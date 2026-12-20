# 论文时间线

[返回论文目录](../README.md)

首次公开日期与正式发表年月分别列出。仅有会议年月的条目不从文献编号反推首发日。

| 首次公开 / 发表或会期 | 论文 | 方法重点 |
| --- | --- | --- |
| 2023-05 / 2023-12 | [ProlificDreamer / VSD](paper-notes.md#2023-12--会议月-prolificdreamer--vsd) | 将3D参数视作分布，用可训练render-score减去预训练图像score，推广单点SDS。 |
| 2024-11 / 2025-10 | [DiffusionGS](paper-notes.md#2025-10--会议月-diffusiongs) | 把Gaussian预测与可微渲染放进每个图像去噪步，共同学习物体和场景先验。 |
| 2024-12 / 2025-06 | [TRELLIS / SLAT](paper-notes.md#2025-06--会议月-trellis--slat) | 用稀疏体素上的局部latent联合承载几何/外观，并以专用decoder输出Gaussian、RF或mesh。 |
| 2025-03 / 2025-10 | [Hi3DGen / Normal Bridging](paper-notes.md#2025-10--会议月-hi3dgen--normal-bridging) | 用法线作为RGB到三维几何的中间接口，并把法线监督加入latent生成训练。 |
| 2025-05 / 2026-06 | [UniTEX / LTM](paper-notes.md#2025-05-unitex--ltm) | 将二维多视图纹理投影后，在triplane-cube颜色函数中补全遮挡；用同一粗纹理分别比较全UV、不可见区域和纯场查询。 |
| 2025-06 / 2026-06 | [PrITTI](paper-notes.md#2026-06--会议月-pritti) | 以三维物体原语与地面栅格联合潜空间生成/编辑城市语义布局；照片级街景是额外ControlNet输出。 |
| 2025-07 / 2025-10 | [L²-VSD / Linearized Lookahead](paper-notes.md#2025-10--会议月-l²-vsd--linearized-lookahead) | 诊断VSD两网络更新错位，只保留LoRA一步lookahead的一阶修正以减轻过拟合。 |
| 2025-09 / 2026-06 | [MeshMosaic](paper-notes.md#2026-06--会议月-meshmosaic) | 以局部量化、已生成边界和整体点云条件逐patch生成，再拼装大网格。 |
| 2025-09 / 2026-06 | [M3DLayout / Text-to-Layout](paper-notes.md#2026-06--会议月-m3dlayout--text-to-layout) | 把真实扫描、专业设计和程序场景整合为结构化文本—布局数据，比较扩散与自回归生成。 |
| 2025-09 / 2026-06 | [UniLat3D / Geometry-Appearance UniLat](paper-notes.md#2026-06--会议月-unilat3d--geometry-appearance-unilat) | 把几何占据与外观压入稠密紧凑latent，以单一flow生成后再稀疏解码GS或mesh。 |
| — / 2025-10 | [MS3D / Multi-scale Latents](paper-notes.md#2025-10--会议月-ms3d--multi-scale-latents) | 以多尺度图像特征逐层注入结构化latent，解码连续SDF后单独补纹理。 |
| 2025-10 / 2026-06 | [CUPID](paper-notes.md#2026-06--会议月-cupid) | 联合生成canonical物体与相机对应场，PnP后用像素对齐条件细化；可见面准确与完整形状语义评测分开。 |
| 2025-11 / 2026-06 | [LoG3D / LoG-VAE](paper-notes.md#2025-11-log3d--log-vae) | 把高分辨UDF切成重叠局部块，用卷积保细节、稀疏Transformer传播全局上下文。 |
| 2025-11 / 2026-07 | [VLM3D / Differentiable Critic](paper-notes.md#2025-11-vlm3d--differentiable-critic) | 用多视渲染下Yes/No log-odds作可微语义与几何反馈，连接SDS优化和三维采样引导。 |
| 2025-11 / 2026-06 | [FlashMesh](paper-notes.md#2026-06--会议月-flashmesh) | 在hourglass自回归网格中并行起草未来坐标，并通过顶点共享修正和骨干验证减少串行前向。 |
| 2025-11 / 2026-06 | [NaTex](paper-notes.md#2025-11-natex) | 联合几何与颜色VAE，使逐点配对条件约束原生三维颜色latent。 |
| 2025-11 / 2026-06 | [Yo’City](paper-notes.md#2026-06--会议月-yocity) | 层级城市规划接并行等距图转三维，并以语义距离目标选择新增街区；扩展质量以有限步数评测。 |
| 2025-11 / 2026-06 | [PartDiffuser](paper-notes.md#2025-11-partdiffuser) | 部件间自回归、部件内离散扩散，分别提供全局和局部点云条件。 |
| 2025-11 / 2026-06 | [NI-Tex](paper-notes.md#2025-11-ni-tex) | 跨姿态/拓扑衣物参考图生成PBR视图并迭代烘焙，区分真实材料恢复与合成MR监督。 |
| 首次公开未确认 / 2026-06 | [LATTICE / VoxSet](paper-notes.md#2026-06-lattice--voxset) | 用粗几何可获得的体素中心作为query，让连续latent同时具备全局紧凑性与位置结构。 |
| 2025-11 / 2026-06 | [MajutsuCity / Layout-Asset-Material](paper-notes.md#2026-06--会议月-majutsucity--layout-asset-material) | 将城市语义布局与楼高先生成，再以独立资产和材质组装可编辑城市。 |
| 2025-11 / 2026-06 | [CaliTex / PAA + CRA](paper-notes.md#2025-11-calitex--paa--cra) | 让参考外观经几何条件路由，并按3D部件限制跨视attention，减少错贴与接缝。 |
| 2025-11 / 2026-06 | [Fast3Dcache / PCSC+SSC](paper-notes.md#2025-11-fast3dcache--pcscssc) | 按占据变化预测缓存配额，再用速度与相邻速度差选择稳定token，比较稀疏结构阶段的质量、FLOPs和实测吞吐。 |
| 2025-12 / 2026-06 | [TEXTRIX](paper-notes.md#2025-12-textrix) | 在表面邻域存原生属性grid，以同空间稀疏参考条件学习纹理与分部标签。 |
| 2025-12 / 2026-06 | [VRSketch2Shape](paper-notes.md#2025-12-vrsketch2shape) | 保留三维草图的笔画与点序，合成预训练后少量真实微调；自由手绘与贴参考表面采集分开。 |
| 2025-12 / 2026-12 | [MoCA](paper-notes.md#2026-12--会议月-moca) | 组件路由以重要部件完整tokens和其余压缩tokens交互，扩到32组件；小规模路由开销仍可能更慢。 |
| 2025-12 / 2026-06 | [MeshRipple / Frontier AR](paper-notes.md#2025-12-meshripple--frontier-ar) | BFS frontier约束面增长，结合稀疏历史attention与下一root指针减少截断AR的破面。 |
| 2025-12 / 2026-06 | [WonderZoom](paper-notes.md#2026-06--会议月-wonderzoom) | 按尺度追加Gaussian surfel，在放大探索时生成新语义细节并控制跨尺度显示。 |
| 2025-12 / 2026-06 | [Photo3D / Photo3D-MV](paper-notes.md#2026-06--会议月-photo3d--photo3d-mv) | 用生成式四视图增强数据和宽松感知监督，为不同三维生成/纹理范式补真实感细节。 |
| 2025-12 / 2026-06 | [UniPart / Geom-Seg VecSet](paper-notes.md#2025-12-unipart--geom-seg-vecset) | 在整体latent中联合生成几何与部件分割，再以双坐标空间细化每个部件。 |
| 2025-12 / 2026-06 | [SceneMaker](paper-notes.md#2026-06--会议月-scenemaker) | 将单图场景生成拆成去遮挡、独立资产生成与联合位姿/尺度估计，记录开放集数据的室内性能代价。 |
| 2025-12 / 2026-06 | [AR3D-R1 / Hi-GRPO](paper-notes.md#2026-06--会议月-ar3d-r1--hi-grpo) | 系统比较三维AR奖励和策略更新，再把语义规划与细节生成拆成两级组相对训练。 |
| 2025-12 / 2026-06 | [Particulate / PAT](paper-notes.md#2026-06--会议月-particulate--pat) | 从已有静态mesh推断刚性部件、运动树和关节约束；生成mesh是上游输入应用。 |
| 2025-12 / 2026-06 | [O-Voxel / SC-VAE](paper-notes.md#2026-06--会议月-o-voxel--sc-vae) | 从原生网格和PBR属性学习16倍空间压缩稀疏latent，减少高分辨三维生成token。 |
| 2025-12 / 2026-06 | [MatLat / MatVAE](paper-notes.md#2025-12-matlat--matvae) | 以与RGB先验相容的单一PBR latent代替分开编码，并同时约束token到像素的局部对应。 |
| 2025-12 / 2026-06 | [MatSpray / Neural Merger](paper-notes.md#2025-12-matspray--neural-merger) | 从多观测图逐对象逆渲染重建可重光照材质，以受限融合统一二维材质预测。 |
| 2026-01 / 2026-06 | [Muses / Skeleton-to-SLAT Composition](paper-notes.md#2026-06--会议月-muses--skeleton-to-slat-composition) | 以骨架作为创作接口，组合已生成生物部件的三维latent，再统一风格。 |
| 2026-01 / 2026-06 | [Gen3R](paper-notes.md#2026-06--会议月-gen3r) | 把重建模型的几何token变成可生成latent，与视频外观latent共同去噪。 |
| 2026-01 / 2026-06 | [Affostruction](paper-notes.md#2026-06--会议月-affostruction) | RGBD生成补全接三维affordance与主动观测，记录GT最差初始视图和八视图时随机策略追平。 |
| 2026-01 / 2026-06 | [ELITE](paper-notes.md#2026-01-elite) | 以视频身份重建为目标，学习Mesh2Gaussian初始化，再用真实帧与单步增强视图两阶段适配，区分每图增强和每身份头像成本。 |
| 2026-01 / 2026-06 | [ShapeR / Metric Multimodal VecSet](paper-notes.md#2026-06--会议月-shaper--metric-multimodal-vecset) | 用带尺度SLAM点、相机与图像共同补全对象，提升杂乱实拍条件下的生成重建。 |
| 2026-01 / 2026-06 | [ActionMesh / Temporal 3D](paper-notes.md#2026-01-actionmesh--temporal-3d) | 先用时序三维扩散预测独立shape，再以时序AE把它们变成固定拓扑参考mesh的变形。 |
| 2026-02 / 2026-07 | [ProCAD / Clarify Before You Draw](paper-notes.md#2026-02-procad--clarify-before-you-draw) | 先确认遗漏或矛盾的尺寸，再把规范交给CAD编码器，比较澄清质量与最终几何。 |
| 2026-02 / 2026-06 | [SAGE / Simulation-in-the-Loop Scene Agent](paper-notes.md#2026-06--会议月-sage--simulation-in-the-loop-scene-agent) | 把视觉评论与Isaac稳定检查放进场景编辑循环，并量测生成数据的策略训练收益。 |
| 2026-02 / 2026-06 | [BiMotion](paper-notes.md#2026-02-bimotion) | 固定mesh顶点轨迹压成B-spline控制点再生成motion latent，可重采样帧率，但不生成任意长新语义动作。 |
| 2026-02 / 2026-06 | [TeHOR](paper-notes.md#2026-02-tehor) | 以单图重建为目标，将文本SDS、局部接触和碰撞约束用于人—物Gaussian联合优化，分开解释mesh后处理与接触端点。 |
| 2026-02 / 2026-06 | [BrepGaussian](paper-notes.md#2026-02-brepgaussian) | 用多视图监督逐对象重建带面片/边缘标签的Gaussian点，再拟合B-Rep；主结果含每对象人工修正面片。 |
| 2026-02 / 2026-07 | [CRAG / Joint Flow](paper-notes.md#2026-02-crag--joint-flow) | 以双向耦合flow同时恢复碎片位姿和补全整体形状，让生成先验与部件证据相互约束。 |
| 2026-02 / 2026-06 | [GIFSplat](paper-notes.md#2026-06--会议月-gifsplat) | 共享权重前馈修正Gaussian，用观测残差和冻结DIFIX提示迭代更新；推理无反传不等于一次网络调用。 |
| 2026-03 / 2026-06 | [RnG / KV-3D](paper-notes.md#2026-06--会议月-rng--kv-3d) | 以重建引导的因果attention把源图KV变成可重复查询的隐式几何/外观状态。 |
| 2026-03 / 2026-06 | [FACE / Face ARAE](paper-notes.md#2026-03-face--face-arae) | 把一张三角面压为主Transformer的单token，再以轻量CausalMLP逐坐标解码。 |
| 2026-03 / 2026-06 | [PixARMesh](paper-notes.md#2026-06--会议月-pixarmesh) | 把局部深度点云、像素特征和全场景上下文注入AR模型，在一条序列预测pose与原生mesh。 |
| 2026-03 / 2026-06 | [Pano3DComposer / Alignment-VGGT](paper-notes.md#2026-06--会议月-pano3dcomposer--alignment-vggt) | 全景先分对象，生成各自几何，再学习跨坐标对齐并合成背景高斯。 |
| 2026-03 / 2026-06 | [MANSION / Verified Multi-Floor Layout](paper-notes.md#2026-06--会议月-mansion--verified-multi-floor-layout) | 将多层建筑拆为语义拓扑与受约束空间生长，保留垂直核心并支持任务前置编辑。 |
| 2026-03 / 2026-06 | [MV2UV](paper-notes.md#2026-03-mv2uv) | 把生成多视图作为UV扩散的语义参考，直接补全遮挡纹理而非只做回投影。 |
| 2026-03 / 2026-06 | [SwiftTailor](paper-notes.md#2026-03-swifttailor) | VLM纸样预测接语义/缝合几何图，前馈构造衣物网格；0.02秒构造与14.78秒完整管线分别记录。 |
| 2026-03 / 2026-06 | [Points-to-3D](paper-notes.md#2026-03-points-to-3d) | 把可见点云编码为结构latent与mask，在补全缺失几何时显式使用观测区域。 |
| 2026-03 / 2026-06 | [CustomTex](paper-notes.md#2026-03-customtex) | 多参考实例mask引导UV纹理的VSD与超分梯度，保留48小时逐场景优化预算及RGB纹理能力边界。 |
| 2026-03 / 2026-06 | [TIGON](paper-notes.md#2026-06--会议月-tigon) | 让文本语义补充低信息视角图像，用双路DiT的逐层桥接联合生成三维资产。 |
| 2026-03 / 2026-06 | [TopoMesh / Topo-VAE](paper-notes.md#2026-06--会议月-topomesh--topo-vae) | 先统一网格到DMC拓扑格式，再直接监督连接、顶点和法线，补足渲染监督对锐边的欠约束。 |
| 2026-03 / 2026-06 | [NAS3R](paper-notes.md#2026-03-nas3r) | 多视图自监督恢复Gaussian、相机和深度，以预测相机NVS损失学习几何；作为生成表示与监督的邻近重建路线。 |
| 2026-03 / 2026-06 | [Extend3D](paper-notes.md#2026-06--会议月-extend3d) | 扩展物体生成器latent并耦合重叠patch，用部分几何与全图优化约束大场景。 |
| 2026-04 / 2026-06 | [HandDreamer](paper-notes.md#2026-04-handdreamer) | MANO形状初始化、同视角骨架ControlNet与渐退轮廓修正分别约束NeRF；把文字对齐、几何先验和mesh导出后的rig分开评价。 |
| 2026-04 / 2026-06 | [Image-Guided Geometric Stylization](paper-notes.md#2026-04-image-guided-geometric-stylization) | 风格LoRA引导逐面Jacobian与全局Poisson重建；部件cage先调大结构，再细化表面，并独立评价选区外位移和形变有效性。 |
| 2026-04 / 2026-06 | [HOG-Layout / Hierarchical Force Optimization](paper-notes.md#2026-06--会议月-hog-layout--hierarchical-force-optimization) | 按支撑关系分层放置物件，以布局规则检索与分轴约束力缩短优化。 |
| 2026-04 / 2026-06 | [FreeScale / Certainty-Aware View Graph](paper-notes.md#2026-06--会议月-freescale--certainty-aware-view-graph) | 从重建高斯中选择互补虚拟视角，以生成修复数据扩展NVS训练与场景重建。 |
| 2026-04 / — | [ArtiCAD](paper-notes.md#2026-04--首次预印本-articad) | 先设计连接坐标再分别生成FreeCAD零件，局部回滚和经验检索支持可编辑树形装配；运动主要由judge看关键帧评价。 |
| 2026-04 / 2026-06 | [LaviGen / Dual-Guidance Self-Rollout](paper-notes.md#2026-04-lavigen--dual-guidance-self-rollout) | 把逐物件布局写成累积三维占据状态，用整体与逐步教师共同纠正自回归误差。 |
| 2026-04 / 2026-12 | [Dream-Cubed](paper-notes.md#2026-12--会议月-dream-cubed) | 直接在Minecraft离散方块上生成/保留硬约束；渲染偏好与可玩/内部结构分别评价。 |
| 2026-05 / 2026-07 | [CADFit / Residual Program Fitting](paper-notes.md#2026-07--会议月-cadfit--residual-program-fitting) | 用几何候选、CAD内核验证和残差布尔优化，把已有mesh转为可编辑构造程序。 |
| 2026-05 / 2026-07 | [PhysForge / KineVoxel Injection](paper-notes.md#2026-05-physforge--kinevoxel-injection) | 把部件物理蓝图与连续关节参数分开预测，并在生成latent内联合实现。 |
| 2026-05 / 2026-06 | [GaussianZoom / Geometry+Semantic LoD](paper-notes.md#2026-06--会议月-gaussianzoom--geometrysemantic-lod) | 从已知多视低清观测重建，再沿尺度添加可跨视角保持的生成细节。 |
| 2026-05 / 2026-07 | [SphericalDreamer / Panorama Fusion](paper-notes.md#2026-05-sphericaldreamer--panorama-fusion) | 将多层全景生成的点云拼成相连空间，以图像补全和深度调和融合支持多位置全向浏览。 |
| — / 2026-06 | [ViLearn / Visibility Learning](paper-notes.md#2026-06--会议月-vilearn--visibility-learning) | 训练时区分可见与隐藏shape token，用共享/不同位置编码改善图像对齐的收敛效率。 |
| — / 2026-06 | [Thoughtful3D](paper-notes.md#2026-06--会议月-thoughtful3d) | 外部MLLM把语义逐步加入SDS，并以多视反思、候选投票和中间特征对齐修正生成。 |
| — / 2026-06 | [OMGTex](paper-notes.md#2026-06--会议月-omgtex) | 单脸图直接生成规范UV，再以纹理landmark能量修正；推理免输入geometry不等训练数据免几何。 |
| — / 2026-06 | [Nestwork](paper-notes.md#2026-06--发表-nestwork) | 在房屋—房间—家具异构图潜空间共同生成整屋布局，并区分可视化修整与未经修整的评测。 |
| — / 2026-06 | [Semantic Bias Mitigation](paper-notes.md#2026-06--会议月-semantic-bias-mitigation) | 以三维质量评估器的词梯度引导提示扩展，再筛选合成text-3D对微调生成器。 |
| — / 2026-06 | [MeshFlow / MeshVAE](paper-notes.md#2026-06--会议月-meshflow--meshvae) | 将顶点、法线和邻接嵌入压到连续latent，以flow并行生成艺术家风格三角网格。 |
| — / 2026-06 | [C3G](paper-notes.md#2026-06--发表-c3g) | 邻近的前馈重建与语义提升研究：固定2048个Gaussian查询聚合多视角场景，测试时优化后的Gaussian数另计。 |
| — / 2026-06 | [FISHuman](paper-notes.md#2026-06--会议月-fishuman) | RGB/normal双流视频先验配合视角形变和共享UV，最终导出正面视角mesh；完整生成约7分10秒。 |
| — / 2026-06 | [Circular-DPO](paper-notes.md#2026-06--会议月-circular-dpo) | 把末阶段偏好改进重新编码成前阶段训练对，跨越离散结构造成的梯度中断。 |
| — / 2026-06 | [GenNOCS/GenOmni](paper-notes.md#2026-06--会议月-gennocsgenomni) | 以深度约束批量生成朝向一致资产，再分别评测姿态估计与仿真/真实抓取，保留人工筛选与未成功类别。 |
| 2026-06 / 2026-06 | [MeshWeaver](paper-notes.md#2026-06-meshweaver) | 以表面稀疏体素作顶点嵌入、局部预测条件和生成支架，逐顶点编织mesh。 |
| 2026-06 / 2026-10 | [IterCAD (Hu et al.)](paper-notes.md#2026-06-itercad-hu-et-al) | 工程图/编辑的原生CAD闭环，用有效率和包含失败的CD-TR衡量；与同名program-repair预印本区分。 |
| 2026-06 / — | [Instruct-Particulate](paper-notes.md#2026-06--首次预印本-instruct-particulate) | 以明确部件描述、运动树和可选点prompt消除标注粒度歧义，让异质弱监督支持关节资产生成。 |
| 2026-06 / 2026-12 | [Mesh BDF](paper-notes.md#2026-12--会议月-mesh-bdf) | 把三角面重心最大权重场作为拓扑信号，复用TRELLIS.2形状/材质先验；主几何评价以生成稠密mesh为参照。 |
| — / 2026-07 | [XSpecMesh / Multi-head SD](paper-notes.md#2026-07--会期-xspecmesh--multi-head-sd) | 以条件cross-attention多头提出后续mesh token，再经骨干阈值验证减少串行解码。 |
| — / 2026-07 | [FutureCAD / BRepGround](paper-notes.md#2026-07--会期-futurecad--brepground) | 将自然语言操作数查询落到当前B-Rep边/面，连接程序生成与高级CAD操作。 |
| — / 2026-07 | [TextMesh4D / JDF](paper-notes.md#2026-07--会期-textmesh4d--jdf) | 把动态显式mesh表示为逐面Jacobian场，经视频先验优化局部形变和全局运动。 |
| — / 2026-07 | [TIMI / ISG+SGU](paper-notes.md#2026-07--会期-timi--isgsgu) | 在冻结图生三维模型中，用实例mask对应的attention约束和稳定梯度更新改善多实例分离。 |
| — / 2026-07 | [SceneSmith / Designer-Critic-Orchestrator](paper-notes.md#2026-07--会期-scenesmith--designer-critic-orchestrator) | 分层合成高密度场景，并将物理后处理、资产路由与人类偏好独立评价。 |
| — / 2026-07 | [SPADA / Test-Driven CAD Assembly](paper-notes.md#2026-07--会期-spada--test-driven-cad-assembly) | 围绕可编辑多文件CAD工作区，以规范、编译观察与确定性测试反复修复。 |
| — / 2026-07 | [SAMT / Face-Specialized Mesh+Texture](paper-notes.md#2026-07--会期-samt--face-specialized-meshtexture) | 先以脸域三维先验生成显式头部mesh，再用六视人脸先验完成纹理。 |
| — / 2026-07 | [HiCAD / CMTA+SARL](paper-notes.md#2026-07--会期-hicad--cmtasarl) | 用草图和完整/部分说明的四任务联合训练，再以执行后的体积与面邻接图奖励优化。 |
| — / 2026-07 | [DoSs / Superquadric Diffusion](paper-notes.md#2026-07--会期-doss--superquadric-diffusion) | 直接在显式超二次曲面参数集上扩散，以紧凑几何基元提供部件编辑与参数约束。 |
| — / 2026-07 | [ZoneMaestro / Zone-Graph+Z-GRPO](paper-notes.md#2026-07--会期-zonemaestro--zone-graphz-grpo) | 用功能区图连接局部物件、区域关系与不规则房间边界，再交替训练语义和几何。 |
| — / 2026-07 | [LabBuilder / LabForge+LabGen](paper-notes.md#2026-07--发表-labbuilder--labforgelabgen) | 以实验流程约束布局，再分别检查资产、导航与模型内安全条件。 |
| — / 2026-07 | [HIVE-3D / Hierarchical Voxel SR](paper-notes.md#2026-07--会期-hive-3d--hierarchical-voxel-sr) | 从整体粗场景递归细化局部实例，以体素条件和配准保留跨尺度结构。 |
| — / 2026-07 | [GIFT / Geometric Feedback Tuning](paper-notes.md#2026-07--会期-gift--geometric-feedback-tuning) | 将CAD几何验证的成功与近错采样转为离线SFT数据，减少部署时采样依赖。 |
| — / 2026-07 | [CG-MLLM / TokenAR+BlockAR](paper-notes.md#2026-07--会期-cg-mllm--tokenarblockar) | 联合文本顺序建模和三维latent块生成，把物体理解与几何合成接入双Transformer框架。 |
| — / 2026-07 | [A3PL / GCO](paper-notes.md#2026-07--发表-a3pl--gco) | 给CAD自回归参数token加入可微三维点监督，并用语法规则补齐结构token。 |
| — / 2026-07 | [3D MeanFlow / PointPlug](paper-notes.md#2026-07--会期-3d-meanflow--pointplug) | 将平均速度输运用于点集一步补全/生成，并单独量测接入检测器后的收益。 |
| 2026-07 / 2026-07 | [Nexus](paper-notes.md#2026-07--期刊出版月-nexus) | 顶点八叉树flow与拓扑latent分开生成，先恢复边再验证三环候选面；使用9bit坐标并保留面定向后处理。 |
| 2026-07 / — | [Meshy T2](paper-notes.md#2026-07--首次预印本-meshy-t2) | 连续顶点latent联合边与有向face，双flow图生网格；面数是由顶点预算间接控制，不是任意拓扑的严格公式。 |
| 2026-08 / — | [RA-CAD](paper-notes.md#2026-08--首次预印本-ra-cad) | 把生成、执行后批评与改写联合做轨迹GRPO，不把独立critic模型或单步纠错与之混同。 |
| 2026-08 / — | [IterCAD (Wu et al.)](paper-notes.md#2026-08--首次预印本-itercad-wu-et-al) | 正交工程图生成中的REVISE/STOP自修订，保留与Hu等EMNLP方法不同的训练数据、状态和反馈定义。 |
| 2026-09 / — | [CADWorld](paper-notes.md#2026-09--首次预印本-cadworld) | 以保存的原生FreeCAD结构/尺寸/下游产物验收GUI建模，补充只看render或代码可执行的CAD评估。 |
| 2026-09 / 2026-12 | [DirectUV](paper-notes.md#2026-09-directuv) | 把UV到三维表面的坐标用于DiT多层RoPE；以软条件重生成UV，分别检查接缝、遮挡区域和去噪阶段成本。 |
| 2026-10 / — | [SightCAD](paper-notes.md#2026-10--首次预印本-sightcad) | 按最终可执行CAD质量选择视图，先看全候选图再筛给生成器；不是只采集K张图的在线主动相机。 |
| 2026-10 / 2026-12 | [StructParts](paper-notes.md#2026-12--会议月-structparts) | 把完整形状先验改读为局部/全局双坐标部件，保留GT布局与预测scaffold两种评价。 |
| 2026-10 / 2026-12 | [HilbertGen-3D](paper-notes.md#2026-12--会议月-hilbertgen-3d) | 以多尺度Hilbert质量序列和广义分形维数作为点云扩散条件，推理用训练bank或条件VAE而非测试GT。 |
| 2026-10 / — | [BrickWright](paper-notes.md#2026-10--首次预印本-brickwright) | 固定砖块库的连接API与独立碰撞/悬空验证闭环，将100%几何有效与真实稳定可搭建区分。 |
| 2026-11 / — | [Parametric CAD Bench v3](paper-notes.md#2026-11--首次预印本-parametric-cad-bench-v3) | 100任务评估FreeCAD原生几何与设计规格，连续奖励、可执行、完美任务率和编辑继承分别定义。 |
| 2026-11 / 2026-12 | [Split-and-scale](paper-notes.md#2026-11-split-and-scale) | 同一tokenizer分别处理归一化子区域，在可训练显存下提高表示容量；生成另需占据模型与分块自回归。 |
| 2026-11 / — | [CADMAGEDDON](paper-notes.md#2026-11--首次预印本-cadmageddon) | 让VLM选择目标mesh上已拟合命名实体，几何工具提供精确数值，保留单件/干净mesh与多次尝试边界。 |
| 2026-11 / — | [Spe3DUp / Faithful Trajectory Distillation](paper-notes.md#2026-11--首次预印本-spe3dup--faithful-trajectory-distillation) | 分别蒸馏粗形与细化的条件轨迹，并加速解码和网格简化以避免瓶颈转移。 |
| 2026-11 / — | [TOPFlow](paper-notes.md#2026-11--首次预印本-topflow) | 学255种非空子占据的归一后验，再由精确局部均值驱动连续flow；温度控制不等全局拓扑保证。 |
| 2026-11 / — | [Rattan](paper-notes.md#2026-11--首次预印本-rattan) | 以八叉树展开和边插入两种离散增长flow直接生mesh，跨深度生长提高细节，但已插错边不能撤回。 |
| 2026-11 / — | [Workflow-CAD](paper-notes.md#2026-11--首次预印本-workflow-cad) | 从工程feature/assembly结构抽取可校验workflow，原生CAD闭环与机械运动评估相连；单次原子计划与闭环差异明示。 |
| — / 2026-12 | [SILSA](paper-notes.md#2026-12--会期-silsa) | 384个重叠轴切片latent结合共享三维anchor，拓扑监督降低平均Betti误差；切片匹配不构成全形状拓扑保证。 |
| 2026-12 / — | [Wayfarer / Consistency-driven Expansion](paper-notes.md#2026-12--首次预印本-wayfarer--consistency-driven-expansion) | 以累积3DGS为条件逐全景扩展，结合局部修复、历史自由空间约束和检查驱动步长保留已有场景。 |
| 2026-12 / — | [TopoRefine / Vertex Correction](paper-notes.md#2026-12--首次预印本-toporefine--vertex-correction) | 先修正局部顶点数量和坐标，再预测连接，把生成网格的几何错误与拓扑恢复联合处理。 |
| 2026-12 / — | [SARe++](paper-notes.md#2026-12--首次预印本-sare) | 碎片query对齐几何/纹理，并用完整装配奖励作forward-process后训练；合成纹理与原生扫描证据分列。 |
| 2026-12 / — | [DuetCrafter / Hybrid Agentic Modeling](paper-notes.md#2026-12--首次预印本-duetcrafter--hybrid-agentic-modeling) | 用整体到部件的多视图计划、接触对齐和ARAP工具，让代理协调自由形面与程序几何建模。 |
| 2026-12 / — | [ContiStyle3D / Bilinear Latent Surface](paper-notes.md#2026-12--首次预印本-contistyle3d--bilinear-latent-surface) | 在共享稀疏支撑上分别拟合纹理与调色端点，以带交互项的双线性latent曲面连续控制风格强度。 |
| 2026-12 / — | [BLIP-3D / Unified Conditioning](paper-notes.md#2026-12-blip-3d--unified-conditioning) | 用共享条件接口和分阶段三维latent生成统一文本、单图、多图与PBR纹理任务，并给出去泄漏参考资产评测。 |

## 从图像监督到结构化三维状态

在ICCV2025方法中，[DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)把共享Gaussian渲染器放入每个RGB去噪步，[MS3D / Multi-scale Latents](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)则从有位姿RGB/法线逐层重建连续SDF。前者在去噪器预测中引入共同可渲染状态，后者细化占据区域并注入对应尺度的图像特征。固定输入图像、相机假设、生成视图前端与隐藏面评价，可比较几何先验进入流程的位置；图像指标、GT视图消融和重建阶段计时各保留其输入条件。

[TRELLIS / SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)以稀疏空间结构和局部几何/外观latent连接专用输出decoder，[Hi3DGen / Normal Bridging](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html)以法线为中间域并用解码法线约束latent几何。连同MS3D，可以分开检验图像特征质量、中间法线质量、表示容量和最终表面恢复，将渲染外观、几何表面和全部上游预测成本分别测量。

2026研究中，[FullPart](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html)给每个部件分配几何容量，以显式空间编码传递全局布局；[HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101)将空间质量序列和全局描述注入点云去噪器，并分开训练bank与条件VAE。部件布局、质量统计和图像观测具有不同信息预算，分别设计扰动、覆盖和控制实验，并保留参考split。

[Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)直接生成类别block，用固定用户block和重叠窗口控制世界扩展。渲染分布、内部结构、block交互及扩展时延共同说明这种表示的用途。发展路线梳理三维状态的表达能力，配对协议进一步定位收益来自表示、监督还是条件前端。

## 分布蒸馏与更新响应的发展

[ProlificDreamer / VSD](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html)在2023年以相机条件LoRA估计当前渲染分布、预训练模型提供目标，把可微三维渲染连到分布级score目标。其NeRF/几何/纹理的VSD/SDS/VSD阶段选择，提供score估计、渲染分辨率、噪声时间与几何精化分别比较的基础。

[L²-VSD / Linearized Lookahead](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)在2025年进一步分析LoRA如何跟随变化的3D状态，以一阶lookahead响应处理完整lookahead中观察到的高阶不稳。配对记录score拟合和3D输出质量、有效CFG系数、提示/相机与全部优化预算；teacher图像FID与表面/隐藏视角分别解释，最后层近似同时测floaters及预算。

## 统一状态与增量世界的2026进展

[UniLat3D / Geometry-Appearance UniLat](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)将补零空间特征压成几何/外观联合latent，单flow之后以占据指导稀疏解码。正式Findings版区分普通attention与FlashAttention-3计时，mesh解码还受分辨率与后处理成本影响。固定容量、输入特征和decoder设置后比较联合/分离表示。

[Wayfarer / Consistency-driven Expansion](https://arxiv.org/abs/2612.04915v1)在2026年12月以累积Gaussian世界同时作为生成条件与检查参照，保留观察、自由空间、局部修复和步长分别控制扩展。配对比较历史保持、新区域外观和覆盖；同相机与各方法路径上的同距离评估分开，人评维度判断与参与者分计，重复修复和优化调用并入成本。

## 2026年12月的生成精化与逆向装配

[TopoRefine / Vertex Correction](https://arxiv.org/abs/2612.05606v1)将局部顶点数量、坐标修正和连接重建拆开，参考顶点/数量监督把生成输出精化连接到可测的几何与边恢复。联合Euler差、参考T-F1、非流形边和mesh数量一致性，并明确输入占据候选域所能覆盖的缺失结构。

[SARe++](https://arxiv.org/abs/2612.05199v1)以生成query位置恢复给定碎片刚体位姿，query对齐外观和装配奖励后训练提供对应、条件与反馈设计的比较。逆向任务保留已知碎片集合；新资产几何合成另设任务，先区分几何、同分支零纹理、随机/对齐纹理，再比较与奖励后训练的组合。

## 接触装配与载体相关外观控制

[DuetCrafter / Hybrid Agentic Modeling](https://arxiv.org/abs/2612.06105v1)以整物体/部件视图连接接触对齐与ARAP，带类型的关系树支持可编辑装配。固定推理骨干和额外布局提示后，将单部件学生采样、图像生成、mesh生成及装配总成本分别比较；接触修正与轮廓保持有不同消融端点。

[ContiStyle3D / Bilinear Latent Surface](https://arxiv.org/abs/2612.05511v1)分别相对原载体/纹理载体拟合调色后连接双线性面。四角恢复是拟合端点恒等式，严格内部目标达成、跨轴漂移和多视图形状保持检验连续编辑；120生成三元组/480端点与10量化三元组/1内容分开。匹配评测集合、实现和评估器设置后再比较跨方法排序。

## 占据后验与结构增长

[TOPFlow](https://arxiv.org/abs/2611.37005)学习完整子占据分布，以有限后验均值驱动连续细化；数量/粗分配/细布局温度变换同一后验的条件因子。开发/独立报告协议区分低温泛化与联合调参的小幅优势，顶点DCD和连接后mesh质量分别验收。

[Rattan](https://arxiv.org/abs/2611.36991)学习CTMC展开/插边速率，在八叉树跨深度分配事件后以稀疏边插入连顶点。对照完整模式不确定度与事件强度，固定顶点再检验连接。DenseMesh222库存因BPT27例失败而在Table1共同195例比较；成功率、条件质量和实际归一化分列，顶点时延、训练收敛更新数与全链成本分别记录，再进行跨方法比较。

## 工程动作与条件轨迹压缩

[Workflow-CAD](https://arxiv.org/abs/2611.38444)将语义reference、共享坐标、预检与事务恢复封装为原生CAD动作。在同闭环下检验组件，再区分一次性Atomic基线的动作粒度、观察和恢复变化。采样运动/穿插刻画有限机制行为，构造覆盖与部署泛化分别评价。

[Spe3DUp / Faithful Trajectory Distillation](https://arxiv.org/abs/2611.34141v1)在相同图像/粗几何条件下压缩teacher guidance和区间轨迹。固定teacher粗形隔离refiner与上游误差；采样、解码查询和并行QEM揭示瓶颈迁移。全链比较匹配处理方式与硬件，同时保留训练GPUh、目标面数、几何端点与时延。

## 目标mesh恢复与原生生成评估

[CADMAGEDDON](https://arxiv.org/abs/2611.22563)把完整目标mesh上的测量实体转成可编辑CAD构造，逆向设置说明生成前已观察到什么。GT最佳预算曲线给选择上界，实际交付按输入mesh残差选；固定模态、子集、attempt和选择器后再解释恢复排名/成本。

[Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659)直接研究文本/图纸原生CAD生成与两阶段编辑评估。几何/规格门控与跨轴/跨交付harmonic mean暴露不同失败表面；均值奖励、完美任务率、正分与最终异常分别计量。任务样本区间配固定日期/版本，参数历史继承另做检验。

## 连接反馈与观测预算

[BrickWright](https://arxiv.org/abs/2610.31651)以typed connector和相对摆位组合新构建，碰撞/悬空检查、自测和渲染反馈支撑修订。有限提示集最终有效率配验证次数、视觉质量和成本一起报告；几何支撑及离散关节姿态与静力稳定、连续运动和真实装配序列分别设置端点。

[SightCAD](https://arxiv.org/abs/2610.11954)从已获取并编码的36张标定候选图中选择generator输入，固定generator的选择收益与共同适配收益分列；K同时配采集和编码预算。部分观测条件下推断隐藏几何，比较真实/合成CAD结果时固定raw/canon像素、GT相机假设和外部尺度归一化。

## 原生交付检查与修复状态

[CADWorld](https://arxiv.org/abs/2609.16251)检查GUI交互后保留的FreeCAD构建历史、几何与下游输出。固定任务检查/接口权限，modelstep与动作数分开，all-run和success-only效率同时报告；原生特征要求表达流程连续性，最终几何等价仍可有不同构建过程。

[IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020)从原图和自身历史学习修订/停止，可执行语义扰动提供局部监督，轨迹优化协调生成、修复和终止。同backbone阶段/turn消融配观察状态与effectivecode回溯比较；几何、执行、决策校准和时延各自固定协议。

## 学习批评与连接契约

[RA-CAD](https://arxiv.org/abs/2608.05714)把执行后批评当policy动作，以终局几何/序列奖励联合训练critique和code token。冻结模块消融区分执行有效与几何作用；去critique配固定turn预算，Repeat基线保留首个可执行选择，批评准确率与终局reward分别评价。

[ArtiCAD](https://arxiv.org/abs/2604.10992)以局部frame/关节树把连接规划前置于几何，局部connector实现和确定性装配支持保留正确部件的回滚。经验检索固定任务顺序/初始库/快照；编译、关键帧judge、静态几何、joint类型、连续碰撞和载荷有效性分别设端点。

## 可动结构恢复与监督粒度

[Instruct-Particulate](https://arxiv.org/abs/2606.14699v1)用显式kinematic条件对齐异质part标注。扩展数据时分别计partcaption、部分kinematic标签与完整joint监督；学习模块在给定mesh恢复分部/关节，image模式的几何由外部生成器提供。固定GT/VLM条件与上游成本，再分别比较分部、轴、上限姿态和连续运动端点。

## 逐步反馈与原语语言接口

[Seek-CAD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html)用SSR/CapType与逐步渲染显式检查构建历史；固定检索/反馈设置，同时看编译覆盖和成功子集几何，更多修订可使两者相反变化。

[CAD-Tokenizer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html)通过VQ/adapter和FSA把primitive表示接入LLM。语法、solid与编辑意图分别评价；同源CAD跨任务合并配家族划分，分布指标配复制原对象对照。

## 几何材质先验与物理部署

[Seed3D 2.0](https://arxiv.org/abs/2605.13862v1)将全局几何与细节细化分开，并以语义条件联合PBR通道。shape-only与textured偏好分开、prompt/人数/投票数分别计量。part补全增加几何，可动模块结合几何/语义/生成运动先验；导出和定性仿真展示接口，物理参数与下游任务成功另做实测。

## 带纹理三维变形中的对应关系

[Interp3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)将语义patch、SLAT结构KV与纹理token对应贯通。分难度、端点保持与沿路平滑共同评估，hard子集FID排序与平均值不同；版本特定的assignment印刷表达与人评聚合需配实际实现/协议核对。

## 分离顶点、拓扑与分部容量

[LATO.2](https://arxiv.org/abs/2607.10623v2)将连续顶点精度与连接分布分开；offset改善几何时occupancy F1可保持。每part独占latent容量后由T-Flow连接，比较时计全part采样和all-pairs decode成本，同时报请求/实际顶点数、顶点来源与逐表测试协议。

## 对象细节与选择式部件生成

[Hi3D 3.0 (Twinkle3D)](https://arxiv.org/abs/2610.11685v2)分开轮廓、估计法线/OCR与含平局偏好。[SAM3D-Part](https://arxiv.org/abs/2609.15639v1)以mesh anchors、dense XYZ和patch融合实现指定part生成；比较时保留oracle选件、学习轴一致性与全链预算。

## 2022–2023：SDS与表示细化

- 2022-09-29 · [DreamFusion: Text-to-3D using 2D Diffusion](https://arxiv.org/abs/2209.14988) · ICLR 2023 · SDS将冻结Imagen的噪声残差经renderer反传至NeRF；density/albedo、随机光照与textureless视图共同约束形状。
- 2022-11-18 · [Magic3D: High-Resolution Text-to-3D Content Creation](https://arxiv.org/abs/2211.10440) · CVPR 2023 · 低分辨率eDiff-I监督hash-grid coarse field，再以LDM细化可变形tetrahedral SDF提取的mesh；latent encoder梯度进入高分辨率renderer。

## 2026-02：原生编辑与共享场景状态

- 2026-02-21 · [SceneTok: A Compressed, Diffusable Token Space for 3D Scenes](https://arxiv.org/abs/2602.18882) · 作者项目注明CVPR2026录用 · SceneTok把多视图压缩为共享场景token，再由带射线条件的rectified-flow渲染器解码；SceneGen冻结该编码/解码器，以图像和anchor位姿生成新的场景token。
- 2026-02-25 · [Easy3E: Feed-Forward 3D Asset Editing via Rectified Voxel Flow](https://arxiv.org/abs/2602.21499) · 作者项目注明CVPR2026录用 · Voxel FlowEdit在TRELLIS稀疏体素中以目标减源速度编辑结构；轮廓梯度与轨迹残差共同校正，SLAT repainting保留源区域，法线引导的多视图模块细化纹理。

## 2025–2026: 局部控制与三维偏好

- 2025-06-11 · [DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html) · ICLR 2026 · RewardCS将mesh与文本融合，以标量分数回归加负CS散度分离优/劣分布；DreamCS用DMTet和mesh适配接入几何reward，并以SDS−α(t)reward优化已有三维生成器。
- 2025-10-03 · [Towards Scalable and Consistent 3D Editing](https://proceedings.mlr.press/v306/xia26h.html) · ICML 2026 · 冻结TRELLIS，在各层加入两个source cross-attention分支：t≈0的空图像条件提取结构特征，t≈1的目标图像条件提取语义转移特征，由时间MLP门控融合后生成编辑资产。

## 2026-02: 关节图条件的可动画生成

- 2026-02-10 · [Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html) · ICLR2026 · 将画布点击的二维关节点、连边E与文本转成三维骨架，再以骨架条件的多视图生成与mesh重建得到带纹理资产，最后调用外部Blender自动蒙皮。Sk-VAE用GCN/TransformerConv编码关节图并重建XYZ；Sk-DiT在邻接图上去噪，拼接二维坐标条件并对CLIP文本做cross-attention。输入E同时给定目标骨架的连接关系。

## 2026-04: 曲线生成与对比经验

- 2026-04-09 · [3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience](https://arxiv.org/abs/2604.08042) · CVPR 2026 (author-confirmed acceptance) · 冻结LLM以文本或参考图生成三次Bézier曲线，每条含4个三维控制点。多视图CLIP为候选排序，LLM把好/差配对转成几何和格式经验，以Add/Delete/Modify/Keep编辑外部经验库，再将经验放入生成上下文。方法使用少量正确格式示例，CKE的GT=False表示比较反馈阶段使用生成结果与CLIP。

## 2026-01-21: ScenDi

- [ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://arxiv.org/abs/2601.15221) · CVPR 2026 · 先用metric单目深度、相机位姿和跨视图过滤构建RGB体素，再以occupancy/feature双分支VQ-VAE输出每占据体素的3D Gaussian。三维latent diffusion从噪声生成场景，可输入3D框、道路语义volume或文本。渲染的粗RGB作为视频扩散条件，补充高频外观和体积范围外的远景；粗3D资产与细化视频是两个输出层。

## 2026-08-03: Hunyuan3D-Buffalo 1.0

- [Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing](https://arxiv.org/abs/2608.02711) · arXiv 2026 · Hunyuan3D-VLM把几何XYZ/normal与RGB语义经VecSet、Q-Former压成512个3D token；MLP connector把VLM hidden states送入由Hunyuan3D-2.1初始化的DiT。文本生成采用flow matching；编辑及语义part提取再把源对象表示与noisy latent拼接到self-attention。三维理解、原生几何生成和source-conditioned编辑共享接口，最终继续预训练分成三个任务分支。

## 2025-11-24: LumiTex

- [LumiTex: Towards High-Fidelity PBR Texture Generation with Illumination Context](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html) · ICLR 2026 · 输入mesh和参考图，以VAE/DINOv2图像特征、normal/XYZ几何token和material embedding融合条件；multi-view DiT连接各视图latent。先训练shaded illumination分支，再冻结它，以共享shaded keys/values分别引导albedo与metallic–roughness分支。geometry-guided LVSM从稀疏材质视图合成补充视图，反投影、角度加权和UV烘焙输出带PBR材质资产。

## 2026-05-14: Sat3DGen

- [Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image](https://arxiv.org/abs/2605.14984) · ICLR 2026 · 单张卫星图经冻结DINO-v3与decoder生成tri-plane NeRF，密度/颜色MLP支持街景渲染、Marching Cubes网格与DSM导出，天空另用球面特征。16×16×1024网格四边零填充2格后成为20×20×1024，再上采样16倍为320×320×32×3 tri-plane。相对深度的逐图scale/shift对齐、带epsilon松弛的向上密度正则及全景/透视联合训练约束三维场。

## 2025-10-15: FlashWorld

- [FlashWorld: High-quality 3D Scene Generation within Seconds](https://arxiv.org/abs/2510.13678) · ICLR 2026 · 以WAN2.2-5B-IT2V初始化双模式DiT：MV模式预测多视latent，3D模式从1024通道辅助特征解码depth/quaternion/scale/opacity/SH，再以camera ray生成pixel-aligned Gaussians。3D去噪循环中渲染并重新编码当前Gaussian状态。DMD2以冻结MV real-score教师和动态fake-score网络蒸馏四步3D学生，另用权重0.1的cross-mode consistency连接共享DiT的MV学生，抑制漂浮/重复的局部失稳。

## 2026-07-06: PixWorld

- [PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space](https://arxiv.org/abs/2607.05373) · arXiv 2026 · 将给定位姿的视图分为clean/noisy两组，以pixel-space flow matching监督Gaussian渲染图。两流各自拥有QKV/MLP/adaLN投影，在合并token上计算joint attention，共享文本cross-attention与时间embedding。预测深度后反投影pixel-aligned Gaussian中心，并预测其余属性。至少1个clean view作条件；全部clean时退化为重建。冻结π³的多视特征余弦匹配为geometry perception loss，参考分支stop-gradient，渲染分支反传。

## 2025-09-23: Lyra

- [Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation](https://arxiv.org/abs/2509.19296) · ICLR 2026 · 冻结GEN3C视频生成器与RGB decoder，只训练3DGS decoder，把生成多视图的RGB作为渲染监督；latent与Plücker ray embedding分别patchify后相加。两个重建block各含1层Transformer＋7层Mamba2，隐宽512，预测位置、尺度、四元数、opacity与RGB共14通道。ViPE伪深度提供尺度不变几何约束，opacity正则与剪枝保留最高20%的Gaussian。原始正文：[作者v1 HTML](https://arxiv.org/html/2509.19296v1)。

## 2026-10-29: LucidLyra

- [LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation](https://arxiv.org/abs/2610.40495) · arXiv 2026 · 冻结视频模型生成多视latent，以RGB、RADSeg语义与SAM/SAM2实例共同蒸馏Gaussian decoder。输入图C-RADIOv3特征注入共享trunk；重建与理解分支各用7层Mamba2＋1层Transformer。每Gaussian含128维语义、12维对象、4维部件特征；共享首帧mask沿轨迹传播，跨帧track pooling形成语义质心。直接Gaussian语义损失与渲染特征损失配合，HDBSCAN在预测语义类内聚类。

## 2026-01-23: BrepARG

- [AutoRegressive Generation with B-rep Holistic Token Sequence Representation](https://arxiv.org/abs/2601.16771) · CVPR 2026 · 以统一VQ-VAE把face的32×32 UV采样点和edge的32点广播网格编码为各4个geometry token；bbox六坐标独立均匀量化为6个position token，face index token表达edge两侧face邻接。face block为6＋4＋1 token，edge block为2＋6＋4 token。先列全部face再列edge，以START/SEP/END分隔；最高度face起始、优先低度邻居的DFS与MAX-IDX-A edge排序收紧拓扑关联。随机face index循环偏移增加重编号变化。

## 2026-08-17: HiFi-BRep

- [HiFi-BRep: High-Fidelity Latent Representation for Robust B-Rep Generation](https://arxiv.org/abs/2608.16485) · CVPR 2026 · 以Bezier face/edge参数与edge-face邻接矩阵共同表示B-rep。face/edge双流在Topo-Mask下仅对邻接元素做cross-attention，再由48个learnable queries池化固定长度latent。decoder先预测face/edge数量形成hard padding mask，再并行预测几何与邻接；row-wise softmax对两个关联face分配等质量target，推理每edge选top-2。先训练VAE，再在latent上训练DiT，最后单次VAE解码；“单阶段”指几何/拓扑decoder。

## 2026-04-24: BrickNet

- [BrickNet: Graph-Backed Generative Brick Assembly](https://arxiv.org/abs/2604.22984) · CVPR 2026 · 将LDraw部件标注为stud、hinge、axle、ball、fixed五类connector，边以连接位置、flip、旋转/slide参数确定局部SE(3)。图采spanning tree，每步增加part并连接到已有结构，执行build program恢复全局6DoF pose。旋转量化到1度，slide到1 LDU；1 LDU约0.4 mm。图连接参数减少直接累积绝对pose时的数值压力，碰撞约束另检。

## 2026-04-23: Sculpt4D

- [Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers](https://arxiv.org/html/2604.21592v1) · CVPR 2026 (author-reported) · 从Hunyuan3D 2.1的vector-set VAE与3D DiT扩展到视频条件4D mesh。训练点采样先保存rest mesh的face索引/barycentric坐标，再传播到共享拓扑的原始动态mesh并投影到逐帧watertight表面；首帧FPS query索引跨帧复用。VAE重参数化共享epsilon，使latent变化来自各帧mu/sigma。每个4D block依次做空间self-attention、图像cross-attention与temporal attention；首帧是全局anchor，其余frame pair按时间距离使用stride schedule[1,1,2,4,8,16]，仅允许u mod s＝v mod s的block连接，保持v＝u对应。稀疏化对象是连接，token序列完整保留。

## 2026-05-28: NeuROK

- [NeuROK: Generative 4D Neural Object Kinematics](https://arxiv.org/html/2605.30347v1) · CVPR 2026 (author-reported) · 给定静态mesh与作用力/初速度等条件，学习对象实例特定的kinematic state space，再在latent空间解Euler–Lagrange动力学。conditional VAE联合训练prior encoder、deformation posterior encoder和decoder，以deformation L2 reconstruction＋KL学习可行形变分布，lambda0.01。prior均值由K个token预测，covariance为单位阵；decoder以query点与latent attention预测形变，再用近邻形变驱动mesh。Active Subspace按输出形变范数的敏感方向降维。动力学使用decoder Jacobian形成G＝JᵀJ的pullback metric，并保留Christoffel速度项与势能梯度。

## 2026-04-06: 3D-Fixer

- [3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image](https://arxiv.org/abs/2604.04406) · CVPR 2026 · 以单图几何估计和instance mask提取场景坐标中的fragmented point clouds，分别在原位置补全对象。TRELLIS的生成先验接dual-branch conditioning：trainable场景分支融合部分几何、depth-ratio embedding及MoGe全局特征；GAFP把图像特征投到voxel以约束外观。Coarse阶段以可见AABB最大边4倍的立方体估计完整边界，Fine阶段在预测边界内生成细几何，第三个texturer补纹理。ORFA用同noise level/同noised latent的clean-view frozen teacher，对occluded-input student各层特征施加similarity alignment。

## 2026-03-18: Omni-3DEdit

- [Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass](https://arxiv.org/abs/2603.17841) · CVPR 2026 · 面向source multi-view images与编辑instruction，先用VGGT估相对camera poses、Qwen-Image编辑一个reference view，再由SEVA改造的OmniNet生成edited views。source、reference、noisy target latents沿sequence拼接，角色indicator分别-1/1/0，camera转Plücker embedding。geometry LoRA编码source几何上下文，guidance LoRA编码reference的编辑信号，在shared multi-view attention交换信息；只对target latents计算重建目标。AnySplat可把edited views转成3DGS，multi-view生成与下游3D重建分别评价。

## 2026 · 会议年: TouchDream

- [TouchDream: 3D Object Completion through Imagined Touch](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf) · CVPR 2026 · TouchDream从局部点云出发，先用SymmCompletion的预训练LSTNet生成粗完整形状；沿该形状周围的球面采样50个候选方向，以射线与凸包交点形成有效触摸位姿。训练时把GT网格渲染的触觉图像编码为一维latent，解码为含25个顶点、固定三角连接的局部chart，并学习旋转/平移对齐。推理时条件扩散以粗点云和位姿预测clean触觉latent，将生成chart合并并采样256个触点，再用点云特征、cross/self-attention与point-shuffle上采样细化几何。想象触摸提供形状先验，GT触觉图像用于训练监督。

## 2025-10-07: ShapeGen4D

- [ShapeGen4D: Towards High Quality 4D Shape Generation from Videos](https://arxiv.org/abs/2510.06208) · ICLR 2026 · ShapeGen4D以Step1X-3D/3DShape2VecSet的3D latent VAE与预训练3D DiT为基础。首帧FPS query沿原始动画网格变形追踪到后续帧，使每个latent对应连续物理表面区域；表面点及normal用于编码，TSDF解码后逐帧marching cubes提取mesh。冻结原有单帧DiT块，在全部shape/image hidden states间加入零初始化spatiotemporal attention与帧索引1D RoPE，只训练新增层。训练和推理在各帧共享同一高斯扩散噪声，并调整denoising时间分配。纹理输出另经全局姿态配准、逐帧网格配准与首帧纹理传播。

## 2026-05-25: Helix4D

- [Helix4D: Complex 4D Mesh Generation](https://arxiv.org/abs/2605.26109) · NeurIPS 2026 · Helix4D把Trellis2的O-Voxel、Sparse Compression VAE及稀疏结构/几何/材质三阶段flow模型扩展为视频条件mesh序列。O-Voxel保存局部几何、连接及材质，支持开放表面、薄结构与内部表面。每帧token通过局部时间window和全局首帧anchor交换信息；训练用GT首帧latent、仅对后续帧算flow loss，采样用冻结Trellis2生成clean首帧条件。4D RoPE把空间低频bands分配给时间，保持attention维度与参数量，空间保留比例0.75、时间0.25；该设计与在空间RoPE上叠加时间相位分别比较。

## 2026-12-01: Anchor4D

- [Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation](https://arxiv.org/abs/2612.01125) · arXiv · Anchor4D把mesh边长最短路距离加入attention logits，以component-aware FPS选surface anchors；同一连通分量使用可学习bandwidth的负测地距离，跨分量使用欧氏距离加可学习penalty。Motion VAE的encoder/decoder共同接收参考mesh，512个anchor×32channels编码运动，decoder混合anchor局部仿射运动生成逐顶点轨迹。Video-conditioned flow transformer读取冻结Wan2.2特征、camera投影与AllTracker相关反馈，4步Euler采样；第一步用video，后续步用当前轨迹投影的tracker反馈。输出保持输入mesh拓扑及顶点对应关系。

## 作者实现的配置与版本

### GIFSplat

[GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views](https://github.com/terencepp/GIFSplat)

作者实现以AnySplat初始化并读取observation/prior两类feature residual。所见RefinementHeadCfg默认enabled=False、num_refine=3、num_blocks=6、state_channels=256、num_heads=4、window_size=128、grid_resolution=384，loss_weights=[0.4,0.3,0.3]；实验配置决定实际开启的branch。应固定配置、checkpoint、view与refinement轮数，再比较observation-only和带DiFiX cue的分支。作者自有源码声明CC-BY-NC-4.0，AnySplat派生部分与其他组件按各自许可；模型和数据条件独立核验。

### OMGTex

[OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance](https://github.com/XZT24/OMGTex)

作者infer.py示例使用FLUX.1-dev、单条件LoRA、512×512输出、cond_size=512、max_sequence_length=512、25步、guidance_scale=3.5，gradient_guided_refine=False。以该开关和实际checkpoint明确纯扩散输出、gradient-guided texture alignment及后续texture optimization的比较配置。仓库提供两类checkpoint说明，质量与风格泛化应按所选版本报告。作者自有源码root MIT；EasyControl及FLUX模型条件分别核验。

## MatSpray：作者实现配置

[MatSpray: Fusing 2D Material World Knowledge on 3D Geometry](https://github.com/cgtuebingen/MatSpray)

作者训练循环从训练相机栈随机选视角，每1000次迭代提升球谐阶数；deferred rendering的sample_num回退值为32，samples_per_batch上限为8，max_pixels_per_pass为32768。比较运行时与显存时应固定采样数、像素分块和实际配置。作者说明以SVD版DiffusionRenderer生成basecolor、normal、metallic与roughness监督，示例为20帧、20步、512×512；将该预处理预算与后续3D材质优化预算分别报告。根LICENSE.md给出Gaussian-Splatting研究/评估条款，源码再分发保留许可及归属信息；外部渲染器、SDK与模型分别适用各自条款。

## 作者版本与实现配置

### DuetCrafter

版本记录：[v1](https://arxiv.org/abs/2612.06105v1)首次提交于2026-12-03，第四位署名为Zihao Zhang；[v2](https://arxiv.org/abs/2612.06105v2)修订于2026-12-07，第四位署名为Zihao Wang。两版均为17页，保留完整题名和其余五位署名顺序。当前目录与所读版本采用v2首面署名，v1署名作为版本历史保留；机制、数据单位和结果按各自来源版本记录。

v1完整署名：Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Zhang; Jiazheng Liu; Ping Tan

v2完整署名：Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Wang; Jiazheng Liu; Ping Tan

### GIFSplat

[Code](https://github.com/terencepp/GIFSplat/tree/86009c8095cf20391dc3292f56671665fc391899)

固定作者commit 86009c8095cf20391dc3292f56671665fc391899中的GIFSplatCfg默认enabled=False、policy=nearest_pair_midpoint、num_views=2、seed=0。encoder启用先验分支时要求refinement.enabled=True、voxelize=False、gs_prune=False，并用seed构造prior随机生成器、按num_views采样prior相机。比较prior分支时应同时固定相机策略、prior视角数、随机种子及refinement配置；单独报告该预算与输入观测view数量。作者自有文件沿用CC-BY-NC-4.0，AnySplat派生部分保留MIT归属；导入的DPT、VGGT、DiFiX与模型分别遵循各自条款。

## 首稿时间与观测特征配置

### OMGTex

[arXiv v1提交记录](https://arxiv.org/abs/2605.25778)给出首次提交2026-05-25；CVPR正式论文集月份为2026-06。完整题名和四位署名与所读CVF正文首面对应，目录分别记录首稿时间、会议月份和所读版本。材质重建、编辑与训练目标的分析继续对应CVF会议正文，作者infer.py的25步示例另作为实现配置比较。

### GIFSplat

[Code](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/heads/observation_features.py)

固定commit 86009c8095cf20391dc3292f56671665fc391899中的ObservationFeatures使用ResNet18特征金字塔，返回64、64、128通道的三个阶段输出。pretrained=True选择ResNet18_Weights.DEFAULT，输入转float并按mean=[0.485,0.456,0.406]、std=[0.229,0.224,0.225]归一化。参数冻结、train()保持eval状态，forward采用no_grad。比较observation residual时固定权重、归一化与特征阶段，并把输入/当前渲染使用的相同编码接口作为对照条件。

## GIFSplat：状态更新、诊断量与梯度路径

[Code](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/anysplat.py)

固定commit 86009c8095cf20391dc3292f56671665fc391899的encoder把latent分为position 3维、log-scale 3维、raw quaternion 4维、opacity logit 1维及SH系数。位置与尺度相对固定initializer解码，quaternion归一化，接近零范数时使用initializer旋转；valid mask决定更新总体。源码的delta_mean_norm按scene scale转换位置增量，delta_scale_norm统计log-scale增量，delta_opacity_norm统计logit增量。比较物理尺度与透明度变化时，分别计算解码后的scale和sigmoid后的alpha差异，旋转采用角距离。

观测特征缓存一次，每轮渲染/残差证据使用detached Gaussian和no_grad；head与各步输出Gaussian状态另行传递。detach_prev_iter作用于latent，recurrent state沿next_state继续传递。训练预算比较应分别记录固定证据计算、latent截断、state传递及实际外部loss-render调用。论文列position/scale/color/opacity残差，所选实现另有quaternion通道；按paper/run/source版本与旋转开关组织消融，保持原PSNR/SSIM/LPIPS结果的来源条件。

## ELITE：作者实现与适配配置

[ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation](https://github.com/kaist-ami/ELITE)

作者personalize.sh依次执行真实帧适配、100帧随机表情渲染、DIFIX增强及真实+合成帧联合适配。所见personalize.py的num_real_frames默认64，stage1/2的n_steps默认21/51；shell将eval_last_n_frames设为64。把这些CLI参数与论文3真实监督帧、600 held-out帧的协议按配置分别报告，并结合trainer内循环、batch和实际身份/帧划分计量优化预算。脚本按首图height>600选择802×550，其余用512×512。根许可声明Apache-2.0；FLAME、VHAP及模型分别适用各自条款。

## ELITE：固定版本的帧划分与更新预算

[Code](https://github.com/kaist-ami/ELITE/blob/58a7a71dc3e922f589f87882de46154594da0bc3/src/dataloader/finetune_dataloader.py)

固定commit 58a7a71dc3e922f589f87882de46154594da0bc3中，n_steps参数传入train_model(epochs)，按0起始的range遍历训练集；stage1/2默认21/51次遍历。优化器更新数按遍历次数乘实际train_data_loader批次数记录。先验YAML的num_id=334、batch_size=32与个性化loader采用的CLI train_batch_size默认8分别报告，stage2的num_synth_frames默认64。

所选loader的训练候选为fids[start_frame:-K]，评测为fids[-K-1:-1]。在K>0、帧数充分且real-frame linspace选取两个及以上端点样本时，训练末候选与评测首索引同为T-K-1。以固定版本逐项列出身份、真实/合成帧ID及交集，再比较其边界处理和指标；论文3真实帧/600评测帧的实际运行版本与配置单列。该边界分析对应所选源码切片，论文原结果继续按原来源报告。

## ELITE：初始化来源、适配范围与指标处理

[Author release](https://github.com/kaist-ami/ELITE/tree/58a7a71dc3e922f589f87882de46154594da0bc3)

固定作者版本的README声明测试环境为Ubuntu24.04、RTX A6000（48GB）、CUDA11.8、Python3.10及gcc11/g++11；requirements列出PyTorch2.0.1、torchvision0.15.2和schedulefree1.2.7。复现比较按作者环境声明、实际安装版本与测量硬件分别记录；外部FLAME、VHAP、光栅器和模型资源继续按各自入口与条款管理。

个性化trainer冻结encoder参数，AdamWScheduleFree优化decoder，学习率为实际prior配置中的lr乘0.05。shell的两个适配阶段均传入ELITE_CKPT，第一阶段输出st1_final另供随机表情渲染；比较适配路径时，同时列出两阶段初始化checkpoint及合成监督的生成来源。

该trainer的验证调用将预测RGB乘预测alpha、目标RGB乘目标mask后送入PSNR函数；SSIM接收原始预测RGB与目标RGB。外层循环对各验证batch返回的指标等权平均。比较结果时同时对齐mask处理、batch划分及指标函数内部归约，论文报告值与固定实现的调用协议各自列示。

## CRAG：part、对象与point的指标归约

[Code](https://github.com/ai4ce/CRAG/blob/dab3f2ed832cecc48aad236f3bb933cf93dd3b6c/source/utils/evaluation.py)

固定commit dab3f2ed832cecc48aad236f3bb933cf93dd3b6c的evaluation.py按part调用双向Chamfer，point_reduction为mean、batch_reduction为None，并传入各part的真实点数作为两侧长度。part返回值按默认thre=0.01作严格小于比较，再在每个对象内对part指示量等权平均；shape Chamfer将同一对象全部变换后part点合并，另传对象点数。函数返回每对象PA和shape Chamfer向量。比较PA时同时列出Chamfer范数、坐标归一化、阈值、part大小分布与对象/part/point三个归约层，数据集聚合按调用端单列。

## MatLat：flow监督表示与time分组

[Code](https://github.com/KAIST-Visual-AI-Group/MatLat/blob/a0ce5d359bb58cad503099d109955b1c88dbab05/mcgen/matdiff/training/flow.py)

固定commit a0ce5d359bb58cad503099d109955b1c88dbab05的flow helper在precondition_outputs分支将预测转换为x_sigma−sigma×v_pred，监督目标为clean model_input；velocity分支监督noise−model_input。weighted MSE用float32计算加权逐元素平方差，先按每sample的非batch维取mean，再对sample取mean。对照损失时并列记录sigma来源、输出表示和weighting配置。

训练入口按geometry.groups采样u_group，再用geometry.repeat_groups展开time索引到branch/view布局；噪声张量采用torch.randn_like(model_input)。比较多视图一致性时分别记录timestep分组与noise张量构造，保留实际配置及group映射的版本来源。

## MajutsuCity：建筑、轮廓与GeoJSON的计数单位

[Code](https://github.com/LongHZ140516/MajutsuCity/blob/8cd8c9847f901f087f16e7993c869e1077bad5f5/utils/buildings_extract.py)

固定commit 8cd8c9847f901f087f16e7993c869e1077bad5f5的buildings_extract.py以connectivity=2标记连通分量，保留外轮廓并用minAreaRect拟合旋转矩形，同时将分量内height_map均值写入ObjectInfo.height。函数返回的object_num对应筛选前连通分量数，objects_info对应通过轮廓筛选的对象；比较建筑数量时分别报告这两层计数。

GeoJSON导出按默认IMAGE_PIXEL坐标、decimals=2处理矩形，每个通过尺寸和中心有效性检查的对象输出Polygon矩形和Point中心两个feature，属性列为id、label、cx、cy、w、h、angle、feat_type。比较布局几何时同时列出保留对象数、feature数、旋转矩形与原轮廓的面积差，并给出像素到实际尺度的映射和下游高度字段来源。

## NI-Tex：batch分支监督与多视图噪声层级

[Code](https://github.com/SII-Hui/NI-Tex/blob/20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83/hunyuanpaintpbr/unet/model.py)

固定commit 20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83的训练入口由对ref_image_paths[0]逐项检索image_prompt的布尔结果确定mr_training，并在整个batch采用同一分支。v_prediction下，mr_training=True时总损失为albedo MSE与MR MSE之和，False时为2×albedo MSE；compute_loss调用F.mse_loss。对照材质监督时记录路径容器与dataloader的对应关系、batch来源构成和分支权重。

训练先为B个样本各采样一个timestep，再沿PBR和生成视图维重复；noise由展平为B×PBR×view的gen_latents经torch.randn_like构造。比较多视图PBR一致性时，分别记录时间层级共享方式、噪声张量构造与实际训练配置版本。

## BrepGaussian：边缘支持区间与端点连接容差

[Code](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/BRep/surface_fitting_pipeline.py)

固定commit 7e8619d9cd4f435b932d334f511560adf4a1aba7的交线裁剪helper以distance_thresh=0.02筛选边缘支持点。直线用垂距严格小于阈值的点投影得到t_min/t_max，形成一个线段区间；圆同时检查到平面的距离和径向残差，保留满足两项严格阈值的支持计数与圆记录。比较边界质量时同时报告边缘点密度、坐标归一化、区间跨度和圆弧覆盖范围。

端点吸附helper的默认dist_tol=0.01、endpoint_tol=0.02；两线最近点间距小于等于dist_tol且参数位于扩展区间时，取最近点中点为候选节点，按半径递增合并并更新簇均值，再将端点吸附到容差内最近簇中心。run_pipeline调用端在局部存在line_radius时取其0.5倍，否则取0.005，再与0.003取最大值设置dist_tol，endpoint_tol=0.02。对照拓扑连接时固定调用值、坐标尺度和候选顺序，分别记录几何残差、节点合并与闭合性指标。

## CADWorld：多指标归约、reward与诊断口径

[Code](https://github.com/Zdong104/CADWORLD/tree/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a/blob/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a/adapters/cadworld/src/cadworld/task-template/tests/verifier.py)

固定commit 5e9529ff984b5426a5c194b94a09dc84cbe7fa7a的Harbor verifier对列表metric采用默认conj=and：遇到结果文件缺失或某项得分恰为0时返回0，其余情况取各项得分的算术平均；conj=or遇到得分恰为1时返回1，其余情况取最大值。对照任务成功率时同时列出每项metric的取值域、conj、汇总reward和论文success判定规则，逐项检查连续得分与二值得分的口径。

调用端把agent的FAIL终止和评测异常记为0分，先保存reward，再用限时子进程生成分阶段diagnostics。比较失败类型时联合保留最终工程文件、metric明细、reward和诊断字段，并分别统计任务结果与诊断覆盖范围。

## GeoStyle：局部编辑的Poisson响应与测量

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)

由论文式3可建立局部编辑的线性灵敏度对照：固定网格、面积权重W及锚点条件，对固定顶点消元后，以G表示自由顶点的离散梯度。在H=GᵀWG可逆的约束系统中，Jacobian增量ΔJ产生自由顶点响应ΔX=H⁻¹GᵀWΔJ。区域内Jacobian更新经这个恢复算子传到顶点，空间影响范围由网格连接、权重和约束共同决定。

比较部件编辑时固定上述系统，并列记录区域内形变、区域外顶点位移RMS与最大值、每个连通分量的锚点，以及面翻转和自交率；分别报告梯度选择范围与输出几何响应。该对照推导用于设计测量，具体作者实现的锚点配置按所用版本记录。

## BiMotion：拟合秩条件与时间校准

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)

由论文式3–4的正则化拟合可得到明确的条件检查：μ>0时，H=BᵀB+μLᵀL正定的条件为ker(B)∩ker(L)={0}。比较短序列拟合时同时给出采样时间、clamped knots、控制点数、μ、Cholesky残差和重投影误差，将采样矩阵的秩条件落实到实际设置。

对同一组已解码的16个控制点P，输出重采样通过更换C=BP中的B实现；重新拟合P属于另一操作。将既定样条区间映射到τ∈[0,1]，并定义物理经过时间s=Dτ，则速度为C′(τ)/D，加速度为C″(τ)/D²。按同一时长D和帧采样率比较轨迹、速度、加速度及接触指标，并把新时长的重定时与原轨迹的加密采样分别记录；这里给出的是时长校准的比较推导。

## Gen3R：论文目标与固定发布训练分支

[Code](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/train_geo_adapter_pl.py)

论文式6的token重建写为平方误差。固定commit 1df25b63a8de618a0568924dc2e6dfb43e925039的训练入口对image token采用SmoothL1（beta=0.15）；camera token先按空间维取均值，再用SmoothL1（beta=0.1）。camera/depth/point helper的汇总系数为10/2/1，并另加image/camera余弦相似度项。比较adapter目标时同时固定token归约、helper定义和外层recon/similarity权重。

align_kl_loss_weight>0分支计算posterior.kl(wan_posterior)，在no_grad内计算adaptive helper权重×0.1，再乘align_kl_loss_weight和KL项；另一分支调用posterior.kl()，采用helper原权重。对照KL消融时分别列明目标后验、分支开关、权重构造和checkpoint/实验配置，按论文设置与对应发布版本分组报告。

## VRSketch2Shape：归一化坐标与F阈值

[Code](https://github.com/chenyizi086/VRSketch2Shape/blob/bd6af992427a0c3d0dabad58b2b65aa9fab5cbde/infer.py)

固定版本bd6af992427a0c3d0dabad58b2b65aa9fab5cbde的infer.py对预测和参考采样点分别居中，再除以各自最大轴向半宽；F-score对最近欧氏距离使用严格阈值d<0.04。为分析尺度，选择共同中心c、完整包围盒最长边M>0和对角线D，定义比较坐标x_d=(x-c)/D与x_b=2(x-c)/M，则x_b=2(D/M)x_d。x_d中的0.02对应x_b中的0.04(D/M)，其中1≤D/M≤√3。这是采用单位对角线的条件化比较推导，论文原文描述的是预测与参考包围盒对角线的平移/尺度对齐。

可将同一组采样点分别放入共同GT变换与逐云独立归一化两组对照，记录中心、M、D、采样数、距离幂次、严格/闭阈值与F-score平滑常数。独立变换会吸收各自的整体平移与等比尺度；共同GT变换保留这些误差。索引位置编码的该固定版本基数为1000，论文式4基数为10000；将这项配置、checkpoint与评测依赖版本共同列入比较条件。

## ShapeR：距离矩、尺度与阈值

[Code](https://github.com/facebookresearch/ShapeR/blob/d4402f55dc698104c69aaa7b5dc5e2c8e03bacd6/evaluation/eval.py)

固定版本d4402f55dc698104c69aaa7b5dc5e2c8e03bacd6的evaluation/eval.py将两份mesh共同乘以s=2max(bounds)，对双向最近欧氏距离分别求均值后等权平均，显示CD时再乘100。其F-score采用d≤τ，τ=1/144+10(2−1/144)/999=3869/143856≈0.026894950506；在乘尺度之前的坐标中，对应阈值为τ/s。若比较协议把“1%”定义为输入坐标中某个长度L的0.01倍，则阈值一致的条件是max(bounds)·L=τ/0.02，并需给出bounds和L的实际语义。

对两方向各占一半总权重的最近距离总体r，定义CD1=E[r]、CD2=E[r²]，有CD2=CD1²+Var(r)；共同尺度s使两者分别乘s和s²。这个矩关系给出幂次比较所需的距离分布条件，显示倍率100单列为表格呈现设置。可在固定mesh、采样点和双向权重下记录距离均值/二阶矩、归一化尺度、阈值包含关系和F-score分母平滑项1e-5，再与论文的normalized-space Chamfer ℓ2、F1@1%协议逐项对应。

## Gen3R：固定源码许可与组件

[Code license](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/LICENSE)

固定作者版本1df25b63a8de618a0568924dc2e6dfb43e925039的根LICENSE为MIT，版权行为2025 Jiaxin Huang。geometry adapter和Wan Transformer文件保留Alibaba Wan版权，train_dit.py保留HuggingFace Apache2.0声明；按文件来源分别保留对应通知。资源入口覆盖所选adapter、Transformer、pipeline和训练入口；VGGT/Wan、完整loss helper、训练脚本、数据加载和checkpoint按各自组件与版本配置。

## MeshMosaic：根许可与组件入口

[Code license](https://github.com/Xrvitd/MeshMosaic/blob/389367bdbe936fd938bfef15e0c2432ce25a6d20/LICENSE)

固定作者版本389367bdbe936fd938bfef15e0c2432ce25a6d20的根LICENSE为GNU AGPL版本3文本，其中第13节描述修改版本的远程网络交互与对应源码。两个lit_gpt模型文件另列MIT来源的RoPE归属；PartField/LICENSE与miche/LICENSE是各组件的独立入口。所选模型与采样入口、训练/预处理发布范围、PartField及checkpoint的访问条件分别记录，保留项目根许可和组件通知。

## None-to-All：固定源码与渲染器版本

[Code license](https://github.com/ranrhuang/NAS3R/blob/6cf00624e780db977f50ca25a258ae9f24067518/LICENSE)

固定作者版本6cf00624e780db977f50ca25a258ae9f24067518的根LICENSE为MIT，版权行为2026 Ranran Huang。encoder、Gaussian decoder、model wrapper与YAML组成所选源码范围；固定树将diff-gaussian-rasterization子模块指向6d189ef451e4b7cda2f42b1c4de1c82f7623087f。渲染器、VGGT/MASt3R、实验配置与预训练模型分别沿对应组件入口管理，保留随机初始化/预训练、已知/未知内参的设置区别。

## LaviGen：固定源码许可与组件入口

[Code license](https://github.com/fenghora/LaviGen/blob/b96c0890fbb118e1d561a47cd98c682c08fde619/LICENSE)

固定作者版本b96c0890fbb118e1d561a47cd98c682c08fde619的根LICENSE为Apache License版本2.0（January 2004）完整文本，保留许可副本、文件来源及随附通知。所选范围包括布局Transformer、pipeline、两阶段训练系统与Stage2 YAML；Transformer头部注明改编自HuggingFace diffusers的QwenImage。TRELLIS、Qwen2.5-VL、Self-Forcing与LayoutVLM按各自组件和checkpoint入口配置，区分Stage1基础模型、Stage2起点以及teacher/fake-score模型的版本。

## ActionBench：配对样本与跟踪点单位

作者链接的[ActionBench数据卡](https://huggingface.co/datasets/facebook/actionbench)以128个视频/动画点云配对样本为评测单位，每样本包含16帧带alpha的RGBA图像，以及逐帧100000个跟踪表面点；6通道存储xyz和法向。数据卡采用[-1,1]^3归一化与Blender相机约定X_cam=X@R^T+T、视线沿-Z，按对象uid组织预测与参考。访问条款见[FAIR Noncommercial Research License](https://huggingface.co/datasets/facebook/actionbench/blob/main/LICENSE.txt)及其适用使用政策；v1文本的2025-08-18是许可版本日期。

## Photo3D-MV：论文与发布对象口径

作者链接的[Photo3D-MV发布数据卡](https://huggingface.co/datasets/LaPetitRose/Photo3D-MV)列出10268个对象、52个tar分包与约256GB的README规模描述；平台总文件量另显示274GB，两个显示字段各自保留。论文/项目的10K对象与373类、每对象四视图沿其研究口径记录。发布目录按对象ID组织realistic.png、rgb_grid.png、slat.npz、mesh.obj、meta.json及normal/position文件；slat通过TRELLIS.1解码。按对象ID、相机、几何及重编辑图像的版本对应关系组织比较，生成器/API、输入资产与模型各保留对应来源条款。

## LATTICE：阶段资源与提交日期字段

[作者项目](https://lattice3d.github.io/)按coarse结构与细节几何两个阶段组织流程，前者可采用Hunyuan3D-2等生成器，后者由LATTICE生成。项目模型浏览器展示Hunyuan3D2.5生成资产，论文的LATTICE-Bench(R)重建评价沿各自对象清单与协议记录。资源比较分别列出coarse输入、VoxSet/query配置、细节解码和整链路成本。[arXiv v1提交历史](https://arxiv.org/abs/2512.03052v1)记录2025-11-24 03:22:19 UTC，作为reported submission时间；首次公开日期和CVPR正式读版日期各自单列。

## NaTex：同图同几何与albedo展示条件

[作者项目](https://natex-ldm.github.io/)的遮挡、对齐与一致性展示采用共同输入图像和几何。其性能展示将商业系统的自有几何与其他方法共用的Hunyuan3D2.5几何分组，渲染统一采用albedo。组织比较时先在共同mesh、输入图像与渲染条件下比较纹理，再将自有geometry组作为整系统条件记录。材质、五步refinement与分割/分区着色案例保留各自输入和任务标签，定量结果沿MaterialMVP评价协议解释。

## ArtLLM：源码许可、模型卡与模块入口

作者[源码根许可](https://github.com/AuthorityWang/ArtLLM/blob/main/LICENSE)全文为MIT，版权行为2026 Penghao Wang；作者链接的[模型卡](https://huggingface.co/AuWang/ArtLLM)单独标注MIT。资源入口按layout/articulation预测、XPart部件几何与URDF转换三个环节组织，并记录输入mesh、token模板和axis codebook版本。SpatialLM、XPart、预训练模型和原始数据分别沿对应组件条款管理；README环境说明作为作者配置记录。

## Seed3D2.0：技术报告与服务发布记录

[作者技术报告页](https://seed.bytedance.com/en/public_papers/seed3d-2-0-advancing-high-fidelity-simulation-ready-3d-content-generation)标注2026-04-22与arXiv身份；[服务发布公告](https://seed.bytedance.com/en/blog/seed3d-2-0-released-higher-precision-and-greater-usability)日期为2026-04-23。公告给出的访问路径是火山方舟体验中心登录后选择Vision Model、3D Generation、Doubao-Seed3D-2.0。论文版本、发布公告和服务入口分别记录；服务访问、计费与输出资产条件沿对应条款管理，评测比较同时记录所用服务版本及输入、渲染和预算。

## SAM3D-Part：交互源码与组件条款

[作者Code](https://github.com/Jiahao620/sam3d-part)提供点击选取、occupancy/pose预测、SLat粗几何和可选TRELLIS.2细化入口。演示配置分别记录Stage1的25步与SLat的12步，细化单独计入时间和显存。[根许可](https://github.com/Jiahao620/sam3d-part/blob/main/LICENSE)界定作者原创文件的MIT范围，[组件说明](https://github.com/Jiahao620/sam3d-part/blob/main/NOTICE.md)将SAM派生部分、TRELLIS系列和Hunyuan ShapeVAE分别对应各自条款；实验比较记录论文版本、演示版本及启用的细化分支。

## Hunyuan3D-Buffalo：论文与项目资源发布记录

[作者项目页](https://tencent-hunyuan.github.io/Hunyuan3D-Buffalo1.0/)组织理解、文本生成、指令编辑与部件提取四种接口。[作者发布记录](https://github.com/Tencent-Hunyuan/Hunyuan3D-Buffalo1.0)将论文和项目页发布日记为2026-08-05；目录将该资源公告日期与首次稿件、所读v3版本日期分别保存。复核生成与编辑时分别记录指令、源mesh、评价样本和推理预算，并沿对应版本的作者资源入口获取实现。

## CADWorld：运行分组与轨迹计数

[作者项目](https://cad-world.github.io/)将2026-09论文与2026-10扩展运行分栏，页面汇总显示14个agents、最高成功率41.5%；所读论文的7个agents与GPT成功率17.5%沿各自论文设置记录。比较时按模型、harness、任务、权限、环境与预算分组。固定源码的轨迹记录把一次predict调用记作一个ATIF step，把该次执行列表中的每个元素分别计入action_count；保存原始响应、动作、观察及provider usage可将模型调用、执行动作和token预算对应起来。

## DuetCrafter：部件工具与装配资源版本

[DuetCrafter v2](https://arxiv.org/abs/2612.06105v2)以whole-to-part共享视图连接部件生成和装配。资源比较分别记录neural生成器、procedural工具、接触区刚体配准与ARAP形变的版本及启用条件；以源图、部件集合、接触区和最终mesh组成对应记录，支持复核部件替换、局部编辑和装配结果。论文署名与方法版本一同保存，资源发布沿独立作者记录跟踪。

## PixWorld：相机与导出资源约定

[作者推理指南](https://github.com/SensenGao/PixWorld/blob/main/infer/README.md)将checkpoint与相邻config配对，并为文本、单图与重建记录camera输入。16个camera使用real-first quaternion，fx/cx按图像宽度、fy/cy按高度归一化；首帧对齐单位姿态并归一化平移尺度。导出的PLY保存未激活参数，查看时scale取exp、opacity取sigmoid；默认保留opacity最高的2M点。比较质量和资源预算时分别保存完整Gaussian场、导出点数及从16个camera重采样的81帧展示视频配置。

## LucidLyra：生成场景的下游资源接口

[作者项目](https://research.nvidia.com/labs/sil/projects/lucidlyra/)将语义、实例和几何输出连接到三个资源流程：仿真用提取mesh提供碰撞几何、Gaussian渲染提供外观；编辑用OmniPaint及后续LucidLyra解码补全暴露背景；资产提取用6个分割视图驱动Pixal3D，再由PARTICULATE估计运动部件与关节。比较时分别记录教师预处理、decoder、碰撞mesh、补全模型和资产工具版本，并评价各接口的几何及身份保持。

## Anchor4D：窗口与顶点接口

[固定版本pipeline](https://github.com/Tianhang-Cheng/Anchor4D/blob/e1667e249da7a30fae88633e8bf9bf4b2d92da87/pipeline.py)按16帧窗口、15帧步长推进，并把尾窗对齐到T-16；每窗以已有预测mesh为参考，尾窗预测写回其覆盖区间。复核长序列时保存窗口起点、seed和重叠区间。以导入后的mesh及顶点索引为拓扑基准，同时记录weld选项和原始到规范顶点的映射；针对评测中刻意分离的顶点采用作者no-weld条件。相机使用OpenGL轴、水平FOV和方形RGBA帧，视频生成、mesh导入、动画解码分别记录资源与误差。

## SphericalDreamer：分阶段资源和组件条款

[作者实现](https://github.com/AntoineSchnepf/SphericalDreamer)按全景生成、层化深度、成对对齐、harmonic blending、世界几何调整和渲染组织入口，num_dreams控制场景扩展。资源比较分别记录LayerPano3D环境、360monodepth、Gaussian栅格器、checkpoint和Open3D/Blender渲染配置。[根许可声明](https://github.com/AntoineSchnepf/SphericalDreamer/blob/master/LICENSE)为CC BY 4.0，版权行为2026 Antoine Schnepf、Karim Kassab；署名、来源及修改说明随资源版本保存，第三方组件沿各自条款管理。

## HIVE-3D：源码、模型与组件条款

[作者模型卡](https://github.com/xbdff/HIVE-3D-Code/blob/main/MODEL_CARD.md)将denoiser、latent projector及配套config标为CC BY-NC 4.0；[源码根条款](https://github.com/xbdff/HIVE-3D-Code/blob/main/LICENSE)对原创贡献采用PolyForm Noncommercial 1.0.0。[组件说明](https://github.com/xbdff/HIVE-3D-Code/blob/main/THIRD_PARTY_NOTICES.md)按路径记录TRELLIS、HYPIR、Gaussian Splatting及各helper条款。比较资源时分别固定TRELLIS环境、HIVE附加依赖、flat-root输入和HYPIR开关，并分别记录code、checkpoint及示例资产的许可范围。

## CG-MLLM：checkpoint与发布版本

[作者发布记录](https://github.com/dreaming-huang/CG-MLLM)区分v0.1多任务与4B图像到3D专用checkpoint，分别采用Qwen3-VL-2B和Qwen3-VL-4B。示例输入分别为transparent/background border_ratio 0.45和white/border_ratio 0.15；比较时固定checkpoint、backbone、背景与边框预处理。BAGEL图像VAE、Hunyuan ShapeVAE和PointBERT按任务接口及各自条款记录，训练代码发布日与推理、专用checkpoint日期独立保存。

## SceneTok：压缩、先验与依赖资源

[作者实现](https://github.com/mohammadasim98/scenetok)分别组织SceneTok压缩与解码、SceneGen场景先验及配套checkpoint。比较时固定VA-VAE、VideoDCAE或Wan VAE版本，并分别记录输入views、anchor poses、scene tokens和渲染views的数量及预算。[根许可](https://github.com/mohammadasim98/scenetok/blob/master/LICENSE)为MIT，版权行为2026 Mohammad Asim；FVD子模块、预训练模型和数据沿对应版本的来源与条款单列。仓库、SceneTok和SceneGen资源发布日期分别保存。

## 3DEditFormer：指标输出与缓存协议

[图像指标脚本](https://github.com/LVLab-SMU/3DEditFormer/blob/main/calculate_metric_2d.py)在PSNR写出分支按对象重建记录，[表面指标脚本](https://github.com/LVLab-SMU/3DEditFormer/blob/main/calculate_metric_3d.py)读取同一eval_metric.json并补写几何项。为每个checkpoint与输入mesh版本使用独立输出目录，按先图像后表面安排运行；保存JSON前后快照、样本ID和有效view数，同时固定wo_mixamo筛选及Full、mask-available子集。这样可将编辑结果、指标缓存和评价总体对应起来。

## DreamCS：几何奖励与评价资源分组

[DreamCS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)的资源比较可分为mesh/text编码、RewardCS评分、DMTet与mesh适配、SDS优化和评价器五组。逐组固定预训练来源、mesh化版本、reward调用频率与优化预算，并按原始资产、prompt及SDS轨迹分组检查训练和测试重合。GA沿另一RewardCS配置训练，适合与MiniCPM-o、人工评分和Janus判断分别列出；每组保留自身prompt总体与评判者单位，便于追踪几何奖励带来的变化。

## Stroke3D：投影评价与发布数据约定

[作者模块指南](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SkDiff/README.md)分列骨架推理与历史训练组件；[Chamfer实现](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SkDiff/scripts/eval_chamfer.py)对三种投影的候选分别取J2J、J2B和B2B最小值，保存的pred_path按J2J选择。比较时同时报告单投影、逐指标三投影择优及各指标对应候选，冻结输出UUID集合与测试清单的映射。[SKA-DPO格式](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SKDream_DPO/docs/DATA_FORMAT.md)每个ID含四张优选、四张劣选和四张骨架条件图，配套caption与camera；历史发布的pair_scores为可选字段，分差与尝试次数随可用记录保存。TextuRig发布的6633份captioned GLB/骨架对与论文约6800份训练样本分别标注；[组件说明](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SKDream_DPO/THIRD_PARTY.md)按上游模型、重建与渲染组件管理来源和条款。

## ScenDi：生成阶段与资源版本

[ScenDi作者项目](https://xdimlab.github.io/ScenDi_website/)把体素输入、Gaussian场、相机渲染序列和视频细化组织为分层接口。资源比较分别固定深度估计器、voxel/VQ-VAE、场景扩散、预训练视频模型与相机轨迹，并保存粗场及细化视频两套输出。按原始轨迹和空间重叠块划分数据，分别评价原生几何、精细像素、远景与回访一致性；I2V参照图像的观测支持单列。项目页面采用CC BY-SA 4.0，研究实现、预训练模型与数据使用各自对应的版本和条款。

## 3DrawAgent：经验库与分支预算

[经验学习入口](https://github.com/Qi-CVLab/3DrawAgent/blob/main/train.py)将候选生成、评分、对比归纳与外部经验JSON串联；当前分支默认1轮、每prompt生成5个候选、每次最多新增2条经验、库容量100条。[推理入口](https://github.com/Qi-CVLab/3DrawAgent/blob/main/infer.py)每prompt请求1个候选，使用可选经验库；无效输出单列格式失败。两入口默认max_tokens=6000，论文输出上限为32768。比较时保存命令覆盖值、API模型版本、经验库快照和全部尝试，分别统计经验构建预算与首个输出的格式有效率、质量和成本。[根许可](https://github.com/Qi-CVLab/3DrawAgent/blob/main/LICENSE)采用Apache-2.0，diffvg及API模型按各自来源和条款记录。

## LumiTex：通道与渲染资产版本

[作者流水线指南](https://github.com/LumiTexPBR/LumiTex/blob/main/data_pipeline/README.md)以UID组织资产，描述6个相机角度、2组HDR及每对象288张PNG，包含RGBA、Normal、Depth、CCM与材质通道。材质打包为R=1.0、G=roughness、B=metallic。将这套发布配置与论文30视图、3个环境的训练设置分别记录，按UID追踪源资产、渲染pass、光照和训练/测试归属，检查通道解释与重复资产。[作者仓库](https://github.com/LumiTexPBR/LumiTex)声明Apache-2.0，并将FLUX与Hunyuan渲染组件的使用条件分列；比较时固定basecolor、MR、LVSM及checkpoint的对应配置。

## FlashWorld：卸载、量化与导出配置

[作者资源说明](https://github.com/imlixinyang/FlashWorld)建议用保留未压缩Gaussian参数的CLI进行基线比较。作者A800配置表中，默认8.5秒/51GB，offload_t5为16.6秒/30GB，叠加transformer卸载为20秒/24GB，T5与VAE卸载组合为10分钟/9GB；每项连同输入、输出分辨率及硬件单列。[量化模块](https://github.com/imlixinyang/FlashWorld/blob/main/quant.py)提供E4M3FN逐张量缩放，对名称含blocks的Linear进行替换，按GPU capability选择原生FP8或反量化后的linear路径。对照时记录该模块的调用、dtype、offload组合与导出格式，并保存原始Gaussian场和渲染结果。

## BrepARG：配套词表与有效率分母

[作者配置](https://github.com/123qiang06/BrepARG/blob/main/config.json)将DeepCAD/ABC的VQ码本设为4096/8192，bbox量化为2048、face索引预算为50；对应AR词表由[仓库说明](https://github.com/123qiang06/BrepARG)分别列为6198/7222。将AR、VQ与数据类别作为配套版本保存。评价时用A记录全部尝试、G记录成功生成、W记录水密模型，并同时给出G/A、W/G与W/A；作者Valid公式连接这三个总体。按停止条件记录请求尝试数、成功保存数、超时及STEP写出失败，固定CAD kernel与序列化版本后比较。

## HiFi-BRep：发布评估与数据总体

[发布评估指南](https://github.com/1nnoh/HiFi-BRep/blob/main/docs/EVALUATION.md)对每个variant请求4096样本，采用batch32、基准seed42加batch索引、FP32与400步DDIM、eta=0.2。Valid以全请求集为分母，包含重建失败及face范围越界；DeepCAD发布分数由4-30与7-30两组等量合并，ABC发布checkpoint单独训练并按版本列出。为所有样本启用STEP序列化时报告Compilability，分别保存run_config、逐样本记录及summary。[数据说明](https://github.com/1nnoh/HiFi-BRep/blob/main/docs/DATA.md)列出ABC训练/验证/测试186148/10341/10343，DeepCAD为83612/6709/0；论文DeepCAD训练数83611另行保留。按manifest路径选择训练数据，并记录checkpoint状态、批次和协议指纹以比较生成总体。

## BrickNet：模型、路径与碰撞版本

[作者数据说明](https://github.com/kulits/BrickNet/blob/master/DATA.md)按pt/sft/val列出253623/67185/512个图模型，以及32572697/5912934/45516条采样路径；模型、路径与caption分别计量。SFT每模型对应5条caption，val为1条；通过source模型ID连接caption与路径。文档声明三组按模型互斥，划分比较时进一步保存原模型ID及设计家族映射。PT使用合并去重后的8092423条序列、6400 token打包；SFT采用2816 token打包并仅对路径token计算损失。DATA中的0.25 LDU内缩网格与[2026-10-01凸体碰撞发布](https://github.com/kulits/BrickNet)的1 LDU容许重叠分别建立评价配置。[根许可](https://github.com/kulits/BrickNet/blob/master/LICENSE)采用MIT，版权为2026 Peter Kulits；LDraw素材、碰撞网格、数据及模型按各自来源和条款管理。

## Sculpt4D：帧窗口、划分与使用条款

[8帧配置](https://github.com/TencentARC/Sculpt4D/blob/main/configs/4d_config_8.yaml)与[16帧配置](https://github.com/TencentARC/Sculpt4D/blob/main/configs/4d_config_16.yaml)均设置20000训练步；论文24000步协议按原版本保留。两配置分别列出40960个均匀点与40960个锐边点。train_data_list和val_data_list的模板值均为merged_dataset，实验时显式提供各组对象ID清单，并保存来源对象、动画和设计家族的对应关系。[作者指南](https://github.com/TencentARC/Sculpt4D)将32帧预处理、每帧24视图与模型的8/16帧输入窗口分别计量；比较时固定文件排序、帧窗口、checkpoint与噪声注入位置。[Tencent许可](https://github.com/TencentARC/Sculpt4D/blob/main/LICENSE.txt)将公开推理代码、参数和权重限定于学术用途，并要求保留版权及许可声明；训练组件和上游模型分别核对条款。

## NeuROK：物理条件与交互预算

[作者项目](https://chen-geng.com/neurok/)将交互过程分为静态形状、初始物理条件、隐状态轨迹和逐帧形变四个环节。比较时分别保存初始位置/速度、外力及边界条件、势能设定、积分步长与轨迹时长，用统一解码器连接隐坐标与网格输出。真实扫描示例包含物体分割和后处理，评价时将扫描预处理预算与隐空间动力学预算分别记录。将运动幅度、用户动作匹配偏好和接触/碰撞、能量残差分别汇报，并按同一外部做功与耗散条件比较轨迹。

## 3D-Fixer：测试总体、距离与组件条款

[ARSG测试评价源码](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/eval_metrics_ours_testset.py)按首帧实例mask像素占比选最多5个对象，过滤ID 0/1/2，每个预测与GT mesh各均匀采样20480点。对象bbox IoU在归一化前计算；对象CD为双向欧氏最近邻距离均值的平均，F-score使用严格距离阈值<0.1。对象点云共同应用GT平移、尺度倒数、绕z轴负GT角旋转和0.95/0.5缩放；场景Chamfer与同阈值F-score由成功对象点云拼接计算。脚本默认seed=1，并设置Python、NumPy、PyTorch和CUDA种子；Open3D均匀采样未单独设种子。输出JSON记录成功场景/对象分数和均值；缺失预测mesh或GT资产会跳过，异常打印到终端，文件不写跳过/失败清单或有效分母。比较结果时同时记录有效对象数、场景数与跳过数。[数据指南](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/DATASET.md)分列物体编码、场景放置、渲染和深度估计阶段；以原始资产ID审查跨场景划分。[第三方组件说明](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/THIRD_PARTY_NOTICES.md)为原创源码声明Apache-2.0，并分别列出TRELLIS、Gen3DSR、MIDI、MoGe等组件条款；分发所选原创文件时保留[NOTICE](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/NOTICE.md)。

## Omni-3DEdit：视图采样与相机输入

[训练数据加载器](https://github.com/mt-cly/Omni3DEdit/blob/main/seva/seva_dataset_edit.py)按JSON文件名的数据源与任务字段筛选，再读取逐对success标志。T=21对应10个source、1个condition和10个target槽位；固定记录唯一图像ID与重复采样次数。训练长度10000000表示曝光索引范围，实际场景数由筛选后的文件清单统计。[测试加载器](https://github.com/mt-cly/Omni3DEdit/blob/main/seva/seva_test_dataset_edit.py)固定首个成功pair为anchor，其余每9个组成一块，尾块循环补齐到10个pair；按唯一场景/视图汇总指标并记录重复权重。add分支用编辑后target图像估计相机，remove/color分支用原source图像；比较时将相机输入信息与参考编辑条件一并固定。appearance配置包含color_change，训练与测试分支的任务名称分别核对。源码配置、任务checkpoint、相机估计及AnySplat重建各自保存版本和预算。

## TouchDream：有效触觉与分阶段预算

[TouchDream](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)先从50个候选方向筛出有效触觉位姿，每个局部chart含25个顶点，再融合采样为256个触觉点。有效位姿数、局部chart数和输出点数分别计量，用于比较初始化误差、表面覆盖与生成成本。训练每物体最多7对触觉监督；评价时分别列出generated-touch、GT-skeleton和GT-touch的输入信息及几何精度。全文将训练设备写为RTX 4090，效率段将评价设备写为NVIDIA GTX 4090；按原段落分别记录。1200个PCN形状的6.7小时总预算折合约20.1秒/形状的摊销时间，端到端测试进一步分列粗补全、有效位姿筛选、逐位姿去噪、chart解码与细化耗时。

## ShapeGen4D：注册、拓扑转换与纹理预算

[ShapeGen4D](https://arxiv.org/abs/2510.06208)的完整资产流程包含几何生成、逐帧姿态注册、拓扑转换和纹理传播。原稿附录A将相机参数写为yaw、pitch、radius与lookat坐标：先以DreamSim选择候选视角，再用VGGT点云和全局相似变换初始化相机，经PSO及前景mask梯度优化细化，最后将相机运动反变换到几何。纹理阶段先用CD和渲染损失做相邻网格全局对齐，再用预条件优化与ARAP约束局部形变，逐帧替换为拓扑一致的网格并复用首帧UV/纹理。比较时分别保存生成原始网格、姿态注册结果、拓扑转换结果及最终纹理资产，逐阶段报告几何误差、局部形变、纹理一致性和处理时间。

## Helix4D：几何与视频评价的对应关系

[Helix4D](https://arxiv.org/abs/2605.26109)将52个视频的图像/语义评价，与ActionBench和32个TexVerse对象的GT几何评价分组。CD-3D逐帧做ICP，CD-4D将首帧ICP变换固定用于后续帧；ActionBench的0.051/0.093与ActionMesh的0.053/0.081分别呈现形状拟合和序列运动误差。对齐策略、原始位姿误差与跨帧对应关系一起保存。ULIP-2/Uni3D使用10000个表面点，按统一灰色材质处理相应基线；ShapeGen4D在该比较中提供几何输出，纹理相关指标单独按可用输出统计。Mesh4D比较从16帧统一抽取6帧，明确固定采样索引，并按视频、帧、几何对象和用户选择各自的总体汇报。

## CRAG：续跑配置与逐对象评价

[作者发布指南](https://github.com/ai4ce/CRAG)将Stage 1权重初始化与Stage 2续跑checkpoint分开配置；Breaking Bad Stage 2同时固定categories和data_root，并保存完整继承配置、对象ID与checkpoint。固定源码的test_step逐对象按category记录PA、shape Chamfer及旋转/平移RMSE，设置sync_dist、epoch统计和batch_size=1。比较时同时保留每对象向量、类别计数、采样器分片和重复ID，明确对象等权与类别等权的汇总方式；将marching-cubes失败与有效几何均值分别报告。[子模块声明](https://github.com/ai4ce/CRAG/blob/main/.gitmodules)为TripoSG指定独立作者仓库，按CRAG、TripoSG、数据和checkpoint分别保存版本与使用条款。

## HiCAD：推理缓存与几何评价边界

[HiCAD推理入口](https://github.com/zqwlearning/HiCAD-Code/blob/839b9b2992ed9b9aa4a5b49009ecaabc0f6245e9/infer_HiCAD.py)默认每输入生成1个候选，temperature=0.1、top-p=0.9、输出预算4096 token、上下文上限32768、seed=0；GSPO训练的10个rollout单独计量。脚本先保存原始响应，再提取think块及外层代码围栏之外的CadQuery文本。将文本提取、CAD执行成功、GED/IoU和任务约束满足率分阶段报告，并为每个输入记录异常及有效候选数。源码按预测文件是否存在跳过已有结果；更换checkpoint、输入或解码设置时使用独立输出目录，连同run_config保存模型、输入与预处理文件的内容摘要，逐项核对缓存来源。

## GeoStyle：拟合复用与变形预算

[GeoStyle运行指南](https://github.com/changwoonchoi/GeoStyle/blob/master/docs/codebase.md)将近似VAE拟合与网格变形串接：approx_encoder_path为空时先拟合编码器矩阵，再继续优化；提供img2latent_aug.pt时直接复用已有拟合。比较端到端耗时与变形阶段耗时时，分别记录编码器拟合、LoRA准备、PartField分割和网格优化预算，并保存输入网格、参考图、分割图及拟合矩阵的内容摘要。[安装指南](https://github.com/changwoonchoi/GeoStyle/blob/master/docs/installation.md)给出Ubuntu 20.04、CUDA 11.8、Python 3.9、PyTorch 2.3.0和igl 2.2.1；用独立的环境版本与组件清单对应几何求解、渲染及扩散模型，复用拟合矩阵时同时核对生成它的输入和配置。

## HandDreamer：配置、续跑与网格导出

[HandDreamer发布说明](https://github.com/SamsungLabs/HandDreamer)要求同时设置guidance.trainer_max_steps与trainer.max_steps，默认均为24000；比较生成预算时将初始化、优化和网格导出分别计时。固定源码的启动器将命令行附加参数传给配置加载器，随机种子使用cfg.seed加进程rank，导出前从checkpoint恢复epoch和global_step，再调用predict。作者导出示例配对保存的parsed.yaml与last.ckpt，采用mesh-exporter、mc-cpu及256分辨率。比较网格质量时保存这组配置/checkpoint、等值面参数、有效网格数、顶点数与后续绑定步骤；MANO模型依照其独立许可取得。

## Extend3D：阶段预算与网格后处理

[Extend3D示例入口](https://github.com/SNU-VGILab/Extend3D/blob/main/example.py)默认width=2、length=2、div=4，SS设置iterations=3、steps=25、t_noise=0.6、t_start=0.8，SLAT设置steps=25，两个阶段batch_size均为1。将这些入口预算与实际活跃patch数、每步Adam迭代、峰值显存和各阶段耗时一起记录，比较面积扩展和重叠密度。生成后，示例分别保存Gaussian PLY、渲染视频与GLB；GLB采用simplify=0.9和texture_size=1024。几何评价同时保留优化后原始mesh与简化导出mesh，分别报告预处理、SS、SLAT、渲染和导出耗时，连同输入、预训练模型及参数摘要对应每次运行。

## BiMotion：统计版本与输出帧协议

[BiMotion的mesh入口](https://github.com/wangmiaowei/BiMotion/blob/main/demo_evaluate_mesh.py)将最长包围盒边归一化为1.8，导出时用保存的中心与尺度恢复坐标；VAE、DiT和motion/static均值及标准差组成同一版本配置。脚本默认seed=3407、采样长度20，README示例显式采用seed=0；当前mesh采样调用使用guidance_scale=3.0。16个三次样条控制点在[0,1]上按T个时刻取样，保存序列前拼接输入初始帧。比较时分别计量输入帧、样条采样帧和实际有效文件，核对端点重复，并固定物理时长与帧率。发布时按[MIT正文](https://github.com/wangmiaowei/BiMotion/blob/main/LICENSE)保留版权和许可声明，源资产与模型条款分别记录。

## SAGE：物理协议与运行版本

[SAGE当前物理协议文档](https://github.com/NVlabs/sage/blob/main/.agents/skills/sage-physics-critic/SKILL.md)将物理参数、预沉降和稳定判据分开配置。isaac:realistic说明采用摩擦系数0.5，先沉降3秒并写回姿态，再测试5秒，以1厘米位移和5度转角为界；论文的120步、0.2米与8度设置单独保留。评价时记录沉降前后场景、自由刚体分母、壁挂固定对象、碰撞几何、时间步长及final/peak测量方式，同时报告对象数和逐场景均值。多critic配置还需保存all/any组合方式与姿态写回来源，并核对候选筛选、增强路径使用的Isaac协议。[客户端说明](https://github.com/NVlabs/sage/blob/main/client/README.md)将模型选择和task/layout/model/token记录纳入运行信息；据此配对保存模型、提示词、资产版本和端到端预算。

## MeshRipple：缓存分层与解码预算

[MeshRipple固定源码](https://github.com/MayMhappy/MeshRipple/tree/2ada1e283638c6be36d97727200995beb668c308)将初始化序列处理与单token更新分开，后者按3和9个token的边界调用不同尺度的数学分支。比较效率时分别记录点编码、prefill、编译与预热、稳定解码及导出耗时，并分层核对KV分配与reset。该快照的NSA上下文块将缓存初始化返回值设为0，其他层缓存按各自实现记录；模型cache_size保存初始化返回值之和。GPU峰值另按层状态、全局布尔attention mask、保留的logit向量和编译缓存测量，连同有效生成面数、上下文窗口、量化与root干预设置报告。

## NI-Tex：三阶段视图与纹理预算

[NI-Tex固定推理入口](https://github.com/SII-Hui/NI-Tex/blob/20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83/inference.py)依次调用几何视图选择/渲染、扩散与UV烘焙，入口设置最多10视图、2048渲染分辨率、4096纹理分辨率，默认seed=42、orth_scale=1.35，并启用超分增强。比较成本时分别计量模型载入、扩散、超分、烘焙和OBJ/GLB转换，并将该入口预算与论文IQA迭代视图预算分别记录。阶段间按camera ID对齐法线、位置、albedo、MR及权重，保存bake_weight.txt、两次UV包装结果和checkpoint键清单；按实际可用视图与通道记录烘焙覆盖及误差，连同增强开关报告最终纹理评价。

## MajutsuCity：阶段调度与逐资产验收

[MajutsuCity固定控制器](https://github.com/LongHZ140516/MajutsuCity/blob/8cd8c9847f901f087f16e7993c869e1077bad5f5/scripts/run_city_asset_pipeline.py)在phase模式下依次等待Qwen图像、Shape和Paint各阶段的并行worker完成，按风格与建筑ID分配任务；另一个执行分支按风格串行处理。比较吞吐量时保存execution-order、worker/GPU映射、计划资产数、模型载入次数和阶段耗时，并逐建筑记录复用、重试、失败及有效几何输出。pipeline_manifest.json中的状态对应进程阶段；将这些状态与逐资产网格、材质和VLM验收结果分别计量。为提示词、输入图、点云、模型和产物补充内容摘要，使续跑、覆盖与跳过已有结果的成本具有可比来源。

## Easy3E：输入对应与源码许可

[Easy3E示例入口](https://github.com/linchanyi/Easy3E/blob/main/inference.sh)使用原始视图ID“012”，将cfg_src=5.0与cfg_tar=5.0传给几何编辑流程；论文中的目标CFG范围仍按实验设置记录。案例按同名条件图与3D遮罩组织，比较时固定原始相机、模型坐标、遮罩、编辑图和预处理版本，分别测量编辑区域达成、保留区域形变与纹理质量。预算分开记录Blender预处理、几何求解、SLAT重绘和论文纹理细化阶段。源码按[MIT正文](https://github.com/linchanyi/Easy3E/blob/main/LICENSE)保留版权与许可声明，TRELLIS、模型和源资产使用各自条款。

## Lyra：版本组件与预算对应

Lyra原版与Lyra2采用独立论文ID和模型版本；原版的冻结GEN3C视频生成、RGB解码、3D Gaussian解码、剪枝与渲染分别记录版本和耗时。将输入源ID、相机轨迹、静态/动态任务及反向视频增强写入同一实验清单，按共享源聚合观测，并配对记录剪枝前后的原语数、解码峰值和渲染预算。发布资源时按照[源码Apache-2.0正文](https://github.com/nv-tlabs/lyra/blob/main/LICENSE)保留许可证、修改说明和适用归属声明；每个模型版本、GEN3C及第三方组件分别对应其许可与内容摘要，便于在相同生成观测和计算预算下比较重建质量。

## MatLat：相机、UV与材质导出

[MatLat固定纹理管线](https://github.com/KAIST-Visual-AI-Group/MatLat/blob/a0ce5d359bb58cad503099d109955b1c88dbab05/mcgen/utils/texturing/pipeline.py)默认使用6个正交相机与4096 UV分辨率，内部将方位角偏移−90度。投影调用传入视角余弦阈值0.2、深度梯度阈值0.1和混合指数3；比较时保存网格归一化、朝向、UV、相机与可见掩码，并在相同坐标尺度下报告覆盖率和接缝误差。分别记录视图上采样、UV网络修补与view inpaint开关及耗时。可选normal输入经几何切线空间、世界空间与UV切线空间转换，ORM输出首通道设为1；将这些导出处理与五通道材质生成、20视图评价及c-PSNR协议分别计量。

## AR3D-R1：组内顺序与渲染预算

[单阶段训练器](https://github.com/Ivan-Tang-3D/3DGen-R1/blob/204b808ce041feaa80f497096aaa10365a76b390/src/gen3d-r1/src/open_r1/trainer/grpo_3d_trainer.py)按每prompt的G个描述、每描述H个对象组织连续组，H默认1；奖励以G×H分组，在本地计算均值和std后加0.0001稳定项归一化，跨进程gather用于后续指标汇总。比较时保存prompt/description/candidate/view ID及rank分片，并单列单候选、零方差、空视图和judge异常。该生成函数先渲染60帧RGB与60帧法线，再默认选6个RGB视图评分；将解码、SLAT生成、两路渲染、各judge与反传分别计时，按有效对象数报告预算。论文双阶段Hi-GRPO的高低组、λ反馈和更新配置继续独立记录。

## FreeScale：评估参考与增强预算

[FreeScale固定评估入口](https://github.com/mvp-ai-lab/FreeScale/blob/a7c466d5aa93c957cf391494a75e4733e2cec371/gaussian_splatting/conerf/evaluators/active_evaluator.py)将查询相机与训练相机计算WIoU对应，参考图从训练相机列表中选取。DIFIX调用采用1步、timestep=199、guidance_scale=0.0，颜色校正参数默认color_correct=False；所选函数在val分支计算逐视图PSNR、SSIM与LPIPS，再取视图均值。test分支返回(0,0,0)并保存增强图像，分别记录图像生成状态与实际评分来源。比较时保存split、查询/参考ID、输入渲染、增强输出和每视图指标，并将评估阶段的查询位姿用途与增广候选生成分别记录。将参考匹配、DIFIX增强、训练与指标计算分项计时，按场景聚合并保存独立迭代记录，便于核对覆盖与质量之间的变化。

## BrepGaussian：特征训练与组件许可

[BrepGaussian固定第二阶段入口](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/GS/train_stage2.py)读取第一阶段checkpoint的高斯状态，再由restore为extra_features随机初始化，并为该参数组建立Adam。调用设置每mask 64个锚点、8个负候选、triplet margin=0.3，第二阶段15000次迭代，默认第一阶段checkpoint编号30000。比较几何固定条件时同时保存参数组、梯度设置、mask版本、损失调度与checkpoint来源，并将阶段初始化和阶段续跑分别验收。所含[rasterizer许可正文](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/GS/submodules/diff-surfel-segment-rasterization/LICENSE.md)规定研究/评估用途、商业使用另行授权及分发保留许可和归属声明；BRep拟合、其他组件和输入资产分别记录其条款。

## IterCAD：采样预算、指标人群与续跑

[IterCAD评估指南](https://github.com/KnowledgeXLab/IterCAD/blob/main/eval/README.md)将重复采样与多轮反馈分别设为pass_k=2、max_turns=5；默认4个worker，建议上限8个。比较时保存每次尝试的任务ID、结束状态、CD与轮数，并记录最佳候选的选择规则。指南按最终状态定义成功，并对成功样本汇总mean/median CD；评测表同时保存全任务数、成功数和有效CD数，延续CD-TR的全样本分母。续跑沿用run_id、gen_model、output_dir并跳过已完成uid，配套保存配置、模型和数据版本。[完整许可](https://github.com/KnowledgeXLab/IterCAD/blob/main/LICENSE)为Apache-2.0，署名2026 IterCAD Authors；分发时保留许可、修改与归属声明，bundled ms-swift条款分别核对。

## LabBuilder：批次纳入与预算

[LabBuilder归档批处理入口](https://github.com/che-0212/LabBuilder/blob/122fe2f445d55ac46e2e33bfd769320849d2d985/scripts/batch_optimize_layouts_parallel.py)先匹配协议，再提交布局优化任务；summary的total_layouts统计已提交任务。比较时同时报告发现布局数、协议匹配数、提交数和验收输出数，保留缺协议的布局清单。包装器以子进程正常退出且目标文件存在标记success，几何、导航和约束评分分别保存。所选CLI默认5轮并开启skip_semantic，默认150个worker且要求至少100个；记录实际并行度、模型、温度和语义评分开关。将并发批次总耗时、按提交数均摊耗时与逐布局延迟分别报告，便于比较完整评分条件下的预算。

## WonderZoom：持久化与训练恢复

[WonderZoom归档模型入口](https://github.com/jin-cao-tma/WonderZoom/blob/c23184a6504f078d85a80b0788f773af44620306/scene/gaussian_model.py)提供训练capture/restore与场景save/load两套状态接口。capture携带优化器状态；场景保存携带尺度边界、可见性掩码和标签，并先合并当前与先前点集。合并过程将点集设为可训练，满足已有优化器和训练参数条件时重建优化器；load重新构造可训练Parameter。比较持久化结果时，按原语ID核对保存前后的坐标、颜色、native scale、尺度边界与掩码，保存训练分组及恢复配置；分别验收重载后的画面一致性与继续训练轨迹，并标明实际调用位置。

## Nestwork：缓存、划分与预处理条件

[Nestwork归档预处理入口](https://github.com/shuhanmomo/Nestwork/blob/32878735a20217df5688fb6953963c9f2fe75e8a/preprocess/front_graph/preprocess.py)将原始场景、过滤后house unit、房间与家具节点、输出ID列表分阶段组织。unit缓存按文件存在性与recompute开关复用；比较数据版本时保存输入清单、过滤配置、家具上限、朝向目录和缓存指纹。有限长度ID列表通过逐次random.sample生成，单次调用内采样唯一unit；训练、验证和测试划分另附互斥ID清单及源house映射。CLI默认输出all列表并采用seed=0，朝向处理在unit缓存读取之后运行。记录随机种子、输出阶段、朝向修正记录与最终ID集合，将论文划分、抽样子集和缓存复用条件分别对齐。

## HilbertGen-3D：条件来源与样本身份

[HilbertGen-3D固定采样入口](https://github.com/shixuanli01/HMC-DiT3D/blob/5d40078e9f1e39f7b2ce4a719326efbc888574d2/src/hmc_dit3d/train/sample.py)的bank分支有放回抽取条件，记录bank索引、model ID、源路径与checkpoint步数，并从同一源路径加载随附reference的前sample_size个点。比较生成分布时分别保存条件bank的训练来源和独立评测reference的split、点选取及ID清单。VAE分支以reference_model_ids保存评测身份；旁路manifest按model_ids列表与batch长度一致时写出，完整payload承担条件来源和checkpoint等元数据记录。验收时按分支核对payload字段、逐行身份、重复条件比例和文件指纹，再将其映射到论文bank/VAE表格的实际配置。

## LaviGen：训练分组与导出版本

[LaviGen固定Stage2训练入口](https://github.com/fenghora/LaviGen/blob/b96c0890fbb118e1d561a47cd98c682c08fde619/trainer/system_qwenvoxel_layout_dualTeacher.py)将student的Transformer/connector与fake-score模型分为2个AdamW参数组，按global_step与更新比率切换训练分支。所选配置使用更新比率5、student学习率2e-6、critic学习率5e-7，EMA权重0.99并从第200步开始。导出时临时置换Transformer的EMA参数，另存custom adapter，随后恢复训练参数。比较蒸馏版本时保存base、object teacher、scene teacher与fake-score的checkpoint指纹，区分训练恢复、EMA推理导出和实际启用的损失路径，并核对训练步数与执行框架。

## Gen3R：验证子集与恢复配置

[Gen3R固定adapter训练入口](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/train_geo_adapter_pl.py)分别接受预训练adapter初始化和Lightning checkpoint续跑。优化器使用adapter参数，保存时state_dict保留model前缀；VGGT/Wan版本与运行配置配套记录。验证数据目录由训练路径中的train替换为test得到，再按分布式world size选择列表前缀；训练可随机抽帧间隔，验证固定间隔并从第0帧开始。比较KL与重建损失时保存实际验证视频/帧ID、world size、采样规则和权重配置，将训练期验证子集与论文完整评测人群分别汇总。

## MeshMosaic：拼接版本与修复状态

[MeshMosaic固定推理入口](https://github.com/Xrvitd/MeshMosaic/blob/389367bdbe936fd938bfef15e0c2432ce25a6d20/sampleGPCBD.py)分别输出patch、累积拼接与修复后网格；后续patch读取异常会进入跳过分支，修复异常时则回存原始拼接网格。比较接缝与拓扑时，保存预期/成功patch ID、修复状态及所用输出版本，再对相同顶点和区域评测。所选CLI默认4次重复、16384个条件点和temperature=0.5，seed=-1选择随机路径；逐patch记录采样预算、终止状态和重复编号，将生成、拼接与修复耗时分项汇总。

## NAS3R：相机优化与分数身份

[NAS3R固定测试入口](https://github.com/ranrhuang/NAS3R/blob/6cf00624e780db977f50ca25a258ae9f24067518/src/model/model_wrapper.py)按estimating_pose与estimating_focal分支选择预测或提供的相机参数。align_pose开启时，以目标RGB的MSE/LPIPS优化目标外参，再渲染评测图像；相机误差记录沿用初始预测外参。比较时分别报告原始预测相机渲染、目标相机渲染和图像优化后的相机渲染，保存alignment步数、学习率及前后位姿。逐scene分数记录首条条目，配套保存完整scene/context/target ID与重复次数，再核对图像指标和pose AUC各自的人群与聚合。
