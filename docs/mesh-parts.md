[返回论文目录](../README.md)

# 直接网格、拓扑与部件结构

部件可分、表面距离小、拓扑正确和能交互使用，是四个不同的目标。

| 方法 | 生成结构 | 结果与预算 | 适用边界 |
| --- | --- | --- | --- |
| [MeshFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) | MeshVAE连续表示顶点/法线/边，邻接距离恢复三角面 | CD2.45×100；约nv/4 latent；1.2秒为特定batch平均协议。 | 小边界修补与三环假设不保证一般拓扑；私有600K数据限制等预算复现。 |
| [FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) | 结构化推测并行草拟face/vertex/coord，再验证和修正标签 | 1.1→1.6B：98.6→180.4 TPS；小模型CD .137→.140退化。 | 联合训练与额外参数后的输出分布不等价于无损推测；仓库目前仅文档。 |
| [PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) | 部件AR、部件内双向离散扩散；依赖PartField排序 | 默认每part1024步；63.8→17.1秒需减至256步且CD变差。 | HSSD CD5.364弱于Tree4.522；不能宣称各数据集几何全面提高。 |
| [UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) | 整体Geom-Seg VecSet＋局部canonical/global双空间细化 | CD .72、F1 92.21；IoU21.99低于XPart31.95。 | 合并mesh、四旋转取优抹去部件与姿态问题；不是部件语义准确率。 |
| 评价缺口 | CD/F1仅测表面邻近 | 需列阈值、单位、点采样和是否逐部件匹配。 | 加非流形率、自交/开口、语义匹配及关节运动测试，避免以整体几何替代结构。 |
| [FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) | 主Transformer每面1token，面内CausalMLP仍9坐标AR | ToysHD .067/CD .033；主序列.11。 | 81×是主attention的理论计算量缩减，不是端到端时间。图生量化尚不足。 |
| [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) | 分级voxel-index顶点＋surface scaffold | 压缩.18；cross-KV26.8→30.7token/s；NC .732略弱于Silksong .734。 | 输入包括surface体素和局部特征；顶点近表面不等连接无自交。 |
| [MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) | patch局部量化、GRU边界、全局点云与量化补偿拼接 | Thingi CD_L2 .052/EF1 .271；ShapeNetHD .037弱于BPT .017。 | 每patch额外16384条件点；远程对称和全局拓扑不由局部边界自动保证。 |
| [MeshRipple](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) | frontier BFS约束root扩展＋NSCA历史访问 | denseCD48.73较好但HD .1057差于DeepMesh .0893。 | 5K面NSCA更慢且精度略低；100K是资源实验，主生成上限20K。 |
| [Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) →[Instruct-Particulate](https://arxiv.org/abs/2606.14699v1) | 从自动结构估计到显式关节tree/type/文字/点条件 | Lightwheel mesh模式mIoU .576→.724；GT条件.821。 | 额外GT条件不能当同信息；尚缺仿真物理属性和全运动路径无碰撞证明。 |
| [CRAG](https://proceedings.mlr.press/v306/jiang26ab.html) | 共享TripoSG VAE＋组装SE3/整形flow双向交互 | 无图完整PartNeXt PA61.67优58.19，但CD3.31差3.10。 | 必须匹配有无图/缺件；生成评4626与组装3903不是同一测试集。 |
| [DuetCrafter](https://arxiv.org/abs/2612.06105v1) | 整体四视→部件生成→接触对齐/ARAP | 16例，Geo .822优Procedura .770；无ARAP的Sem略高。 | 4步仅单part学生；几何工具和代理调用仍有成本，视觉judge不是碰撞验证。 |
| [TopoRefine](https://arxiv.org/abs/2612.05606v1) | 修坐标/局部顶点数后重建三角连接 | TaoFlowForge CD3.368→3.138；MeshFix Euler更低却删除大量表面。 | 低Euler差不等拓扑正确；前缀slot和GT-count训练/预测数量推理分开。 |
| [A3PL](https://proceedings.mlr.press/v306/guan26g.html) | token概率×GT数值，经PLM给几何梯度＋GCO | Text2CAD IR3.57→1.96，mean CD30.50→22.78。 | 该软数值不是全词表期望；teacher forcing监督不等推理访问GT。 |
| [CADFit](https://proceedings.mlr.press/v306/nehme26a.html) | 草图先验筛选＋IoU/内核候选验证＋残差布尔 | ABC Hard IoU .662优Cadrille .438；Hard先验加速2.9倍。 | 重建程序而非任意创作；有限操作集/预处理、kernel与上游预算要列。 |
| [PhysForge](https://proceedings.mlr.press/v306/yang26cf.html) | 离散物理蓝图＋几何/关节联合flow | 全类axis/pivot .164/.096，340关节实例。 | 150K PhysDB不是150K精确关节轴；语义物性和真实动力学不可混同。 |
| [Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) | 骨架/蒙皮→SLAT组合→风格外观 | 30自动例、10人评例；hard分类8%/LLM11%失败分列。 | 可骨架化先验、上游资产质量与小样本偏好限制；非严格连接/rig验证。 |
| [SPADA](https://proceedings.mlr.press/v306/zheng26q.html) | 参数化多文件程序＋黄金几何/约束测试 | 装配APR41.9%远低于程序有效97.6%。 | 自己的测试过了不等benchmark全过；机械可制造性超出有限测试。 |
| [FutureCAD](https://proceedings.mlr.press/v306/li26jd.html) | 生成feature程序时查询当前B-Rep边面 | 高级IR1.01%，primitive F1仅50.23%。 | 可执行与选对操作对象是两层；R-F1高也可能几何或参数不对。 |
| [Nexus](https://doi.org/10.1145/3811344) /[Meshy T2](https://arxiv.org/abs/2607.28675) | 显式顶点/边/面flow，对照半边后继和开放边；连接分量不等语义部件。 | [Nexus](https://doi.org/10.1145/3811344) ≤20K面约60秒；Meshy image约6秒/115样本，输入与预算不同。 | 无自交、制造可用、语义分部和可动关节均不能由CD或闭合率单独证明。 |
| [BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) | 50视图+人工SAM面片修正学Gaussian，几何拟合/求交组成B-Rep。 | 面片F1 .9040、边F1 .9301；曲线CD5.01优于5.42，曲面4.90差于3.38（表倍率）。 | 人工约3分钟/物体；非一一面片匹配，主文未给完整拓扑有效率或测试对象分母。 |
| [SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) | 结构化裁片→GIM→DPT连续几何，再remesh/缝合。 | 主表MMD5.31/COV .68；全链14.78秒，含MLLM9.93与后处理4.83。 | 0.02秒只是DPT阶段；当前仓库H100复测5.49不是论文5.31，衣片结构不等材料/动态仿真。 |
| [FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) | 多视RGB/normal联合扩散，canonical mesh + 视角变形与共享UV。 | THuman CD .817对PSHuman1.133；A6000约5分视频+2分mesh+10秒UV。 | 最终选择正面变形mesh；canonical分离并无唯一性保证，动画rig外接，不是实时4D捕获。 |
| [SARe++](https://arxiv.org/abs/2612.05199v1) | 保持碎片几何的合成纹理与对齐latent；reward-guided rigid flow。 | RePAIR PA66.89/CD6.85对SARe24.68/22.36；5120查询约0.9秒。 | reward使用GT监督，非无标注自验证；四项奖励的精确权重另见补充说明，不能仅按正文重建全部训练配置。 |
| [MoCA](https://neurips.cc/virtual/2026/poster/153055) /[StructParts](https://neurips.cc/virtual/2026/poster/153133) | 组件压缩路由，对照局部/全局RoPE复用完整shape先验。 | [MoCA](https://neurips.cc/virtual/2026/poster/153055)物体CD .1010，但Self-IoU .0125劣PartPacker .0120[StructParts](https://neurips.cc/virtual/2026/poster/153133)单图CD .045劣X-Part .043。 | GT部件布局、预测scaffold、实例mask及专业训练数据不同；整体CD可能掩盖part错配。 |
| [TOPFlow](https://arxiv.org/abs/2611.37005) /[Rattan](https://arxiv.org/abs/2611.36991) | 非空占据后验均值的连续flow，对照跨深度离散octree/edge增长。 | Toys40K CD分别2.07/1.46；均以控制重实现[Nexus](https://doi.org/10.1145/3811344)作为主要对照，非官方checkpoint。 | [TOPFlow](https://arxiv.org/abs/2611.37005)精确仅局部有限求和[Rattan](https://arxiv.org/abs/2611.36991)边只能增加，3-clique可能非面且无朝向。 |
| [BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) | 固定mesh顶点位移转16控制点B-spline，形状/text条件flow再回投轨迹。 | A1004.383秒，20例感知/人评；SC .948稍低 .951但动态.800高 .100。 | 任意输出帧数是重采样，不是无限动作规划；固定拓扑、不保证真实关节/动力学。 |
| [ArtiCAD](https://arxiv.org/abs/2604.10992) | 早期connector规划+FreeCAD树形关节，局部回滚和经验good/issue检索。 | 120任务编译100%；去经验重试3.1→4.4，但Detail2.94略优full2.92。 | 运动judge关键帧不等全程碰撞或载荷验证；不采用缺概率假设的普遍重试复杂度保证。 |
