# Reactive Diffusion Policy 论文阅读笔记

> **论文**：Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation  
> **作者**：Han Xue, Jieji Ren, Wendi Chen, Gu Zhang, Yuan Fang, Guoying Gu, Huazhe Xu, Cewu Lu  
> **版本**：arXiv:2503.02881v3, 2025-04-23  
> **项目页**：reactive-diffusion-policy.github.io  
> **本地文件**：`2503.02881v3.pdf`  
> **阅读时长**：约 18 分钟  
> **难度**：★★★★☆  
> **前置知识**：Diffusion Policy、action chunking、触觉/力觉机器人操作、模仿学习

## TL;DR

Diffusion Policy / ACT 这类 action chunking 方法擅长生成复杂、平滑、非马尔可夫动作，但 chunk 执行期间基本是 open-loop，接触状态一变就很难及时修正。RDP 将策略拆成低频 Latent Diffusion Policy 和高频 Asymmetric Tokenizer：慢策略负责生成 latent action chunk，快策略使用实时触觉/力觉反馈解码并修正动作，从而兼顾复杂轨迹建模和接触闭环控制。

## 论文概述

**问题**：接触丰富任务要求机器人在执行动作时持续感知接触状态并快速修正，而现有 action chunking 模仿学习方法在 chunk 执行期间反应慢。

**方案**：提出 TactAR 采集高质量视觉-触觉示教数据，并提出 Reactive Diffusion Policy，用慢速扩散模型做动作规划，用快速触觉/力觉网络做闭环修正。

**贡献**：

1. 设计 TactAR：基于 AR 的低成本触觉/力觉遥操作系统，可实时显示 3D deformation / force field。
2. 提出 RDP：慢策略 LDP 在 latent action chunk 上做 diffusion，快策略 AT 根据高频触觉/力觉反馈实时解码和修正动作。
3. 在 Peeling、Wiping、Bimanual Lifting 三个接触丰富任务上显著超过 Diffusion Policy 系列 baseline，并验证跨触觉/力觉传感器可用。

![TactAR 与 RDP 总览](images/fig1_arch_overview.png)

**图示内容**：论文整体系统，左侧是 TactAR 数据采集系统，中间是机器人环境与传感器，右侧是 RDP 慢快策略结构。

**关键信息**：

- TactAR 通过 AR 给操作者显示实时 tactile / force feedback。
- RDP 明确分成 slow policy 和 fast policy 两个控制频率。
- slow policy 建模复杂视觉线索和多模态动作，fast policy 处理高频触觉/力觉闭环。

**与正文对应**：论文 Fig. 1，适合作为理解整篇工作的入口。

## 背景与动机

人类做削皮、擦拭、夹取易变形物体时，动作通常包含两个层次：

1. 预测式动作：根据视觉和经验规划接下来一段动作。
2. 感觉反馈微调：接触发生后，根据触觉/力觉快速调整力度和方向。

现有视觉模仿学习方法已经证明 action chunking 很有用。它能减轻长序列任务中的 compounding error，也能表达示教中的暂停、振荡、多模态动作。但它的短板同样清楚：一段 action chunk 一旦开始执行，中间很少根据高频接触反馈重新调整。

在接触丰富任务中，这个缺陷会被放大。削黄瓜时，工具压得太重会损坏传感器或切入太深；压得太轻又会丢失接触。擦曲面物体时，末端需要沿表面自适应旋转和贴合。双臂夹纸杯时，夹得太松会掉，太紧会压扁。这些都不是纯 RGB 轨迹预测能稳定解决的问题。

论文的一个重要判断是：简单把 tactile image 或 tactile embedding 加进 observation，并不能真正解决问题。触觉信号必须进入动作执行的高频闭环，而不是只在低频 chunk 生成时被看一眼。

![Action chunking 与 slow-fast policy 对比](images/fig2_method_chunking_compare.png)

**图示内容**：比较 vanilla action chunking、temporal ensembling、RDP slow-fast policy 和人类预测/反馈式控制。

**关键信息**：

- Vanilla action chunking 在 chunk 执行时是 open-loop。
- Temporal ensembling 只能提供半闭环，且容易在平滑性和响应速度之间冲突。
- RDP 将 latent action 和 tactile / force feedback 在 fast policy 中结合，形成真正的高频闭环。

**与正文对应**：论文 Fig. 5，也是理解 RDP 设计动机的关键图。

## TactAR：用于采集高质量视觉-触觉数据

TactAR 是一个基于 Meta Quest 3 的 AR 遥操作系统。它的目标不是提供真实触觉力反馈，而是在 AR 中实时可视化触觉/力觉信息，让操作者能看到接触状态。

### 3D Deformation Field

对于 GelSight Mini、MCTac 这类光学触觉传感器，传感器表面的 marker dot 会随着接触产生形变。系统先从当前触觉图像中提取 marker 位置：

$$
F_t = [d_x, d_y] = Flow(D_0, D_t)
$$

其中：

- $D_0$：初始 marker 位置。
- $D_t$：当前帧 marker 位置。
- $F_t$：相对初始状态的 2D deformation field。

随后将其扩展为 3D deformation field：

$$
V_t = [d_x, d_y, o_z]
$$

其中 $o_z$ 是用于 AR 可视化的 z 方向偏移。对于 force / torque sensor，系统直接可视化：

$$
V_t = [f_x, f_y, f_z]
$$

这样做的好处是统一。不同触觉/力觉传感器都可以转成 3D field，在 AR 空间中附着到机器人末端执行器上。

### TactAR 的价值

TactAR 对论文结果的贡献不是装饰性的。用户研究显示，有触觉/力觉 AR feedback 时，Peeling 任务的数据质量明显更好：

- normalized peeling length 从 0.72 提升到 0.91。
- stable contact force ratio 从 0.58 提升到 0.87。
- 用低质量数据训练 RDP(force)，Peeling 分数会下降 30% 以上。

这说明快策略要学到“触觉/力觉信号如何对应动作修正”，数据里的接触力必须相对稳定。如果示教时接触本身忽大忽小，网络很难学出可靠的反馈控制规律。

## 核心方法：Reactive Diffusion Policy

RDP 的核心是 slow-fast hierarchy。

```text
低频 observation
    -> Slow Policy: Latent Diffusion Policy
    -> latent action chunk Z
    -> Fast Policy: Asymmetric Tokenizer
    + 高频 tactile / force feedback
    -> 高频动作输出
```

慢策略保持 action chunking 和 diffusion 对复杂轨迹的建模能力；快策略负责在 chunk 执行期间根据实时接触信号做闭环修正。

## Fast Policy：Asymmetric Tokenizer

Fast Policy 由 1D-CNN encoder 和 GRU decoder 组成。给定 action chunk：

$$
A \in \mathbb{R}^{T \times D}
$$

encoder 将其压缩成 latent action chunk：

$$
Z = E(A), \quad Z \in \mathbb{R}^{t \times d}
$$

decoder 根据 latent action chunk 和高频触觉/力觉表示重建动作：

$$
\hat{A} = D(\text{concat}([Z, F_{reduced}]))
$$

训练目标是：

$$
L_{AT} =
\mathbb{E}_{(A,F_{reduced}) \in D_{policy}}
\left[
\|A-\hat{A}\|_1 + \lambda_{KL}L_{KL}
\right]
$$

其中：

- $\|A-\hat{A}\|_1$：动作重建损失。
- $L_{KL}$：让 latent space 更平滑的 KL penalty。
- $\lambda_{KL}$：论文中设得很小，作用不是把 AT 变成生成模型，而是平滑 latent 表示。

### 为什么叫 Asymmetric

AT 的不对称设计是这篇论文最关键的细节之一：

- Encoder 只看动作 $A$。
- Decoder 看 latent $Z$ 和触觉/力觉 $F_{reduced}$。

这个设计迫使 $Z$ 只保留高层动作策略，而不是把具体接触状态、局部修正也编码进去。真正依赖实时接触信号的细节动作，由 decoder 在高频执行时生成。

如果 encoder 也吃触觉/力觉，latent chunk 会混入低层反馈细节。那慢策略就必须在低频 observation 下预测这些高频变化，学习难度反而变高。附录中的消融支持这一点：Peeling 任务中，RDP(force) 默认总分 0.95，而 symmetric tokenizer 只有 0.58。

## Slow Policy：Latent Diffusion Policy

Slow Policy 是运行在 latent action chunk 上的 Diffusion Policy。标准 Diffusion Policy 在原始动作空间中 denoise action sequence；RDP 先通过 AT encoder 得到：

![RDP 训练与推理流程](images/fig3_arch_rdp_pipeline.png)

**图示内容**：RDP 的两阶段训练和 slow-fast 推理流程。左侧展示 AT 与 LDP 的训练方式，右侧展示推理时慢策略低频生成 latent chunk、快策略高频自回归解码动作。

**关键信息**：

- AT 先学习 action chunk 的 latent 表示与触觉/力觉条件解码。
- LDP 不在原始 action space 做 diffusion，而是在 latent action chunk 上预测噪声。
- 推理时 fast policy 持续读取 recent tactile / force feedback，并修正 slow policy 给出的 latent chunk。

**与正文对应**：论文 Fig. 6，核心方法图。

$$
Z_0 = E(A_0)
$$

然后训练扩散模型预测噪声：

$$
L_{LDP} =
\mathbb{E}_{(O,A_0)\in D_{policy},k,\epsilon_k}
\left\|
\epsilon_k - \epsilon_\theta(O, Z_0+\epsilon_k, k)
\right\|^2
$$

其中：

- $O$：低频 observation，包括图像、触觉/力觉、本体状态。
- $k$：diffusion iteration index。
- $\epsilon_k$：加入 latent action chunk 的噪声。
- $\epsilon_\theta$：网络预测的噪声。

LDP 使用 CNN-based Diffusion Policy 和 FiLM condition injection。由于它在 latent space 中预测 action chunk，计算成本更低，也不需要直接建模高频接触修正。

## 推理流程

推理时两个网络按不同频率运行：

- LDP 每 1-2 Hz 生成新的 latent action chunk。
- AT 以 24 Hz 读取 tactile / force feedback，并输出新的动作预测。
- 机器人侧通过 Flexiv RDK 将动作插值到更高频率执行，论文中超过 500 Hz。

论文报告的 RTX 4090 推理时间：

| 模块 | 推理时间 |
|---|---:|
| Diffusion Policy | 120 ms |
| Slow Policy, LDP | 100 ms |
| Fast Policy, AT | < 1 ms |

AT 的推理小于 1 ms，理论上可以支持高于 300 Hz 的触觉/力觉输入。论文实验中使用 24 Hz，主要受 GelSight 帧率约束。

## 触觉/力觉表示

### 光学触觉传感器

对于 GelSight Mini 和 MCTac，论文不用 raw tactile image 作为主要输入，而是从 marker deformation field 中提取低维 PCA feature。

具体做法：

1. 随机与不同物体交互，收集 tactile dataset。
2. 对每帧提取 deformation field $F_t$。
3. 将所有帧 reshape 成 $F_{concat} \in \mathbb{R}^{m \times 2n}$。
4. 做 PCA 得到投影矩阵 $T_{proj}$。
5. 新帧通过 $f'_{reduced}=T_{proj}F'_t$ 得到低维触觉表示。

论文中发现 $d=15$ 已经足够重建大部分细节。前几个 PCA component 还具有较强可解释性，分别对应切向力、扭矩、法向力等。

### Force / Torque Sensor

force 表示更直接：将 6D wrench，也就是 force + torque，拼进 observation vector。实验里 RDP(force) 在三个任务中表现最好。作者推测原因是 force signal 维度更低、延迟更低，虽然噪声较大，但对网络来说更容易学习。

## 关键实现细节

### Relative Trajectory

RDP 使用相对末端执行器轨迹，而不是直接预测绝对 pose。具体做法是以 action chunk 的最后一个 observation frame 作为 base frame，将绝对 pose trajectory 转成相对变换。

这样有两个好处：

1. 快策略更容易学习局部反馈修正。
2. latent space 被压缩，慢策略的 diffusion 学习更稳定。

Peeling 消融中，absolute action 明显差于相对轨迹。

### Latency Matching

慢快策略对延迟非常敏感。论文计算 policy inference 和 action execution 造成的 latency，并丢弃预测动作开头的若干步，让真正发送给机器人的动作与当前时间对齐。

这对 RDP 比对普通 DP 更重要，因为快策略会根据当前触觉/力觉做修正。如果动作延迟没有对齐，网络看到的是当前接触状态，执行的却是过期动作，容易产生 OOD tactile signal。

## 实验设置

论文设计了三个任务：

### Peeling

机器人抓住削皮器，接近人手拿着的黄瓜并削皮。任务要求：

- 毫米级精度。
- 接触后的快速响应。
- 对工具抓取位置、黄瓜姿态、人为扰动鲁棒。

### Wiping

机器人抓住橡皮，擦除人手拿着的花瓶表面字迹。任务要求：

- 沿曲面自适应贴合。
- 保持合适接触力。
- 扰动后快速恢复接触。

### Bimanual Lifting

双臂抓住 handler，夹住纸杯并沿轨迹抬起。任务要求：

- 精确力控制。
- 双臂协调。
- 不能夹瘪纸杯。
- 处理示教中的多模态上抬轨迹。

## 主要实验结果

![Peeling 结果表](images/fig4_result_peeling_table.png)

**图示内容**：Peeling 任务中 DP 系列 baseline 与 RDP 在三种扰动设置下的分数。

**关键信息**：

- DP 加 tactile image / tactile embedding 并没有带来稳定提升。
- RDP 在接触后扰动下优势最大，说明高频闭环修正是主要收益来源。
- RDP(force) 在 Peeling 中总分达到 0.95。

### Peeling

| 方法 | No Perturb. | Perturb. before Contact | Perturb. after Contact | All |
|---|---:|---:|---:|---:|
| DP | 0.56 | 0.58 | 0.19 | 0.44 |
| DP w. tactile img. | 0.60 | 0.49 | 0.16 | 0.41 |
| DP w. tactile emb. | 0.48 | 0.55 | 0.15 | 0.39 |
| RDP GelSight | 0.98 | 0.93 | 0.80 | 0.90 |
| RDP MCTac | 1.00 | 0.84 | 0.79 | 0.88 |
| RDP Force | 0.99 | 0.98 | 0.88 | 0.95 |

最关键的一列是 Perturb. after Contact。DP + tactile embedding 只有 0.15，而 RDP GelSight 达到 0.80，RDP Force 达到 0.88。这说明提升主要来自接触后的高频闭环修正。

![Wiping 与 Bimanual Lifting 结果表](images/fig4_result_wiping_lifting_tables.png)

**图示内容**：Wiping 与 Bimanual Lifting 任务的主实验结果。

**关键信息**：

- Wiping 中 RDP(force) 总分 0.87，接触后扰动分数 0.80。
- Bimanual Lifting 中 DP 几乎完全失败，RDP(force) 总分 0.70。
- 跨传感器组合 GelSight + MCTac 也能用于双臂任务。

### Wiping

| 方法 | No Perturb. | Perturb. before Contact | Perturb. after Contact | All |
|---|---:|---:|---:|---:|
| DP | 0.75 | 0.70 | 0.25 | 0.57 |
| DP w. tactile emb. | 0.60 | 0.75 | 0.15 | 0.50 |
| RDP GelSight | 0.85 | 0.95 | 0.50 | 0.77 |
| RDP Force | 0.95 | 0.85 | 0.80 | 0.87 |

Wiping 对接触力和旋转贴合要求更高。RDP(force) 在接触后扰动下分数达到 0.80，远高于 DP 的 0.25 和 DP tactile embedding 的 0.15。

### Bimanual Lifting

| 方法 | Soft Cup Clamp | Soft Cup Lift | Soft Cup Score | Hard Cup Clamp | Hard Cup Lift | Hard Cup Score | All |
|---|---:|---:|---:|---:|---:|---:|---:|
| DP | 0% | 0% | 0.00 | 0% | 0% | 0.00 | 0.00 |
| DP w. tactile emb. | 10% | 10% | 0.10 | 20% | 10% | 0.05 | 0.08 |
| RDP GelSight + MCTac | 100% | 100% | 0.55 | 90% | 80% | 0.40 | 0.48 |
| RDP Force | 100% | 90% | 0.80 | 90% | 90% | 0.60 | 0.70 |

双臂任务里，DP 几乎完全失败。RDP 能夹起纸杯但分数没有接近 1，说明它能解决大部分接触协调问题，但精细控制仍有明显提升空间。

![实验成功与失败案例](images/fig5_result_failure_cases.png)

**图示内容**：Peeling、Wiping、Bimanual Lifting 三个任务中的 RDP 成功案例和 DP baseline 失败案例。

**关键信息**：

- Peeling 中 DP 容易接触点错误、卡在接触前或产生过大接触力。
- Wiping 中 DP 对扰动响应慢，temporal ensemble 过强会让轨迹过度平滑。
- Bimanual Lifting 中 DP tactile embedding 容易卡在夹杯前，RDP 能完成平滑抬升。

**与正文对应**：论文 Fig. 8，用来直观看 baseline 失败模式。

## 关键消融

### 缩短 chunk size 不能替代 RDP

![Chunk size 与 temporal ensemble 消融](images/fig6_ablation_chunk_temporal.png)

**图示内容**：Wiping 任务中，缩短 action chunk 和 temporal ensemble 的消融结果。

**关键信息**：

- chunk size 从 8 缩到 2 后，grasp 成功率从 100% 掉到 20%。
- temporal ensemble 对 tau 很敏感，偏新预测会不稳定，偏旧预测会反应慢。
- RDP 在相同 chunk size 下保持 100% grasp，并把 score 提升到 0.50。

在 Wiping 的接触后扰动设置中：

| 方法 | chunk size | temporal ensemble | Grasp | Score |
|---|---:|---:|---:|---:|
| DP w. tactile emb. | 8 | - | 100% | 0.15 |
| DP w. tactile emb. | 2 | - | 20% | 0.10 |
| DP w. tactile emb. | 8 | tau=0.2 | 30% | 0.05 |
| DP w. tactile emb. | 8 | tau=0.5 | 0% | 0.00 |
| DP w. tactile emb. | 8 | tau=0.8 | 100% | 0.15 |
| RDP GelSight | 8 | - | 100% | 0.50 |

缩短 chunk size 会让策略对示教中的暂停、非马尔可夫动作更敏感，抓取成功率从 100% 掉到 20%。temporal ensemble 则很依赖权重参数：偏新预测会变得不稳定，偏旧预测又会过度平滑，反应慢。

### Shear / torque 信息很重要

Peeling 任务中：

| 方法 | No Perturb. | Perturb. before Contact | Perturb. after Contact | All |
|---|---:|---:|---:|---:|
| DP | 0.56 | 0.58 | 0.19 | 0.44 |
| RDP only normal force | 0.47 | 0.62 | 0.36 | 0.48 |
| RDP symmetric tokenizer | 0.75 | 0.62 | 0.36 | 0.58 |
| RDP default | 0.99 | 0.98 | 0.88 | 0.95 |

只保留 normal force 会让分数从 0.95 掉到 0.48。接触丰富任务里，剪切力和扭矩不是可有可无的辅助信号，它们直接决定了工具是否沿表面运动、是否发生滑移或旋转。

![RDP 快策略修正可视化](images/fig7_method_reactive_visualization.png)

**图示内容**：RDP 推理过程中 fast policy 对 slow policy 原始动作 chunk 的修正方向和幅度。

**关键信息**：

- 接触力突然增大时，快策略会预测上移修正，降低接触力。
- 削皮接近末端时，快策略会沿表面做下压修正，保持接触。
- 双臂夹杯时，快策略会向外修正，避免把纸杯夹瘪。

**与正文对应**：论文 Fig. 9，帮助理解 fast policy 不是重新规划，而是做亚毫米级 reactive correction。

![相对轨迹与延迟匹配消融](images/fig8_ablation_relative_latency.png)

**图示内容**：Peeling 接触后扰动设置中，相对轨迹和 latency matching 的消融。

**关键信息**：

- absolute action 明显弱于默认 RDP。
- 不做 latency matching 也会显著掉分。
- 相对轨迹和延迟对齐不是实现细节，而是 slow-fast 闭环能稳定工作的条件。

![TactAR 用户研究](images/fig9_user_study_tactar.png)

**图示内容**：用户对 TactAR 触觉/力觉反馈帮助程度的主观评价。

**关键信息**：

- 多数用户认为触觉/力觉反馈对数据采集有帮助。
- 无论是遥操作方还是持黄瓜方，反馈都改善了交互体验。
- 这与后文数据质量分析相互印证：更稳定的接触力会带来更好的策略训练效果。

## 深度理解问答

### Q1: RDP 和“Diffusion Policy 加触觉输入”有什么本质区别？

区别在控制时间尺度。

DP 加触觉输入后，触觉只参与 action chunk 的生成。一旦 chunk 开始执行，策略仍然基本 open-loop。接触状态如果在 chunk 中间变化，机器人只能继续执行旧轨迹。

RDP 把触觉/力觉放进 fast policy。慢策略生成的是 latent chunk，快策略每一帧都根据当前 tactile / force feedback 解码新动作。因此它不是只“看到了触觉”，而是用触觉参与高频闭环控制。

### Q2: 为什么慢策略还要保留 diffusion 和 action chunking？

因为接触任务并不只有局部反馈修正，还包含复杂长时序结构。

例如双臂夹纸杯，示教中存在两种上抬轨迹，这是多模态行为。削皮、擦拭中也有接近、接触、沿表面运动、结束等阶段切换。Diffusion Policy 对这种非马尔可夫、多模态、长时序动作建模很强。

RDP 没有把整个问题变成一个高频 reactive controller，而是让 slow diffusion 继续负责“想清楚接下来怎么做”，fast tokenizer 只负责“接触变化时怎么微调”。

### Q3: Asymmetric Tokenizer 为什么重要？

如果 encoder 和 decoder 都接收触觉/力觉，latent 里会编码很多具体接触状态。慢策略随后要预测这个 latent，而它的 observation 是低频的，很难准确预测高频触觉变化。

Asymmetric Tokenizer 将任务拆开：

- latent $Z$ 表示高层动作意图。
- 实时触觉/力觉 $F$ 决定具体修正。

这个结构让慢策略少管高频细节，快策略专门处理接触反馈。消融里 symmetric tokenizer 从 0.95 掉到 0.58，说明这个设计不是小修小补。

### Q4: 为什么缩短 action chunk 不行？

短 chunk 确实能更频繁重新预测，但它会削弱 action chunking 的核心优势：时间一致性和对非马尔可夫示教的建模。

人类示教里常有暂停、微振荡、等待接触这类局部行为。如果 chunk 太短，模型容易把这些局部状态误认为独立动作目标，导致抓取前卡住或动作抖动。论文中 Wiping 任务的 grasp success 从 100% 掉到 20%，就是这个问题。

### Q5: Force 版本为什么比 optical tactile 版本还强？

论文给出的解释是推测性的，但合理：force / torque 信号维度低、延迟低，更直接反映接触力。光学触觉虽然空间信息丰富，但图像处理和 marker tracking 会带来额外延迟和噪声。

不过 force 传感器也有缺点。Flexiv 内置 joint torque 推算的 TCP force / torque 在快速运动时噪声较大。RDP 能从 noisy force 中学出有用模式，说明 slow-fast 结构本身比较稳。

### Q6: TactAR 的作用是不是只是为了采数据？

不只是。TactAR 提高的是示教数据中的接触质量。

接触丰富任务里，示教轨迹是否稳定，比普通 pick-and-place 更重要。快策略要学习“当触觉/力觉变成这样时，动作应该如何修正”。如果示教中接触力波动很大，同样的触觉状态可能对应不同甚至矛盾的动作，模型就很难学。

用户研究中，TactAR 让 stable contact force ratio 从 0.58 提升到 0.87。后续用低质量数据训练 RDP，分数下降 30% 以上，说明数据质量直接影响 fast policy。

## 局限性

1. **仍是单任务策略**  
   RDP 当前不是通用机器人基础模型。作者也提到未来可以和 VLA 结合，例如把 VLA tokenizer 替换成类似 AT 的结构，让 VLA 获得实时触觉闭环。

2. **快策略主要处理触觉/力觉，不处理高频视觉**  
   如果任务扰动发生在接触前，并且主要依赖视觉快速响应，RDP 的 fast policy 目前不能直接利用高频图像输入。

3. **TactAR 面向两指夹爪**  
   迁移到 dexterous hand 会涉及更多触觉阵列、更复杂控制维度和更高数据采集难度。

4. **AR 反馈不等于真实触觉反馈**  
   TactAR 通过视觉化方式让操作者看到力/形变，成本低且容易部署，但直觉性和效率仍不如真实手部操作或高质量力反馈设备。

## 总结

RDP 的技术亮点不是“引入触觉”，而是把触觉放到了正确的控制层级。慢策略用 diffusion 保留复杂动作建模能力，快策略用触觉/力觉做高频闭环修正。这个分工解释了为什么普通 DP 加 tactile embedding 提升有限，而 RDP 在接触后扰动、曲面擦拭、双臂夹取中提升明显。

这篇论文最值得借鉴的设计是 Asymmetric Tokenizer。它把 latent action chunk 从低层接触细节中解耦出来，让 slow diffusion 负责高层动作，让 fast decoder 负责反馈控制。对于任何需要“长时序规划 + 高频传感反馈”的机器人任务，这个思路都有迁移价值。
