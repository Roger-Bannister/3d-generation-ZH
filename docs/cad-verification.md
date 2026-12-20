[返回论文目录](../README.md)

# CAD与装配：从设计意图到可执行约束

从输入是否明确开始，再检查程序能否执行、几何是否接近目标、操作对象是否正确以及装配约束是否满足。下表按证据接口比较，不按单一CD排名。

| 路线 | 建模与反馈接口 | 正文中的证据 | 适用条件与边界 |
| --- | --- | --- | --- |
| [ProCAD](https://proceedings.mlr.press/v306/yuan26p.html) | 先ASK/ACCEPT再生成CadQuery | 合成人测IR .9%与12.2%分开；人测与Claude同为12.2%。 | 默认用户能提供尺寸，Efficiency是澄清质量；不是无问答创作。 |
| [HiCAD](https://proceedings.mlr.press/v306/zhang26de.html) | 草图/完整或部分文字四任务＋GSPO | 真实手绘IoU43.27，加完整说明73.37。 | 模态增加本身提供额外信息，不能把跨模态差值全部归因RL。 |
| [A3PL](https://proceedings.mlr.press/v306/guan26g.html) | token数值概率映射＋几何损失 | Text2CAD meanCD30.50→22.78、IR3.57→1.96。 | teacher-forcing目标与推理条件分开；语法token监督不能自动保证执行。 |
| [FutureCAD](https://proceedings.mlr.press/v306/li26jd.html) | 当前B-Rep的文本边/面grounding | 高级IR1.01%，grounding F1 50.23%。 | fillet/chamfer/shell需要选对当前实体，不只是生成操作名。 |
| [CADFit](https://proceedings.mlr.press/v306/nehme26a.html) | 已有mesh→候选primitive＋kernelIoU搜索 | ABC Hard IoU .662，903.7→311.8s。 | mesh预处理和有限操作集；恢复程序不等恢复原始设计意图。 |
| [GIFT](https://proceedings.mlr.press/v306/giannone26a.html) | 训练集GT内核验证＋成功/近错SFT | Table2单采样IoU .779，SFT .698。 | 近错渲染配原GT是去噪，IoU-best消除部分姿态/尺度；离线oracle成本另计。 |
| [SPADA](https://proceedings.mlr.press/v306/zheng26q.html) | spec/inspect/agent自测→最终黄金verifier | partsAPR52.3%、assembly41.9%，远低于有效代码比例。 | 自测与benchmark测试严格区分；可编辑接口和参数扰动纳入，但不等全面制造认证。 |
| [CRAG](https://proceedings.mlr.press/v306/jiang26ab.html) /[DuetCrafter](https://arxiv.org/abs/2612.06105v1) | 碎片flow或部件生成＋几何装配工具 | 有图/无图、完整/缺件任务分别评pose和geometry。 | 视觉mesh装配不必保留参数程序，也不能用CAD APR与它的CD直接混排。 |
| [Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) | 骨架/蒙皮区域→latent组合 | 组合语义有视觉偏好支持，复杂骨架模块失败8%/11%。 | 适合骨架化创作；没有CAD参数接口、rig或连接力学保证。 |
| 证据层级 | 执行有效→目标几何→操作/接口→装配/任务 | [FutureCAD](https://proceedings.mlr.press/v306/li26jd.html)的R-F1回退、[SPADA](https://proceedings.mlr.press/v306/zheng26q.html)的APR缺口揭示指标分离。 | IR、CD/IoU、边面选择和任务全通过各自回答不同问题；需要同输入和预算。 |
| CadMAGEDDON | mesh实体拟合给数值，视觉agent选策略，残差反馈并保留最佳版本。 | MCB IoU .933对Father .862；无效.67%；BenchCAD2多次尝试20/23达IoU .9。 | 输入干净单part mesh；参数字面可改不等设计意图正确；不同内核/体素/重试口径分列。 |
| Parametric CAD Bench | 100任务创建/编辑/工程图，native FCStd结构与几何gated调和评分。 | 13系统1300产物；最高平均61.03是连续评分，不是Pass@1；edit最高39.69。 | 同模型不同harness差3.08的CI跨0；最终两文件不证明编辑继承，等价建模可被结构门槛惩罚。 |
| WorkflowCAD | 检索原生工作流+共享坐标/语义refs；执行、检查效果、回滚。 | 200任务中50装配含33驱动/17多姿态；装配.50、运动68.3对 .28/36.3。 | 原子基线one-shot无中间观察/回滚，不能纯归因为粒度；运动几何测试非力学安全。 |
| [BrickWright](https://arxiv.org/abs/2610.31651) | 固定17K LDraw连接件、0.1mm内缩碰撞检查、连通支撑图与离散关节姿态。 | 512提示，Luna .086→1.0 valid；VQA .6504→.6945，但去validator .6975略高。 | 无validator同时移除render；离散valid不等承载/可建造顺序或连续全路径无碰撞。 |
| [BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) /[SARe++](https://arxiv.org/abs/2612.05199v1) | 从面片重建B-Rep，与GT监督碎片刚体组装，输入/输出接口不同。 | 前者面片/边F1、曲面CD，后者PA/CD分别可核。 | B-Rep拟合有效性与碎片接触、CAD特征树/机械装配不是同一层级，不能互代验收。 |
| [CADWorld](https://arxiv.org/abs/2609.16251) | GUI生成保存原生FCStd，task-specific全检查；比较几何、结构和工艺。 | 200任务最高17.5%，CAM/FEM/TechDraw全0；单专家参考87%。 | 指定feature/工艺会拒绝几何等价方案；GUI200与terminal50不是同一比较，专家非人口统计。 |
| [IterCAD (Hu et al.)](https://aclanthology.org/2026.emnlp-main.1466/) /[IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020) | 前者尺寸化OCCT反馈+prefix RL，后者target图与代码历史修订。 | 不同Draw/Edit与CADExpert数据，AUC-TR/IR和IoU/Exec各按本篇协议。 | 同名不等同方法；判停、reward、失败分母和反馈输入逐项辨认，不汇成统一排行榜。 |
| [SightCAD](https://arxiv.org/abs/2610.11954) | 按执行solid IoU学习候选视图与generator，实拍另做对齐/canon。 | TLESS原图mIoUeff8.26低于CADRecode25.66，canon后32.48是新条件。 | 先看所有候选图和GT派生可行性；单位归一会移除真实尺寸误差，不能称现场只看K图的制造恢复。 |
