# 论文技术报告：反应式扩散策略

> **arXiv ID**: 2503.02881v3  
> **原文标题**: Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation  
> **翻译日期**: 2026-06-06

---

## 论文概览

### 基本信息
- **作者**: Han Xue, Jieji Ren, Wendi Chen, Gu Zhang, Yuan Fang, Guoying Gu, Huazhe Xu, Cewu Lu
- **机构**: 上海交通大学、清华大学 IIIS、上海期智研究院、上海人工智能实验室、上海创智学院
- **领域**: 机器人学习、视觉-触觉模仿学习、富接触操作

### 核心贡献
- 提出 **TactAR**，一种低成本 AR 遥操作系统，可通过 Meta Quest3 在增强现实中提供实时触觉/力反馈。
- 提出 **Reactive Diffusion Policy (RDP)**，一种慢-快视觉-触觉模仿学习算法，兼顾复杂动作序列建模和高频闭环反应。
- 通过三个真实富接触任务验证方法有效性：削皮、擦拭、双臂抬升。
- 展示 RDP 可跨 GelSight Mini、MCTac 和关节力矩传感器等不同触觉/力传感器工作。

---

## 研究背景与动机

现有视觉模仿学习方法通常依赖动作分块来保持长序列动作的一致性，但动作块执行期间多为开环控制，难以及时响应接触状态变化。富接触任务需要毫米级精度、稳定接触力和快速扰动响应，仅靠视觉很难完成。

本文的关键动机是模仿人类在接触任务中的控制方式：慢速预测性动作负责规划整体轨迹，快速闭环调整负责根据触觉/力反馈微调接触。

---

## 方法论

### TactAR

TactAR 使用 AR 将触觉/力传感器的 3D 形变场或力场可视化，并附着到机器人末端执行器附近。系统支持多种传感器和不同机器人本体，避免依赖昂贵或同构的力反馈硬件。

### Reactive Diffusion Policy

RDP 包含两个层级：

- **慢策略 LDP**: 在低频下基于视觉、触觉/力和本体感知观测，使用潜在扩散模型预测潜在动作块。
- **快策略 AT**: 使用非对称 tokenizer，在高频下读取触觉/力反馈，对慢策略给出的潜在动作块进行闭环修正并输出真实动作。

这种设计把“复杂非马尔可夫轨迹建模”和“高频接触反应”拆开处理，避免了小动作块或时间集成带来的副作用。

---

## 实验与结果

### 实验任务
- **削皮**: 需要精确接触和对人手扰动快速响应。
- **擦拭**: 需要沿曲面进行自适应力控。
- **双臂抬升**: 需要双臂协调、精确夹持力和多模态轨迹建模。

### 对比方法
- 纯视觉 Diffusion Policy
- 加入原始触觉图像的 Diffusion Policy
- 加入触觉 PCA 嵌入的 Diffusion Policy
- RDP with tactile embedding
- RDP with force input

### 主要结果
- 单纯把触觉信号加入开环 Diffusion Policy 并不稳定提升性能。
- RDP 在三个任务中整体分数相比视觉 IL 基线提升超过 35%。
- RDP 能在接触后扰动等困难设置中快速修正轨迹。
- 力输入版本的 RDP 在多个任务中表现最好，可能得益于低延迟和低维度。

### 消融结论
- 减小动作块大小会削弱对非马尔可夫行为的处理，容易卡住。
- 时间集成对平滑系数敏感，难以兼顾时间一致性和反应性。
- 相对轨迹、延迟匹配、非对称 tokenizer、切向/扭转力信息都对性能重要。

---

## 关键见解

高质量触觉/力反馈不仅改善策略输入，也改善示范数据质量。TactAR 让用户更容易维持稳定接触力，从而让 RDP 的快策略更容易学习触觉/力信号与反应式修正动作之间的关联。

---

## 局限性与未来工作

- AR 触觉/力反馈仍不如人手直接操作直观高效。
- 当前系统主要面向两指夹爪，扩展到灵巧手仍需研究。
- 快策略目前处理高频触觉/力输入，尚未处理高频视觉输入。
- RDP 当前偏单任务，可进一步与 VLA 模型结合，引入实时触觉闭环能力。

---

## 术语表

| 英文术语 | 中文译法 |
|---|---|
| Reactive Diffusion Policy | 反应式扩散策略 |
| TactAR | TactAR 遥操作系统 |
| action chunking | 动作分块 |
| tactile / force feedback | 触觉/力反馈 |
| Latent Diffusion Policy | 潜在扩散策略 |
| Asymmetric Tokenizer | 非对称 tokenizer |
| contact-rich manipulation | 富接触操作 |
| bimanual lifting | 双臂抬升 |

---

## 参考资源

- **论文原文**: https://arxiv.org/abs/2503.02881
- **项目主页**: https://reactive-diffusion-policy.github.io/

---

**报告生成说明**: 本报告基于 arXiv LaTeX 源码、翻译后的 PDF 和论文实验内容整理，旨在提供结构化中文技术概览。
