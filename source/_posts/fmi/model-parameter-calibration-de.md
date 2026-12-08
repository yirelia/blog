---
title: 仿真模型参数标定的工程实现：目标函数、差分进化与可复现的并行评估
date: 2026-11-16 14:34:50
tags:
  - 参数标定
  - 差分进化
  - 仿真
  - 优化算法
  - Python
  - 数值计算
categories:
  - 仿真建模
---

仿真模型的结构通常由物理定律确定，而模型中的刚度、阻尼、摩擦系数、换热系数等参数往往无法直接测量，或者手册给出的数值与实物存在偏差。参数标定（parameter calibration）要解决的问题是：给定模型和若干次试验的实测曲线，反求一组参数，使模型在相同输入下的仿真输出与实测曲线尽可能一致。

标定在数学上是一个带边界约束的非线性最小化问题，但工程实现的难点并不在优化公式本身，而在于周边的一系列决策：误差如何定义才能跨工况、跨物理量比较；仿真失败如何处理；数千次仿真如何并行且不影响结果；何时可以判定收敛；同一配置重复运行能否得到逐位一致的结果。这些决策任何一处处理不当，都会导致标定结果不可信或不可复现。

本文以差分进化（Differential Evolution, DE）为优化算法，系统阐述一个参数标定内核的完整设计：问题建模、目标函数、仿真接口、算法细节、批量并行评估、终止判定与可复现性保证。最后给出一个可独立运行的演示项目：以带立方刚度的质量-弹簧-阻尼系统为被标定对象，使用合成数据完成两工况、三参数的标定，并通过对照实验验证文中的各项结论。

<!-- more -->

## 一、问题定义

### 1.1 术语

标定涉及的概念较多，先统一术语。

| 术语 | 英文 | 含义 |
|---|---|---|
| 待标定参数 | calibration parameter | 需要反求的模型参数 `θ_j`，每个参数给出初值和上下界 `[l_j, u_j]` |
| 工况 | condition | 一次试验：一组激励条件、一个实测文件、对应一次仿真 |
| 实测数据 | measured data | 试验采集的时间序列，含时间列和若干信号列 |
| 配对 | pair | 一个模型输出与一个实测列的对应关系，带缩放、偏移、权重和容差 |
| 目标值 | target | 实测值经单位换算和零点修正后的序列：实测 × scale + offset |
| 比较窗口 | comparison window | 参与误差计算的时间区间 `[t_s, t_e]` |
| 容差 | tolerance | 配对 RMSE 的上限，只用于判定是否达标，不参与优化 |
| 总误差 | total cost | 优化算法最小化的标量目标 `J(θ)` |

工况之间共享同一组待标定参数。一个工况可以包含多个配对，例如同一次试验同时测量位移和速度。

### 1.2 数学形式

记待标定参数向量为 `θ ∈ R^d`，标定问题表述为：

```text
θ* = argmin J(θ)
      θ

约束：l_j ≤ θ_j ≤ u_j，j = 1, …, d
```

`J(θ)` 的每一次求值都需要在全部工况上各运行一次仿真。这一事实决定了算法选型的基本约束：

1. **目标函数是黑箱**。仿真器通常以 FMU 或可执行程序的形式提供，无法获得解析梯度；数值差分的代价是每个参数额外一次仿真，且仿真器的积分误差会使差分梯度失真。
2. **单次求值代价高**。一次仿真耗时从毫秒到分钟不等，整个标定的计算预算以「仿真次数」计量。
3. **可能存在多个局部极小**。非线性模型在宽参数范围内的误差曲面通常不是凸的。
4. **部分参数组合无法仿真**。参数越过物理可行域时，积分器可能发散或报错。

上述四点共同指向一类方法：无梯度、全局搜索、天然支持批量并行、能容忍求值失败。差分进化满足全部条件，这是本文选用它的原因，第五节给出与其他方法的对比。

## 二、系统组成与数据流

标定内核由四个部分组成：任务配置、目标函数、评估器、优化算法。它们之间的数据流如下：

```text
 task.json ---> build_scenarios() ---> Scenario[]
                                           |
                                           v
 +------------+   X (n x d)    +---------------------+       +------------+
 | DE.ask()   | -------------> | Evaluator           | <---> | simulate() |
 +------------+                | n x m jobs          |       +------------+
       ^                       +---------------------+
       |                                  |
       | continue                         | J (n)
       |                                  v
 +------------+                +---------------------+
 | stop?      | <------------- | DE.tell()           |
 +------------+                +---------------------+
       |
       | maxEpoch / earlyStop / timeout
       v
 finalize()
```

图中各节点的含义：

- `build_scenarios()`：读取实测数据，按 scale、offset 计算目标值，截取比较窗口，得到每个工况的 `Scenario`。
- `DE.ask()`：基于本代种群生成 `n` 个试验个体，组成 `n × d` 的候选矩阵。
- `Evaluator`：把候选矩阵拆成「候选 × 工况」共 `n × m` 个作业，分发给 worker 并行调用仿真器，汇总为每个候选的总误差。
- `DE.tell()`：试验个体与父代逐个比较，执行贪婪选择。
- `stop?`：终止判定，满足最大代数、早停或超时之一即进入收尾。
- `finalize()`：达标判定、接近边界告警、生成复现指纹。

一次标定的生命周期分为五个阶段：

| 阶段 | 工作内容 | 仿真次数 |
|---|---|---|
| prepare | 读取配置与实测数据，构造工况，启动 worker | 0 |
| initial | 在初值处评估一次，失败则整个任务失败 | `m` |
| presearch | 用 Sobol 序列在参数空间撒点，选出初始种群 | `S·m` |
| evolve | 差分进化逐代迭代，直到满足终止条件 | `G·n·m` |
| finalize | 组装结果，判定达标与接近边界，不再大规模仿真 | `m` |

其中 `m` 为工况数，`S` 为预搜索采样点数，`n` 为种群规模，`G` 为实际迭代代数。

分层上有一条原则：**计算内核不依赖任何基础设施**。内核只依赖数值库，通过回调函数向外报告进度和结果；消息队列、任务调度、文件下载等属于外层适配。这样内核可以离线单测，也可以在本地命令行和服务端两种入口之间复用同一套逻辑。

## 三、目标函数的设计

目标函数是标定的核心契约。优化算法只看到一个标量 `J`，因此 `J` 的定义直接决定标定结果的含义。

### 3.1 单位换算与零点修正

实测数据的单位和零点经常与模型输出不一致：位移传感器以 mm 输出而模型以 m 计算，或者传感器存在零点漂移。配对中的 scale 和 offset 用于把实测值换算到模型输出的量纲：

```text
y_target,k = s · y_meas,k + b
```

换算发生在构造工况时，只计算一次。这一设计把「数据预处理」限制在线性换算范围内，复杂的滤波、重采样不进入标定内核。

### 3.2 配对误差：RMSE

对每个配对，在比较窗口内的全部实测时刻上计算均方根误差：

```text
RMSE = sqrt( (1/N) · Σ_k ( y_sim(t_k) − y_target,k )² )
```

`N` 为比较窗口内的实测点数。RMSE 与信号同量纲，便于设定容差（例如位移 RMSE 不超过 0.5 mm）。

### 3.3 工况误差与总误差

一个工况内的多个配对按权重合成：

```text
E_c = Σ_i ( w_i · RMSE_i² ) / Σ_i w_i
```

全部工况的误差取算术平均作为总误差：

```text
J = (1/M) · Σ_c E_c
```

这一定义包含三个有意的选择：

1. **合成时使用 RMSE² 而非 RMSE**。RMSE² 即均方误差，与最小二乘一致，误差曲面在极小点附近光滑；直接对 RMSE 加权，在 RMSE 接近零时梯度方向会发生突变。
2. **权重归一化**。除以 `Σ w_i` 后，所有权重同乘一个常数不改变 `E_c`，用户只需关注相对权重。
3. **工况取平均而非求和**。每个工况内部已按点数取均值，工况之间再取平均，使得每个工况对 `J` 的贡献与采样点数无关。一次 10 s 的试验与一次 100 s 的试验具有相同的话语权，避免长试验淹没短试验。

### 3.4 容差不参与优化

容差只用于收尾时的达标判定：配对 RMSE ≤ 容差即达标；工况内所有带容差的配对都达标，该工况才达标；工况内一个带容差的配对都没有时，判定结果为「未判定」而非「达标」。

容差不进入目标函数，原因在于：如果把容差写成惩罚项（例如 `max(0, RMSE − τ)`），一旦所有配对进入容差范围，目标函数就变为常数零，优化失去方向，最终参数取决于搜索的偶然路径，结果不可解释。

### 3.5 时间对齐：在实测时刻上直接输出

仿真时间网格与实测时间网格一般不一致。常见做法是先按固定步长仿真，再把仿真结果插值到实测时刻。插值会引入与参数无关的额外误差，并且使误差对参数的依赖出现锯齿。

更好的做法是让仿真器直接在实测时刻上输出。对于 ODE 求解器，`solve_ivp` 的 `t_eval` 参数利用稠密输出在指定时刻求值；对于协同仿真（co-simulation）的 FMU，可以把通信点集合取为「等距网格 ∪ 终止时刻 ∪ 比较窗口内的实测时刻」，对几乎重合的点去重，使每个实测时刻恰好是一个通信点。两种方式下，读取到的都是该时刻的状态值，无需插值。

## 四、仿真接口的抽象

评估器通过一个极简接口调用仿真器：

```python
def simulate(params: dict[str, float], condition: dict, sample_times: np.ndarray):
    """成功返回 (True, {输出名: 数组}, None)，失败返回 (False, None, 原因)。"""
```

这个接口有两条约束。

**第一，不抛出异常。** 仿真失败是标定过程中的正常事件而非程序错误：DE 在探索阶段必然会生成物理上不合理的参数组合。如果仿真器以异常表达失败，评估器就需要在多进程边界上捕获、序列化、还原异常，复杂且容易遗漏。以返回值表达失败，失败原因作为数据传递，评估器只需检查一个布尔值。

**第二，失败映射为 `J = +∞`。** 一组参数在任一工况上仿真失败，该组参数即作废，总误差记为正无穷。DE 的贪婪选择保证无穷大的个体永远不会进入种群，因此失败的参数组合会被自然淘汰，不需要额外的约束处理逻辑。需要注意的是，数值发散有时不会使求解器报错，而是产生 NaN；NaN 参与比较时任何比较都返回 False，会破坏选择逻辑，因此 NaN 同样要映射为 `+∞`。

**初值是例外。** 初值处的仿真失败意味着模型或配置本身存在问题（参数名错误、激励缺失、初值越界），继续搜索没有意义。因此 initial 阶段一旦失败，整个任务立即以失败终止，并指明失败的工况。

接入 FMU 时，接口实现的要点是：参数在初始化之前设置（FMI 2.0 中参数在 `fmi2EnterInitializationMode` 之前写入）；每个 worker 进程只加载一次 FMU 动态库并在多次仿真之间复用实例；仿真结束后只返回采样时刻上的输出，不返回完整轨迹，以降低进程间通信量。

## 五、为什么选择差分进化

| 方法 | 是否需要梯度 | 全局性 | 批量并行 | 容忍求值失败 | 主要局限 |
|---|---|---|---|---|---|
| Levenberg–Marquardt / TRF | 需要（数值差分） | 局部 | 差分可并行 | 差 | 依赖初值，差分梯度受积分误差影响 |
| Nelder–Mead | 不需要 | 局部 | 不支持 | 一般 | 高维收敛慢，本质串行 |
| 粒子群（PSO） | 不需要 | 全局 | 支持 | 好 | 超参数较多，易早熟 |
| CMA-ES | 不需要 | 全局 | 支持 | 好 | 实现复杂，小预算下优势不明显 |
| 贝叶斯优化 | 不需要 | 全局 | 有限 | 一般 | 维数超过十几维后代理模型代价高 |
| **差分进化** | 不需要 | 全局 | 支持（同步批量） | 好 | 收敛末段较慢，可接局部精修 |

差分进化由 Storn 与 Price 于 1997 年提出（*Journal of Global Optimization*, 11: 341–359）。它的优势在于：超参数只有种群规模、缩放因子和交叉概率三个，且默认值适用面广；变异步长由种群自身的差分向量决定，具有自适应的尺度；同一代个体相互独立，适合整批并行。其局限是在极小点附近收敛较慢，工程上常在 DE 之后接一次局部精修（如 TRF 或 LM）。

## 六、差分进化的算法细节

### 6.1 变异

对种群中的每个个体 `x_i`，从其余个体中随机选取若干个互不相同的个体，构造变异向量 `v_i`。常用策略：

| 策略 | 变异向量 | 特点 |
|---|---|---|
| rand/1 | `v = x_r0 + F·(x_r1 − x_r2)` | 探索性强，收敛慢 |
| best/1 | `v = x_best + F·(x_r0 − x_r1)` | 收敛快，易早熟 |
| current-to-best/1 | `v = x_i + F·(x_best − x_i) + F·(x_r0 − x_r1)` | 介于两者之间 |
| current-to-rand/1 | `v = x_i + F·(x_r0 − x_i) + F·(x_r1 − x_r2)` | 保持多样性，适合多峰问题 |

`F` 为缩放因子（本文记作 `wf`），常取 0.5～0.9。差分向量 `x_r1 − x_r2` 的尺度随种群收缩而收缩：种群分散时步长大，种群聚拢时步长小，这就是 DE 无需手动调节步长的原因。

### 6.2 交叉

二项式交叉逐维决定试验个体 `u_i` 的每一维取自变异向量还是父代：

```text
u_i,j = v_i,j    若 rand_j < CR 或 j = j_rand
u_i,j = x_i,j    其他情况
```

`j_rand` 是随机选定的一维，保证试验个体至少有一维来自变异向量，避免生成与父代完全相同的个体而浪费一次评估。`CR` 常取 0.9：高交叉概率使参数之间的相关方向能够被同时搜索。

### 6.3 越界处理

变异后的向量可能越过参数边界。常见处理方式有三种：

| 方式 | 做法 | 影响 |
|---|---|---|
| 截断（clip） | 越界维度置为边界值 | 实现简单；最优解位于边界附近时能够精确到达边界 |
| 反射 | 以边界为镜面反射回可行域 | 边界附近采样密度均匀 |
| 随机重置 | 在可行域内重新均匀采样 | scipy 的做法；探索性强，但最优解恰在边界时收敛变慢 |

本文采用截断。截断的副作用是标定结果可能正好落在边界上，这通常意味着边界设置过窄或模型结构不足，因此收尾阶段需要对「接近边界」的参数给出告警（见第十节）。

### 6.4 选择

试验个体 `u_i` 评估后与父代 `x_i` 一对一比较：

```text
x_i ← u_i    若 J(u_i) ≤ J(x_i)
x_i ← x_i    其他情况
```

使用 `≤` 而非 `<`，使得误差相等的试验个体也能替换父代，种群可以在平坦区域内漂移而不是停滞。由于选择是贪婪的，种群中的最优误差单调不增；结合第八节「初值一定在初始种群中」的设计，可以得到一个对使用者有价值的保证：**标定结果的总误差不会大于初值的总误差**。

## 七、同步批量与异步更新

DE 的种群更新存在两种时序：

- **异步更新（immediate）**：每评估完一个试验个体就立即执行选择，后续个体的变异可以使用刚被替换的新个体。经典 DE 论文和 scipy 的默认值采用这种方式。
- **同步批量（deferred）**：一代的全部试验个体都基于本代开始时的种群生成，整批评估完成后再逐个选择。

异步更新在串行条件下收敛略快，但存在两个工程问题：第一，第 `i + 1` 个试验个体的生成依赖第 `i` 个的评估结果，评估无法并行；第二，若强行并行，个体完成的先后顺序会影响后续变异所用的种群，结果取决于进程调度，无法复现。

同步批量消除了代内依赖：`ask()` 一次生成整代候选，`tell()` 一次完成整代选择。评估可以任意并行，而选择的结果只取决于候选和误差的数值，与评估顺序无关。scipy 在 `workers` 大于 1 时也会强制使用 `updating='deferred'`，原因相同。

```text
 main loop           DE              Evaluator             worker pool
     |    ask()       |                  |                      |
     |--------------->|                  |                      |
     |<---------------|  X (n x d)       |                      |
     |    evaluate(X)                    |                      |
     |---------------------------------->|  n x m jobs          |
     |                                   |--------------------->|
     |                                   |<---------------------|
     |                                   |  write by (i, c)     |
     |<----------------------------------|                      |
     |    J (n)                          |                      |
     |    tell(X, J)  |                  |                      |
     |--------------->|                  |                      |
     |    stop? -> next epoch / finalize                        |
```

每一代的时序：主流程调用 `ask()` 得到整代候选；评估器把 `n × m` 个作业交给进程池，结果按（候选编号 `i`, 工况编号 `c`）写回；主流程拿到整代误差后调用 `tell()` 完成选择，再执行终止判定。

## 八、初始种群：初值与 Sobol 预搜索

初始种群的质量对 DE 的收敛速度影响显著。本文的初始种群由两部分组成：

1. **用户给定的初值**，保证在第 0 代中。这是第六节「结果不劣于初值」保证的前提。
2. **预搜索的最优点**。用 Sobol 低差异序列在参数空间中撒 `S` 个点并全部评估，按误差升序取前 `n − 1` 个。

Sobol 序列相比独立均匀随机采样，在同样点数下对空间的覆盖更均匀，不会出现大片空白或局部聚集。加扰（scramble）的 Sobol 序列由种子控制，保持确定性。采样点数取 `S = max(256, 10n)`：对于低维问题，256 个点已能以较高概率在每个吸引域内落点；对于大种群，保证采样点至少是种群规模的 10 倍，使选出的初始种群具有足够的筛选余地。

预搜索相当于一次粗粒度的全局扫描，代价是 `S·m` 次仿真。在演示案例中，预搜索把最优误差从初值的 7.1×10⁻¹ 降到 4.8×10⁻³，下降两个数量级，之后 DE 只需在一个较好的区域内精细搜索。

## 九、批量评估与并行

### 9.1 作业粒度：候选 × 工况

评估器把一批 `n` 个候选在 `m` 个工况上的仿真拆成 `n × m` 个独立作业。以「候选 × 工况」而非「候选」为粒度，可以在工况数较多、候选数较少时仍然充分利用 worker。

作业结果按（候选编号, 工况编号）写回结果矩阵，再逐行计算总误差。写回位置由编号决定而非由完成顺序决定，因此 worker 数量、调度顺序都不影响结果。

### 9.2 进程而非线程

并行采用多进程，原因有三：Python 的全局解释器锁使 CPU 密集的纯 Python 求解无法通过线程加速；许多 FMU 的动态库包含全局状态，同一进程内并发调用不安全；单个仿真崩溃（例如动态库内部访问越界）在多进程模型下只影响一个 worker，主进程可以重启该 worker 后继续。

### 9.3 数据只传一次

工况数据（实测序列、目标值）在整个标定过程中不变。通过进程池的 `initializer` 在 worker 启动时传入一次，之后每个作业只传递候选编号、工况编号和参数向量，进程间通信量与实测数据规模无关。

### 9.4 失败短路

一组参数在某个工况上失败后，它在其他工况上的仿真已无意义。生产实现中可以在收到失败结果后丢弃该候选尚在排队的作业，节省计算量。演示代码为保持简洁未实现这一优化，但保留了「任一工况失败则 `J = +∞`」的语义。

### 9.5 Windows 平台的 spawn 启动

Windows 上的多进程只能以 spawn 方式启动：子进程重新导入主模块。入口脚本必须用 `if __name__ == "__main__":` 保护，否则每个 worker 都会再次执行标定主流程，表现为进程数量失控或程序挂起。

## 十、终止条件与收敛判定

### 10.1 三类终止条件

| 条件 | 判定方式 | 终态 |
|---|---|---|
| 跑满 | 迭代达到最大代数 | 完成 |
| 早停 | 种群已收敛（判据见 10.2） | 完成 |
| 超时 | 累计运行时间达到上限 | 超时，返回当前最优，标记未收敛 |

超时只在代与代之间检查，不中断正在进行的一代。这样超时返回的结果等价于「用同一种子跑到第 `g` 代」的结果，仍然可以复现。

### 10.2 停滞不等于收敛

一种直观的早停判据是：连续若干代最优误差的改进量都小于阈值，即判定收敛。这一判据存在缺陷。以下是演示案例中关闭早停后逐代记录的数据：

| 代数 | 最优误差 J | 种群误差相对离散度 std/\|mean\| | 最优参数 (k, c, k3) |
|---|---|---|---|
| 5 | 1.2790751e-04 | 7.41e-01 | (41.4957, 1.1955, 814.1171) |
| 10 | 1.2572194e-05 | 1.24e+00 | (40.1134, 1.1996, 800.5300) |
| 20 | 1.2572194e-05 | 5.39e-01 | (40.1134, 1.1996, 800.5300) |
| 30 | 1.2572194e-05 | 7.02e-02 | (40.1134, 1.1996, 800.5300) |
| 40 | 1.2507328e-05 | 3.55e-03 | (40.0351, 1.1998, 800.2541) |
| 50 | 1.2502785e-05 | 1.56e-04 | (40.0219, 1.1994, 800.2146) |
| 60 | 1.2502480e-05 | 6.69e-06 | (40.0275, 1.1994, 800.2388) |
| 80 | 1.2502472e-05 | 7.36e-09 | (40.0277, 1.1994, 800.2371) |

第 10 代到第 30 代，最优误差完全没有变化。若采用「连续 10 代无改进即停止」的判据，标定会在第 20 代结束，得到 k = 40.11。而此时种群的相对离散度仍高达 0.5，大部分个体尚未到达最优区域；继续迭代后，种群聚拢，最优点移动到 k = 40.03，误差进一步下降。用 Nelder–Mead 从第 20 代的最优点出发做局部精修，得到的极小值为 1.25025×10⁻⁵，与第 60 代以后的结果一致，说明第 20 代的结果并未收敛。

停滞的原因在于：最优个体只有在某个试验个体优于它时才会更新，而种群其余个体在收敛过程中主要改善的是自身，暂时不会产生优于全局最优的试验个体。

因此本文采用种群离散度作为早停判据：

```text
std(J_1, …, J_n) ≤ r_tol · |mean(J_1, …, J_n)|
```

即整个种群的误差已经聚拢到同一水平，并要求代数不少于 `minEpoch`。scipy 的 `differential_evolution` 使用同一类判据（`tol` 与 `atol` 参数）。演示案例中取 `r_tol = 1e-4`，标定在第 52 代结束。

### 10.3 达标判定与边界告警

收尾阶段对最优参数做两项检查：

- **达标判定**：按 3.4 节的规则逐配对、逐工况判定。存在未达标工况时，任务仍以「完成」结束并给出告警，结果可以导出；是否接受由使用者决定。
- **接近边界告警**：参数与上下界的距离小于区间宽度的 1% 时给出告警。最优参数贴近边界，通常说明真实值在边界之外，需要放宽边界或检查模型结构。

## 十一、可复现性

「同一配置、同一种子、同一软件版本、同一平台，结果逐位一致」是标定内核必须满足的性质。不可复现的标定结果无法审查、无法回归测试，也无法与其他工具对标。实现上需要逐项消除不确定性来源：

| 不确定性来源 | 处理方式 |
|---|---|
| 随机数 | 全程只用一个以种子初始化的生成器，每个个体消耗的随机数次数固定 |
| 评估顺序 | 同步批量更新；结果按编号写回 |
| 并列最优 | 误差相等时取下标最小的个体，`argmin` 和稳定排序天然满足 |
| 墙钟时间 | 时间只用于超时判定，且只在代与代之间检查，不进入算法逻辑 |
| 浮点归约顺序 | 误差按固定顺序累加，不使用依赖线程数的并行归约 |
| 平台差异 | 求解器版本、BLAS 实现、编译器优化会导致末位差异，复现承诺限定在同一平台 |

演示代码在结果中输出一个「复现指纹」：最优参数向量与最优误差的二进制表示的 SHA-256 摘要前 16 位。两次运行的指纹相同，即证明结果逐位一致。第十二节的实验对比了 1 个 worker 与 4 个 worker 的运行结果。

## 十二、演示项目

### 12.1 被标定对象

演示模型是带立方刚度的质量-弹簧-阻尼系统（Duffing 振子），在阶跃外力作用下运动：

```text
m·x'' + c·x' + k·x + k3·x³ = F
```

质量 m = 2 kg 已知，待标定参数为线性刚度 `k`、阻尼系数 `c` 和立方刚度 `k3`。模型输出位移 `x` 与速度 `v`。

合成实测数据的生成方式：取真值 k = 40 N/m、c = 1.2 N·s/m、k3 = 800 N/m³ 仿真，在位移上叠加标准差 0.2 mm 的高斯噪声，在速度上叠加标准差 0.005 m/s 的高斯噪声。设置两个工况：

| 工况 | 外力 F | 峰值位移 | 峰值处立方项与线性项之比 `k3·x²/k` | 传感器零点 |
|---|---|---|---|---|
| small | 1 N | 44.35 mm | 约 4% | 0 mm |
| large | 20 N | 378.66 mm | 约 287% | +5 mm |

两个工况的设置有明确目的：小外力下位移小，立方项 `k3·x³` 的贡献很弱，主要反映 `k` 和 `c`；大外力下立方项显著，才能确定 `k3`。large 工况的位移传感器带有 +5 mm 的零点偏差，用配对中的 offset 抵消。

### 12.2 项目结构

```text
calib-demo/
├── requirements.txt     # 依赖：numpy、scipy
├── model.py             # 被标定模型与仿真接口
├── make_data.py         # 生成合成实测数据
├── objective.py         # 工况构造与目标函数
├── de.py                # 同步批量差分进化与 Sobol 预搜索
├── calibrate.py         # 评估器、生命周期、结果报告
├── compare_scipy.py     # 与 scipy 实现交叉核对
├── task.json            # 标定任务配置
└── data/                # 运行 make_data.py 后生成
    ├── small.csv
    └── large.csv
```

### 12.3 依赖

```text
numpy>=2.0
scipy>=1.15
```

`qmc.Sobol` 与 `differential_evolution` 的 `rng` 参数自 SciPy 1.15 起提供，因此要求 SciPy 不低于 1.15。

### 12.4 模型：model.py

```python
"""演示模型：带立方刚度的质量-弹簧-阻尼系统（Duffing 振子），受阶跃外力作用。

    m·x'' + c·x' + k·x + k3·x³ = F

待标定参数：k（线性刚度，N/m）、c（阻尼系数，N·s/m）、k3（立方刚度，N/m³）。
质量 m 视为已知。模型输出：位移 x（m）、速度 v（m/s）。
"""
from __future__ import annotations

import numpy as np
from scipy.integrate import solve_ivp

MASS = 2.0  # kg，已知量，不参与标定


def simulate(params: dict[str, float], condition: dict, sample_times: np.ndarray):
    """只在 sample_times 上输出结果。

    成功返回 (True, {"x": ..., "v": ...}, None)；失败返回 (False, None, 原因)，不抛异常。
    """
    k, c, k3 = params["k"], params["c"], params["k3"]
    force = condition["force"]

    def rhs(t, y):
        x, v = y
        return [v, (force - c * v - k * x - k3 * x ** 3) / MASS]

    sol = solve_ivp(rhs, (condition["start"], condition["stop"]), [condition["x0"], 0.0],
                    t_eval=sample_times, method="DOP853", rtol=1e-8, atol=1e-10)
    if not sol.success:
        return False, None, sol.message
    return True, {"x": sol.y[0], "v": sol.y[1]}, None
```

积分器选用 8 阶显式方法 DOP853，相对容差 10⁻⁸。积分误差必须远小于测量噪声，否则误差曲面会因积分误差而出现锯齿，DE 的末段收敛会受到干扰（见第十三节）。

### 12.5 合成数据：make_data.py

```python
"""生成合成「实测」数据：用一组真值仿真，再叠加测量噪声和传感器零点偏差。"""
from __future__ import annotations

import csv
from pathlib import Path

import numpy as np

from model import simulate

TRUE_PARAMS = {"k": 40.0, "c": 1.2, "k3": 800.0}
CONDITIONS = {
    # zero_mm：位移传感器的零点偏差（mm），标定时用 offset 抵消
    "small": {"force": 1.0, "x0": 0.0, "start": 0.0, "stop": 10.0, "zero_mm": 0.0},
    "large": {"force": 20.0, "x0": 0.0, "start": 0.0, "stop": 10.0, "zero_mm": 5.0},
}
SIGMA_X_MM = 0.2    # 位移噪声标准差，mm
SIGMA_V = 0.005     # 速度噪声标准差，m/s


def main() -> None:
    rng = np.random.default_rng(2026)
    out = Path(__file__).parent / "data"
    out.mkdir(exist_ok=True)
    t = np.round(np.arange(0.0, 10.0 + 1e-9, 0.02), 6)
    for cid, cond in CONDITIONS.items():
        ok, y, err = simulate(TRUE_PARAMS, cond, t)
        assert ok, err
        disp_mm = y["x"] * 1000.0 + cond["zero_mm"] + rng.normal(0.0, SIGMA_X_MM, t.size)
        vel = y["v"] + rng.normal(0.0, SIGMA_V, t.size)
        with open(out / f"{cid}.csv", "w", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerow(["time", "disp_mm", "vel"])
            for ti, xi, vi in zip(t, disp_mm, vel):
                writer.writerow([f"{ti:.2f}", f"{xi:.4f}", f"{vi:.5f}"])
        print(f"{cid}: {t.size} 行，峰值位移 {y['x'].max() * 1000:.2f} mm -> data/{cid}.csv")


if __name__ == "__main__":
    main()
```

### 12.6 目标函数：objective.py

```python
"""目标函数：配对 RMSE → 工况误差 → 总误差。

- 目标值 = 实测值 × scale + offset（单位换算与零点修正）
- 配对 RMSE = sqrt(mean((仿真 − 目标)²))，只在比较窗口 [start, stop] 内的实测点上计算
- 工况误差 E = Σ w·RMSE² / Σ w
- 总误差 J = 各工况误差的算术平均
"""
from __future__ import annotations

import csv
import math
from dataclasses import dataclass
from pathlib import Path

import numpy as np

from model import simulate


@dataclass(frozen=True)
class Pair:
    output: str             # 模型输出名
    column: str             # 实测文件列名
    target: np.ndarray      # 已换算的目标值
    weight: float
    tolerance: float | None  # RMSE 上限，只用于达标判定，不参与优化


@dataclass(frozen=True)
class Scenario:
    id: str
    condition: dict
    times: np.ndarray
    pairs: tuple[Pair, ...]


def read_csv(path: Path) -> dict[str, np.ndarray]:
    with open(path, encoding="utf-8", newline="") as f:
        rows = list(csv.DictReader(f))
    return {key: np.array([float(r[key]) for r in rows]) for key in rows[0]}


def build_scenarios(task: dict, base_dir: Path, only: set[str] | None = None) -> tuple[Scenario, ...]:
    scenarios = []
    for c in task["conditions"]:
        if only is not None and c["id"] not in only:
            continue
        data = read_csv(base_dir / c["file"])
        t = data["time"]
        window = (t >= c["start"]) & (t <= c["stop"])
        pairs = tuple(Pair(output=p["output"], column=p["column"],
                           target=data[p["column"]][window] * p["scale"] + p["offset"],
                           weight=p["weight"], tolerance=p.get("tolerance")) for p in c["pairs"])
        scenarios.append(Scenario(id=c["id"], condition=c, times=t[window], pairs=pairs))
    return tuple(scenarios)


def pair_rmse(simulated: np.ndarray, target: np.ndarray) -> float:
    return float(np.sqrt(np.mean((simulated - target) ** 2)))


def condition_cost(rmse, weights) -> float:
    return sum(w * r * r for w, r in zip(weights, rmse)) / sum(weights)


def total_cost(condition_costs) -> float:
    return sum(condition_costs) / len(condition_costs)


def run_job(names, x, scenario: Scenario):
    """一个作业 = 一组参数 × 一个工况。返回 (工况误差, 各配对 RMSE)；仿真失败返回 (inf, None)。"""
    ok, values, _ = simulate(dict(zip(names, map(float, x))), scenario.condition, scenario.times)
    if not ok:
        return math.inf, None
    rmse = tuple(pair_rmse(values[p.output], p.target) for p in scenario.pairs)
    cost = condition_cost(rmse, [p.weight for p in scenario.pairs])
    if not math.isfinite(cost):  # 数值发散产生的 NaN 同样视为失败
        return math.inf, None
    return cost, rmse
```

`build_scenarios` 在标定开始前一次性完成目标值换算与比较窗口截取；`run_job` 是 worker 中执行的最小单元，对应第九节所述的「一组参数 × 一个工况」。

### 12.7 差分进化：de.py

```python
"""同步批量差分进化（DE）与 Sobol 预搜索。

- ask() 用本代开始时的种群一次生成全部试验个体，tell() 逐个贪婪选择。
  同一代的试验个体互不依赖，因此可以整批并行评估，结果与评估顺序无关。
- 全程只使用一个随机数生成器，调用次数和顺序固定，同一 seed 的候选序列逐位一致。
"""
from __future__ import annotations

import warnings

import numpy as np
from scipy.stats import qmc

DONORS = {"rand_1": 3, "best_1": 2, "current_to_rand": 3}


class DifferentialEvolution:
    def __init__(self, lower, upper, population, costs, *, wf, cr, strategy, rng):
        self.lower, self.upper = np.asarray(lower, float), np.asarray(upper, float)
        self.X = np.array(population, dtype=float)
        self.cost = np.array(costs, dtype=float)
        self.wf, self.cr, self.strategy, self.rng = wf, cr, strategy, rng

    @property
    def best_index(self) -> int:
        return int(np.argmin(self.cost))  # 并列时取下标最小的个体

    def ask(self) -> np.ndarray:
        X, wf = self.X, self.wf
        n, d = X.shape
        g = X[self.best_index]
        trials = np.empty_like(X)
        for i in range(n):
            r = self.rng.choice([j for j in range(n) if j != i], DONORS[self.strategy], replace=False)
            if self.strategy == "rand_1":
                v = X[r[0]] + wf * (X[r[1]] - X[r[2]])
            elif self.strategy == "best_1":
                v = g + wf * (X[r[0]] - X[r[1]])
            else:  # current_to_rand
                v = X[i] + wf * (X[r[0]] - X[i]) + wf * (X[r[1]] - X[r[2]])
            mask = self.rng.random(d) < self.cr
            mask[self.rng.integers(d)] = True  # 至少一维取自变异向量，避免试验个体与父代相同
            trials[i] = np.clip(np.where(mask, v, X[i]), self.lower, self.upper)
        return trials

    def tell(self, trials: np.ndarray, costs: np.ndarray) -> None:
        better = costs <= self.cost
        self.X[better] = trials[better]
        self.cost[better] = costs[better]


def sobol_points(n: int, lower, upper, seed: int) -> np.ndarray:
    sampler = qmc.Sobol(d=len(lower), scramble=True, rng=np.random.default_rng(seed))
    with warnings.catch_warnings():
        warnings.simplefilter("ignore", UserWarning)  # n 不是 2 的幂时的均衡性提示
        unit = sampler.random(n)
    return qmc.scale(unit, lower, upper)
```

`ask()` 中每个个体固定消耗三类随机数：`choice` 选取差分个体、`random(d)` 决定交叉掩码、`integers(d)` 选取 `j_rand`。调用次数与评估结果无关，这是可复现性的基础。

### 12.8 主程序：calibrate.py

```python
"""参数标定主程序：initial → presearch → evolve → finalize。

用法：python calibrate.py [--task task.json] [--workers 4] [--seed 42] [--only small]
"""
from __future__ import annotations

import argparse
import hashlib
import json
import math
import time
from concurrent.futures import ProcessPoolExecutor
from pathlib import Path

import numpy as np

import objective
from de import DifferentialEvolution, sobol_points

# ---------------------------------------------------------------- 评估器

_SCENARIOS: tuple[objective.Scenario, ...] = ()
_NAMES: list[str] = []


def _init_worker(scenarios, names) -> None:
    """每个 worker 启动时接收一次工况数据，之后的作业只传参数向量。"""
    global _SCENARIOS, _NAMES
    _SCENARIOS, _NAMES = scenarios, names


def _job(arg):
    i, c, x = arg
    return i, c, objective.run_job(_NAMES, x, _SCENARIOS[c])


class Evaluator:
    """把一批候选参数在全部工况上仿真，返回每组参数的总误差 J。"""

    def __init__(self, scenarios, names, workers: int) -> None:
        self.scenarios, self.names, self.m = scenarios, names, len(scenarios)
        self.simulations = 0
        self.failed = 0
        self.pool = None
        if workers > 1:
            self.pool = ProcessPoolExecutor(workers, initializer=_init_worker, initargs=(scenarios, names))
        else:
            _init_worker(scenarios, names)

    def evaluate(self, X: np.ndarray) -> np.ndarray:
        jobs = [(i, c, X[i]) for i in range(len(X)) for c in range(self.m)]
        mapper = self.pool.map(_job, jobs, chunksize=4) if self.pool else map(_job, jobs)
        parts = np.empty((len(X), self.m))
        for i, c, (cost, _) in mapper:   # 按 (候选, 工况) 写回，与完成顺序无关
            parts[i, c] = cost
        self.simulations += len(jobs)
        self.failed += int(np.isinf(parts).sum())
        return np.array([math.inf if np.isinf(row).any() else objective.total_cost(row) for row in parts])

    def detail(self, x: np.ndarray):
        """单组参数的逐工况结果，只在收尾时调用一次。"""
        return [objective.run_job(self.names, x, s) for s in self.scenarios]

    def close(self) -> None:
        if self.pool:
            self.pool.shutdown()


# ---------------------------------------------------------------- 生命周期

def early_stop(costs: np.ndarray, epoch: int, min_epoch: int, rtol: float) -> bool:
    """epoch ≥ minEpoch 之后，种群误差的相对离散度 std/|mean| 小于 rtol，即整个种群已经聚拢。"""
    return epoch >= min_epoch and float(np.std(costs)) <= rtol * abs(float(np.mean(costs)))


def bound_warning(name, value, low, high, ratio):
    margin = (high - low) * ratio
    if value - low < margin:
        return f"{name} = {value:.6g}，接近下界 {low:g}"
    if high - value < margin:
        return f"{name} = {value:.6g}，接近上界 {high:g}"
    return None


def run_calibration(task: dict, base_dir: Path, *, workers: int = 1, seed: int | None = None,
                    only: set[str] | None = None, log=print) -> dict:
    algo = task["algorithm"]
    seed = algo["seed"] if seed is None else seed
    pop, epochs = algo["popSize"], algo["epoch"]
    names = [p["name"] for p in task["parameters"]]
    lower = np.array([p["min"] for p in task["parameters"]], float)
    upper = np.array([p["max"] for p in task["parameters"]], float)
    x0 = np.array([p["initial"] for p in task["parameters"]], float)
    scenarios = objective.build_scenarios(task, base_dir, only)
    started = time.perf_counter()
    ev = Evaluator(scenarios, names, workers)
    try:
        # 1. initial：初值必须能仿真，否则直接失败
        c0 = ev.evaluate(x0[None, :])[0]
        if math.isinf(c0):
            raise RuntimeError("初值下仿真失败，检查初值和模型")
        log(f"[initial]   J0 = {c0:.6e}")

        # 2. presearch：Sobol 撒点，第 0 代 = 初值 + 最好的 pop-1 个点
        n_samples = max(256, 10 * pop)
        samples = sobol_points(n_samples, lower, upper, seed)
        costs = ev.evaluate(samples)
        order = np.argsort(costs, kind="stable")[:pop - 1]
        population = np.vstack([x0, samples[order]])
        pop_costs = np.concatenate([[c0], costs[order]])
        log(f"[presearch] {n_samples} 个采样点，第 0 代最优 J = {pop_costs.min():.6e}")

        # 3. evolve：同步批量 DE
        de = DifferentialEvolution(lower, upper, population, pop_costs, wf=algo["wf"], cr=algo["cr"],
                                   strategy=algo["strategy"], rng=np.random.default_rng(seed))
        history = [float(de.cost.min())]
        reason, epoch = "maxEpoch", 0
        es = task["earlyStop"]
        for epoch in range(1, epochs + 1):
            trials = de.ask()
            de.tell(trials, ev.evaluate(trials))
            history.append(float(de.cost.min()))
            if epoch == 1 or epoch % 10 == 0:
                log(f"[evolve]    epoch {epoch:3d}  best J = {history[-1]:.6e}  仿真 {ev.simulations} 次")
            if early_stop(de.cost, epoch, es["minEpoch"], es["rtol"]):
                reason = "earlyStop"
                log(f"[evolve]    epoch {epoch:3d}  种群误差相对离散度小于 {es['rtol']:g}，提前结束")
                break

        # 4. finalize：组装结果，判定达标和接近边界
        best = de.X[de.best_index].copy()
        conditions = []
        for s, (cost, rmse) in zip(scenarios, ev.detail(best)):
            pairs = [{"output": p.output, "column": p.column, "rmse": r,
                      "pass": None if p.tolerance is None else r <= p.tolerance}
                     for p, r in zip(s.pairs, rmse)]
            judged = [q["pass"] for q in pairs if q["pass"] is not None]
            conditions.append({"id": s.id, "cost": cost, "pairs": pairs, "pass": all(judged) if judged else None})
        warnings = [w for w in (bound_warning(n, v, lo, hi, task["boundHitRatio"])
                                for n, v, lo, hi in zip(names, best, lower, upper)) if w]
        warnings += [f"工况 {c['id']} 未达标" for c in conditions if c["pass"] is False]
        return {
            "parameters": dict(zip(names, map(float, best))),
            "totalCost": float(de.cost.min()),
            "initialCost": float(c0),
            "lastEpoch": epoch,
            "reason": reason,
            "simulations": ev.simulations,
            "failedSimulations": ev.failed,
            "conditions": conditions,
            "warnings": warnings,
            "history": history,
            "elapsedSeconds": round(time.perf_counter() - started, 2),
            # 复现指纹：最优参数与误差的二进制摘要，逐位一致时才相同
            "fingerprint": hashlib.sha256(best.tobytes() + de.cost.min().tobytes()).hexdigest()[:16],
        }
    finally:
        ev.close()


def print_report(result: dict) -> None:
    print("\n========== 标定结果 ==========")
    for name, value in result["parameters"].items():
        print(f"  {name:<4} = {value:.6g}")
    print(f"  总误差 J: {result['initialCost']:.6e} -> {result['totalCost']:.6e}")
    print(f"  结束原因: {result['reason']}，第 {result['lastEpoch']} 代，"
          f"仿真 {result['simulations']} 次（失败 {result['failedSimulations']} 次），"
          f"耗时 {result['elapsedSeconds']} s")
    for c in result["conditions"]:
        print(f"  工况 {c['id']:<6} E = {c['cost']:.6e}  达标: {c['pass']}")
        for p in c["pairs"]:
            print(f"      {p['output']} <- {p['column']:<8} RMSE = {p['rmse']:.6g}  达标: {p['pass']}")
    for w in result["warnings"]:
        print(f"  [告警] {w}")
    print(f"  复现指纹: {result['fingerprint']}")


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--task", default="task.json")
    ap.add_argument("--workers", type=int, default=1)
    ap.add_argument("--seed", type=int)
    ap.add_argument("--only", nargs="*", help="只使用这些工况")
    args = ap.parse_args()
    task_path = Path(args.task).resolve()
    task = json.loads(task_path.read_text(encoding="utf-8"))
    result = run_calibration(task, task_path.parent, workers=args.workers, seed=args.seed,
                             only=set(args.only) if args.only else None)
    print_report(result)
    out = task_path.parent / "result.json"
    out.write_text(json.dumps(result, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"  结果已写入 {out.name}")


if __name__ == "__main__":  # Windows 以 spawn 方式启动 worker，必须有这个保护
    main()
```

### 12.9 任务配置：task.json

```json
{
  "parameters": [
    {"name": "k",  "initial": 20.0, "min": 5.0,  "max": 100.0},
    {"name": "c",  "initial": 0.5,  "min": 0.05, "max": 5.0},
    {"name": "k3", "initial": 0.0,  "min": 0.0,  "max": 2000.0}
  ],
  "conditions": [
    {
      "id": "small", "file": "data/small.csv",
      "force": 1.0, "x0": 0.0, "start": 0.0, "stop": 10.0,
      "pairs": [
        {"output": "x", "column": "disp_mm", "scale": 0.001, "offset": 0.0,    "weight": 1.0, "tolerance": 0.0005},
        {"output": "v", "column": "vel",     "scale": 1.0,   "offset": 0.0,    "weight": 1.0, "tolerance": 0.01}
      ]
    },
    {
      "id": "large", "file": "data/large.csv",
      "force": 20.0, "x0": 0.0, "start": 0.0, "stop": 10.0,
      "pairs": [
        {"output": "x", "column": "disp_mm", "scale": 0.001, "offset": -0.005, "weight": 1.0, "tolerance": 0.0005},
        {"output": "v", "column": "vel",     "scale": 1.0,   "offset": 0.0,    "weight": 1.0, "tolerance": 0.01}
      ]
    }
  ],
  "algorithm": {"epoch": 100, "popSize": 20, "wf": 0.7, "cr": 0.9, "strategy": "current_to_rand", "seed": 42},
  "earlyStop": {"minEpoch": 20, "rtol": 1e-4},
  "boundHitRatio": 0.01
}
```

### 12.10 交叉核对：compare_scipy.py

```python
"""用 scipy.optimize.differential_evolution 求解同一个目标函数，交叉核对自研实现的结果。"""
from __future__ import annotations

import json
import math
from pathlib import Path

import numpy as np
from scipy.optimize import differential_evolution

import objective


class TotalCost:
    """可 pickle 的目标函数，workers > 1 时 scipy 会把它发给子进程。"""

    def __init__(self, scenarios, names):
        self.scenarios, self.names = scenarios, names

    def __call__(self, x):
        costs = [objective.run_job(self.names, x, s)[0] for s in self.scenarios]
        return math.inf if any(math.isinf(c) for c in costs) else objective.total_cost(costs)


def main() -> None:
    base = Path(__file__).parent
    task = json.loads((base / "task.json").read_text(encoding="utf-8"))
    names = [p["name"] for p in task["parameters"]]
    bounds = [(p["min"], p["max"]) for p in task["parameters"]]
    x0 = [p["initial"] for p in task["parameters"]]
    f = TotalCost(objective.build_scenarios(task, base), names)
    res = differential_evolution(
        f, bounds, strategy="currenttobest1bin", popsize=7, maxiter=100, mutation=0.7, recombination=0.9,
        rng=42, init="sobol", x0=x0, tol=1e-4, polish=False, updating="deferred", workers=4)
    print("scipy DE:", {n: round(float(v), 4) for n, v in zip(names, res.x)}, f"J = {res.fun:.6e}",
          f"迭代 {res.nit} 代，目标函数调用 {res.nfev} 次")
    ours = json.loads((base / "result.json").read_text(encoding="utf-8"))
    print("本文实现:", {k: round(v, 4) for k, v in ours["parameters"].items()}, f"J = {ours['totalCost']:.6e}")


if __name__ == "__main__":
    main()
```

### 12.11 运行步骤与输出

创建虚拟环境并安装依赖：

```bash
python -m venv .venv
source .venv/bin/activate        # Windows 使用 .venv\Scripts\activate
pip install -r requirements.txt
```

生成合成数据：

```bash
python make_data.py
```

```text
small: 501 行，峰值位移 44.35 mm -> data/small.csv
large: 501 行，峰值位移 378.66 mm -> data/large.csv
```

以 4 个 worker 运行标定：

```bash
python calibrate.py --workers 4
```

```text
[initial]   J0 = 7.122279e-01
[presearch] 256 个采样点，第 0 代最优 J = 4.763763e-03
[evolve]    epoch   1  best J = 4.396630e-03  仿真 554 次
[evolve]    epoch  10  best J = 1.257219e-05  仿真 914 次
[evolve]    epoch  20  best J = 1.257219e-05  仿真 1314 次
[evolve]    epoch  30  best J = 1.257219e-05  仿真 1714 次
[evolve]    epoch  40  best J = 1.250733e-05  仿真 2114 次
[evolve]    epoch  50  best J = 1.250278e-05  仿真 2514 次
[evolve]    epoch  52  种群误差相对离散度小于 0.0001，提前结束

========== 标定结果 ==========
  k    = 40.0297
  c    = 1.19946
  k3   = 800.25
  总误差 J: 7.122279e-01 -> 1.250264e-05
  结束原因: earlyStop，第 52 代，仿真 2594 次（失败 0 次），耗时 71.24 s
  工况 small  E = 1.275802e-05  达标: True
      x <- disp_mm  RMSE = 0.000212472  达标: True
      v <- vel      RMSE = 0.00504687  达标: True
  工况 large  E = 1.224725e-05  达标: True
      x <- disp_mm  RMSE = 0.000200036  达标: True
      v <- vel      RMSE = 0.00494515  达标: True
  复现指纹: 66e01a3e29d67fbe
  结果已写入 result.json
```

输出中的几个数值值得逐项解读：

- **总误差下降到噪声水平**。理论上，若模型与真值完全一致，残差只剩测量噪声，每个工况的误差约为 `(σ_x² + σ_v²)/2 = (0.0002² + 0.005²)/2 ≈ 1.25e-5`。标定得到的 J = 1.2503×10⁻⁵ 与此吻合，各配对 RMSE 也分别接近 0.2 mm 和 0.005 m/s。总误差达到噪声水平，说明模型已解释了数据中除噪声以外的全部成分，这是判断标定是否充分的一个实用标准。
- **参数相对误差在 0.1% 以内**。`k`、`c`、`k3` 的相对误差分别约为 0.07%、0.04%、0.03%。残余偏差来自测量噪声：标定结果的总误差略低于真值处的总误差（1.25247×10⁻⁵），即优化器拟合了一部分噪声，这是有限样本下最小二乘估计的正常现象。
- **早停生效**。第 52 代种群离散度降到 10⁻⁴ 以下，提前结束，共仿真 2594 次。

### 12.12 实验一：复现性

以 1 个 worker 重新运行：

```bash
python calibrate.py --workers 1
```

```text
[initial]   J0 = 7.122279e-01
[presearch] 256 个采样点，第 0 代最优 J = 4.763763e-03
[evolve]    epoch   1  best J = 4.396630e-03  仿真 554 次
[evolve]    epoch  10  best J = 1.257219e-05  仿真 914 次
[evolve]    epoch  20  best J = 1.257219e-05  仿真 1314 次
[evolve]    epoch  30  best J = 1.257219e-05  仿真 1714 次
[evolve]    epoch  40  best J = 1.250733e-05  仿真 2114 次
[evolve]    epoch  50  best J = 1.250278e-05  仿真 2514 次
[evolve]    epoch  52  种群误差相对离散度小于 0.0001，提前结束

========== 标定结果 ==========
  k    = 40.0297
  c    = 1.19946
  k3   = 800.25
  总误差 J: 7.122279e-01 -> 1.250264e-05
  结束原因: earlyStop，第 52 代，仿真 2594 次（失败 0 次），耗时 164.58 s
  工况 small  E = 1.275802e-05  达标: True
      x <- disp_mm  RMSE = 0.000212472  达标: True
      v <- vel      RMSE = 0.00504687  达标: True
  工况 large  E = 1.224725e-05  达标: True
      x <- disp_mm  RMSE = 0.000200036  达标: True
      v <- vel      RMSE = 0.00494515  达标: True
  复现指纹: 66e01a3e29d67fbe
  结果已写入 result.json
```

两次运行的 worker 数不同，耗时分别为 164.58 s 和 71.24 s，而最优参数、各工况误差与复现指纹 `66e01a3e29d67fbe` 完全相同。并行只改变计算速度，不改变计算结果。

4 个 worker 的加速比约为 2.3，低于理想值 4。主要原因有三：Windows 以 spawn 方式启动进程的固定开销；主进程与 worker 之间的参数序列化开销；同步批量更新在每一代末尾需要等待全部作业完成，一代中最慢的作业决定该代的耗时。单次仿真耗时越长、种群越大，这些开销所占比例越低。

### 12.13 实验二：与 scipy 交叉核对

```bash
python compare_scipy.py
```

```text
scipy DE: {'k': 40.0279, 'c': 1.1994, 'k3': 800.2385} J = 1.250247e-05 迭代 44 代，目标函数调用 1440 次
本文实现: {'k': 40.0297, 'c': 1.1995, 'k3': 800.2496} J = 1.250264e-05
```

scipy 使用的是 current-to-best/1 策略与随机重置的越界处理，搜索路径与本文实现不同，因此不追求逐位一致。两者的参数在前 4 位有效数字上一致，总误差在前 5 位有效数字上一致（1.2502×10⁻⁵），说明两种实现收敛到同一极小点，自研实现没有系统性偏差。

两者第 6 位的差异来自早停阈值：本文实现在种群离散度降到 10⁻⁴ 时停止，此时最优误差距离极小值还有约 1.4×10⁻⁵ 的相对差距。第十节关闭早停的实验中，第 80 代的最优误差为 1.2502472×10⁻⁵，与 scipy 的结果一致。需要更高精度时，可以收紧 `rtol` 或在 DE 之后接局部精修。

### 12.14 实验三：工况设计与参数可辨识性

只使用 small 工况标定：

```bash
python calibrate.py --workers 4 --only small
```

```text
[initial]   J0 = 3.204955e-03
[presearch] 256 个采样点，第 0 代最优 J = 1.331794e-05
[evolve]    epoch   1  best J = 1.331794e-05  仿真 277 次
[evolve]    epoch  10  best J = 1.304352e-05  仿真 457 次
[evolve]    epoch  20  best J = 1.274094e-05  仿真 657 次
[evolve]    epoch  30  best J = 1.271190e-05  仿真 857 次
[evolve]    epoch  37  种群误差相对离散度小于 0.0001，提前结束

========== 标定结果 ==========
  k    = 39.5319
  c    = 1.21523
  k3   = 1041.48
  总误差 J: 3.204955e-03 -> 1.271051e-05
  结束原因: earlyStop，第 37 代，仿真 997 次（失败 0 次），耗时 45.09 s
  工况 small  E = 1.271051e-05  达标: True
      x <- disp_mm  RMSE = 0.000272986  达标: True
      v <- vel      RMSE = 0.00503453  达标: True
  复现指纹: c407af93940e7181
  结果已写入 result.json
```

只使用 small 工况时，总误差同样下降到噪声水平（1.271×10⁻⁵），两个配对均达标，但 k3 = 1041.48，偏离真值 800 约 30%。

原因在于小外力下位移峰值仅约 44 mm，峰值处立方项与线性项之比 `k3·x²/k ≈ 800 × 0.044² / 40 ≈ 4%`，且大部分时刻的位移小于峰值。`k3` 在较大范围内变化对曲线的影响与测量噪声处于同一量级，数据不足以确定它。这是参数不可辨识的典型表现：误差很小、全部达标，参数却不正确。达标判定只能说明曲线吻合，不能说明参数正确。

加入 large 工况后，峰值处立方项与线性项之比达到约 287%，`k3` 的作用被充分激发，其相对误差从 30% 缩小到 0.03%。工况设计的目标不是增加数据量，而是使每个待标定参数都至少在一个工况中对输出产生显著影响。

### 12.15 实验四：更换随机种子

```bash
python calibrate.py --workers 4 --seed 7
```

```text
[initial]   J0 = 7.122279e-01
[presearch] 256 个采样点，第 0 代最优 J = 3.087080e-03
[evolve]    epoch   1  best J = 3.087080e-03  仿真 554 次
[evolve]    epoch  10  best J = 4.002172e-04  仿真 914 次
[evolve]    epoch  20  best J = 1.880140e-05  仿真 1314 次
[evolve]    epoch  30  best J = 1.257703e-05  仿真 1714 次
[evolve]    epoch  40  best J = 1.251419e-05  仿真 2114 次
[evolve]    epoch  50  best J = 1.250282e-05  仿真 2514 次
[evolve]    epoch  54  种群误差相对离散度小于 0.0001，提前结束

========== 标定结果 ==========
  k    = 40.0249
  c    = 1.19933
  k3   = 800.229
  总误差 J: 7.122279e-01 -> 1.250282e-05
  结束原因: earlyStop，第 54 代，仿真 2674 次（失败 0 次），耗时 100.1 s
  工况 small  E = 1.275783e-05  达标: True
      x <- disp_mm  RMSE = 0.000211765  达标: True
      v <- vel      RMSE = 0.00504686  达标: True
  工况 large  E = 1.224782e-05  达标: True
      x <- disp_mm  RMSE = 0.00019863  达标: True
      v <- vel      RMSE = 0.00494532  达标: True
  复现指纹: b71e559ac6007327
  结果已写入 result.json
```

更换种子后搜索路径不同：第 10 代的最优误差为 4.0×10⁻⁴，而种子 42 在同一代已达到 1.26×10⁻⁵。标定最终在第 54 代早停，得到 k = 40.0249、c = 1.19933、k3 = 800.229，与种子 42 的结果在前 4 位有效数字上一致，复现指纹不同。

种子改变的是搜索路径。在参数可辨识、误差曲面极小点唯一的前提下，不同种子应收敛到同一极小点，残余差异由早停阈值决定。用多个种子重复标定并比较结果的离散程度，是检验标定结果可靠性的有效手段：若不同种子给出误差相近而参数差异很大的结果，说明存在不可辨识的参数组合。

## 十三、常见问题与排查

| 现象 | 可能原因 | 排查与处理 |
|---|---|---|
| 初值阶段即失败 | 参数名与模型不一致；激励缺失；初值超出物理可行域 | 单独以初值运行一次仿真，检查求解器报错信息 |
| 参数收敛到边界并出现告警 | 边界过窄；模型结构缺失某一物理效应；实测存在系统偏差 | 放宽边界重新标定；若参数随边界移动，说明该参数在补偿模型缺陷 |
| 总误差远高于噪声水平且无法下降 | 模型结构不足；单位或零点换算错误；时间轴未对齐 | 叠加绘制仿真与目标曲线，观察残差是否呈系统性形态 |
| 某一信号的拟合明显较差 | 各配对 RMSE² 量级相差悬殊，小量级信号的权重被淹没 | 按 `w_i ∝ 1/σ_i²` 设置权重，`σ_i` 为该信号的噪声水平或允许误差 |
| 不同种子得到差异较大的参数，但误差相近 | 参数不可辨识：数据不足以区分参数的不同组合 | 增加能激发该参数作用的工况；或固定其中一个参数 |
| 早停过早，结果随最大代数变化 | 使用了「最优误差停滞」判据 | 改用种群离散度判据，并设置 `minEpoch` |
| 末段收敛缓慢，最优误差小幅震荡 | 积分容差过松，误差曲面带有数值噪声 | 收紧求解器容差，使积分误差至少比测量噪声小两个数量级 |
| 大量仿真失败 | 参数边界包含不可仿真区域 | 失败本身不影响结果；若失败比例过高，应收窄边界以免浪费计算预算 |
| 同一配置两次运行结果不同 | 使用了异步更新；结果按完成顺序写回；多个随机数生成器；算法逻辑依赖时间 | 对照第十一节的不确定性来源逐项检查 |
| Windows 上进程数异常增长或程序挂起 | 入口缺少 `if __name__ == "__main__":` 保护 | 补上入口保护 |

关于权重，演示案例本身就是一个例子。位移 RMSE² 约为 4×10⁻⁸，速度 RMSE² 约为 2.5×10⁻⁵，两者相差约 600 倍，等权重下总误差几乎完全由速度决定。在本例中位移与速度来自同一运动、信息一致，因此标定结果不受影响；但若两者分别反映不同的物理过程，小量级信号就会被忽略。按 `1/σ²` 设置权重等价于加权最小二乘，在高斯噪声假设下对应极大似然估计。

## 十四、方案选择

| 场景 | 推荐方案 |
|---|---|
| 参数 2～20 个，范围宽，可能多峰，单次仿真秒级 | 本文方案：Sobol 预搜索 + 同步批量 DE |
| 初值可信，只需在附近精修 | TRF / LM 局部最小二乘 |
| 需要全局性与高精度 | DE 收敛后接 TRF / LM 局部精修 |
| 单次仿真耗时分钟级，预算仅数百次 | 贝叶斯优化或代理模型辅助优化 |
| 需要参数的不确定度区间 | 在最优点计算 Jacobian 近似协方差，或采用 MCMC 等贝叶斯方法 |

## 十五、实践要点

1. 目标函数先于算法确定。缩放、偏移、权重、比较窗口、容差的含义写成明确的公式，并在代码中只保留一套实现。
2. 容差只用于达标判定，不写入目标函数。
3. 仿真接口以返回值表达失败，失败映射为 `J = +∞`；NaN 同样视为失败；初值失败则任务失败。
4. 仿真器直接在实测时刻输出，避免插值误差。
5. 初值放入初始种群，保证标定结果不劣于初值。
6. 采用同步批量更新，并按编号写回评估结果，使并行与复现同时成立。
7. 早停使用种群离散度判据，不使用最优误差停滞判据。
8. 超时只在代与代之间检查。
9. 积分误差至少比测量噪声小两个数量级。
10. 工况设计以参数可辨识为目标：每个待标定参数都应有至少一个工况能显著激发其作用。
11. 收尾时检查参数是否贴近边界，检查总误差是否接近噪声水平。
12. 输出复现指纹，把「同一输入结果逐位一致」作为回归测试的一部分。

## 附录 A：task.json 字段说明

| 字段 | 类型 | 说明 |
|---|---|---|
| `parameters[].name` | string | 参数名，与模型参数一致 |
| `parameters[].initial` | number | 初值，必须位于边界内且能仿真 |
| `parameters[].min` / `max` | number | 搜索边界 |
| `conditions[].id` | string | 工况标识 |
| `conditions[].file` | string | 实测 CSV 路径，相对于 task.json |
| `conditions[].force` / `x0` | number | 本工况的激励与初始条件（模型相关） |
| `conditions[].start` / `stop` | number | 仿真区间，同时作为比较窗口 |
| `pairs[].output` | string | 模型输出名 |
| `pairs[].column` | string | 实测列名 |
| `pairs[].scale` / `offset` | number | 目标值 = 实测 × scale + offset |
| `pairs[].weight` | number | 配对权重，只有相对大小有意义 |
| `pairs[].tolerance` | number \| null | RMSE 上限，只用于达标判定 |
| `algorithm.epoch` | int | 最大代数 |
| `algorithm.popSize` | int | 种群规模，常取参数个数的 5～10 倍，不少于 10 |
| `algorithm.wf` | number | 缩放因子 `F` |
| `algorithm.cr` | number | 交叉概率 `CR` |
| `algorithm.strategy` | string | `rand_1`、`best_1` 或 `current_to_rand` |
| `algorithm.seed` | int | 随机种子 |
| `earlyStop.minEpoch` | int | 早停的最少代数 |
| `earlyStop.rtol` | number | 种群误差相对离散度阈值 |
| `boundHitRatio` | number | 接近边界告警的阈值，占区间宽度的比例 |

## 附录 B：公式速查

| 量 | 公式 |
|---|---|
| 目标值 | `y_target = s · y_meas + b` |
| 配对 RMSE | `sqrt( Σ_k (y_sim,k − y_target,k)² / N )` |
| 工况误差 | `E_c = Σ_i w_i·RMSE_i² / Σ_i w_i` |
| 总误差 | `J = (1/M) · Σ_c E_c` |
| 达标 | `RMSE_i ≤ τ_i` |
| 早停 | `std(J) ≤ r_tol · abs(mean(J))` 且 `g ≥ g_min` |
| 接近边界 | `θ_j − l_j < ρ·(u_j − l_j)` 或 `u_j − θ_j < ρ·(u_j − l_j)` |
| 预搜索点数 | `S = max(256, 10n)` |

## 参考资料

- R. Storn, K. Price. Differential Evolution – A Simple and Efficient Heuristic for Global Optimization over Continuous Spaces. *Journal of Global Optimization*, 1997, 11: 341–359.
- SciPy `differential_evolution` 文档：<https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.differential_evolution.html>
- SciPy `qmc.Sobol` 文档：<https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.Sobol.html>
- SciPy `solve_ivp` 文档：<https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html>
- FMI 标准：<https://fmi-standard.org/>
