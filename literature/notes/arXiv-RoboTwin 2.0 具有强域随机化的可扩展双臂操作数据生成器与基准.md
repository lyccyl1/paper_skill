---
title: "RoboTwin 2.0：具有强域随机化的可扩展双臂操作数据生成器与基准"
title_en: "RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation"
authors: "Tianxing Chen, Zanxin Chen, Baijun Chen, Zijian Cai, Yibin Liu, et al."
year: 2025
journal: "arXiv"
arxiv: "2506.18088v2"
citekey: "chen2025robotwin2"
pdf_file: "RoboTwin 2.0 A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation.pdf"
tags:
  - literature
  - robotics
  - bimanual-manipulation
  - sim2real
  - domain-randomization
  - benchmark
methodology:
  - "MLLM代码生成 + VLM执行观测闭环修复"
  - "五维域随机化（杂物、背景、光照、桌高、语言）"
  - "具身差异感知的抓取候选扩展"
material_system:
  - "RoboTwin-OD: 731对象, 147类别"
  - "50个双臂任务, 5种双臂具身"
key_property:
  - "自动代码生成成功率与策略鲁棒性提升"
---

## 核心问题
[@chen2025robotwin2] 关注双臂操作中“可扩展数据生成 + 真实复杂度覆盖”两大瓶颈：
- 仅靠真实演示难以扩展到大量任务/对象/具身。
- 既有合成数据环境过于干净，域随机化不足，导致策略在真实和未见场景中鲁棒性不足。
- 缺少针对双臂、多具身、统一评测协议的数据生成器与基准。

## 主要方法
1. 自动专家数据生成闭环（Code Agent + VLM Observer）
- 输入任务描述、API列表和示例函数，先生成任务代码。
- 每轮仿真执行10次，记录成功率和失败类型（如抓取失败、目标位置错误、代码不可执行）。
- VLM做逐步观测与错误定位，反哺代码修复；最多迭代5轮，达到成功率阈值则通过。

2. 五维域随机化
- 在训练数据生成中同时随机化：桌面杂物、背景纹理、光照、桌面高度、语言指令。
- 目标是覆盖视觉、空间和语义扰动，提高 sim-to-real 泛化。

3. 具身感知抓取适配
- 针对不同DoF与运动学差异，为对象标注多抓取候选姿态，并做偏置采样。
- 缓解低DoF机械臂在同一任务上的可达性/可行解不足问题。

4. 发布资源
- RoboTwin-OD（731对象/147类）。
- 50任务、5具身、10万+轨迹的数据生成与评测框架。
- 统一benchmark与leaderboard。

## 实验结果
1. 代码生成质量（Table 1）
- R2.0 + MM FB: ASR 71.3%，Top5-ASR 78.6%。
- 相比 R1.0 Vanilla（ASR 47.4%），提升显著。
- R2.0在一次生成下代码更短（Token 569.4 vs 1236.6），并保持更高结构相似度（Table 7）。

2. 跨具身效率（Table 2）
- 相比RoboTwin 1.0，RoboTwin 2.0平均成功率提升 +8.3%。
- Aloha-AgileX +13.7%，ARX-X5 +22.7%，UR5 +5.6%。
- Franka/Piper变化较小（-0.1%、-0.5%），说明收益与具身约束强相关。

3. 策略鲁棒性（Table 3）
- 在域随机化测试条件下，RDT/Pi0使用随机化数据预训练后平均成功率分别达到 24.8%/29.1%。
- 明显高于对应的 clean 数据预训练（14.6%/24.9%）以及未额外预训练版本（18.8%/22.5%）。

4. 真实世界迁移（Table 4）
- 10条干净真实演示基础上，加入1000条RoboTwin 2.0随机化合成轨迹后：
- Seen+Uncluttered: 29.5% -> 43.0%（+13.5%）
- Seen+Cluttered: 14.0% -> 41.5%（+27.5%）
- Unseen+Uncluttered: 15.5% -> 39.0%（+23.5%）
- Unseen+Cluttered: 9.0% -> 42.0%（+33.0%）
- 仅用1000条合成数据做zero-shot时，在未见背景下也有可用性能（36.5%/29.5%）。

5. 论文主结论（Abstract + Conclusion）
- 自动代码生成成功率提升 10.9%。
- “10条真实 + 大规模合成”相对10条真实基线可达 367% 相对提升。
- 纯合成zero-shot相对基线可达 228% 相对提升。

## 方法局限性
论文未单独设置“Limitations”章节，以下为基于文中结果的归纳：
- 硬评测条件下性能仍明显下降（例如Table 10中多模型Hard平均值远低于Easy）。
- 具身抓取增强对不同平台收益不均衡，高DoF平台提升较有限。
- 未来工作仍指向更复杂多物体任务与更大规模真实部署，说明当前在任务复杂度和真实闭环方面尚未完全解决。

## 相关文献
- 当前 `literature/notes/` 目录暂无其他文献笔记，暂无法添加双向链接。
- 后续可优先补充并互链：RoboTwin 1.0、GenSim2、RoboGen、RoboCasa、Open X-Embodiment 等。

## 与我研究的关联
- 若当前研究方向是双臂操作/VLA/仿真到真实迁移，这篇工作可直接作为“数据生成器 + benchmark”的实验底座。
- 可借鉴其“代码代理+观测代理”闭环数据构建范式，把数据质量控制前置到采集阶段，而不是后验筛选。
- 可将其五维域随机化拆分为可控开关，用于做鲁棒性归因实验（哪一类扰动贡献最大）。

## 下一步实验建议
1. 先复现论文中的 clean vs randomized 预训练对照（固定模型与任务子集）。
2. 在你现有真实任务上做“10条真实 + 合成增强”小样本实验，重点看 clutter/unseen 背景增益。
3. 对比“仅扩数据量”与“扩数据量+闭环代码修复”两条路线，确认收益来自数据规模还是数据质量。
4. 增加按具身分组报告（低DoF vs 高DoF），验证抓取候选扩展是否真正缓解可达性瓶颈。

## 我的想法/问题
- 
- 
- 
