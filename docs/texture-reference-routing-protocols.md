# 纹理参考路由与评测条件

## 先匹配参考接口

[CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html)从逐实例分配的参考图优化场景纹理；[MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html)以生成多视图作为UV扩散语义prompt；[CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html)在多视图阶段通过几何和部件组路由参考信息。参考内容、分配信息和几何条件定义不同控制接口。

| 工作 | 给定结构与参考 | 评测总体和预算 |
| --- | --- | --- |
| CustomTex | 已展开UV/分实例场景，逐实例图像分配，随机view RGB/depth/mask |10场景，5000预采样相机，30000优化迭代，单A800每场景约48小时，4096方图纹理。 |
| MV2UV | 已知mesh/UV与单参考图；MV-Adapter先生成六view | 端到端200GSO/200DTC，rendered-condition重建/冲突和10遮挡例另列；六768方图、1024方图UV。 |
| CaliTex | mesh几何/PartField组与参考，含姿态不匹配 |80K训练对象、六768方图，测试每mesh32albedo视图；LoRA16、约600GPUh，25人1–5评分；主文未列测试对象总数。 |

会议论文提供筛选子集和上游资产定义；保留mesh/scene ID、来源权利、UV处理、保留成员和渲染数。场景、对象、视图与人评条目是不同单位；条件分配与观测预算随架构一并匹配。

## 对照参考信息路由的层级

CustomTex在cross-attention内用实例mask，再交替优化texture与LoRA。“去feature mask”变体改在预测noise层mask，仍有mask；“去multi-reference”提供拼接图，仍有参考内容而分配更隐式。这是具体接口替换，与删掉全部mask/参考分开。

完整图参考CLIP-I/CLIP-FID0.797/106.229，对noise-mask0.743/111.205、拼图0.757/109.243；外部图像baseline也接拼图。新实验先固定逐实例分配接口测feature路由，再单独比较分配信息对可控性的贡献。

MV2UV把坐标/normal编码加到query/key，为view和UV token提供可学习几何偏置；CaliTex按20个PartField组限制跨view，边界token可多归属、视内仍全attention。按各自暴露的粒度比较：位置关系、部件归属和精确可见表面对应。

## 保留约束实际作用的阶段

CaliTex先在single-view网络全attention混合reference/condition/noise；CRA在后续multiview阶段分condition-reference和noise-condition路径。多视图限制是具体架构选择；若要讨论全流程信息隔离，还需包括前阶段与跨block更新。实现时记录重叠token合并和组归属。

CustomTex冻结SR先验，其梯度仍更新texture；前5000步禁用SR，之后权重1.2。去SR使CLIP-I/CLIP-FID0.797/106.229→0.736/118.247。48小时预算计入逐场景texture、交替LoRA与参考构造；文本比较还有参考图prompt构造路线，记录该路线，不据此推断单一组件直接输出像素。

## rendered条件重建与生成条件测试分开

MV2UV端到端GSO FID24.4对MV-Adapter24.7、DTC26.4对28.4，使用前置生成多视图；重建/冲突表使用六个rendered view。后者GSO换backview后PSNR25.7→25.5、FID3.32→4.03，3.32与24.4的条件难度和总体不同。

rendered-condition消融GSO PSNR：去位置13.6、去reference attention18.9、去UV attention21.5、完整25.7；10例遮挡FID67.5对123.6属于专项小总体。扩展测试时保留对象/区域选择，按对象估计不确定性。

## 一致性同时配参考忠实度和材质范围

CaliTex MV-MSE0.0384对去part0.0415、去CRA0.0403。随协议保留对应pixel有效阈值、可见性、eligible pair与pixel/pair聚合；常量颜色也可跨view一致但失去细节，因此同时检查LPIPS、参考对齐和表面/UV接缝。

CustomTex Q-Align是学习式质量/审美指标，CaliTex25人评分是另一种测量。MV2UV重建、CustomTex场景参考相似度、CaliTex32view albedo忠实度各属不同总体。现有主评测以RGB/albedo外观为主，PBR roughness/metallic/normal和新照明需要明确通道/光照协议。

发展线是更显式的对应分配：实例→参考、view→UV位置、跨view部件归属。固定分配与几何条件，逐项替换路由，分别报告参考忠实、遮挡、一致性和完整资产成本。

## 跨帧服装条件和预测误差选视图

[NI-Tex](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html)参考另一帧的照明图，按Fig6以目标帧normal/position和PBR监督。BEDLAM跨帧共享albedo，roughness为合成U[0,1]、metallic0；跨拓扑编辑图只在适合的通道上监督。UQ回归SSIM派生误差，再增选视图和加权烘焙；误差分数与概率校准、argmax视图索引与质量指标分别解释。KID0.0364/FID237.59来自10对象/10图prompt，多视图和42seed设置仍需按对象分组。

## 约束粒度、条件冲突与刷新范围

- [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html)的mask指定实例参考归属，[MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html)用坐标/法向特征学习跨UV岛关系，[CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html)以20个模型parts约束跨视图交互。比较时固定mesh与观察证据，分别构造参考错配、背视图冲突和重叠part边界；同时报告参考忠实度、投影对应误差、UV接缝和完整运行预算，才能判断改善来自更强条件、学习到的几何偏置还是显式交互范围。

### CustomTex：设置与条件

同SceneTex的10个3D-FRONT场景，已给几何/UV/实例；5000预采相机、30000迭代，单A800每场景约48小时、4096²。前5000步禁SR，后权重1.2。外部单图baseline接拼图，本文接逐实例参考；文本比较另经论文GPT-4v参考prompt构造路线。 纹理场与LoRA的学习率分别0.001/0.0001；前5000步t均匀采样于[0.02,0.98]，随后逐渐移至[0.02,0.5]。GPT-4v路径按文中“reference image prompts”描述保留，额外图像生成后端及提示构造成本需随实验设置列出。

每场景48小时、实例/UV供给纳入完整预算；与拼图baseline的条件接口差异随结果列出。文本路线另有参考构造及先验/成本。仅RGB/albedo，PBR通道与新光照另测，10场景和学习式外观指标的总体有限。

### MV2UV：设置与条件

MaterialAnything/Objaverse约80K，合部件并xatlas重展UV，六768²view/1024²UV；lighting和MVAdapter redraw按所述20%概率增强。端到端200GSO/200DTC用生成多view；重建/冲突另用六rendered view、26周围测试view，backview以strength0.5重绘。遮挡仅10例；主文未列完整GPU/训练步/全耗时。 MV-Adapter redraw强度取[0.1,0.25,0.5]；照明增强与redraw分别有20%采样概率，联合抽样关系需由具体训练配置说明。两项实验保留生成条件和真值渲染条件的标志，KID显示单位为×10^-4。

rendered条件重建和单图经生成条件端到端分开；10例FID总体小且未给不确定性。几何attention偏置不保证精确对齐；SDXL VAE会模糊文字。前置多view与UV准备计入成本，RGB纹理评测和全PBR恢复分开。

### Fast3Dcache / PCSC+SSC：设置与条件

单RTX4090/FlashAttention；Toys4K筛71对象×12固定视图=852单独输入的图像条件，来自同对象的视图相关。单位立方体归一化+ICP、F阈值0.05。只测初始稀疏结构阶段，SLAT/纹理/完整资产链另计；表吞吐单位保留iter/s。

缓存近似有质量变化；斜率、刷新间隔和后段比例需校准。公式与选定实现将c_t用于缓存/跳过token数量。FLOPs更低的DSO τ8实测吞吐略低于τ5；结构阶段倍速与全资产端到端倍速分别报告。 固定commit selector以每token连续缓存计数和阈值3触发重算，acceleration权重0.7；Phase3另有每3步全纠正的默认配置。将论文Phase2每τ=3/5/8步全刷新与逐token最大stale age分别记录，源码参数到各表格设置的映射需逐配置明确。

### CaliTex / PAA + CRA：设置与条件

80K ObjaverseXL/Texverse、六768²及随机参考；FLUX.1-Kontext/LoRA16，8GPU约600GPUh。每mesh32albedo测试view，角色随机姿态参考/A-pose目标；25人1–5评分。主文未列总测试对象数、完整采样预算或MV-MSE数值对应阈值。

20模型分区可能过/欠分且token可重叠，部件关系比精确点对应更粗。前single-view全attention使阶段性CRA不等全流程reference/noise隔离；albedo和人评与全PBR/重光照分开。

