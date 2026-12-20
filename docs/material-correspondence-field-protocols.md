# 材质通道、对应关系与属性查询

## 先匹配观测和输出接口

[MatLat](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html)给定mesh和文本生成PBR视图，再投影到几何；[TEXTRIX](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html)由规范参考图与几何条件生成近表面属性grid；[MatSpray](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html)从多张实观测图经逐对象优化重建Gaussian材质。生成纹理、标签预测和逆渲染比较都保留供给信息。

| 工作 | 数据/条件单位 | 输出与预算 |
| --- | --- | --- |
| MatLat |40723训练PBR资产、每个26视图；128保留mesh、各20评测视图，给定mesh/文本 | albedo/roughness/metallic五通道，六视图生成与投影；VAE/flow200K/20K，Frozen-VAE分配45K flow步匹配论文所报训练计算。 |
| TEXTRIX | Objaverse来源2048方图目标、给定几何/规范图；随机/复杂分割各100mesh |1024³空间稀疏grid→128³、16通道latent，15推理步；纹理/标签/PBR各按任务评价。 |
| MatSpray | ARIA17对象，每个100训练/200评测视图；NAVI实物平均27视图 | 逐对象逆材质重建，RTX4090上几何30K+材质10K步；重光照和消融子集分别记录。 |

会议论文提供筛选集合与来源入口。按对象ID、来源版本保存资产权利，代码/数据/权重许可分开；一个mesh的20渲染视图仍是同一资产的相关观测。稀疏grid分辨率、占据voxel数和内存分别计量。

## 分布相容和空间局部分开约束

MatLat围绕冻结albedo后验学习材质残差，KL鼓励与图像预训练latent相容，配对crop重建鼓励token与像素局部对应；correspondence-aware attention再在可见同表面窗口交换特征。分布和空间对齐使用不同接口。

[固定作者编码器](https://github.com/KAIST-Visual-AI-Group/MatLat/tree/a0ce5d359bb58cad503099d109955b1c88dbab05)用缩放mean offset与相加log-variance offset。原始logvar残差0对应标准差倍率1；映射到论文后验时保留mean尺度、base标准差和方差裁剪，零原始残差与零后验方差区分。代数对应与具体配置/checkpoint是否产生论文表是两项证据。

MatLat c-PSNR21.934，去CAA为18.687、去locality为19.437，按论文对应协议做同题比较；精确聚合/eligible需配套指标定义。单latent34秒、Frozen-VAE111秒，重复测时时硬件和完整流程边界一并保留。

## 材质误差与渲染图分布分别报告

MatLat shaded CLIP-FID3.083优于MaterialMVP6.309，metallic RMSE0.134略高于0.133，roughness0.158高于MeshGen0.143；Inception KID1.327也高于Frozen-VAE1.052。通道误差、渲染分布、文本对齐和跨视图一致性可有不同趋势，随分数保存embedding空间和材质通道。

MatSpray ARIA重光照PSNR27.282优于ExtR3DGS25.483，roughness PSNR15.331低于IRGS16.182，而SSIM0.820高于0.744。外观匹配仍可有材质/照明歧义，因此同照明/观测条件下同时比较通道和新光照渲染。

MatSpray metallic的有限均值27.202排除了零误差/无穷PSNR对象，复用时保存被排对象ID和数量，并分别汇总有限和完美病例。消融29.164来自独立子集，与17对象总体27.282分开，分数旁保留总体身份。

## 输入视图和不可见视图分别评价

TEXTRIX正面PSNR30.0985对TRELLIS25.5405，去稀疏条件24.3984，衡量的是输入对齐视图保持；新视角CLIP/FID是另一个端点。MVAdapter增量CLIP-FID21.9120→21.7571。成本和接口保留规范图生成器、几何位置图、稀疏投影、VAE与最终UV查询。

标签任务的复杂组mIoU60.82优于PartField51.79，随机组72.26低于74.63；两组各100mesh，组间重叠与精确训练测试成员另列。彩色标签、上游mask/合并、最终聚类定义了独立训练任务，主文颜色/标签表与PBR逐通道准确率分开解释。

## 同时检查属性场查询

固定坐标原点、grid分辨率、稀疏单元可用性与UV→表面映射。八角点插值应保持常量场并恢复角点值；局部坐标均0.25时，常规下/上角点因子0.75/0.25的权重和为1。常量属性算例可将查询归一性与生成质量分离，再测接缝、薄结构和跨多个voxel的大平面。

MatSpray的softmax将每个融合通道限制在已投影视图值的凸包，约束漂移同时也保留全视图共同偏差的限制。MatLat的几何对应和TEXTRIX的同空间条件提供不同一致性接口；在相同几何/观测预算下，分别报告通道误差、保留视图表现、查询正确性和完整生产成本。

## 用连续颜色场分离纹理表示与生成

[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)用点到体素attention把原色/位置/法线编码为稀疏颜色场latent，并用同一encoder对白色点云编码几何。先几何→albedo、再albedo→roughness/metallic，材质输出以同一查询场烘焙到UV。与MatLat多视生成/投影及TEXTRIX属性grid相比，比较轴包括采样信息、几何条件、输出通道、场查询和最终烘焙。

约1M训练资产的VAE用约2M点，缓存latent用约5M点；64³到128³的latent分辨率与点数各自统计。Table2已知纹理重建PSNR34.62，对TRELLIS-RF128*的23.07，其中*由64模型直接升分辨率；该差值与新纹理生成的质量分开。Table3固定128分辨率，将20480点增到4096000点，PSNR26.07→34.45，显示观测密度本身也影响表示评测。

约800个商业生成mesh来自200张参考图，渲染3规范视图。先按参考图分组估计不确定性，再按mesh汇总。unshaded FID107.46优于MaterialMVP113.20、略差UniTEX106.45；20名用户每人30例，600次三选一选择中Lafite占58.5%。保存光照、roughness、metallic和相机配置，匹配PBR与默认材质的shaded比较。将颜色点采样、latent缓存、field查询和UV超采样烘焙计入系统成本。

## 几何和颜色共编码的对照

[NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html)让几何latent作为颜色encoder query，以RoPE和逐token通道条件进入DiT；[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)则复用白色点云encoder形成几何条件。比较时保持mesh/参考图、采样密度、latent token数和输出通道相同。NaTex6144→24576 token的点PSNR28.74→30.86与六视图PSNR*31.70→34.30是独立的重建量；生成albedo CLIP-I0.908低于MaterialMVP0.921，即使cFID21.96优于24.78。兼容颜色VAE和另训材质模型分开，不将定性一步示例当全面低预算结果。

## 从颜色场补全到UV位置关系

[UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)首次稿为2025-05-29，CVPR 2026开放版在给定几何/参考图后，以多视图投影建立部分颜色，在triplane-cube中查询补全并融合。它的表2不可见UV PSNR19.89与TexGEN17.07对照，表4纯场查询另取消融合，渲染PSNR25.81→27.01。将全流程和纯表示消融分开后，可判断改进来自补全支持域还是已见颜色的保留。

[DirectUV](https://neurips.cc/virtual/2026/poster/153147)首次稿为2026-09-28，NeurIPS 2026录用记录对应的v4在同一UV DiT里改Q/K的三维坐标相位。固定backbone、训练集和粗UV条件，无坐标、CCM拼接、单层和多层的全局PSNR23.82/23.97/24.36/25.13；GT参照接缝跳变差0.18/0.14/0.10/0.09。接缝真值允许真实颜色边界，不把所有RGB差抹平作为目标。

粗UV可以被生成器改写：0→1视图PSNR23.07→25.08，1→4视图25.08→25.13，而FID50.43→39.17。固定覆盖mask比较可见和未见面，另统计碎片岛数与细长sliver，便于区分条件信息、位置关系和参数化质量。单A100-80GB的1024²去噪36.40秒、18.04 GiB与UniTEX的A800训练21.50秒/步、53.6GB属于不同成本阶段，整体比较需计入上游多视图、投影、场查询和融合。

## 域偏移、照片参照与几何控制

[Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)

Domain Shifter为X加Wleft·Wright·e_domain，rank8域bias向每个token广播；它由域标签决定，不依赖当前token内容。Stage1冻结DiT、在无控制的两域图上学bias，Stage2冻结Shifter并微调backbone：有normal/position控制的合成图学几何，无控制的拟真图按层随机冻结早部block，并以概率0.1将早层置synthetic域。τB为40%层数；推断将前30%层或t≥950的全部层置synthetic，其他位置用real域。四视图2×2布局支持mesh纹理投影，以及通过LGM将文字多视图提升到3D。

纹理表1：PSNR24.78/SSIM0.9153/LPIPS0.0865，对SynOnly25.76/0.9269/0.0831；FIDB141.90对168.21，FIDI200.24对218.29。文字多视图表3：PSNR19.02对19.66，FIDB122.01对168.60，FIDI196.01对215.57。表2仅两阶段DS的PSNR23.97/FIDI198.44，完整为24.78/200.24，控制一致性改善伴该真实参照指标变差。r8、40%随机冻结范围、0.1重分配概率、前30%层或t≥950的推断域切换构成实际设置；不把真实感与几何代理的取舍归为所有指标同增。

120K为训练资产数，4视图/资产与2×2图格为相关渲染；拟真池也是base模型生成图，和被拍摄照片分开。40为纹理/多视图评测对象，20为调参held-out对象，42×4=168为ImageNet类别筛选参照图。内部资产、base模型与完整训练split/访问许可未在所读版本给出；上游训练是否含参照对象/类别没有独立泄漏审计。mesh纹理由normal/position与文本生成RGB后投影，LGM是文字多视图分支的上游3D提升器；不把多视图或参照图数当独立资产数。


## 参数映射与联合评价单位

- [LabBuilder](https://proceedings.mlr.press/v306/cao26ad.html)把资产齐备与整条protocol可达分别统计。若它们基于同一场景总体，0.833与0.867只把联合通过率限制在约0.700–0.833，乘积需独立性假设；step加权的0.966使用另一个分母。保存逐场景资产指示、每条transition和整protocol结果，才能直接计算可执行布局成功率，并比较导航修复对几何、化学约束和任务端点的影响。

### LabBuilder / LabForge+LabGen：设置与条件

同30筛选实验/注释资产池；Holodeck+额外给相同结构协议，其他baseline导航按其接口不适用。知识库176实验室实体与30流程任务分开。规划半径0.3m，策略成功阈值0.5m；步骤转换/整协议导航分列，停止可按可达/平台期/迭代上限，预算随运行记。

模型内布局几何、注释风险关系和导航条件分别解释；设备规格/机械臂操作/法规覆盖/实体执行另需验证。A*可达与学习策略成功是不同端点；资产和导航独立平均不能确定联合成功率，需同场景结果。baseline不适用格与零分区分。 当asset与protocol-navigation率使用相同场景总体时，联合通过率的Fréchet界为max(0,a+b−1)至min(a,b)；以0.833与0.867代入约为0.700–0.833，受报表舍入影响。相乘需要额外独立性假设，step-weighted的0.966不能代替场景级protocol率。

### A3PL / GCO：设置与条件

五个DeepCAD来源任务/模型：DeepCAD序列、Text2CAD/CADFusion文本、Drawing2CAD SVG、DeepCAD-LFA点云；8RTX3090，各基线原设置。两几何权重10，ESAug概率分别0.7/0.5/0.1按任务配置；主设置未列统一成员划分、N或CD无效输出eligible规则。 附录D在同一正式PDF内给出分任务预算：DeepCAD用Adam/0.001、2000步warmup、1000 epochs/batch512；Text2CAD用AdamW/0.001、160 epochs/batch512、最长512 tokens，双方均只用expert-level prompts。Drawing2CAD用Adam/0.001、200 epochs/batch512、2000步warmup。CADFusion以LLaMA-3-8B和1024 tokens为基础，LoRA rank/alpha均32；AdamW/1e-4、40 epochs后接5轮“5 epoch视觉反馈+1 epoch序列学习”，batch8。DeepCAD-LFA用8192点、KNN16、decimation4、4层32/128/256/512维LFA及8层decoder，AdamW/0.001、150 epochs/batch128、前15 epochs按曲线数渐进、ExponentialLR0.999。

Eq2目标概率/数值乘积与全词表数值期望定义不同；训练需要配对目标几何，推理不提供GT。确定性结构填充之外，数值参数、实体执行和设计意图另检。点代理覆盖特定草图/拉伸参数，组件收益依任务及组合而变。

### MatLat / MatVAE：设置与条件

40723 Objaverse-XL PBR训练资产，每mesh26视图，Bootstrap3D/Cap3D caption；128保留mesh各20视图，同相机/随机HDR对照GT。VAE/flow200K/20K步，Frozen-VAE另分45K flow匹配所报整体训练计算；外部baseline沿用各自官方权重/默认配置，仅渲染评测共享。 20个评价视角由方位均匀的8个0°、6个30°、4个45°及±90°两极2视角构成，六面生成视角与此评价相机集合分别记录。

已知mesh提供几何及对应；通道误差/图像分布/文本/一致性端点分开。CLIP FID与Inception KID可偏好不同变体。固定源码采用缩放raw mean和相加logvar，连同裁剪记录参数映射；训练后分布恒等不能从KL鼓励相容直接推出。 固定commit的model.py默认scaled：均值为mu_base+30000×sigma_base×delta_mu，log-variance为logvar_base+delta_logvar并截到[-30,20]。以mu_res=30000×sigma_base×delta_mu、sigma_res²=exp(delta_logvar)可对应论文参数化；当base log-variance在该范围内时，零raw residual还原base posterior。逐配置记录此映射与截断，KL正则不证明训练后分布完全相同。

### TEXTRIX：设置与条件

Objaverse/XL来源2048×2048纹理/标签与条件图；32A100、每GPU batch16、约30K步，1000训练timestep/15推理步/guidance3.0。正面重建和新视角分开；随机/复杂分割各100mesh，复杂阈值>10000锐边经DORA识别。主文未列确切纹理N/成员划分/两组重叠。 AdamW的学习率为1e-4、betas=(0.9,0.999)，条件drop概率0.1；以每GPU16和32 GPU计，名义全局batch为512，梯度累积未在该设置段给出。

原生属性生成包含front规范化、投影和最终表面/UV查询；标签采用专门的训练与条件流程，共享架构与checkpoint适用范围分别记录。大简单面与高频复杂表面的表现按组比较，PBR按通道评价。查询端固定三个局部坐标与8个角点的索引对应，检查常量场、角点还原和跨cell连续性。条件算例：印式Eq4中各α_i均取0.25、8个角点属性均为1时，字面权重和为3.375；标准三线性权重的和为1。该算例检验给定索引解释；周围文字所称trilinear interpolation、角点权重约定与实际查询实现分别对应。


## LumiTex

[LumiTex: Towards High-Fidelity PBR Texture Generation with Illumination Context](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html)

输入mesh和参考图，以VAE/DINOv2图像特征、normal/XYZ几何token和material embedding融合条件；multi-view DiT连接各视图latent。先训练shaded illumination分支，再冻结它，以共享shaded keys/values分别引导albedo与metallic–roughness分支。geometry-guided LVSM从稀疏材质视图合成补充视图，反投影、角度加权和UV烘焙输出带PBR材质资产。

区分固定mesh的材质生成、原参考光照下纹理评价和新光照渲染。报告FID、CLIP-FID、CMMD分布距离、CLIP-I与LPIPS；CMMD与逐对象材质真值误差各有含义。图像prompt含GPT-4o生成样例，mesh来自Hunyuan3D-2.5和Objaverse；商业/私有训练数据方法按各自信息条件单列。1-stage对2-stage、multi-branch对multi-channel及去illumination分支为Fig.9定性消融。

纹理FID/CLIP-I/LPIPS为160.8/0.9417/0.1903；Hunyuan3D-2.1为196.6/0.9268/0.2413。relighting FID/LPIPS为99.6/0.0831，对照为103.7/0.0808，保留分布与配对感知误差的取舍。五项人评质量/完整性/diffuse/metallic/roughness为4.48/4.61/4.34/4.14/4.07。输出UV为2048×2048，单视图768×768与UV图尺寸分别计量。

适合固定几何下比较光照上下文、材质分支和视图补全。固定同一mesh、参考图、光照、UV和视图预算，分别检查反照率漏光、MR误差、接缝及遮挡区覆盖，并把LVSM/test-time training、逆渲染和GLB导出计入成本。当前材质表示覆盖albedo/metallic/roughness，透明/透射需额外通道；小文字与高频细节受单视图分辨率约束。复用实现时保持相同checkpoint、材质通道与依赖版本，并按同一配置测量实际输出与成本。
