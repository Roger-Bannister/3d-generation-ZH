[返回论文目录](../README.md)

# 发展重点与时间线

概述分别标注稿件/提交、所读版本与会议/出版事件，精确日期及录用/发表状态见逐篇时间，未知字段留空。ICML 2026会期为2026-07，PMLR 306论文集日期为2026-09-29；NeurIPS 2026录用条目的2026-12为会期。LATTICE报告提交日为2025-11-24，首次公开日期字段留空。Meshy T2首稿2026-07-28、所读v3为2026-08-12。

| 时间 | 代表路线 | 发展重点 |
| --- | --- | --- |
| 2023-05 → NeurIPS 2023-12 | ProlificDreamer / VSD | 分布层score蒸馏与有限粒子近似；小时级优化的理论/实际差距。 |
| 2024-11 → ICCV 2025-10 | DiffusionGS | 把可渲染三维预测嵌入RGB扩散过程；混合物体和场景监督。 |
| 2024-12 → CVPR 2025-06 | TRELLIS / SLAT | 稀疏局部latent、两个生成阶段和多个decoder奠定后续表示/mesh工作基础。 |
| 2025-03 → ICCV 2025-10 | Hi3DGen | 法线桥接与细节数据；中间条件质量开始影响最终几何。 |
| 2025-05 → CVPR 2026-06 | UniTEX | 多视二维先验与三维连续texture field结合；尚非去除2D流程。 |
| 2025-07 → ICCV 2025-10 | L²-VSD | 修正LoRA与3D状态的更新错位；更低去噪loss不必然更好的3D。 |
| 2025-09 → CVPR Findings 2026-06 | UniLat3D | 单flow统一几何/外观，仍需稀疏decoder；首次预印本、会议月和记录公开时间分开。 |
| 2025-09 → CVPR 2026-06 | M3DLayout | 多源文本布局的密度/细粒度控制；布局、资产检索和物体几何生成分别评价。 |
| 2025-11—12（LATTICE为报告提交月） → CVPR 2026-06 | LATTICE / O-Voxel / NaTex / MatLat / TEXTRIX | 查询结构、原生属性和材质latent成为高分辨率路线；应分别计算前置与解码成本。 |
| 2025-11—12 → CVPR 2026-06 | FlashMesh / PartDiffuser / UniPart | 直接mesh的效率、部件顺序与几何/分割联合建模；表面指标不能替代结构评价。 |
| 2025-12 → CVPR 2026-06 | AR3D-R1 / WonderZoom | 偏好/策略优化与多尺度持久状态扩大了应用问题，也暴露judge和时间口径限制。 |
| 2025-12—2026-06 | Particulate → Instruct-Particulate | 从自动部件/关节估计转向显式运动规格和异质监督；控制条件与simulation-ready要分开。 |
| 2025-12 → NeurIPS 2026-12（已录用） | MoCA | 用组件压缩路由拓展部件/场景规模，实际小规模路由开销与实例mask条件进入对照。 |
| 2026-01—03 → CVPR 2026-06 | Gen3R / Points-to-3D / TIGON / TopoMesh / Extend3D | 教师几何latent、观测先验、跨模态桥接、拓扑解码与场景扩展；评价需同时追踪观测成本和几何误差。 |
| 2026-01 → CVPR 2026-06 | ShapeR / Muses | 从真实观测点/相机补全对象，或以骨架重组创作；度量恢复与开放创作采用不同证据。 |
| 2026-01—03 → CVPR 2026-06 | ELITE / BiMotion / NAS3R | 从头像先验适配、B-spline运动latent到预测相机自监督，区分表示、监督与真正完整时延。 |
| 2026-02—07（已知首稿） → ICML 2026-07；论文集2026-09 | CRAG / TIMI / HIVE-3D / CADFit / A3PL | 把几何先验接入装配、实例分离和程序恢复；条件证据与局部错误修复成为比较中心。 |
| 2026-02 → ICML 2026-07；论文集2026-09 | ProCAD | 先检测模糊规范并问清尺寸，再生成程序；模拟用户和真实人测的性能差距进入评估。 |
| 2026-02 → CVPR 2026-06 | SAGE | 把仿真验证接入编辑循环，场景/演示扩增后的策略成功成为独立终点。 |
| 2025-12（VRSketch2Shape）/2026-02（BrepGaussian） → CVPR 2026-06 | BrepGaussian / VRSketch2Shape | 人工面片、50视图或GT吸附草图为几何约束，真实自由输入另行检验。 |
| 2026-03 → CVPR 2026-06 | Pano3DComposer / MANSION | 全景对象坐标对齐与多楼层拓扑约束分别推进；对齐速度、可达与长程任务不混用。 |
| 2026-04 → CVPR 2026-06 | LaviGen / FreeScale / HOG-Layout | 累积三维状态、自rollout教师、虚拟视角图和层级力约束，体现不同空间接口。 |
| 2025-10（CUPID）/2025-11（NI-Tex）/2026-04（HandDreamer） → CVPR 2026-06 | HandDreamer / CUPID / NI-Tex | 骨架先验、相机形状联合建模与材质分支拓展条件；源码版本和伪GT需单列。 |
| 2026-05 → ICML 2026-07；论文集2026-09 | PhysForge | 由物性蓝图连接离散关节型和连续轴/限位；数据标注粒度与仿真证据分开。 |
| 2026-05 → CVPR 2026-06 | GaussianZoom | 已知相机低清观测约束生成式LoD，超出真实分辨率后的评价转为无参考感知指标。 |
| 2026-06 → EMNLP 2026-10 | IterCAD (Hu et al.) | 尺寸反馈、轨迹训练与含失败的容差曲线，让原生CAD闭环评价更具体。 |
| 2026-07（ICML会期）；FutureCAD首稿2026-03；论文集2026-09 | FutureCAD / HiCAD / SAMT / SPADA / 3D MeanFlow | B-Rep操作数、图/体积奖励、脸域几何纹理和确定性约束测试扩展接口；未核首次日期的条目不倒推提交时间。 |
| Nexus首稿/TOG：2026-07；Meshy T2首稿：2026-07，所读v3：2026-08 | Nexus / Meshy T2 | 由压缩latent进一步显式建模顶点、面和半边后继；首挂、修订和正式出版时间分开。 |
| 2026-08—10 | RA-CAD / IterCAD (Wu et al.) / CADWorld / SightCAD | 批评学习、自读代码修订、原生文档验收与候选视图预算，分别辨认反馈和成功定义。 |
| 2026-10 | BrickWright | 把连接件、碰撞与支撑反馈纳入工具循环，但valid不等真实承载与构建可行性。 |
| 2026-09—11 → NeurIPS 2026-12（已录用） | HilbertGen-3D / StructParts / SILSA / Split-and-scale / DirectUV | 密度条件、双坐标、切片、局部容量和表面坐标分别改变表示接口；重建、生成、全局结构分开验证。 |
| 2026-11 | Spe3DUp | 条件轨迹蒸馏与解码/简化协同；从DiT阶段倍速转向完整可用资产成本。 |
| 2026-11 | Parametric CAD Bench / CadMAGEDDON / WorkflowCAD | 原生参数结构、几何拟合与工作流反馈共同推进；编辑继承、反馈机会和预算成为核心比较轴。 |
| TOPFlow/Rattan：2026-11预印本；Mesh BDF：2026-06首稿/NeurIPS 2026-12录用 | TOPFlow / Rattan / Mesh BDF | 由局部占据后验、离散增长和连续表面拓扑场三条路线连接顶点与面；有限后验精确不等全局保证。 |
| 2026-12 | BLIP-3D / DuetCrafter / TopoRefine / ContiStyle3D / Wayfarer | 共享条件接口、几何工具、顶点分配、载体相关风格控制和历史状态修复；新预印本证据规模与公开实现范围同时标注。 |
| 2026-12 | SARe++ | 纹理对齐与GT reward后训练连接碎片装配，主要结果与未获取的奖励实现细节分开。 |

## 逐篇时间

| 首次预印本 | 会议年月 | 论文 | 研究问题 |
| --- | --- | --- | --- |
| 2023-05-25 | 2023-12 · NeurIPS 2023 | [ProlificDreamer / VSD](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) | 将3D参数视作分布，用可训练render-score减去预训练图像score，推广单点SDS。 |
| 2024-11-21 | 2025-10 · ICCV 2025 | [DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) | 把Gaussian预测与可微渲染放进每个图像去噪步，共同学习物体和场景先验。 |
| 2024-12-02 | 2025-06 · CVPR 2025 | [TRELLIS / SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) | 用稀疏体素上的局部latent联合承载几何/外观，并以专用decoder输出Gaussian、RF或mesh。 |
| 2025-03-28 | 2025-10 · ICCV 2025 | [Hi3DGen / Normal Bridging](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) | 用法线作为RGB到三维几何的中间接口，并把法线监督加入latent生成训练。 |
| 2025-05-29 | 2026-06 · CVPR 2026 | [UniTEX / LTM](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) | 将二维多视图纹理投影后，在triplane-cube颜色函数中补全遮挡；用同一粗纹理分别比较全UV、不可见区域和纯场查询。 |
| 2025-06-23 | 2026-06 · CVPR 2026 | [PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) | 以三维物体原语与地面栅格联合潜空间生成/编辑城市语义布局；照片级街景是额外ControlNet输出。 |
| 2025-07-13 | 2025-10 · ICCV 2025 | [L²-VSD / Linearized Lookahead](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) | 诊断VSD两网络更新错位，只保留LoRA一步lookahead的一阶修正以减轻过拟合。 |
| 2025-09-24 | 2026-06 · CVPR 2026 | [MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) | 以局部量化、已生成边界和整体点云条件逐patch生成，再拼装大网格。 |
| 2025-09-28 | 2026-06 · CVPR 2026 | [M3DLayout / Text-to-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) | 把真实扫描、专业设计和程序场景整合为结构化文本—布局数据，比较扩散与自回归生成。 |
| 2025-09-29 | 2026-06 · CVPR 2026 Findings | [UniLat3D / Geometry-Appearance UniLat](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) | 把几何占据与外观压入稠密紧凑latent，以单一flow生成后再稀疏解码GS或mesh。 |
| 2025-10-23 | 2026-06 · CVPR 2026 | [CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) | 联合生成canonical物体与相机对应场，PnP后用像素对齐条件细化；可见面准确与完整形状语义评测分开。 |
| 2025-11-13 | 2026-06 · CVPR 2026 | [LoG3D / LoG-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) | 把高分辨UDF切成重叠局部块，用卷积保细节、稀疏Transformer传播全局上下文。 |
| 2025-11-18 | 2026-07 · ICML 2026 | [VLM3D / Differentiable Critic](https://proceedings.mlr.press/v306/bai26d.html) | 用多视渲染下Yes/No log-odds作可微语义与几何反馈，连接SDS优化和三维采样引导。 |
| 2025-11-19 | 2026-06 · CVPR 2026 | [FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) | 在hourglass自回归网格中并行起草未来坐标，并通过顶点共享修正和骨干验证减少串行前向。 |
| 2025-11-20 | 2026-06 · CVPR 2026 | [NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) | 联合几何与颜色VAE，使逐点配对条件约束原生三维颜色latent。 |
| 2025-11-24 | 2026-06 · CVPR 2026 | [Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) | 层级城市规划接并行等距图转三维，并以语义距离目标选择新增街区；扩展质量以有限步数评测。 |
| 2025-11-24 | 2026-06 · CVPR 2026 | [PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) | 部件间自回归、部件内离散扩散，分别提供全局和局部点云条件。 |
| 2025-11-24 | 2026-06 · CVPR 2026 | [NI-Tex](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) | 跨姿态/拓扑衣物参考图生成PBR视图并迭代烘焙，区分真实材料恢复与合成MR监督。 |
| 未确认 | 2026-06 · CVPR 2026 | [LATTICE / VoxSet](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) | 用粗几何可获得的体素中心作为query，让连续latent同时具备全局紧凑性与位置结构。 |
| 2025-11-25 | 2026-06 · CVPR 2026 | [MajutsuCity / Layout-Asset-Material](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) | 将城市语义布局与楼高先生成，再以独立资产和材质组装可编辑城市。 |
| 2025-11-26 | 2026-06 · CVPR 2026 | [CaliTex / PAA + CRA](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) | 让参考外观经几何条件路由，并按3D部件限制跨视attention，减少错贴与接缝。 |
| 2025-11-27 | 2026-06 · CVPR 2026 | [Fast3Dcache / PCSC+SSC](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) | 按占据变化预测缓存配额，再用速度与相邻速度差选择稳定token，比较稀疏结构阶段的质量、FLOPs和实测吞吐。 |
| 2025-12-02 | 2026-06 · CVPR 2026 | [TEXTRIX](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) | 在表面邻域存原生属性grid，以同空间稀疏参考条件学习纹理与分部标签。 |
| 2025-12-04 | 2026-06 · CVPR 2026 | [VRSketch2Shape](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) | 保留三维草图的笔画与点序，合成预训练后少量真实微调；自由手绘与贴参考表面采集分开。 |
| 2025-12-08 | 2026-06 · CVPR 2026 | [MeshRipple / Frontier AR](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) | BFS frontier约束面增长，结合稀疏历史attention与下一root指针减少截断AR的破面。 |
| 2025-12-08 | 2026-12 · NeurIPS 2026 | [MoCA](https://neurips.cc/virtual/2026/poster/153055) | 组件路由以重要部件完整tokens和其余压缩tokens交互，扩到32组件；小规模路由开销仍可能更慢。 |
| 2025-12-09 | 2026-06 · CVPR 2026 | [WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) | 按尺度追加Gaussian surfel，在放大探索时生成新语义细节并控制跨尺度显示。 |
| 2025-12-09 | 2026-06 · CVPR 2026 | [Photo3D / Photo3D-MV](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) | 用生成式四视图增强数据和宽松感知监督，为不同三维生成/纹理范式补真实感细节。 |
| 2025-12-10 | 2026-06 · CVPR 2026 | [UniPart / Geom-Seg VecSet](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) | 在整体latent中联合生成几何与部件分割，再以双坐标空间细化每个部件。 |
| 2025-12-11 | 2026-06 · CVPR 2026 | [SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) | 将单图场景生成拆成去遮挡、独立资产生成与联合位姿/尺度估计，记录开放集数据的室内性能代价。 |
| 2025-12-11 | 2026-06 · CVPR 2026 | [AR3D-R1 / Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) | 系统比较三维AR奖励和策略更新，再把语义规划与细节生成拆成两级组相对训练。 |
| 2025-12-12 | 2026-06 · CVPR 2026 | [Particulate / PAT](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) | 从已有静态mesh推断刚性部件、运动树和关节约束；生成mesh是上游输入应用。 |
| 2025-12-16 | 2026-06 · CVPR 2026 | [O-Voxel / SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) | 从原生网格和PBR属性学习16倍空间压缩稀疏latent，减少高分辨三维生成token。 |
| 2025-12-19 | 2026-06 · CVPR 2026 | [MatLat / MatVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) | 以与RGB先验相容的单一PBR latent代替分开编码，并同时约束token到像素的局部对应。 |
| 2025-12-20 | 2026-06 · CVPR 2026 | [MatSpray / Neural Merger](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) | 从多观测图逐对象逆渲染重建可重光照材质，以受限融合统一二维材质预测。 |
| 2026-01-06 | 2026-06 · CVPR 2026 | [Muses / Skeleton-to-SLAT Composition](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) | 以骨架作为创作接口，组合已生成生物部件的三维latent，再统一风格。 |
| 2026-01-07 | 2026-06 · CVPR 2026 | [Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) | 把重建模型的几何token变成可生成latent，与视频外观latent共同去噪。 |
| 2026-01-14 | 2026-06 · CVPR 2026 | [Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) | RGBD生成补全接三维affordance与主动观测，记录GT最差初始视图和八视图时随机策略追平。 |
| 2026-01-15 | 2026-06 · CVPR 2026 | [ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) | 以视频身份重建为目标，学习Mesh2Gaussian初始化，再用真实帧与单步增强视图两阶段适配，区分每图增强和每身份头像成本。 |
| 2026-01-16 | 2026-06 · CVPR 2026 | [ShapeR / Metric Multimodal VecSet](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) | 用带尺度SLAM点、相机与图像共同补全对象，提升杂乱实拍条件下的生成重建。 |
| 2026-01-22 | 2026-06 · CVPR 2026 | [ActionMesh / Temporal 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) | 先用时序三维扩散预测独立shape，再以时序AE把它们变成固定拓扑参考mesh的变形。 |
| 2026-02-03 | 2026-07 · ICML 2026 | [ProCAD / Clarify Before You Draw](https://proceedings.mlr.press/v306/yuan26p.html) | 先确认遗漏或矛盾的尺寸，再把规范交给CAD编码器，比较澄清质量与最终几何。 |
| 2026-02-10 | 2026-06 · CVPR 2026 | [SAGE / Simulation-in-the-Loop Scene Agent](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) | 把视觉评论与Isaac稳定检查放进场景编辑循环，并量测生成数据的策略训练收益。 |
| 2026-02-21 | 2026-06 · CVPR 2026 | [BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) | 固定mesh顶点轨迹压成B-spline控制点再生成motion latent，可重采样帧率，但不生成任意长新语义动作。 |
| 2026-02-23 | 2026-06 · CVPR 2026 | [TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) | 以单图重建为目标，将文本SDS、局部接触和碰撞约束用于人—物Gaussian联合优化，分开解释mesh后处理与接触端点。 |
| 2026-02-24 | 2026-06 · CVPR 2026 | [BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) | 用多视图监督逐对象重建带面片/边缘标签的Gaussian点，再拟合B-Rep；主结果含每对象人工修正面片。 |
| 2026-02-26 | 2026-06 · CVPR 2026 | [GIFSplat](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) | 共享权重前馈修正Gaussian，用观测残差和冻结DIFIX提示迭代更新；推理无反传不等于一次网络调用。 |
| 2026-02-26 | 2026-07 · ICML 2026 | [CRAG / Joint Flow](https://proceedings.mlr.press/v306/jiang26ab.html) | 以双向耦合flow同时恢复碎片位姿和补全整体形状，让生成先验与部件证据相互约束。 |
| 2026-03-01 | 2026-06 · CVPR 2026 | [RnG / KV-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) | 以重建引导的因果attention把源图KV变成可重复查询的隐式几何/外观状态。 |
| 2026-03-02 | 2026-06 · CVPR 2026 | [FACE / Face ARAE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) | 把一张三角面压为主Transformer的单token，再以轻量CausalMLP逐坐标解码。 |
| 2026-03-06 | 2026-06 · CVPR 2026 | [PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) | 把局部深度点云、像素特征和全场景上下文注入AR模型，在一条序列预测pose与原生mesh。 |
| 2026-03-06 | 2026-06 · CVPR 2026 | [Pano3DComposer / Alignment-VGGT](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) | 全景先分对象，生成各自几何，再学习跨坐标对齐并合成背景高斯。 |
| 2026-03-12 | 2026-06 · CVPR 2026 | [MANSION / Verified Multi-Floor Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) | 将多层建筑拆为语义拓扑与受约束空间生长，保留垂直核心并支持任务前置编辑。 |
| 2026-03-16 | 2026-06 · CVPR 2026 | [MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) | 把生成多视图作为UV扩散的语义参考，直接补全遮挡纹理而非只做回投影。 |
| 2026-03-19 | 2026-06 · CVPR 2026 | [SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) | VLM纸样预测接语义/缝合几何图，前馈构造衣物网格；0.02秒构造与14.78秒完整管线分别记录。 |
| 2026-03-19 | 2026-06 · CVPR 2026 | [Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) | 把可见点云编码为结构latent与mask，在补全缺失几何时显式使用观测区域。 |
| 2026-03-19 | 2026-06 · CVPR 2026 | [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) | 多参考实例mask引导UV纹理的VSD与超分梯度，保留48小时逐场景优化预算及RGB纹理能力边界。 |
| 2026-03-22 | 2026-06 · CVPR 2026 | [TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) | 让文本语义补充低信息视角图像，用双路DiT的逐层桥接联合生成三维资产。 |
| 2026-03-25 | 2026-06 · CVPR 2026 | [TopoMesh / Topo-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) | 先统一网格到DMC拓扑格式，再直接监督连接、顶点和法线，补足渲染监督对锐边的欠约束。 |
| 2026-03-29 | 2026-06 · CVPR 2026 | [NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) | 多视图自监督恢复Gaussian、相机和深度，以预测相机NVS损失学习几何；作为生成表示与监督的邻近重建路线。 |
| 2026-03-31 | 2026-06 · CVPR 2026 | [Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) | 扩展物体生成器latent并耦合重叠patch，用部分几何与全图优化约束大场景。 |
| 2026-04-06 | 2026-06 · CVPR 2026 | [HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) | MANO形状初始化、同视角骨架ControlNet与渐退轮廓修正分别约束NeRF；把文字对齐、几何先验和mesh导出后的rig分开评价。 |
| 2026-04-09 | 2026-06 · CVPR 2026 | [Image-Guided Geometric Stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) | 风格LoRA引导逐面Jacobian与全局Poisson重建；部件cage先调大结构，再细化表面，并独立评价选区外位移和形变有效性。 |
| 2026-04-12 | 2026-06 · CVPR 2026 | [HOG-Layout / Hierarchical Force Optimization](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) | 按支撑关系分层放置物件，以布局规则检索与分轴约束力缩短优化。 |
| 2026-04-12 | 2026-06 · CVPR 2026 | [FreeScale / Certainty-Aware View Graph](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) | 从重建高斯中选择互补虚拟视角，以生成修复数据扩展NVS训练与场景重建。 |
| 2026-04-13 | 2026-04 · arXiv | [ArtiCAD](https://arxiv.org/abs/2604.10992) | 先设计连接坐标再分别生成FreeCAD零件，局部回滚和经验检索支持可编辑树形装配；运动主要由judge看关键帧评价。 |
| 2026-04-17 | 2026-06 · CVPR 2026 | [LaviGen / Dual-Guidance Self-Rollout](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) | 把逐物件布局写成累积三维占据状态，用整体与逐步教师共同纠正自回归误差。 |
| 2026-04-22 | 2026-12 · NeurIPS 2026 | [Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806) | 直接在Minecraft离散方块上生成/保留硬约束；渲染偏好与可玩/内部结构分别评价。 |
| 2026-05-02 | 2026-07 · ICML 2026 | [CADFit / Residual Program Fitting](https://proceedings.mlr.press/v306/nehme26a.html) | 用几何候选、CAD内核验证和残差布尔优化，把已有mesh转为可编辑构造程序。 |
| 2026-05-06 | 2026-07 · ICML 2026 | [PhysForge / KineVoxel Injection](https://proceedings.mlr.press/v306/yang26cf.html) | 把部件物理蓝图与连续关节参数分开预测，并在生成latent内联合实现。 |
| 2026-05-18 | 2026-06 · CVPR 2026 | [GaussianZoom / Geometry+Semantic LoD](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) | 从已知多视低清观测重建，再沿尺度添加可跨视角保持的生成细节。 |
| 2026-05-19 | 2026-07 · ICML 2026 | [SphericalDreamer / Panorama Fusion](https://proceedings.mlr.press/v306/schnepf26a.html) | 将多层全景生成的点云拼成相连空间，以图像补全和深度调和融合支持多位置全向浏览。 |
| 2026-06-03 | 2026-06 · CVPR 2026 | [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) | 以表面稀疏体素作顶点嵌入、局部预测条件和生成支架，逐顶点编织mesh。 |
| 2026-06-11 | 2026-10 · EMNLP 2026 | [IterCAD (Hu et al.)](https://aclanthology.org/2026.emnlp-main.1466/) | 工程图/编辑的原生CAD闭环，用有效率和包含失败的CD-TR衡量；与同名program-repair预印本区分。 |
| 2026-06-12 | 2026-06 · arXiv | [Instruct-Particulate](https://arxiv.org/abs/2606.14699v1) | 以明确部件描述、运动树和可选点prompt消除标注粒度歧义，让异质弱监督支持关节资产生成。 |
| 2026-06-30 | 2026-12 · NeurIPS 2026 | [Mesh BDF](https://neurips.cc/virtual/2026/poster/154136) | 把三角面重心最大权重场作为拓扑信号，复用TRELLIS.2形状/材质先验；主几何评价以生成稠密mesh为参照。 |
| 2026-07-15 | 2026-07 · ACM TOG 2026 | [Nexus](https://doi.org/10.1145/3811344) | 顶点八叉树flow与逐顶点拓扑latent分开生成，先边再三角验证；保留坐标量化、定向修正和辅助NC口径疑点。 |
| 2026-07-28 | 2026-07 · arXiv | [Meshy T2](https://arxiv.org/abs/2607.28675) | 连续顶点latent联合边与有向face，双flow图生网格；面数是由顶点预算间接控制，不是任意拓扑的严格公式。 |
| 2026-08-06 | 2026-08 · arXiv | [RA-CAD](https://arxiv.org/abs/2608.05714) | 把生成、执行后批评与改写联合做轨迹GRPO，不把独立critic模型或单步纠错与之混同。 |
| 2026-08-25 | 2026-08 · arXiv | [IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020) | 正交工程图生成中的REVISE/STOP自修订，保留与Hu等EMNLP方法不同的训练数据、状态和反馈定义。 |
| 2026-09-14 | 2026-09 · arXiv | [CADWorld](https://arxiv.org/abs/2609.16251) | 以保存的原生FreeCAD结构/尺寸/下游产物验收GUI建模，补充只看render或代码可执行的CAD评估。 |
| 2026-09-28 | 2026-12 · NeurIPS 2026 | [DirectUV](https://neurips.cc/virtual/2026/poster/153147) | 把UV到三维表面的坐标用于DiT多层RoPE；以软条件重生成UV，分别检查接缝、遮挡区域和去噪阶段成本。 |
| 2026-10-08 | 2026-10 · arXiv | [SightCAD](https://arxiv.org/abs/2610.11954) | 按最终可执行CAD质量选择视图，先看全候选图再筛给生成器；不是只采集K张图的在线主动相机。 |
| 2026-10-15 | 2026-12 · NeurIPS 2026 | [StructParts](https://neurips.cc/virtual/2026/poster/153133) | 把完整形状先验改读为局部/全局双坐标部件，保留GT布局与预测scaffold两种评价。 |
| 2026-10-15 | 2026-12 · NeurIPS 2026 | [HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101) | 以多尺度Hilbert质量序列和广义分形维数作为点云扩散条件，推理用训练bank或条件VAE而非测试GT。 |
| 2026-10-22 | 2026-10 · arXiv | [BrickWright](https://arxiv.org/abs/2610.31651) | 固定砖块库的连接API与独立碰撞/悬空验证闭环，将100%几何有效与真实稳定可搭建区分。 |
| 2026-11-02 | 2026-11 · arXiv | [Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659) | 100任务评估FreeCAD原生几何与设计规格，连续奖励、可执行、完美任务率和编辑继承分别定义。 |
| 2026-11-12 | 2026-12 · NeurIPS 2026 | [Split-and-scale](https://neurips.cc/virtual/2026/poster/153852) | 同一tokenizer分别处理归一化子区域，在可训练显存下提高表示容量；生成另需占据模型与分块自回归。 |
| 2026-11-17 | 2026-11 · arXiv | [CADMAGEDDON](https://arxiv.org/abs/2611.22563) | 让VLM选择目标mesh上已拟合命名实体，几何工具提供精确数值，保留单件/干净mesh与多次尝试边界。 |
| 2026-11-25 | 2026-11 · arXiv | [Spe3DUp / Faithful Trajectory Distillation](https://arxiv.org/abs/2611.34141v1) | 分别蒸馏粗形与细化的条件轨迹，并加速解码和网格简化以避免瓶颈转移。 |
| 2026-11-27 | 2026-11 · arXiv | [TOPFlow](https://arxiv.org/abs/2611.37005) | 学255种非空子占据的归一后验，再由精确局部均值驱动连续flow；温度控制不等全局拓扑保证。 |
| 2026-11-27 | 2026-11 · arXiv | [Rattan](https://arxiv.org/abs/2611.36991) | 以八叉树展开和边插入两种离散增长flow直接生mesh，跨深度生长提高细节，但已插错边不能撤回。 |
| 2026-11-28 | 2026-11 · arXiv | [Workflow-CAD](https://arxiv.org/abs/2611.38444) | 从工程feature/assembly结构抽取可校验workflow，原生CAD闭环与机械运动评估相连；单次原子计划与闭环差异明示。 |
| 2026-12-03 | 2026-12 · arXiv | [Wayfarer / Consistency-driven Expansion](https://arxiv.org/abs/2612.04915v1) | 以累积3DGS为条件逐全景扩展，结合局部修复、历史自由空间约束和检查驱动步长保留已有场景。 |
| 2026-12-03 | 2026-12 · arXiv | [TopoRefine / Vertex Correction](https://arxiv.org/abs/2612.05606v1) | 先修正局部顶点数量和坐标，再预测连接，把生成网格的几何错误与拓扑恢复联合处理。 |
| 2026-12-03 | 2026-12 · arXiv | [SARe++](https://arxiv.org/abs/2612.05199v1) | 碎片query对齐几何/纹理，并用完整装配奖励作forward-process后训练；合成纹理与原生扫描证据分列。 |
| 2026-12-03 | 2026-12 · arXiv | [DuetCrafter / Hybrid Agentic Modeling](https://arxiv.org/abs/2612.06105v1) | 用整体到部件的多视图计划、接触对齐和ARAP工具，让代理协调自由形面与程序几何建模。 |
| 2026-12-03 | 2026-12 · arXiv | [ContiStyle3D / Bilinear Latent Surface](https://arxiv.org/abs/2612.05511v1) | 在共享稀疏支撑上分别拟合纹理与调色端点，以带交互项的双线性latent曲面连续控制风格强度。 |
| 2026-12-03 | 2026-12 · arXiv | [BLIP-3D / Unified Conditioning](https://arxiv.org/abs/2612.04855v1) | 用共享条件接口和分阶段三维latent生成统一文本、单图、多图与PBR纹理任务，并给出去泄漏参考资产评测。 |
| — | 2025-10 · ICCV 2025 | [MS3D / Multi-scale Latents](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) | 以多尺度图像特征逐层注入结构化latent，解码连续SDF后单独补纹理。 |
| — | 2026-06 · CVPR 2026 | [ViLearn / Visibility Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) | 训练时区分可见与隐藏shape token，用共享/不同位置编码改善图像对齐的收敛效率。 |
| — | 2026-06 · CVPR 2026 | [Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) | 外部MLLM把语义逐步加入SDS，并以多视反思、候选投票和中间特征对齐修正生成。 |
| — | 2026-06 · CVPR 2026 | [OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) | 单脸图直接生成规范UV，再以纹理landmark能量修正；推理免输入geometry不等训练数据免几何。 |
| — | 2026-06 · CVPR 2026 | [Nestwork](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) | 在房屋—房间—家具异构图潜空间共同生成整屋布局，并区分可视化修整与未经修整的评测。 |
| — | 2026-06 · CVPR 2026 | [Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) | 以三维质量评估器的词梯度引导提示扩展，再筛选合成text-3D对微调生成器。 |
| — | 2026-06 · CVPR 2026 | [MeshFlow / MeshVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) | 将顶点、法线和邻接嵌入压到连续latent，以flow并行生成艺术家风格三角网格。 |
| — | 2026-06 · CVPR 2026 | [C3G](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) | 邻近的前馈重建与语义提升研究：固定2048个Gaussian查询聚合多视角场景，测试时优化后的Gaussian数另计。 |
| — | 2026-06 · CVPR 2026 | [FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) | RGB/normal双流视频先验配合视角形变和共享UV，最终导出正面视角mesh；完整生成约7分10秒。 |
| — | 2026-06 · CVPR 2026 | [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) | 把末阶段偏好改进重新编码成前阶段训练对，跨越离散结构造成的梯度中断。 |
| — | 2026-06 · CVPR 2026 | [GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) | 以深度约束批量生成朝向一致资产，再分别评测姿态估计与仿真/真实抓取，保留人工筛选与未成功类别。 |
| — | 2026-07 · ICML 2026 | [XSpecMesh / Multi-head SD](https://proceedings.mlr.press/v306/chen26dn.html) | 以条件cross-attention多头提出后续mesh token，再经骨干阈值验证减少串行解码。 |
| — | 2026-07 · ICML 2026 | [FutureCAD / BRepGround](https://proceedings.mlr.press/v306/li26jd.html) | 将自然语言操作数查询落到当前B-Rep边/面，连接程序生成与高级CAD操作。 |
| — | 2026-07 · ICML 2026 | [TextMesh4D / JDF](https://proceedings.mlr.press/v306/dai26h.html) | 把动态显式mesh表示为逐面Jacobian场，经视频先验优化局部形变和全局运动。 |
| — | 2026-07 · ICML 2026 | [TIMI / ISG+SGU](https://proceedings.mlr.press/v306/cai26n.html) | 在冻结图生三维模型中，用实例mask对应的attention约束和稳定梯度更新改善多实例分离。 |
| — | 2026-07 · ICML 2026 | [SceneSmith / Designer-Critic-Orchestrator](https://proceedings.mlr.press/v306/pfaff26a.html) | 分层合成高密度场景，并将物理后处理、资产路由与人类偏好独立评价。 |
| — | 2026-07 · ICML 2026 | [SPADA / Test-Driven CAD Assembly](https://proceedings.mlr.press/v306/zheng26q.html) | 围绕可编辑多文件CAD工作区，以规范、编译观察与确定性测试反复修复。 |
| — | 2026-07 · ICML 2026 | [SAMT / Face-Specialized Mesh+Texture](https://proceedings.mlr.press/v306/wang26bf.html) | 先以脸域三维先验生成显式头部mesh，再用六视人脸先验完成纹理。 |
| — | 2026-07 · ICML 2026 | [HiCAD / CMTA+SARL](https://proceedings.mlr.press/v306/zhang26de.html) | 用草图和完整/部分说明的四任务联合训练，再以执行后的体积与面邻接图奖励优化。 |
| — | 2026-07 · ICML 2026 | [DoSs / Superquadric Diffusion](https://proceedings.mlr.press/v306/liu26eo.html) | 直接在显式超二次曲面参数集上扩散，以紧凑几何基元提供部件编辑与参数约束。 |
| — | 2026-07 · ICML 2026 | [ZoneMaestro / Zone-Graph+Z-GRPO](https://proceedings.mlr.press/v306/zhang26fl.html) | 用功能区图连接局部物件、区域关系与不规则房间边界，再交替训练语义和几何。 |
| — | 2026-07 · ICML 2026 | [LabBuilder / LabForge+LabGen](https://proceedings.mlr.press/v306/cao26ad.html) | 以实验流程约束布局，再分别检查资产、导航与模型内安全条件。 |
| — | 2026-07 · ICML 2026 | [HIVE-3D / Hierarchical Voxel SR](https://proceedings.mlr.press/v306/zang26c.html) | 从整体粗场景递归细化局部实例，以体素条件和配准保留跨尺度结构。 |
| — | 2026-07 · ICML 2026 | [GIFT / Geometric Feedback Tuning](https://proceedings.mlr.press/v306/giannone26a.html) | 将CAD几何验证的成功与近错采样转为离线SFT数据，减少部署时采样依赖。 |
| — | 2026-07 · ICML 2026 | [CG-MLLM / TokenAR+BlockAR](https://proceedings.mlr.press/v306/huang26be.html) | 联合文本顺序建模和三维latent块生成，把物体理解与几何合成接入双Transformer框架。 |
| — | 2026-07 · ICML 2026 | [A3PL / GCO](https://proceedings.mlr.press/v306/guan26g.html) | 给CAD自回归参数token加入可微三维点监督，并用语法规则补齐结构token。 |
| — | 2026-07 · ICML 2026 | [3D MeanFlow / PointPlug](https://proceedings.mlr.press/v306/zhong26b.html) | 将平均速度输运用于点集一步补全/生成，并单独量测接入检测器后的收益。 |
| — | 2026-12 · NeurIPS 2026 | [SILSA](https://neurips.cc/virtual/2026/poster/149726) | 384个重叠轴切片latent结合共享三维anchor，拓扑监督降低平均Betti误差；切片匹配不构成全形状拓扑保证。 |
