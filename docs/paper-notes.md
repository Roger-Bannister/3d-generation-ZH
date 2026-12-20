# 论文详解

[返回论文目录](../README.md)

方法、协议和数值按指定论文版本解释。不同教师、工具、基座、数据切分及总预算的结果分别列示；作者报告与独立复现分别判断。

## [2023-12 · 会议月] ProlificDreamer / VSD

ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation

**元数据作者：** Wang, Zhengyi；Lu, Cheng；Wang, Yikai；Bao, Fan；LI, Chongxuan；Su, Hang；Zhu, Jun

**所读版署名：** Zhengyi Wang；Cheng Lu；Yikai Wang；Fan Bao；Chongxuan Li；Hang Su；Jun Zhu

[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1a87980b9853e84dfb295855b425c262-Paper-Conference.pdf) · [Code](https://github.com/thu-ml/prolificdreamer)

**方法：** ProlificDreamer的VSD在3D参数分布上优化渲染图像与2D扩散先验的KL目标，以NeRF/mesh粒子近似该分布。预训练噪声预测减去当前渲染分布的相机条件LoRA预测，形成几何/外观梯度；LoRA在加噪渲染上交替适配。单粒子仍学习参数化render-score，Dirac经验分布替代得到SDS。512²渲染、两段噪声时间退火与空心场景密度初始化构成额外设计轴。NeRF先VSD，DMTet几何精化采用SDS，纹理再用VSD。

**实验协议与预算：** 一般1粒子、资源限制最多4；2D隔离实验用恒等render并另测8粒子。时间从U(0.02,0.98)转U(0.02,0.5)，VSD CFG7.5、SDS100。100提示各渲染10视图共1000图，方位均匀、俯角30°；参考为50步DPM-Solver++各提示500图、共50000。25提示多粒子比较每例随机选1粒子。源码README三阶段示例为25000/15000/30000步、约27GB/<20GB/512²纹理，4粒子例100000步；这些入口预算与论文结果分列，端到端预算将调度、底座推理和全部阶段一并计时。

**数据与任务：** 三维评估采用来自DreamFusion/Magic3D/Fantasia3D的100文本提示，25为其中随机子集；每提示物体、视图和图像参考分别计量。2DFID从MSCOCO2014 validation随机取1000提示，每提示随机取1生成图，对全validation图像分布。人评为15提示/109志愿者、文字报告1635成对判断；基线展示使用原论文图，参加者重复判断按人和提示聚类。本文无需新3D训练集；2D底座预训练、COCO数据及底座模型的访问许可分别沿发布方，作者代码根Apache2.0。

**指标：** 3D-FID实为3D结果的2D渲染与teacher2D图像之间的FID，另列真实表面、跨视隐藏几何、Janus和可编辑性。固定512²与退火设置的SDS/VSD比较有助于隔离score更新；2D恒等render实验检验采样算法。单粒子随机种子、多粒子共同优化、每例随机选1的FID分别解释；完整多样性需测所有粒子覆盖和质量。CFG比较写出有效条件/无条件系数；源码训练guidance与2D采样helper的同名scale采用相差1的系数约定。 100提示、每提示10视图对应1000渲染，参照每提示500图合50000；这些单位分别记录。25提示多粒子比较按每提示随机1粒子的规则评量选取后的边际分布，全部粒子的覆盖度和物体间多样性单列。

**结果与消融：** 100提示3D-FID为VSD107.02对SDS118.92；25提示为SDS191.82、VSD n1 186.87、n4 185.88，样本数与粒子选择方式保持。2D1000提示FID为SDS90.09、VSD n4 68.02、n8 66.68、DPM++47.91。消融顺序从64²/SDS升512²、加退火、再加VSD；场景初始化、CFG和纹理精化另列。几何阶段VSD与SDS整体细节相近，最终管线按效率选SDS精化几何，VSD用于NeRF和纹理。

Table3人评按原表并列记录“偏好基线/偏好本法”：DreamFusion为6.87%/94.13%，Magic3D为5.50%/94.50%，Fantasia3D为9.73%/90.27%。DreamFusion这一列的打印数合计101.00%，另外两列各100.00%；将其用作互斥成对偏好比例或汇总估计时，需配套原始票数与各列分母。

**适用条件：** 分布空间梯度流、精确render-score及收敛的理想条件，与有限粒子/有限LoRA更新分别评估；图像分布匹配还受多视相容性和相机采样约束。生成耗时为小时级，复杂提示与Janus仍会失败。teacher-FID反映底座外观偏好，原论文图的人评不构成同一重跑预算。作者代码提供LoRA、score接口、NeRF字段与main等组件，训练调度、依赖、数据及模型分别配置；整套生成的显存和时延按阶段核算。

**版本：** NeurIPS 2023正式36页含合并附录；正式元数据出版日2023-12-15，独立PDF发行日未知。

**资源与许可:** 根Apache2.0；固定commit含LoRA、score差梯度、NeRF字段及main，缺完整训练调度；数据、模型和依赖按各自许可配置。训练guidance与采样helper分开核有效CFG系数。

## [2025-10 · 会议月] DiffusionGS

Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction

**元数据作者：** Cai, Yuanhao；Zhang, He；Zhang, Kai；Liang, Yixun；Ren, Mengwei；Luan, Fujun；Liu, Qing；Kim, Soo Ye；Zhang, Jianming；Zhang, Zhifei；Zhou, Yuqian；Zhang, Yulun；Yang, Xiaokang；Lin, Zhe；Yuille, Alan

**所读版署名：** Yuanhao Cai；He Zhang；Kai Zhang；Yixun Liang；Mengwei Ren；Fujun Luan；Qing Liu；Soo Ye Kim；Jianming Zhang；Zhifei Zhang；Yuqian Zhou；Yulun Zhang；Xiaokang Yang；Zhe Lin；Alan Yuille

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.pdf) · [Code](https://github.com/caiyuanhao1998/Open-DiffusionGS)

**方法：** DiffusionGS在多视角RGB图像上加噪，每个去噪步将干净条件视图、带噪视图和相机射线映射为逐像素3D Gaussian，再联合渲染干净视图作为x0预测。共享Gaussian使多视角通过同一3D表示交互，30步DDIM后直接输出Gaussian。混合训练以视点位置/朝向角约束保持重叠，物体与场景使用不同深度范围的双解码器。RPPC以射线到世界原点的最近点和方向编码相机，为网络提供几何参数化偏置。

**实验协议与预算：** 物体解码深度0.1–4.2并裁剪中心至[-1,1]³，场景深度0–500；混合训练后只用相应分支微调。先32 A100混训40000步、每GPU batch16，再64 A100物体80000步/batch8或场景54000步/batch16；256²升至512²另训20000步。RGB L2/VGG19同时监督去噪及新视角，物体另有分布warm-up。评估每例1输入/10测试视图。256² A100的5.8秒对应图像到Gaussian，外部文本到图像/视频前端另计。

**数据与任务：** 训练物体来源为Objaverse 730000与MVImgNet 220000，保留各自3D资产/多视角样本定义；Objaverse每物体渲染32随机视图、50°视场。场景来源RealEstate10K约80000视频片段、DL3DV-10K 10510视频/96复杂场景类，视频数与mesh数分开。RealEstate10K采用标准训练/测试划分；物体测试ABO与GSO。数据清理、跨源重叠和隐藏面的真实几何需按资产ID另核。论文/作者项目提供资源入口，各原数据的许可和访问条件独立。

**指标：** PSNR/SSIM/LPIPS评价已选测试视图，FID评价渲染分布；共享3D渲染的一致性与隐藏几何准确度分别测。27名参与者对14物体按1–7评分，参与者、物体和评分单位分开。Table2为连续加入模块的累积消融，前一步到后一步的增量依赖已有模块。RPPC对单位方向d可由Plücker矩m经p=d×m换算，反向m=p×d；比较时固定射线、归一化和相机范围，检验参数化的学习效果。 联合记录每步噪声RGB、预测Gaussian及其重渲x0，分别比较图像denoising、跨view共享状态和最终3D几何。Table2的17.63/20.57/20.94/21.73/22.07为逐项累积消融，按前一配置比较边际结果；30-step DDIM与训练/图生前端成本各自计量。

**结果与消融：** ABO PSNR25.89/FID9.03，对DMV3D 23.69/32.28；GSO为22.07/11.52。RealEstate10K为21.63/15.87，对Flash3D 20.29/35.03。GSO累积消融PSNR17.63→20.57→20.94→21.73→22.07，对应基础、扩散、分布损失、混训、RPPC，FID118.31→47.86→28.41→17.79→11.52。人评分5.89，对DMV3D 4.07；推理5.8秒对31.4秒，LGM4.1和DiffSplat4.3另有更短时延。

**适用条件：** 单图允许多种隐藏面解释，像素指标配合mesh/深度和遮挡分层评价；混训的视图重叠筛选与双深度范围限定泛化设置。比较DDPM时固定同一alpha_bar约定：正式稿高斯分布的条件均值写为sqrt(alpha_bar)x_0，采样表达使用alpha_bar x_0。给定alpha_bar=0.25、x_0=2的条件算例，两者均值分别为1和0.5；噪声日程、符号约定和目标转换需明确对应。后续作者Open-DiffusionGS属于重新实现并重新训练的独立版本，其配置、速度与实验按该版本解释；原论文表格另按原协议评价。所选实现覆盖扩散、解码器、renderer和pipeline，完整训练配置、数据条件与环境设置分别核对。

**版本：** ICCV 2025正式开放正文，11页；论文集月2025-10，所读PDF独立发行日未知。

**资源与许可:** 作者后续Open-DiffusionGS重实现/重新训练，MIT根许可；固定commit选取扩散/denoiser/renderer/pipeline，配置、数据、依赖、模型及子模块完整状态另核。其速度与原Adobe论文实验分别比较。

## [2025-06 · 会议月] TRELLIS / SLAT

Structured 3D Latents for Scalable and Versatile 3D Generation

**元数据作者：** Xiang, Jianfeng；Lv, Zelong；Xu, Sicheng；Deng, Yu；Wang, Ruicheng；Zhang, Bowen；Chen, Dong；Tong, Xin；Yang, Jiaolong

**所读版署名：** Jianfeng Xiang；Zelong Lv；Sicheng Xu；Yu Deng；Ruicheng Wang；Bowen Zhang；Dong Chen；Xin Tong；Jiaolong Yang

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS)

**方法：** 默认64³稀疏格约20K active voxels，从每资产150个视图的DINOv2特征投影均值学习8维局部latent。先用Gaussian渲染训练encoder，再冻结encoder分别训练RF与FlexiCubes mesh decoder；mesh上采样至256³。两个独立rectified-flow模型先生成结构、再生成局部SLAT；共享latent与专用输出head分别计量。固定结构可改细节，Repaint式局部编辑只重采样指定区域。

**实验协议与预算：** 约500K Objaverse-XL/ABO/3D-FUTURE/HSSD资产，GPT-4o caption，每资产150渲染视图；CFG drop0.1。Basic/Large/XL总参数342M/1.1B/2B，XL用64 A100 40GB、400K步/batch256，lr1e-4。论文推断设置CFG3、50步；固定源码有结构与SLAT独立sampler参数，记录各阶段配置及调用数。Toys4K量化，外观默认Gaussian、几何默认mesh；人评用68文本/67图像AI条件、超过100参与者。 Table4逐阶段对比将当前阶段设为Large，同时固定另一阶段XL，结构与局部生成的消融各自解释；Table5的B/L/XL整体容量比较独立报告。记录两个sampler各自的时间坐标、步长符号、CFG和实际调用次数，再合计结构、SLAT和输出decoder时间。

**数据与任务：** 500K资产来自Objaverse-XL、ABO、3D-FUTURE、HSSD，Toys4K被列为训练外测试源。资产、每资产150视图和人评68文本/67图像是不同单位；主文未列完整资产族split、validation比例和近重复ID。AI条件新颖性不自动证明与训练资产语义隔离。官方[项目](https://trellis3d.github.io/)与[源码](https://github.com/microsoft/TRELLIS)提供入口，MIT根源码、数据与模型/上游组件条件分别记录。首次稿件2024-12-02沿既有arXiv记录，所读CVPR2025正式12页正文的论文集月为2025-06，精确发行日未知。

**指标：** AE外观PSNR/LPIPS与mesh CD/F-score/normal渲染分组；生成FD/KD按Inception-v3、DINOv2、PointNet++特征分别计算，Table2 KD显示×100。CLIP与人类偏好各有条件总体。Gaussian/RF外观和mesh几何不能混作同一decoder指标；64³×8与32³×64改变空间组织和通道数，稀疏active token数也需保存，完整采样与decoder计时另列。 论文CFM路径x(t)=(1−t)x0+tε，目标速度ε−x0；从noise端到data端采样时，用同一时间坐标核对积分方向。固定粗结构的细节变化、局部latent编辑与完整mesh表面保持各设评价端点。

**结果与消融：** AE Gaussian PSNR32.74/LPIPS0.025，mesh CD0.0083/F-score0.9999；RF外观PSNR32.19另列。Toys4K图生Inception FD9.35对InstantMesh20.22，PointNet++ FD2.03对9.63；此图生行为Large结果，XL图生表为空。64³×8的PSNR32.74优于32³×64的31.85。文本L→XL的DINO FD238.60→237.48改善较小，人评文字67.1%/图像94.5%偏好与FD总体分开。

**适用条件：** 适合多输出表示的原生资产生成及局部latent编辑。共享SLAT仍需专用decoder和结构/局部两阶段采样；Gaussian半透明外观不等完整物理PBR或透明mesh材质。固定latent/粗结构与全部decoder表面不变性分别测量，编辑主要定性。FD/KD随feature与renderer改变，训练数据/语义覆盖与人评AI条件要匹配；mesh有渲染监督和有限256³输出，拓扑质量需独立检查。

**版本：** CVPR 2025正式会议正文，12页；精确发行日未知

**资源与许可:** 含结构/SLAT flow、encoder、GS/RF/mesh decoder、Euler采样和图生pipeline。两sampler分别读取模型配置，依赖、训练器、数据与权重配套使用。

## [2025-10 · 会议月] Hi3DGen / Normal Bridging

Hi3DGen: High-fidelity 3D Geometry Generation from Images via Normal Bridging

**元数据作者：** Ye, Chongjie；Wu, Yushuang；Lu, Ziteng；Chang, Jiahao；Guo, Xiaoyang；Zhou, Jiaqing；Zhao, Hao；Han, Xiaoguang

**所读版署名：** Chongjie Ye；Yushuang Wu；Ziteng Lu；Jiahao Chang；Xiaoyang Guo；Jiaqing Zhou；Hao Zhao；Xiaoguang Han

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.pdf)

**方法：** Hi3DGen以法线图桥接RGB到几何：干净/加噪双流回归估计法线，先真实域训练，再以合成域只微调加噪流，保持干净流。几何latent生成训练中在线解码预测clean latent，从多视角渲染法线并加监督正则。DetailVerse通过文本整理、FLUX图像、TRELLIS生成和清洗提供高细节几何；法线条件、在线几何监督和合成数据是可分别比较的三个组件。

**实验协议与预算：** 法线训练结合真实域数据及从500K DetailVerse资产渲染的20M RGB-normal对；几何训练用170K清洗Objaverse及700K DetailVerse资产。LUCES-MV评法线，生成几何从22视角渲染法线。3D人评源为300×6生成：50普通用户评100×6抽样，10专业人员评20×6抽样，图像、方法、参与者为不同单位。Dora仅比较项目页示例，其余公开/商业方法的可用输入、采样和训练预算分别记录；正文未给统一GPU预算。

**数据与任务：** DetailVerse总700K合成mesh，法线训练使用其中500K资产形成20M图像对；170K Objaverse用于几何训练。约14M DiffusionDB raw prompts经LLaMA整理、FLUX.1-Dev生成、OrientAnything过滤、TRELLIS提升和人工/自动清洗。LUCES-MV是现实法线评估数据；完整训练/测试重叠控制未在所读正文中详细列出。资产、RGB-normal对、prompt与渲染视角分别计量，数据、基础模型和代码许可沿各原发布条件核定。

**指标：** NE为平均法线角误差、单位度；SNE在锐边区域强调细节。生成几何的法线评价采用22视角，图像到法线指标与完整3D几何/用户偏好分别报告。用户偏好关注输入图像的整体形状和局部细节一致性。DetailVerse sharp-edge统计保持原检测器和mean/median口径；视觉锐利度、可见面一致性、隐藏面正确率及材质质量是不同端点。 NiRNE法线指标、22视角normal-to-geometry评价及两组人评分别保存原输入与样本总体；训练数据700K资产、500K子集及20M图像对按各自单位列示。

**结果与消融：** LUCES-MV上NE/SNE为21.837/26.628度，对Lotus-d26.386/31.232。去DetailVerse为22.209/28.324，去双流21.918/29.520，去域分段训练23.288/29.690。法线桥接及在线正则对最终几何的证据主要为对照图和上述用户研究；法线定量表不直接代替全3D精度或所有表面误差。DetailVerse sharp-edge mean/median为45773/14521，反映检测统计而非mesh合法性或无伪细节证明。

**适用条件：** 法线误差、噪声或伪高频会传给几何，输入细节的精确对齐需独立评价。频域SNR提供学习动机，监督梯度强弱由损失、噪声与网络共同决定。Eq4把条件score称作true velocity，比较时固定概率路径与目标转换。条件算例：给定自设路径x_t=(1−t)x_0+tε及标准高斯ε，在x_0=0、t=0.5、ε=1时，x_t=0.5，沿路径的速度为1，而条件score为−2；该算例只描述这条给定路径。作者模型目标需按实际路径、网络输出与score/velocity转换逐项对应。Dora项目例图、商业输出和不同预算分别比较。本文聚焦几何，完整纹理/PBR、制造与物理任务另设端点；全链成本累计法线、latent采样、解码和训练期在线渲染。

**版本：** ICCV 2025正式12页正文，会议/论文集月2025-10；PDF独立发行日未知，首次2025-03-28沿既有arXiv记录。

## [2025-05] UniTEX / LTM

UniTEX: Universal High Fidelity Generative Texturing for 3D Shapes

**元数据作者：** Liang, Yixun；Luo, Kunming；Chen, Xiao；Chen, Rui；Yan, Hongyu；Li, Weiyu；Liu, Jiarui；Tian, Fei-Peng；Tan, Ping

**所读版署名：** Yixun Liang；Kunming Luo；Xiao Chen；Rui Chen；Hongyu Yan；Weiyu Li；Jiarui Liu；Fei-Peng Tian；Ping Tan

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.pdf) · [Code](https://github.com/HKUST-SAIL/UniTEX)

**方法：** 两个FLUX LoRA依次生成六个512²正交shaded视图和delighted diffuse color，可选SR，投影形成partial textured mesh。LTM以3×32×32 triplane和8×8×8 cube的learnable token为底，融合六视图/CCM/alpha及对部分有色点云的cross-attention，经transformer和2D/3D上采样后，用grid-sampled feature的MLP查询RGB，再与已有部分纹理融合。Texture Function把查询点映射到最近表面颜色，在0.025截断薄壳外用背景色，TV正则权重0.0005。训练随机丢50% token、推断恢复完整token。 6视图图像、CCM与alpha先编码为triplane并加到初始token，再由triplane-cube token查询部分着色点云。输出reshape后分别作2D/3D反卷积上采样，grid-sample特征供轻量MLP查询RGB。

**实验协议与预算：** 艺术家mesh按Meta 3D TextureGen评测设置；生成mesh由Craftsman和Hunyuan3D 2.0产生，分别测视觉/语义和人偏好。补全比较固定同一stage1生成图、比较Paint3D-UVpaint/TexGEN/LTM；全有效UV与不可见UV分开。TF消融直接查询全模型，取消partial texture blending，与补全表2口径不同；部分消融使用较少训练迭代。Drop训练耗时/显存在A800、batch4测，同迭代预算，38.76→21.50秒/步、69.2→53.6GB；训练总对象数、训练/验证/测试精确划分、整系统推断时间和主文人评样本/人数未列。 drop-training表3以相同iterations比较，训练步成本和推理总耗时分别计。TF表4直接query全物体、关闭partial texture blending；表2保留投影纹理并评估不可见UV，输入mask与blend协议逐表对应。

**数据与任务：** 输入为textureless mesh与单参考图，输出完整RGB/diffuse texture；阶段1为六正交视图，每视图512²，阶段2为部分有色点云和三维颜色场。艺术家mesh与Craftsman/Hunyuan生成mesh分组；查询点、UV texel、渲染视图、mesh对象及人评选择为不同单位。主文没有给训练总N、完整split或对象级泄漏清单；Meta 3D TextureGen评测引用本身不提供本研究全量ID。作者仓库入口含FLUX纹理/去光照实现；底层模型、资产与数据授权分别适用。

**指标：** 艺术家mesh用CMMD/FIDCLIP/CLIPscore/LPIPS；生成mesh用CLIPscore和偏好占比。补全表2 PSNRuv覆盖全部有效UV，PSNRuv*只在不可见区域；渲染PSNR/SSIM/LPIPS另列。TF表4取消部分纹理融合，报告PSNRuv及渲染PSNR。Drop训练报告秒/iteration和GB，两者为训练成本。各表固定输入、渲染、mask与单位后比较，偏好百分比保留原始总体范围。

**结果与消融：** 艺术家mesh CMMD0.826/FIDCLIP16.03/CLIP0.844/LPIPS0.090，对Hunyuan3D-Paint0.909/20.38/0.824/0.091；生成mesh CLIP0.807/偏好65.91%，对0.800/21.36%。补全全UV PSNR23.01、不可见19.89、渲染30.45，对TexGEN20.47/17.07/25.19；SSIM0.989/LPIPS0.023，对0.977/0.040。独立TF消融PSNRuv20.31→20.99、渲染25.81→27.01。Drop训练38.76→21.50秒/步、69.2→53.6GB，LPIPS从0.087到0.090略升，CMMD0.912→0.826；降低训练时间与逐项质量取舍同时保留。

**适用条件：** 颜色场学习依赖既定mesh、二维先验、去光照、投影和最终融合，几何细节和照明解耦需各自评价。0.025是归一化空间阈值，换尺度或相近表面时最近点颜色支持域需要重检；Eq2以表面Ω写期望，而正文另述off-surface薄壳监督，精确采样分布需实现协议。drop训练秒/步不代表端到端推断加速；65.91%偏好在未知人数/题数下只保留描述性比较。RGB/diffuse输出与完整PBR材质参数分开；纹理函数消融与保留投影颜色的完整流程有独立评测口径。

**版本：** CVPR 2026开放会议版，11页；pp.19917–19927

**资源与许可:** 作者实现提供FLUX多视纹理与去光照的训练/推理模块，以及mesh预处理、投影和RGB纹理pipeline接口。 所读固定selected快照带Apache-2.0 LICENSE；FLUX模型权重及其他依赖的许可单列。

## [2026-06 · 会议月] PrITTI

PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes

**会议元数据作者：** Tze, Christina Ourania；Dauner, Daniel；Liao, Yiyi；Tsishkou, Dzmitry；Geiger, Andreas

**所读版本与署名：** CVPR 2026 CVF OA正文（12页） · Christina Ourania Tze; Daniel Dauner; Yiyi Liao; Dzmitry Tsishkou; Andreas Geiger

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.pdf)

**方法：** 地面5类高度/占据图与11类cuboid/ellipsoid分支形成联合LVAE。物体以3维中心和6维Cholesky extent参数编码，加类别/存在标志经Transformer，再按中心scatter-mean到2D grid；地面CNN latent与其拼接，DETR查询和Hungarian匹配重建对象。冻结LVAE训练DiT，植被密度条件经adaLN-Zero注入；RePaint可固定地面通道/空间区域，50%重叠滑窗外扩。照片级视图另用语义图条件ControlNet。

**实验协议与预算：** KITTI-360以64×64m、ego中心块构成61913训练/1233测试pose，16合并语义类；作者称尽量减少空间重叠，具体splitID不在主表。地面256²、每分支32通道，物体encoder/decoder各6层、514查询。生成用训练集作参照，256²语义BEV评FID/IS；P/R选最远分布1000参照/k3。各法生成同参照数、250 DDPM步；本法平衡3档植被条件且无CFG，基线无条件。计时各100样本、层级基线累积各层，主文硬件/完整训练预算未知。

**数据与任务：** 训练/测试的61913/1233单位是pose中心布局块，附近块可能共享城市内容，保持空间分组和场景身份。KITTI-360提供原语/地面标注，稀有类合并成16类；11对象类与5地面类各有表示。Argoverse2被正文指向独立补充，当前主表只支持KITTI-360范围。原数据、标注和底座模型按各来源条款使用；正式CVF June2026和首次arXiv2025-06-23分开，正式PDF具体发行日未知。

**指标：** 重建IoU为前景占据、mIoU排除空类；AP3D排除vegetation ellipsoid，平均IoU阈值.05–.50，AP50固定.50；高度MSE表标×10^-2。生成FID/IS/P/R刻画训练参照的语义BEV分布。每样本2.52MB为原生表示体积，非GPU峰值或模型权重。语义原语编辑、地面/对象一致、道路连通/碰撞和照片级纹理质量分别验收；使用相同条件分布、参照选样和预算再比较生成指标。

**结果与消融：** DiT-B P/R.712/.491、FID73.952/.58s，对XCube2级.482/.230、94.822/3.50s。DiT-L FID71.028/1.78s，XL71.735/2.11s，XL recall.616高于L.545，FID方向相反。原生2.52MB含2.50地面/.02原语；体素mIoU70.27低于XCube79.47和SemCity-1M93.81。分latent使AP62.12对53.78、MSE.0075对.0355；独立训练地面MSE.0059更低，而joint对象AP62.12高于60.28。

**适用边界：** 适合粗粒度3D语义布局与原语参数编辑，照片级外观另计生成器。正文编码写h=H/2^d，设置又称downsampling factor d=8；H=256下两种尺度解释对应1或32，精确latent grid/压缩预算需固定实现约定，保留这个局部记号限制。训练参照、条件配平和单一语义BEV评价不直接给未见城市泛化、道路连通或驾驶安全结论；原语参数可改与完整物理场景可用有不同端点。

**版本：** CVPR 2026正式正文，12页


## [2025-10 · 会议月] L²-VSD / Linearized Lookahead

Advancing Text-to-3D Generation with Linearized Lookahead Variational Score Distillation

**元数据作者：** Lei, Yu；Liu, Bingde；Xie, Qingsong；Lu, Haonan；Deng, Zhijie

**所读版署名：** Yu Lei；Bingde Liu；Qingsong Xie；Haonan Lu；Zhijie Deng

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.pdf)

**方法：** L²-VSD针对当前3D渲染分布与滞后LoRA更新之间的错位，先计算当前样本上的LoRA去噪梯度，再沿该参数方向线性化噪声预测。预训练预测减去原LoRA预测与一阶lookahead校正，更新3D粒子。完整一步非线性lookahead的高阶变化在诊断中范数较大且不稳；线性化保留局部响应，并可只近似LoRA最后层以减少开销。forward-mode自动微分计算沿梯度方向的预测变化；该校正适配VSD、ESD与HiFA流程。

**实验协议与预算：** threestudio中比较SDS/VSD/ESD/L-VSD/HiFA，渲染分辨率64和256。LoRA更新步数γ=1/2/5/10及顺序诊断以汉堡提示为主；L-VSD另测学习率缩至0.1。正文一阶/高阶范数比较设η0.01；η消融0.001/0.01/0.1/1及最后层近似保持其定性设置。每迭代较VSD多1次LoRA forward，完整生成仍为小时级；正文未列完整GPU与全管线训练/生成预算，未将单步增量当总时延。

**数据与任务：** 定量评估从DreamFusion gallery随机抽20文本提示，另有2DGaussian分布示例用于隔离优化顺序/过拟合。提示数、视图数与teacher参考图像数需分别报告；所读主文未完整列出后两项，不能按提示数补成图像样本量。无需新增3D训练集，依赖已有2D扩散底座。底座预训练重复、提示选择、相机分布与参考采样设置在复核时单列，数据/模型许可按原发布方。

**指标：** CLIP计算图文嵌入余弦相似度后取角度，表中↓代表较小角度更好，单位未在所读正文明确；FID比较随机渲染图像与文本条件teacher图像分布。隐藏面几何、跨视身份和Janus分别量测，2Dteacher-FID与几何真值指标各自解释。LoRA去噪loss、预测范数、一阶/高阶校正范数用于优化诊断，不能单独替代3D输出质量。20提示的小样本比较保留提示清单、视图与重复随机种子，最后层近似比较同时列总预算和floaters。 令当前LoRA预测为f、denoising梯度为g，沿−ηg的一阶响应与实际参数更新后的非线性预测分别记录；两者使用相同渲染样本、噪声和相机。对last-layer近似同时报告floaters、最终几何与完整优化耗时。

**结果与消融：** CLIP角度L²-VSD0.285，对VSD0.324、HiFA0.313、L-VSD0.337；FID284.06，对301.54、292.88、496。增加LoRA更新次数降低去噪loss，输出改善未持续，完整L-VSD可出现过饱和/坍塌。最后层近似仍改善真实感但出现floaters；ESD组合以向日葵/推土机、HiFA组合以象头骨/南瓜僵尸图例说明兼容性。组合与η结果主要定性，主定量结论限20提示及既定输入/底座。

**适用条件：** 一阶lookahead为当前参数附近的局部近似，作者正文尚未给出指导此更新的完整分布目标；VSD理想梯度流的收敛条件需另行建立。主要优化诊断集中在少量提示，最后层投影省略其余层响应，复杂提示与隐藏几何需独立验证。沿LoRA方向的自动微分开销、基础score前向、渲染和全部优化轮次共同构成预算，单次额外forward不代表一次生成。复杂目标适用性按提示与视角分层，并报告随机种子敏感性和稀疏几何。

**版本：** ICCV 2025正式10页正文；论文集月2025-10，独立PDF发行日未知。

## [2026-06 · 会议月] MeshMosaic

MeshMosaic: Scaling Artist Mesh Generation via Local-to-Global Assembly

**会议元数据作者：** Xu, Rui；Xue, Tianyang；Dong, Qiujie；Wan, Le；Zhu, Zhe；Li, Peng；Dou, Zhiyang；Lin, Cheng；Xin, Shiqing；Liu, Yuan；Wang, Wenping；Komura, Taku

**所读版本与署名：** CVPR 2026 CVF OA正文（11页） · Rui Xu; Tianyang Xue; Qiujie Dong; Le Wan; Zhe Zhu; Peng Li; Zhiyang Dou; Cheng Lin; Shiqing Xin; Yuan Liu; Wenping Wang; Taku Komura

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.pdf) · [Code](https://github.com/Xrvitd/MeshMosaic)

**方法：** 从3D参考形状生成artist mesh；推断用PartField语义分区并从最低位置作BFS，训练用随机FPS/Voronoi与连通组件分区。每patch归一到[0,1]作512³局部量化，采16,384点，冻结Michelangelo编码局部/全局点云；最近512个既有边界三角形经token前缀与GRU条件注入hourglass AR。论文用整个新patch平移补偿量化位移以粘接；作者推断缝合分支对匹配的边界顶点作近邻吸附。两种补偿对非边界区域和接缝的影响需按具体版本比较。

**实验协议与预算：** DeepMesh0.5B初始化，310K训练mesh含约90K连通组件标注；32 H20 96GB训7天，lr1e-4→1e-5 cosine，9K token滑窗/50%重叠，temperature0.5，KV cache。随机分patch数按Nfaces/2000乘λ∈[0.5,2.5]，推断由PartField默认分区。ShapeNet/Thingi10K/Objaverse各100个评测对象；27名专业用户看10模型，对5方法按4项标准给top3赋3/2/1分、其他0分。完整划分/重复种子、逐patch总成本与生成时长未在会议正文给全。

**数据与任务：** 310K是训练mesh数，90K是具连通组件信息的子集；组件/表面patch不自动等可动语义部件。3个测试池各100对象，16,384是每patch采点而非每整物体一次采点；baseline整物体单套点与本法多patch点输入预算不同。27为参与者、10为评测模型、5为方法、4为评分维度，名次分不是独立资产数。训练/测试来源族交叠、资产版本/许可和PartField/Michelangelo上游暴露需分别核对；代码根LICENSE为AGPL-3.0，模型/数据权限另列。

**指标：** 表1 HD、CDL1与ECD保留原量纲；仅CDL2列显示×10³，NC/F1/EF1为各自一致性或F-score。锐边ECD/EF1比较细节保持，阈值、采样/归一化需固定；正文没有完整所有边界/流形/碰撞设置。人评Neatness/Artistry/Similarity-to-GT/Detail-Recovery是top3名次平均分，最高3而非5级满意度。联合报告点预算、face/token数、接缝孔洞、远距离对称与编辑保持，区分几何保真、艺术拓扑和语义部件能力。

**结果与消融：** Thingi10K本法HD0.051/CDL2(×10³)0.052/EF1 0.271；Objaverse为0.072/0.387/0.348。ShapeNet F1 0.929优BPT0.875，但HD0.037差于0.017、ECD0.052差于0.040，CDL2 0.019亦高于BPT0.012；保留取舍。27用户人评Detail-Recovery2.912对BPT1.084，Similarity-to-GT同为2.912。超过100K面展示不是所有样本平均面数或实测统一时长；边界条件、图文输入与运行时间的比较分别采用各自实验设置，主表几何结果不外推为所有条件同增。

**适用边界：** 局部量化和每patch采点同时增加有效分辨率与条件信息，架构比较需匹配输入点/face/预算。边界条件主要局部，远处对称仍可能失配；BFS、边界复制/吸附不自动保证全局流形、闭合或可动部件。整patch位移补偿与边界顶点吸附应固定版本后比较接缝和区域保持，不能混成同一算子。公开推断的训练/预处理依赖和资产/权重许可需分开核验；从完整参考形状生成mesh的结果与文字/图像端到端创作保持不同证据范围。

**版本：** CVPR 2026会议正文，11页

**固定版本协议：** [源码与组件](#meshmosaic根许可与组件入口) · [拼接与修复](#meshmosaic拼接版本与修复状态)


## [2026-06 · 会议月] M3DLayout / Text-to-Layout

M3DLayout: A Multi-Source Dataset of 3D Indoor Layouts and Structured Descriptions for 3D Generation

**元数据作者：** Zhang, Yiheng；Cai, Zhuojiang；Wang, Mingdao；Guo, Meitong；Li, Tianxiao；Lin, Li；Wang, Yuwang

**所读版署名：** Yiheng Zhang；Zhuojiang Cai；Mingdao Wang；Meitong Guo；Tianxiao Li；Li Lin；Yuwang Wang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.pdf) · [Code](https://github.com/Graphic-Kiliani/M3DLayout-code)

**方法：** 输出是语义类别、中心、尺寸及yaw的3D OBB集合。3D-FRONT用规则模板描述，Matterport3D/Infinigen以全局/局部多视渲染交给GPT-4o，再抽样人工复核。扩散联合去噪对象属性，AR按已有对象与文本顺序预测；布局经资产检索填充再渲染。模型直接生成3D结构状态，新的纹理物体几何属于后续资产阶段，数据集贡献与生成基线分别陈述。

**实验协议与预算：** 正式CVPR版21367布局/433842对象；三个来源分别计算FID/KID，同1500提示用于各法，检索与渲染策略也影响分布。人评42参与者/15场景/3类房间，6项1–5评分。正文把精确train/val划分、完整预算和数据消融转至另文，当前主表不补造细节。固定commit配置给120扩散槽、AR长度121、1000训练时间步和v参数化、loss_iou=true；这些配置与正式epsilon目标的实际运行关系分开，未测碰撞率。 训练入口把同一dataset配置分别与train_data和val_data合并；验证sampler的shuffle=false只控制顺序，随机description rewriting和small-object filtering仍由dataset开关决定。固定评估样本及文本，分别关掉或记录augmentation，再比较布局密度与文本匹配。

**数据与任务：** 正式三来源布局数5754/1684/13929，实例39494/21212/373136；Inf占布局65.2%。登记对象总433842，大小列169966+263866=433832，相差10，两个原表字段保持分别记录。标注包含全局、大家具关系及小物体安排，来自模板/GPT-4o/抽样人工检查。代码MIT；作者数据入口[Dataset](https://huggingface.co/datasets/Metaverse-AI-Lab/M3DLayout)的素材/扫描/衍生数据须各核许可。版本与scene/room/house单位分开，来源分train/val文件不能独自证明跨房屋隔离或无资产泄漏。 正式Table1中Inf的大/小物体117700/255426合为373126，与该行Total373136相差10；总量差异来自此行，保留原始列值。当前作者仓库scene inventory的Infinigen15999 rooms、rendering15864 rooms、3D-FRONT5173 rooms与正式布局21367是不同版本和处理层级，不能直接并入一个split总数。

**指标：** FID及KID按3D-FRONT/Matterport/Inf参照分组，KID表头尺度×0.001；CLIP为文本—渲染余弦，1–5人评六维含文本/视觉/丰富度/位置/朝向/总体偏好。评测源码用ViT-B/32，先截300字符再tokenize，异常样本跳过后均值；保留成功pair分母和长文本token截断设置，300字符不保证符合token窗口。物体数、密度、碰撞/支撑关系和新几何质量是独立端点。 CLIP先assert文本记录数与PNG数量相等，再按scene_index读取图像；数量相等仍需逐ID对应。长文本截取前300字符并追加省略号，tokenize异常会被跳过；FID/KID则独立处理图像目录，因此两个指标族的有效总体需要各自登记。

**结果与消融：** Inf参照FID：DIFF70.85、AR57.90，对DiffuScene102.12；Matterport为87.89/107.58对98.03；3D-FRONT为57.64/87.98对29.47。Inf KID50.94/41.04对75.49，均保留×0.001尺度。CLIP DIFF.2001/AR.2026对.1982。8/26/41 boxes密度是单组定性例，不是全测试计数准确率。正文称3D-FRONT多数5–12对象、生成多数>12，固定数量和检索策略有助解释FID取舍。

**适用条件：** 适合结构文本条件的室内OBB布局与小物体分布建模；渲染FID改善、IoU损失开关与真实物理可行性分别验收。原始划分ID、跨来源重复和测试统计未完整公开于主表，完整预算未知。release全局增强设置传入train/val loader，含随机小物过滤和描述抽样；固定评测开关、seed及有效pair数，再比较密度和CLIP。论文规模与仓库scene/room/house清单不互换，源码MIT不扩展成全部数据/权重许可。 正式epsilon目标与release的v配置、不同normalization stats、augmentation开关及渲染retrieval版本需要对应到同一实验配置。先按source、room/house和object-count分层固定test IDs，再报告FID/KID与碰撞/support指标，可定位密度分布改变和结构质量各自的贡献。

**版本：** CVPR 2026正式正文，10页；首稿2509.23728v1为2025-09-28，观察v3日期2026-03-18仅用于版本记录；实读正式CVF版的精确发行日未知。

**资源与许可:** 扩散用cos/sin角度、AR用直接角度；120/121长度、分来源文件和共享augmentation配置影响模型输入。CLIP按scene序号配图，异常pair跳过后计算均值；同时记录输入数、成功数和失败原因以比较有效评测总体。

## [2026-06 · 会议月] UniLat3D / Geometry-Appearance UniLat

UniLat3D: Geometry-Appearance Unified Latents for Single-Stage 3D Generation

**元数据作者：** Wu, Guanjun；Fang, Jiemin；Yang, Chen；Li, Sikuang；Yi, Taoran；Lu, Jia；Zhou, Zanwei；Cen, Jiazhong；Xie, Lingxi；Zhang, Xiaopeng；Wei, Wei；Liu, Wenyu；Wang, Xinggang；Tian, Qi

**所读版署名：** Wu, Guanjun；Fang, Jiemin；Yang, Chen；Li, Sikuang；Yi, Taoran；Lu, Jia；Zhou, Zanwei；Cen, Jiazhong；Xie, Lingxi；Zhang, Xiaopeng；Wei, Wei；Liu, Wenyu；Wang, Xinggang；Tian, Qi

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.pdf) · [Code](https://github.com/UniLat3D/UniLat3D)

**方法：** UniLat3D将多视图视觉特征投影到表面体素，稀疏编码后在空位置补零，再压缩为低分辨率稠密几何/外观联合latent。单一flow Transformer生成UniLat，上采样同时预测占据并剪枝，再用稀疏Gaussian或mesh decoder输出资产。Mesh采用逐层八分细化，从64³提升到512³；先训到256³，再冻结旧路径单训256→512分支。局部放大深度/法线监督补细节，解码后移除退化面并填小孔。

**实验协议与预算：** VAE与flow在64 GPUs上于两周内训练，具体GPU型号及两者分配未列。训练约450000公开3D资产，重建以颜色L1/LPIPS/SSIM、KL与占据/几何损失监督。生成用4视图DINOv2特征FD，Blender渲染FOV40°、分辨率512并归一化物体；Gaussian/mesh分开列A100时间与模型参数。19人评23图像提示、4模型选最佳，按人/提示处理重复投票。固定commit为参考推理入口，条件encoder、稀疏库、解码/修补与采样成本共同计量。 所选reference pipeline从pretrained配置的image_cond_model选择DINOv2或DINOv3；该conditioning字段与FD评价的DINOv2 encoder分别记录。默认run入口50 steps/CFG5，按论文表所用sampling、attention实现及输出类型配齐后再对齐latency。

**数据与任务：** 训练来自Objaverse(XL)、ABO、3D-FUTURE、HSSD，约450000为筛选资产量。测试Toys4K全3218物体；复杂集为500 Sketchfab加500 Toys4K，总1000，和Toys4K主测试集合存在来源重叠，分组比较。另有GSO几何评估；所读正文未列GSO测试物体总数与训练跨源去重清单。图像条件取既有方法或由VLM生成，与真实照片分列。数据、底座模型与网站访问条件独立于作者代码根Apache2.0；源码以参考推理为资源入口。

**指标：** CLIP测渲染/条件图像相似度，FD用DINOv2特征；表中ULIP/Uni3D乘100。GSO的CD表值按10⁻³尺度，F-score阈值0.01；VAE PSNR/SSIM/LPIPS与生成分布指标分别比较。单flow统计生成阶段数，端到端仍包含稀疏化、两类decoder及mesh后处理。参数规模消融与联合/分离dense VAE消融固定任务解释，Gaussian外观质量、mesh几何和物理材质各设测量端点。 正式Findings版本的32s mesh与8s/3s Gaussian时间各有输出及attention条件；19页旧稿36s单独保留。将复杂测试集中的500个Toys4K成员作为来源重叠组，以asset为单位汇总，再对person/prompt重复投票聚类。

**结果与消融：** 正式Findings表：Toys4K Gaussian FD47.68对TRELLIS52.54，普通attention时间8/5秒，FlashAttention-3两者3秒。Mesh FD71.81对79.52、时间32/21秒；早期19页预印本表为36秒，版本分别保留。GSO CD2.01对2.08、F-score0.30对0.29。TRELLIS扩至1.81B的FD52.20，UniLat1.55B为47.68；分离dense VAE PSNR34.67/FD52.98，联合34.80/47.68。用户选票UniLat38.6%、Hunyuan28.9%、TRELLIS22.7%、Step1X9.8%，为4选1比例。

**适用条件：** 几何/外观联合表示的收益随latent容量、训练源、decoder分辨率和修补策略变化；固定这些条件后检验统一接口的贡献。采用Findings正式13页版定义输出配置与比较条件。单flow与总延迟分开，正式Gaussian在FlashAttention-3下和TRELLIS同为3秒，mesh更高分辨率增加解码时间。参考代码的DINOv2/v3选择、16³归一化路径、稀疏依赖和模型配置各自核定；重建/渲染性能之外，材质、隐藏面与后处理敏感性需独立评估。

**版本：** CVPR 2026 Findings正式13页版；会议月2026-06，独立正式出版月/日及PDF发行日未知。

**资源与许可:** 固定commit参考推理实现，根Apache2.0；含encoder、GS/mesh decoder、flow与Euler sampler。条件模型、16³归一化路径、稀疏依赖/子模块、权重与完整训练环境分别配置。

## [2025-10 · 会议月] MS3D / Multi-scale Latents

MS3D: High-Quality 3D Generation via Multi-Scale Representation Modeling

**元数据作者：** Luo, Guan；Zhang, Jianfeng

**所读版署名：** Guan Luo；Jianfeng Zhang

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.pdf)

**方法：** MS3D以有位姿的多视角RGB和法线重建mesh。层次结构latent从粗到细，Transformer处理全局关系，稀疏卷积注入局部信息；占据预测筛选体素并分裂为8子节点。跨尺度插值特征拼接后由MLP解码连续SDF，SAMv2多尺度图像特征通过视图感知局部cross-attention注入相应层。几何后轻量纹理autoencoder融合RGB、几何位置与法线，并补全未见区域。层次占据、TSDF及多尺度颜色/法线渲染共同监督。

**实验协议与预算：** 几何与纹理分训于8 A800、每GPU batch1；几何100000步/5天，纹理40000步/2天。SDF监督结合512³格心与近表面点，Dual Marching Cubes提mesh并用nvdiffrast渲染。主单图比较中MS3D、InstantMesh、MeshFormer、TRELLIS*采用Zero123++生成视图/法线，CRM/LGM沿原前端。另以GT有位姿视图做模块消融；固定24小时训练的监督比较单列。低于5秒为重建阶段，纹理模块低于1秒，外部生成前端另计。 主表采用生成多视图前端，Table2模块消融采用有位姿GT图像；将图像前端、相机对应、结构/特征和渲染监督作为独立比较轴。24小时render监督实验按其实际预算保留，表内完整配置另行列示。

**数据与任务：** 训练为筛选后的Objaverse子集，正文未列该子集资产总数；每物体36视图，两个俯仰层各24与12，预处理为watertight mesh计算SDF。测试GSO全1030物体；OmniObject3D文字称每类随机5个、合计1038形状，保留两项来源陈述，具体类别采样清单需核。评估每形状均匀采20000表面点并与GT对齐。文本示范使用DreamFusion/MVDream来源的480 prompts。训练/测试资产ID、跨源重复及前端预训练重叠需单独记录，原始数据许可与访问沿各发布方。

**指标：** 颜色/法线PSNR与LPIPS测视图重建，F-score与Chamfer distance测对齐mesh表面，20000点为每形状单位；正文所读范围未明确F-score距离阈值。分开统计真实多视图输入、生成多视图前端和文本条件，按前端与资产split配对比较。多尺度/单尺度、DINO/SAMv2及稀疏卷积消融共同固定输入和训练预算。GT视图的模块消融数值与主单图流程独立，局部纹理耗时和全流程延迟分别报告。

**结果与消融：** 主表GSO PSNR20.54/F-score0.979/CD0.026，对TRELLIS 20.34/0.955/0.035；OmniObject3D为21.86/0.963/0.033，对21.09/0.933/0.039。GT视图模块消融完整模型颜色PSNR34.08，DINO为32.10、单尺度SAM为30.16；完整模型法线PSNR34.71/CD0.010。文字中的24小时多/单尺度监督比较为33.52/32.32，保持其预算来源。文本到3D在主文以图例展示，几何质量定量来自明确的图像/多视图设置。

**适用条件：** 生成多视图的相机、纹理与法线一致性决定后端输入质量；与真实有位姿视图分组测试可定位前端误差。Watertight预处理和连续SDF对开放薄面/复杂内部需补专门样本，层次细化的占据筛选也需检查细小结构召回。固定24小时监督比较、完整模型消融及主单图评估各保留输入/预算口径。模型支持外部图像或文本生成前端的组合，分别记录前端、重建与纹理的预算、许可及泄漏控制。

**版本：** ICCV 2025正式开放正文，13页；论文集月2025-10，所读PDF独立发行日未知。

## [2026-06 · 会议月] CUPID

CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling

**元数据作者：** Huang, Binbin；Duan, Haobin；Zhao, Yiqun；Zhao, Zibo；Ma, Yi；Gao, Shenghua

**所读版署名：** Binbin Huang；Haobin Duan；Yiqun Zhao；Zibo Zhao；Yi Ma；Shenghua Gao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.pdf) · [Code](https://github.com/cupid3d/Cupid)

**方法：** 在TRELLIS级联flow中联合采样occupancy和UV cube，UV为每个3D voxel锚定输入像素的2D坐标；由对应解camera matrix再分解K/R/t。第二阶段把估计pose投影位置的DINO特征经SLAT encoder压缩，并补浅层卷积细节，和当前噪声latent拼接条件化形状/外观flow，输出完整canonical mesh/Gaussian。单对象完整形状的概率生成与相机对应联合建模构成条件生成端点；场景则先分割逐对象生成，用MoGe pointmap和Umeyama相似变换合成。 UV cube为canonical voxel保存归一化pixel坐标，第二阶段在相机投影位置双线性采DINO与浅层visual features。逐对象生成的canonical尺度与场景全局尺度分开，scene用MoGe pointmap对应再作Umeyama相似变换。

**实验协议与预算：** 主评测Toys4K约3K合成对象、GSO约1K真实对象；按深度/相机反投影GT点，完整3D方法只渲染可见深度形成点集，再用MoGe scale–shift对齐。VGGT额外用GTmask，条件单列。输入一致性按方法的估计相机重渲；OpenLRM/LaRa用GTintrinsics。完整3D量化在Toys4K绕竖轴均匀4view计算CLIP，pose-conditioned消融区分GT粗几何/pose与第一阶段采样。主文未列精确train/val拆分、训练GPU/步数或同硬件端到端时延。场景/多view扩展主要为定性，后续GenSfM结果另列。 固定release在camera decode前把voxel中心映射为(coord+0.5)/resolution−0.5；默认DLT、可选EPnP。UV support默认复用structure occupancy，若不足10 activated voxels就按0.05步长放宽logit threshold；这保证数量下限，solver的几何rank与异常对应处理另测。crop后相机在最终返回前de_crop还原，像素归一化、crop参数与K/R/t一起保存。

**数据与任务：** Toys4K和GSO用于主文对象级测试，约3K/1K是作者评测描述，Toys4K数据集总名额与实际测试数量分开。训练依托TRELLIS canonical资产先验，场景遮挡适配用随机conditioning mask；完整训练资产构成、逐对象去重、validation及评测抽样ID未在本篇主文细分。GSO真实物体并不意味着本实验提供真实不可见面几何终测。官方入口https://cupid3d.github.io；作者代码根MIT，README列diffoctreerast/Modified Flexicubes的独立条款；数据、权重与子模块按各自许可和访问条件。 arXiv v1题名为CUPID: Pose-Grounded Generative 3D Reconstruction from a Single Image，正式CVF版题名为CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling；同ID不同版本题名并存，作者顺序一致，首稿时间仍为2025-10-23。

**指标：** 可见几何报告MaskIoU、CD mean/median和F@0.01/0.05，保留MoGe scale–shift对齐以及VGGT GTmask条件。输入图重渲用PSNR/SSIM/LPIPS，表中SSIM以96.81等百分制显示。完整物体量化是4新view的CLIP图像相似度，分别用ViT-B/16与ViT-L/14；语义相似、可见几何和不可见面真实误差各有含义。UV/camera对应的拟合误差与多对象全局scale/pose配准分别报告，输入PSNR提升本身不等于全场景几何提升。

**结果与消融：** Toys输入PSNR30.05对OpenLRM26.41，GSO28.68对25.79；GSO可见CDmean1.823对OpenLRM3.741，但MoGe1.743和VGGT1.396更低。Toys CDmean2.534对MoGe1.284，median.236低于MoGe.581，尾部误差与典型样本取舍保留。完整3D CLIP ViT-B/16为.9501对TRELLIS.9465，ViT-L/14为.9291对.9210，均为4view语义端点。PAC以GT粗几何/pose得PSNR34.86，采样为30.05；同采样baseline27.47，不能把GT结果当完整pipeline分数。 Table4 full PAC在GT coarse geometry/pose为PSNR34.86、sampled为30.05；无PAC对应31.84/27.47。仅加入visual latent但未加低层feature的两组为32.37/27.85，occlusion-masked版本32.39/27.74；把GT输入收益、预测pose误差和visual detail贡献分别比较。

**适用条件：** 适用于具对象mask的单图完整形状生成与相机联合估计，mask边界、偏中心synthetic训练及外观烘焙光照影响真实输入。场景组合仍依赖MoGe全局pointmap和逐对象相似配准；主文occlusion-aware训练与固定release README仅支持non-occluded assets的接口限制分别保留。release默认pose_solver=dlt，可选epnp；对solver分支、RQ符号、异常对应及退化情况固定评测约定。4view CLIP和可见点对齐给出语义/可见面证据，隐藏面真值与材质解耦需独立协议。

**版本：** CVPR 2026正式正文，12页；首稿及观察arXiv 2510.20776v1日期2025-10-23；正式版读版日/精确出版日未知，CVPR记录月2026-06。

**资源与许可:** 作者实现提供两阶段flow、UV camera decoder、mask/crop处理与mesh/Gaussian输出。根MIT许可，renderer/Flexicubes条款单列；默认DLT/可选EPnP，按voxel中心、crop/de-crop和相机约定比较。README scene接口限定non-occluded assets，GenSfM作为后续工作单列。

## [2025-11] LoG3D / LoG-VAE

LoG3D: Ultra-High-Resolution 3D Shape Modeling via Local-to-Global Partitioning

**元数据作者：** Yang, Xinran；Lai, Shuichang；Lyu, Jiangjing；Li, Hongjie；Pan, Bowen；Li, Yuanqi；Guo, Jie；Zhou, Zhengkang；Guo, Yanwen

**所读正式版署名：** Xinran Yang；Shuichang Lai；Jiangjing Lyu；Hongjie Li；Bowen Pan；Yuanqi Li；Jie Guo；Zhengkang Zhou；Yanwen Guo

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.pdf)

**方法：** UDF近表面u<4/N保留、其他clip5/N后归一化；8³ UBlock默认padding2为12³输入，局部3D卷积与全局shift-window sparse Transformer组成16通道VAE，重叠输出pad-average。Eq6写平方L2，正文实验说明实际改用Huber，另加KL。MC取正等值面1/N；图生3D用Structure Flow预测128³支撑，再用Structured Latent Flow生成latent。

**实验协议与预算：** 约500K ABO/HSSD/Objaverse-XL过滤资产，8H20/5天/batch1，先1024³再微调2048³。Toys4K细节子集和私有iHome类别OOD，精确测试数/成员未列。主量化为VAE重建，图生3D为§4.4/Fig5定性；baseline存在256³和1024³分辨率差。 AdamW初始学习率5e-5；8 H20/5天的模型训练预算与2048³表面提取时间分列。padding2把8³输入块扩到12³，重叠区域的UDF数值取平均，latent token个数随激活块数而变。

**数据与任务：** 约500K训练mesh、UDF有效体素、UBlock、latent token、测试mesh和渲染法线图分别计；保留源资产/过滤/划分/许可证及重叠对象控制。iHome私有访问和确切数量未列；2048³是场分辨率，非样本数或输出顶点数。

**指标：** Table1 CD×10^5、F1@0.001/0.01×100；NMSE为渲染法线误差，SNE聚焦锐利区域。与LATTICE点到面CD×10^4保留各自距离/归一化/显示倍率。重建表与图生3D定性结果分别记录，渲染视图按对象分组。

**结果与消融：** Toys4K1024³ NMSE0.34/SNE1.13/CD0.06/F1@0.001 = 42.85 / F1@0.01 = 99.94；2048³为0.29/0.85/0.06/42.98/99.96。iHome CD0.06与TripoSF0.06持平。去padding为NMSE0.58/SNE1.90；padding1/2/3分别0.40/1.24、0.34/1.13、0.33/1.13，收益趋缓且内存增加。 去掉全局Transformer时NMSE/SNE/CD/F1@0.001为0.96/2.92/0.07/42.48；去掉局部UBlocks为2.13/3.74/0.09/41.77，对照完整0.34/1.13/0.06/42.85。这些是1024³重建消融，不填充单图生成的定量表。

**适用条件：** 正等值面MC形成有限偏移/厚度，精确原始开放/非流形拓扑另测。2048³提面开销高，完整图生3D时间未列；主重建量化与生成定性分开。私有测试集访问、数量和划分细节有限，分辨率/预算不同随baseline列出；几何不含纹理。

**版本：** CVPR 2026正式正文，11页

## [2025-11] VLM3D / Differentiable Critic

Let Language Constrain Geometry: Vision–Language Models as Semantic and Spatial Critics for 3D Generation

**元数据作者：** Bai, Weimin；Li, Yubo；Luo, Weijian；Lai, Zeqiang；Wang, Yequan；Chen, Wenzheng；Sun, He

**所读版署名：** Weimin Bai；Yubo Li；Weijian Luo；Zeqiang Lai；Yequan Wang；Wenzheng Chen；He Sun

[Paper](https://proceedings.mlr.press/v306/bai26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bai26d/bai26d.pdf) · [Code](https://github.com/AI4ImagingLab/VLM3D)

**方法：** 冻结Qwen2.5VL7B，对内容与几何标准构造一条二元query，r=zYes-zNo；SDS−lambda*r优化三维参数，另在native latent采样中加reward梯度；实现须保留图像预处理梯度。 同一binary prompt联合检验content与geometry，单次Yes−No logit差是联合critic标量；每个目标的独立贡献需用query消融比较。最小化source的No−Yes loss与最大化该reward符号对应。

**实验协议与预算：** 优化分支用110 GPTEval3D prompts、GPT4o-mini pairwise Elo，单A100每资产2.2h。native分支50步约60s，另24个展示案例prompt；优化与native设置、骨干版本和样本选择分别记录。 同版附录native TTG从文本先用MVDream生成reference image，再每步decode/render512×512并反传；50步引导权重10线性降至0。该native路径与所读MVDream selected配置10000步/4views及64→256分辨率分开。 native实现说明为Hunyuan3D2.0，对照文字/图为2.1，版本映射分开核。

**数据与任务：** GPTEval3D110 prompts；native24案例

**指标：** 六维GPT-Elo评text alignment、3D plausibility、texture/geometry detail、texture-geometry coherence及overall；native CLIP-D/FID/CLIP-FID/Geometry按source越低越好。logit reward、learned-judge偏好与实测几何正确性分别解释。

**结果与消融：** 优化Overall Elo1268.6 vs DreamDPO1203.1；24例FID274.9 vs Hunyuan338.6、CLIP-D0.19 vs0.23。

**适用条件：** VLM分数与像素梯度量测感知语义，不等几何/物理真值；长复杂prompt仍丢细节。native设置正文Hunyuan2.0、比较行/图Hunyuan2.1的版本桥接未明确，24例来自展示案例。不同版本/案例分布与评审模型偏差需保留，不能归为同骨干无偏全量优势。 梯度链检查还需对齐token选择、输入缩放/归一化和所加载processor版本；源码静态路径与实际数值梯度测试分别记录。

**版本：** ICML 2026正式正文，21页

**资源与许可:** 固定版本含tensor图像预处理、MVDream guidance/system/config及生成脚本，优化Yes/No logits差；Apache-2.0。 selected tensor路径执行resize/normalize和process_precomputed_tensors，最终forward用可微pixel_values；这是静态路径核对，未执行梯度或native采样复现。 所选固定版本的qwen_prob_loss默认False，以logit差构造critic loss；另有二元概率差分支。两分支对同一logit gap的梯度幅度各记，使用时对齐critic开关、最终loss权重及实际启动配置。

## [2026-06 · 会议月] FlashMesh

FlashMesh: Faster and Better Autoregressive Mesh Synthesis via Structured Speculation

**元数据作者：** Shen, Tingrui；Zhang, Yiheng；Tang, Chen；Ping, Chuan；Zhao, Zixing；Wan, Le；Wang, Yuwang；Wang, Ronggang；He, Shengfeng

**所读版署名：** Tingrui Shen；Yiheng Zhang；Chen Tang；Chuan Ping；Zixing Zhao；Le Wan；Yuwang Wang；Ronggang Wang；Shengfeng He

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.pdf)

**方法：** SP-Block并行预测未来token，HF-Block将上层草稿与低层KV cache融合。点标签区分历史、新点和批内共享点；只修正draft，复制邻近共享顶点后按z-y-x重排。骨干用causal mask验证后续token，再接收匹配段。coordinate/label交叉熵联合训练，label权重0.3。面/点/坐标草稿相关性可减少串行前向，网络共同训练、几何修正及验证规则的分布效应仍需单独检验。 face层草稿经过SP和两级HF，point层经SP和一级HF，coordinate层只经SP；HF以草稿作query读取当前层历史KV。intra-batch label的点先查重，缺匹配时复制当前triangle之外最近new point，再按z-y-x排序；main token保持原值。

**实验协议与预算：** 约100K ShapeNetV2/Toys4K及获许可私有资产，过滤面数>10000；测试为训练外ShapeNet500和gObjaverse500。16 H20训练，0.5B/1B/Mesh-RFT/2B变体为3/5/5/10天，lr8e-5。H20测TPS，默认面/点草稿18/15；Mesh-RFT基线只复现hourglass骨干，不含M-DPO。主表、消融表与大小模型保持各自参数和分母，完整每对象响应时延、分辨率及采样策略另计。 Fig5在D=2的例子中按连续匹配段接受，验证后的新main/后续draft随下一次pass推进；正文latest-match表述与first-mismatch、随机sampling及fallback规则需在同一实现下对应。固定reference point cloud、输出坐标量化、temperature/seed和生成token数，再记录每次draft/修正/验证与cache更新成本。

**数据与任务：** ShapeNetV2、Toys4K与商业授权私有mesh混合约100K，测试各500个ShapeNet/gObjaverse mesh。训练资产数、测试对象数和5000表面采样点分开计；完整族级split、validation和跨源近重复ID未给，ShapeNet留出不等于私有混合的全局去重。入口为正式[论文](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)及PDF，数据依各来源条款访问。首次arXiv2025-11-19，正式CVPR2026论文集2026-06；所读正式PDF精确发行日未知。 point-cloud条件、测试对象和surface metric采样分别保存ID/单位；训练私有混合中的许可和近重复控制需逐来源对应，100K训练mesh与两个500测试组分别计数。

**指标：** CD/HD由生成与GT各5000个均匀表面点计算，bboxIoU刻画全局框；TPS为生成token总数/总秒数，速度倍率以同骨干TPS为分母。token预算、实际顶点/面数、模型大小和硬件应与几何误差共同保存。接受token均值、草稿长度和验证开销有不同分母；吞吐、完整对象延迟、拓扑有效性与精确采样分布保持分别评估。 face draft数按9的倍数、point draft数按3的倍数设置；Table3的Face-Acc/Point-Acc是每次draft预测验证正确token的均数。多层草稿有重叠，因此均数除draft长度得到的局部yield应与最终新增token/pass及wall-clock TPS一起报告。

**结果与消融：** Meshtron1B的98.6→180.4 TPS约1.83倍，CD0.121→0.120，参数1.1→1.6B；2B为67.3→136.6 TPS约2.03倍，参数2.3→3.4B。小模型CD0.137→0.140、bboxIoU0.852→0.843回退。Table2的SP/HF/Correction吞吐109.7/176.5/180.4，以95.5基线分列。Table3的27-27为114.4 TPS，低于18-15的180.4；9-9的139.9/98.6约1.42，印出1.52，统一分母排名用实际TPS。 Table3的18-15为9.80/18及10.04/15，27-27为8.24/27及8.39/27，TPS对应180.4与114.4；更长草稿减少单位draft yield。Table2 baseline95.5与Table1/3同名Meshtron1B的98.6分列，180.4除这两个值约1.89/1.83，是按显示值派生的比率，原表数字保留。Table5 gamma0.1/0.3/0.5对应180.3/180.4/180.1 TPS，此设置下波动小，仍按相同sample/seed检验。

**适用条件：** 适合兼容hourglass token层次的原生网格生成加速。参数增大和共同训练与草稿机制共同作用；小骨干质量回退及过长草稿降速提示应按容量调参。几何修正与causal验证有实际价值，精确保持原始骨干采样分布还需给出完整接受/拒绝与采样规则。bbox/CD/HD不能直接保证连通性、无翻面或语义可编辑性，固定输出规模后再测端到端成本。 选择draft长度时同时约束model容量、坐标量化与完整mesh大小；局部shared-vertex修正后还需测重复面、退化三角形、连接性与orientation。对joint-trained backbone、固定backbone的sampling分布、最终geometry提升分别设比较端点。

**版本：** CVPR 2026正式会议正文，10页；精确发行日未知；首稿及观察arXiv2511.15618v1日期2025-11-19，正式所读版发行日/精确出版日未知，CVPR记录月2026-06。

## [2025-11] NaTex

NaTex: Seamless Texture Generation as Latent Color Diffusion

**元数据作者：** Lai, Zeqiang；Zhao, Yunfei；Zhao, Zibo；Yang, Xin；Huang, Xin；Huang, Jingwei；Yue, Xiangyu；Guo, Chunchao

**所读版署名：** Zeqiang Lai；Yunfei Zhao；Zibo Zhao；Xin Yang；Xin Huang；Jingwei Huang；Xiangyu Yue；Chunchao Guo

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.pdf)

**方法：** 几何分支编码位置/法线，颜色分支编码位置/法线/RGB，几何latent作为颜色encoder query联合训练。颜色监督同时覆盖表面及沿法线偏移的near-surface点，几何用归一截断UDF及KL。DiT以query位置RoPE和逐token几何latent通道拼接提供条件，DINOv2-Giant输入1022图像并mask裁切；可再拼初始颜色latent，序列长度不增加。 式3把flow的噪声拟合与同一形状在2种光照下预测的一致性项相加；光照一致性权重与near-surface查询偏移阈值分别记录。材质生成复用color VAE，但另训以albedo latent为条件的generator。

**实验协议与预算：** NaTex-2B训练最多6144个64维token，重建推断比较6144/12288/24576。生成量化沿MaterialMVP同测试集及albedo协议，商业模型图示使用其自身几何，非相同mesh对照。PBR需训练同架构的独立材质生成器；5步refine和1/5/10步生成仅有定性图。训练源规模、精确测试对象数、硬件/采样全链时间未完整列明。 6144/12288/24576×64是VAE重建容量设置；同一对象的6个正交渲染view用于带星号的指标。channel拼几何/初始颜色条件保持序列长度，但增加输入通道及projection工作，需连同decoder查询/UV烘焙测预算。

**数据与任务：** 给定mesh/参考图；同MaterialMVP测试集，精确成员与独立对象数未知。训练数据规模、划分、跨源重复和资产许可未知。点云颜色PSNR与六正交渲染视图的PSNR*/SSIM*/LPIPS*分开；多视图仍属于同一资产。2D分割颜色作为输入的part语义探索，与有监督真实part标签评测分别解释。

**指标：** 生成albedo：cFID/CMMD/CLIP-I/LPIPS；VAE：点云颜色PSNR和六视图渲染PSNR*/SSIM*/LPIPS*。UDF几何辅助监督与颜色重建各有目标；几何条件、一步生成及PBR应用的图示不提供独立系统量化。

**结果与消融：** albedo cFID21.96/CMMD2.055/LPIPS0.102，对MaterialMVP24.78/2.191/0.121；CLIP-I0.908低于0.921。6144→24576 token，点云PSNR28.74→30.86，渲染PSNR*31.70→34.30，LPIPS*0.0492→0.0411。原生几何tight embedding/RoPE、一步与refine的增益主要为定性比较。

**适用条件：** 可查询颜色场和逐点几何条件支持纹理对齐，隐藏区域仍依赖生成先验。VAE兼容多通道与一个已训练生成器覆盖全部任务分开；材质生成需独立模型，分割和一步能力依具体图示设置解释。重建token扩容与生成质量/延迟分别测量；商业模型自带几何的比较包含形状影响。

**版本：** CVPR 2026会议正文，11页

## [2026-06 · 会议月] Yo’City

Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion

**元数据作者：** Lu, Keyang；Zhou, Sifan；Xu, Hongbin；Xu, Gang；Yang, Zhifei；Wang, Yikai；Xiao, Zhen；Long, Jieyi；Li, Ming

**所读版署名：** Keyang Lu；Sifan Zhou；Hongbin Xu；Gang Xu；Zhifei Yang；Yikai Wang；Zhen Xiao；Jieyi Long；Ming Li

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.pdf)

**方法：** Global Planner给city大小/功能district布局，Wikipedia城市结构RAG经GPT-4o-mini提炼；Local Designer联合细化各district的grid描述。各grid并行产生带公共平台的等距图，图像编辑去平台/修外观，VLM produce–refine–evaluate反馈后转Hunyuan3D资产，按grid拼装道路地面。扩展时VLM给新grid描述和定性远近scene graph，BFS得到有限可行位置X；在X上最小化有符号加权欧氏距离加负SentenceBERT邻格相似度。正权拉近、负权排远，λ权衡语义，不把有限argmin解释成任意空间全局最优。 Eq2对邻居embedding similarity求和；候选邻居数变化时，其语义奖励的量级也变化。固定BFS候选边界、grid间距、N(x)定义及λ，分别比较距离、语义与hard-constraint成功率，再解释新grid的最终位置。

**实验协议与预算：** 100城市文本prompt，30%人工/70%GPT-4o；GPT-4o规划、GPT-Image-1编辑、Hunyuan3D API转3D。比较TRELLIS/Hunyuan3D/CityCraft/SynCity，同prompt测VQAScore；GPT-5及10人对5视觉维度成对评胜率，每比较重复2次。分层规划消融与单阶段共用同one-shot示例。扩展量化为5城各4次任务，沿global city prompt评每步VQA，较长扩展例仅定性。完整API费用、生成/重试次数、端到端时长、场景/裁判抽样及误差条未给全。 Figure5为5条city序列，各含step0与4次扩展，即20个新增步骤、25个city-state分数位置；保留city内相关性，按city汇总。produce/refine/evaluate每轮调用数、失败终止规则和并行度与后续串行扩展分开记录，给出完整source-to-city时长与费用。

**数据与任务：** 评测100城市prompt和生成city/grid集合，Wikipedia corpus作参考规划知识；prompt、city、district、grid、视图及judge次数分别计量。人工与GPT prompt覆盖风格/城市功能但不等真实城市重建GT；地图不作为输入，生成器预训练/百科/参考city重叠仍影响泛化。无新任务专用训练集拆分，模型API版本、Wikipedia快照、scene数/每scene view/扩展任务原始清单与资源许可细节未完整列出；应保存固定prompt族/资产族和区域条件以比较。

**指标：** VQAScore测城市prompt与render语义；五维Geometric Fidelity/Texture Clarity/Layout Coherence/Scene Coverage/Overall Realism是GPT-5/人工成对视觉偏好，胜率%与真实mesh误差分开。grid Alignment用grid图与城市query的VQA，Aesthetic为10分预测器；不同量表不混合。扩展VQA变异系数仅描述有限序列的相对波动，需结合均值、最坏步及失败比例；全局稳定分数不直接量测新增格约束/路网连通或碰撞。 CV=标准差/均值在重排同一组分数时保持不变；同时报告first-to-last变化、逐步最差值、新grid指令完成率和道路/边界约束。3.34%的具体跨city/step汇总方式需与原始score表对应，global-city VQA和local expansion task使用不同query。

**结果与消融：** 城市VQA0.7151对SynCity0.6975；对SynCity人工整体真实感88.00%、GPT84.50%，各裁判分开。grid Alignment0.6927/Aesthetic5.52对0.6572/4.95。共用one-shot的分层规划VQA0.7151对单阶段0.7034，GPT布局胜73.00%/整体75.50%。5城各4步扩展VQA变异系数3.34%，只在此样本/协议下报告，保留城市分组和最坏步骤分析需求。 Table2的grid Alignment提升.6927−.6572=.0355、Aesthetic提升5.52−4.95=.57；各自保留量纲。Table1对SynCity的Layout Coherence胜率为GPT86.00%/human89.50%，Scene Coverage82.00%/84.50%，与Overall84.50%/88.00%分别登记。

**适用条件：** 有限BFS候选集使有符号距离目标可求argmin，候选边界/格距/关系权重和λ会改变选择；语义相似度只提供上下文代理，不能保证功能邻接/污染隔离等约束。VLM反馈是渲染检查，生成资产还需独立几何/碰撞/通行验证。100prompt/5城4步规模、API版本与重复裁判的相关性限定泛化；持续扩展需要逐步累计漂移、局部失败率/资源增长和全链预算。并行grid生成与后续串行扩展、图像编辑/转3D调用应分别计时。 初始多grid并行生成和交互式逐步扩展采用不同依赖结构；长序列按新增grid数、原有资产变化、道路连通和重试增长分别验收。基于render的self-critic先提供可见质量反馈，隐藏结构与真实导航可用几何检查或任务执行单列。

**版本：** CVPR 2026正式正文，12页；首稿/观察arxiv2511.18734v1 2025-11-24仅作版本记录；实读正式CVF版精确发行日未知。

## [2025-11] PartDiffuser

PartDiffuser: Part-wise 3D Mesh Generation via Discrete Diffusion

**元数据作者：** Yang, Yichen；Li, Hong；Zhu, Haodong；Yang, Linin；Lei, Guojun；Xu, Sheng；Zhang, Baochang

**所读正式版署名：** Yichen Yang；Hong Li；Haodong Zhu；Linin Yang；Guojun Lei；Sheng Xu；Baochang Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.pdf)

**方法：** PartField分部后邻接BFS排序，BPT每部件padding到1024；组合self-attention使块内双向、块间因果，cross-attention只读全局与当前部件特征，依次完成每部件。

**实验协议与预算：** 约81K Objaverse/3DFront筛选对象，任一部件token>1024即排除该样本；0.3B/4096上下文/1024块；8H100-80GB三天后4H100两周。Objaverse/HSSD/3DFront各300随机测试，主设置未列成员去重清单；条件消融继承完整模型再多训原步数30%。

**数据与任务：** 训练Objaverse/3DFront；三个来源各300测试。PartField随机簇数定义部件及条件点标签；mesh/part/token块/点分别计。来源同名不能确定对象级保留关系，跨源重复与训练测试成员另列。

**指标：** CD为平均平方最近邻距离，显示值×10^3；HD、EMD、F1，主指标段未列F1阈值与确切距离点数。Table3为每mesh平均秒数与每块去噪步；块内并行、块间顺序和反复去噪分别计量。

**结果与消融：** Objaverse CD17.813优于MeshAnythingV2的24.402；HSSD CD5.364差于TreeMeshGPT4.522，3DFront F1 0.453低于0.462。去local CD29.125，去global54.728；每块1024步63.8秒/CD17.813，512步33.7秒/27.657，256步17.1秒/44.720。

**适用条件：** 上游分割/点特征与eligible部件筛选纳入预算，1024token部件限制复杂度。条件消融是完整模型继承后的额外适应实验，与等预算从零训练分开。减步带来时间/几何取舍，距离与语义可编辑/自交/拓扑另测。

**版本：** CVPR 2026会议正文，10页；正式PDF具体版本日未载，arXiv修订日单列。

## [2025-11] NI-Tex

NI-Tex: Non-isometric Image-based Garment Texture Generation

**元数据作者：** Shan, Hui；Li, Ming；Yang, Haitao；Zheng, Kai；Zheng, Sizhe；Fu, Yanwei；Huang, Xiangru

**所读版署名：** Hui Shan；Ming Li；Haitao Yang；Kai Zheng；Sizhe Zheng；Yanwei Fu；Xiangru Huang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SII-Hui/NI-Tex)

**方法：** 参考图guidance分支向albedo分支注入attention，再把该响应加到MR latent。BEDLAM同albedo跨帧训练、NanoBanana跨拓扑编辑与可切换albedo/MR监督组合。Fig6以目标帧normal/position与PBR监督，参考图取另一帧。以front/back GT约束latent优化构造误差样本，ResNet回归SSIM派生的逐像素IQA/UQ，用于增选视图并加权烘焙。 仅albedo训练的式6用alpha=2平衡与双通道式5的交替优化；Nano Banana编辑的反射不一致由关闭MR监督处理。IQA的错误模拟对front/back纹理作latent拟合，10个渲染view与GT形成SSIM误差配对，用于学像素错误分数。

**实验协议与预算：** 100K以上Objaverse、90K TexVerse、150K以上BEDLAM帧mesh和约50K编辑图；8 H200约10天，512²，论文batch2的设备分配未细分。BEDLAM roughness合成U[0,1]、metallic0，跨帧共享albedo。视图选择每次增选高预测误差视角并重新生成/烘焙，到最大view数或阈值停止。主量化10对象/10图prompt、多视图与42个随机seed设置，视角/seed不当独立实物。

**数据与任务：** Objaverse/TexVerse通用PBR与BEDLAM服装序列训练；DeepFashion2野外图用SAM2 mask；工业和Hunyuan3D生成目标mesh分列，4D-Dress同人跨姿态定性。编辑图、帧mesh、跨帧配对、物体与序列分别计，配对组合规模不等实物数。精确train/val/test成员、源间重复及逐资产许可未知。

**指标：** KID/FID为渲染图分布指标，真实metallic/roughness误差未量化。SSIM派生UQ是学习式IQA分数。Eq7的iUQ/icvg是argmax选中视图索引，不是质量百分比；正文平均像素和该式像素求和的实际候选权重需随实现明确。

**结果与消融：** KID0.0364/FID237.59，对Meshy6Preview0.0383/246.39、Hunyuan3D0.0528/272.34、Paint3D0.0695/293.45。主量化仅10对象/10图prompt；跨姿态、非等距拓扑与UQ烘焙主要由定性图支持，未据此估计大总体置信区间。

**适用条件：** PBR输出与BEDLAM人工MR标注的物理真实性分别验收；单图纹理迁移不自动反演真实材质。UQ强调可预测视觉误差，概率校准、视图阈值和完整推理预算需独立测定。Fig6的目标几何条件与参考帧外观条件分开，训练数据的帧/编辑配对相关性需要对象级划分。 固定selected配置含num_view10、view_size512、noise_in_channels12、inference batch1；这些入口配置与论文迭代选view阈值/总预算分别记录。所选inference调用外部view_processor进行选择和baking，精确IQA聚合/停止条件要在相应版本配置中核对。

**版本：** CVPR 2026正式正文，10页

**资源与许可:** 提供albedo/MR分支、扩散pipeline、训练入口及分阶段几何渲染/推理/烘焙接口；依赖与许可按对应组件条款使用。

## [2026-06] LATTICE / VoxSet

LATTICE: Democratize High-Fidelity 3D Generation at Scale

**元数据作者：** Lai, Zeqiang；Zhao, Yunfei；Zhao, Zibo；Liu, Haolin；Lin, Qingxiang；Huang, Jingwei；Guo, Chunchao；Yue, Xiangyu

**所读正式版署名：** Zeqiang Lai；Yunfei Zhao；Zibo Zhao；Haolin Liu；Qingxiang Lin；Jingwei Huang；Chunchao Guo；Xiangyu Yue

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.pdf)

**方法：** VoxSet VAE由含XYZ/法线/锐边标记的点云产生64通道latent；训练query jitter使点query适配推断体素中心。外部Hunyuan/TRELLIS先生成粗几何，体素化为query支撑，3D-RoPE rectified-flow DiT生成细latent，SDF解码+Marching Cubes。训练1024→6144token，可增加推断query数量。

**实验协议与预算：** 0.6–4.5B系列，主生成对照1.9B；DINOv2-G/1022图像条件，对照常用518，记录条件分辨率差。query消融DiT均200K步：1024token100K+3072token100K。重建归一化[-1,1]、点到面距离、F阈值0.001；Table3固定4096token比较query分辨率。 Query jitter的每轴扰动范围为[-1/(2R),1/(2R)]，R为要支持的最低分辨率；生成输入使用裁剪保长宽比且去class token的DINOv2-G特征。训练6144 tokens后12288/24576的test-time扩展同时增加推理工作量。

**数据与任务：** 约2B生成模型64GPU不足24小时为该训练阶段预算；VAE、外部粗几何生成、全链成本另计。LATTICE-Bench(R)为细节资产重建集，主文未列精确对象数/完整划分；生成相似度和商业模型偏好总体分别记录，商业人评人数未知。

**指标：** 重建点到面CD×10^4、F1×10^2且阈值0.001；ULIP/Uni3D文本/图像相似为生成指标，分别报告。token数需连同通道数、query支撑、图像条件与解码成本比较；人评图纵轴写胜率差而图注写胜率，暂不引用其数值。

**结果与消融：** 8192×64 latent重建CD2.909/F1 98.53，对Hunyuan9.157/91.57；20480token1.893/99.59。1.9B生成ULIP-T0.078对0.077，ULIP-I0.130持平，Uni-T0.254对0.251，Uni-I0.315持平。固定4096token的query-jitter分辨率128→256，CD5.32→5.36且F95.3→95.3。

**适用条件：** 粗几何和体素中心是实际条件接口，低成本生成模型训练数值需附带VAE/外部粗生成与图像条件成本。几何VoxSet不涵盖完整材质；更大query预算与固定模型参数分别记录。重建指标与生成相似度、人评分别解读，商业模型比较为示例/偏好且完整人数协议未列。 query数与channel数共同决定latent标量预算；8192×64为524288个标量，仍需结构条件、decoder与表面提取。按相同query支持域比较局部细节和CD/F1，额外图像分辨率也应匹配。

**版本：** CVPR 2026正式正文，11页

## [2026-06 · 会议月] MajutsuCity / Layout-Asset-Material

MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts

**元数据作者：** Huang, Zilong；He, Jun；Huang, Xiaobin；Xiong, Ziyi；Luo, Yang；Ye, Junyan；Li, Weijia；Chen, Yiping；Han, Ting

**所读版署名：** Zilong Huang；Jun He；Xiaobin Huang；Ziyi Xiong；Yang Luo；Junyan Ye；Weijia Li；Yiping Chen；Ting Han

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.pdf) · [Code](https://github.com/LongHZ140516/MajutsuCity)

**方法：** LLM把需求结构化为Layout/Assets/Materials/Skymap，SD2.1+LongCLIP先生成语义layout，ControlNet以layout条件生成height。提取footprint实例并按height拉伸粗体；等距渲染经图像编辑和VLM校准，或可选点云+参考图条件生成独立3D资产。Qwen-Image微调材质/skybox；地面/道路/水/植被用4平面层，树木Poisson采样、路沿距离变换采样，建筑经相似变换入场景。MajutsuAgent设计edit/add/delete/move/replace共5原子操作，编辑能力与几何/交通约束独立评价。 提供的instance helper以connectivity2连通域、external contours、minAreaRect和mask内mean height记录building metadata，再输出pixel-coordinate矩形polygon。该metadata接口与原始footprint、courtyard/细长结构及最终生成mesh分别对照，避免把矩形包围表示当完整建筑边界。

**实验协议与预算：** layout/height为512×512，AdamW lr1e-5、4 A100/100 epoch/global batch128；两阶段均DDIM50step/CFG9.0，生成在单A800。案例所有3D资产用Hunyuan3D，其他生成器用于数据资产库，条件分开。布局对InfiniteGAN/CityDreamer/CityCraft比FID/KID/IS；场景对CityDreamer/GaussianCity/UrbanWorld/CityCraft，以GPT-5和20人评SVC/SRC/MTF/LA。AQS为1–10绝对分；RDR每图至少10成对比较，再用TrueSkill汇总。完整测试数量/拆分、各阶段调用/延迟/内存与评审不确定性未列全。 固定release配置为Omni shape backend、50个surface points、seed42和最多3次VLM尝试；CLI的VLM review需显式启用。提供的wrapper把enable flag及attempt数传给下游，cache/skip-existing与overwrite改变实际运行stage。保存每个building的输入、启用开关、重用状态和重试/失败分母后比较总成本。

**数据与任务：** OSM来源13,300 layout/height样本、5语义类，GPT-5-mini生成文本；覆盖多洲城市，必须按区域/城市隔离近重复。3D资产为10建筑风格×20类型×5商业生成系统得1,000模型；其单位不同于layout样本或真实建筑数。另有2,300套PBR材料与1,000 HDR skybox，来源AmbientCG/PolyHaven等并有文本元数据。论文对材质库写CC0框架、生成建筑资产按各自条款，不能扩展成全库统一授权。作者[数据入口](https://huggingface.co/datasets/SereinH/MajutsuDataset)提供集合路径；版本日、完整split与资产级条款分别核定。

**指标：** FID/KID↓、IS↑衡量2D城市layout分布，条件满足/路网连通需另测。场景SVC为结构/视图一致性、SRC丰富复杂度、MTF材质纹理、LA光照气氛，均基于多视render评审；AQS 1–10和TrueSkill RDR是不同尺度。GPT/用户、人/图/成对比较为不同重复单位；同一图反复比较需按图或scene汇总。渲染偏好和VLM形状校准与点云/mesh真值误差、碰撞、导航/工程约束使用独立端点。

**结果与消融：** layout FID22.7/KID0.013/IS3.14，对CityCraft28.4/0.016/3.11。消融短prompt35.7/0.025/3.08、细空间text28.0/0.023/3.07、加LongCLIP22.7/0.013/3.14，IS在前两项不单调。SVC AQS GPT8.56/用户8.35、RDR34.13/26.76；LA AQS6.67/7.67、RDR32.68/25.78，跨尺度不相除。GaussianCity与UrbanWorld的GPT SVC绝对分6.73对6.17，但RDR23.56低于25.31，说明排名依赖协议；本方法两协议分别领先。 正式Table2中GaussianCity的SVC AQS为GPT6.73/user7.63，UrbanWorld为6.17/7.16；对应RDR23.56/20.40与25.31/23.89。保持SVC/SRC列、GPT/user和AQS/RDR三轴，比较同一endpoint的排序。

**适用条件：** 语义layout/height与形状条件约束生成范围，VLM校准阈值/循环需与真实几何偏差区分；资产相似变换与平面路面不能直接保证复杂地形/交通拓扑。生成器、材质和API串联的总成本、长编辑序列稳定性与约束成功率仍需按条件测试。AQS/RDR主要反映渲染评价，排名反转保留，图像级重复与区域/资产泄漏控制需明确。公开作者源码的LongCLIP/ControlNet与pipeline包装范围、上游生成器和独立编辑代理接口应分别记录。 论文的case-study Hunyuan3D和optional point-cloud策略，与release Omni+2.1 Paint/50-point profile分别记录；image-only兼容路径和可选review同样影响观测与计算预算。LongCLIP wrapper保留768→1024 projection为可训练参数而冻结encoder；该实现接口仍需对应实际训练checkpoint和数据split。

**版本：** CVPR 2026正式正文，11页；首稿/观察arxiv2511.20415v1 2025-11-25仅作版本记录；实读正式CVF版精确发行日未知。

**资源与许可:** 作者源码提供LongCLIP文本投影、ControlNet/U-Net布局与高度组件、城市/资产pipeline控制和建筑实例提取；上游Qwen/Hunyuan3D、模型/数据与编辑代理配置独立管理。

## [2025-11] CaliTex / PAA + CRA

CaliTex: Geometry-Calibrated Attention for View-Coherent 3D Texture Generation

**元数据作者：** Liu, Chenyu；Chen, Hongze；Bao, Jingzhi；Zhu, Lingting；Zhang, Runze；Chen, Weikai；Hu, Zeyu；Yin, Yingda；Luo, Keyang；Wang, Xin

**所读正式版署名：** Chenyu Liu；Hongze Chen；Jingzhi Bao；Lingting Zhu；Runze Zhang；Weikai Chen；Zeyu Hu；Yingda Yin；Keyang Luo；Xin Wang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.pdf)

**方法：** Single-view DiT先对noise/几何condition/reference做full attention；后续multiview DiT用CRA的condition-reference与noise-condition路径。PAA按PartField20组跨view交互，保留视内全attention，边界patch可多归属；六view经Lumitex回投影/补洞。约束明确限multiview阶段。 单视图输入为6×3L tokens；多视图阶段将六份noise、六份condition与平均reference合成13L，CRA覆盖38个attention blocks。跨组重叠的condition关系以token pair只算一次的union描述；标准化与具体合并约定属于实现参数。

**实验协议与预算：** 80K ObjaverseXL/Texverse、六768²及随机参考；FLUX.1-Kontext/LoRA16，8GPU约600GPUh。每mesh32albedo测试view，角色随机姿态参考/A-pose目标；25人1–5评分。主文未列总测试对象数、完整采样预算或MV-MSE数值对应阈值。

**数据与任务：** 80K对象、六训练view、32评测view、测试mesh、25评者分别计；对象ID/来源权利/游戏资产许可/pose/holdout随版本保存。PartField聚类与已验证语义标签分开，边界token可重叠分组。

**指标：** albedo FID/CLIP-FID/CMMD/CLIP-I/LPIPS，人评Qual/GeoAlign/MVCons；MV-MSE在六view的有效同位置投影pixel上比较，阈值/可见性/空pair与聚合均属协议。一致性与参考忠实度分别测量。 Eq9对有效投影对应像素作每view-pair均方误差再汇总；求和下标的有序/无序pair约定应与2/[N(N−1)]系数一并明确，并保留空有效集合的处理。人评25人、1–5分与测试mesh数/每mesh32视图分别计量。

**结果与消融：** FID157.8对Hunyuan3D-2.1的167.4，LPIPS0.2508对0.3215；MV-MSE0.0384，去PAA0.0415、去CRA0.0403；人评Qual4.53对UniTEX3.10，保留albedo/参考/评分设置。

**适用条件：** 20模型分区可能过/欠分且token可重叠，部件关系比精确点对应更粗。前single-view全attention使阶段性CRA不等全流程reference/noise隔离；albedo和人评与全PBR/重光照分开。

**版本：** CVPR 2026会议正文，11页

## [2025-11] Fast3Dcache / PCSC+SSC

Fast3Dcache: Training-free 3D Geometry Synthesis Acceleration

**元数据作者：** Yang, Mengyu；Yang, Yanming；Xu, Chenyi；Song, Chenxi；Zuo, Yufan；Zhao, Tong；Li, Ruibo；Zhang, Chi

**所读正式版署名：** Mengyu Yang；Yanming Yang；Chenyi Xu；Chenxi Song；Yufan Zuo；Tong Zhao；Ruibo Li；Chi Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.pdf) · [Code](https://github.com/Westlake-AGI-Lab/Fast3Dcache)

**方法：** TRELLIS/DSO初始稀疏结构阶段先全量计算；anchor相邻两次解码占据体素，以XOR变化量和固定斜率作对数线性预测。PCSC配额c_t为缓存数量，SSC融合归一化速度/相邻速度差选择小分数token，并周期刷新；后段CFG-off提高缓存比例。固定源码num_to_skip和largest=False支持此解释，归一化有1e-6保护。

**实验协议与预算：** 单RTX4090/FlashAttention；Toys4K筛71对象×12固定视图=852单独输入的图像条件，来自同对象的视图相关。单位立方体归一化+ICP、F阈值0.05。只测初始稀疏结构阶段，SLAT/纹理/完整资产链另计；表吞吐单位保留iter/s。

**数据与任务：** 71对象、每对象12视图、852图像条件与生成样本分别计；保留筛选、背景移除、对象ID和视图归属，按对象分组评估不确定性。无新增训练；推断缓存调度仍有模型相关参数。Toys4K许可与上游模型许可分别核对。

**指标：** 结构阶段表列iter/s、TFLOPs、归一化对齐后的CD与F-score@0.05。实测吞吐、计算量和质量分别记录；同对象视图相关。完整链预算应记录该阶段耗时占比f，再用1/((1-f)+f/S_stage)估计理想总加速并实测。

**结果与消融：** TRELLIS τ5 iter/s0.5055→0.6344，TFLOPs244.2→121.3，CD0.0686→0.0712、F54.8244→53.5003；τ8吞吐0.6426。DSO τ5/τ8吞吐0.4114/0.4071，TFLOPs126.0/115.4。TeaCache独用1.45、加本文1.74 iter/s，即2.84×/3.41×结构阶段倍速，CD0.0705/0.0701、F53.5567/53.9420；baseline0.0686/54.8244。仅速度F44.963、仅相邻差53.5394、二者54.0900。 关闭纠正的CD/F-score为0.0724/51.8157；斜率-0.7/-0.07/-0.007对应F-score53.4978/54.0900/53.7803。这些是结构阶段同一消融条件，不能把项目网页新增的EasyCache组合行并入该正式PDF的TeaCache表。

**适用条件：** 缓存近似有质量变化；斜率、刷新间隔和后段比例需校准。公式与选定实现将c_t用于缓存/跳过token数量。FLOPs更低的DSO τ8实测吞吐略低于τ5；结构阶段倍速与全资产端到端倍速分别报告。 固定commit selector以每token连续缓存计数和阈值3触发重算，acceleration权重0.7；Phase3另有每3步全纠正的默认配置。将论文Phase2每τ=3/5/8步全刷新与逐token最大stale age分别记录，源码参数到各表格设置的映射需逐配置明确。

**版本：** CVPR 2026正式正文，11页

## [2025-12] TEXTRIX

TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond

**元数据作者：** Zeng, Yifei；Bao, Yajie；Qian, Jiachen；Wu, Shuang；Lin, Youtian；Zhu, Hao；Li, Buyu；Zhang, Feihu；Cao, Xun；Yao, Yao

**所读正式版署名：** Yifei Zeng；Yajie Bao；Jiachen Qian；Shuang Wu；Youtian Lin；Hao Zhu；Buyu Li；Feihu Zhang；Xun Cao；Yao Yao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.pdf)

**方法：** 近表面稀疏属性grid经卷积/Transformer VAE由1024³压至128³、16通道。给定几何front位置图指导图像规范化，再投影稀疏volume经同VAE作条件，结合DINOv3；生成grid通过表面位置/UV查询。分割是标签属性训练任务，含上游2D mask/相似合并/聚类。

**实验协议与预算：** Objaverse/XL来源2048×2048纹理/标签与条件图；32A100、每GPU batch16、约30K步，1000训练timestep/15推理步/guidance3.0。正面重建和新视角分开；随机/复杂分割各100mesh，复杂阈值>10000锐边经DORA识别。主文未列确切纹理N/成员划分/两组重叠。 AdamW的学习率为1e-4、betas=(0.9,0.999)，条件drop概率0.1；以每GPU16和32 GPU计，名义全局batch为512，梯度累积未在该设置段给出。

**数据与任务：** 训练资产/占据voxel/空间分辨率/latent通道/图像/mesh分别计。两组各100不是已确认200唯一对象；随机RGB部件码、上游mask合并与聚类改变标签定义；给定几何和position/UV map保留在条件接口。

**指标：** 正面PSNR/SSIM/LPIPS、新视角CLIP/CLIP-FID、分组mIoU。1024³分辨率与稀疏voxel数量/显存分开；主表为颜色/标签，PBR逐通道另评价。查询需核坐标/角点权重/常量保持/接缝。

**结果与消融：** 正面PSNR30.0985对TRELLIS25.5405，去稀疏条件24.3984；复杂mIoU60.82优于PartField51.79，随机72.26低于74.63；MVAdapter加入模型CLIP-FID21.9120→21.7571。

**适用条件：** 原生属性生成包含front规范化、投影和最终表面/UV查询；标签采用专门的训练与条件流程，共享架构与checkpoint适用范围分别记录。大简单面与高频复杂表面的表现按组比较，PBR按通道评价。查询端固定三个局部坐标与8个角点的索引对应，检查常量场、角点还原和跨cell连续性。条件算例：印式Eq4中各α_i均取0.25、8个角点属性均为1时，字面权重和为3.375；标准三线性权重的和为1。该算例检验给定索引解释；周围文字所称trilinear interpolation、角点权重约定与实际查询实现分别对应。

**版本：** CVPR 2026会议正文，10页

## [2025-12] VRSketch2Shape

Order Matters: 3D Shape Generation from Sequential VR Sketches

**作者：** Chen, Yizi；Wu, Sidi；Xiao, Tianyi；Wiedemann, Nina；Landrieu, Loic

**所读版本与署名：** CVPR 2026 CVF OA正文（11页） · Yizi Chen; Sidi Wu; Tianyi Xiao; Nina Wiedemann; Loic Landrieu

**出处：** CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.pdf) · [Code](https://github.com/chenyizi086/VRSketch2Shape)

**方法：** 从形状显著曲率/锐边采样拟合Bezier笔画，经邻接图随机DFS构造顺序。三维Fourier坐标、显式stroke/point索引与SEP/EoS经BERT式encoder，条件化SDFusion；冻结64³ VQ-VAE，联合训练草图encoder/U-Net。ordering消融删除显式两级索引，仍保留空间点token。

**实验协议与预算：** 20838合成训练，900参考表面snapping真实草图来自15人，500微调/400测试；3DVRChair803/202另列。合成200epoch/batch16、真实300epoch/batch12、100DDIM步。指标每mesh4096点，按GT包围盒平移/尺度对齐，论文F阈值0.02。40额外草图=20自由+20参考，38评者各50对，共1900评分。

**数据与任务：** 四类别900真实：chair300、其余table/cabinet/airplane各200；合成20838、真实500/400和3DVRChair1005分开。15采集者/约225人时、40人评草图/100 sketch-shape对、38评者/1900评分分别计。保留ShapeNet资产、采集者/对象划分排重、snapping开关和源许可；自由20例没有GT几何。

**指标：** 论文CD×1000与F@0.02、4096表面点及GT box尺度对齐；零样本chair消融与四类真实微调测试分列。Likert1–5衡量对应，人评人数/草图数不等。RTX4090全链时间含encoder、denoise及SDF+MC，模型训练与合成草图预处理另记。

**结果与负例：** 四类真实测试F69.8/CD4.8，对Luo48.8/13.0；零样本chair全56.8/5.1，去显式索引48.9/7.1，去预训练12.0/99.9。自由手绘评分3.60±1.01对2.02±0.89，参考条件3.92±0.74对2.76±0.84。全链6.61±1.18秒=约0.026编码+6.55去噪+0.031解码/MC。

**适用边界：** 参考表面snapping和GT box评测对齐明确提供几何信息，自由手绘以20例人评为不同设置。固定64³ VQ-VAE限制细节，合成预训练+真实适配与联合encoder/U-Net训练是不同阶段含义。实现比较保留坐标归一化范围、距离单位、阈值与索引频率配置，再对应具体checkpoint/评测入口。

**版本：** CVPR 2026正式正文，11页

**日期：** 首次公开 2025-12-04；发表或会期 2026-06

**评价协议：** [归一化与F阈值](#vrsketch2shape归一化坐标与f阈值)

## [2026-12 · 会议月] MoCA

MoCA: Mixture-of-Components Attention for Scalable Compositional 3D Generation

**元数据作者：** Li, Zhiqi；Li, Wenhuan；Wang, Tengfei；Wang, Zhenwei；Wu, Junta；Wang, Haoyuan；Yang, Yunhan；Huang, Zehuan；Li, Yang；Guo, Chunchao；Liu, Peidong

**所读版署名：** Zhiqi Li；Wenhuan Li；Tengfei Wang；Zhenwei Wang；Junta Wu；Haoyuan Wang；Yunhan Yang；Zehuan Huang；Yang Li；Chunchao Guo；Peidong Liu

[Paper](https://neurips.cc/virtual/2026/poster/153055) · [PDF](https://arxiv.org/pdf/2512.07628v1)

**方法：** MoCA以rectified flow联合生成各组件vecset latent，由冻结decoder分别解码。局部块中形状token仅自注意，压缩token可读形状及压缩token，anchor可读全部本组件token。全局块逐head以anchor sigmoid分数路由25%相关组件的全token，其余组件保留8倍压缩上下文；分数乘key。训练按归一化分数随机选择，测试确定性top-k；随机ID embedding区分组件。 flow定义Zt=(1−t)Z0+t noise，预测noise−Z0；跨实现比较需同时转换时间方向与速度符号。单组件本身保持full vecset，其他组件按head分别路由。

**实验协议与预算：** 近2M公开/专业混合水密part标注mesh，最多32组件；32 H20训练512 token/40K步，再1024 token/10K步，附录按每GPU32 parts描述总batch1024，对象minibatch单位未另明确。场景在8 H20额外10K步微调，图像与实例mask组成7通道条件、图像编码器LoRA随DiT更新。CFG丢条件概率0.1、AdamW/BFloat16。PartObjaverse-Tiny 200对象、ABO随机100对象；PartCrafter用front view，其余对象基线随机view。场景按MIDI处理3D-FRONT测试集；超过16实例主要定性。单H20、每part 1024 token计一次forward。 两阶段对象学习率1e-4/4e-5，场景微调4e-5；随机ID codebook大小50。所有阶段的token数、part数与对象数分别记录。

**数据与任务：** 训练近2M是带part标注的mesh资产数，公开/专业来源比例与测试重叠控制未完整披露。对象测试PartObjaverse-Tiny为200对象、ABO为100对象；场景采用MIDI处理的3D-FRONT，训练另加每scene 4张isometric渲染和随机纹理墙/地板，最多32实例。消融另用Trellis-500K、最多16part、每part 512token。mesh、part、scene与view为不同单位。作者项目提供方法和资源入口；数据许可与专业素材访问条件分别按原始来源核定。

**指标：** 对象CD与F@0.10/0.05在所有part融合表面点上计算，没有生成part到GT part的对应；Self-IoU衡量部件交叠，越低越好。场景分别报scene和object CD/F@0.1及Self-IoU。运行时单位ms，对4/8/16/32part的local/routing/global和整模型单forward分列；这些分项与完整采样、VAE解码、峰值显存分别测量。

**结果与消融：** PartObjaverse CD 0.1010对PartPacker 0.1105，但Self-IoU 0.0125对0.0120；ABO CD 0.1027对0.1094、Self-IoU 0.0116对0.0119。场景CD 0.1201对MIDI 0.1548，object CD 0.1163对0.1442。32组件单forward 1894ms对2018，global attention 79ms对142，routing 36ms；4组件180ms对146。Trellis-500K消融CD：去全token路由0.1969、去压缩上下文0.1523、key改value门控0.1519、完整0.1180；单forward与整个生成预算分开。

**适用条件：** 融合几何与部件交叠分别评价；语义对应、关节和物理交互需额外标注及端点。场景额外实例mask、对象front/random视角及专业训练素材影响可比性。sigmoid乘key会改变有符号logit；负内积下缩小key可增大softmax概率，注意分配按实际分数和上下文测量。冻结VAE可能限制小组件细节，超过16实例的定性展示与定量测试分开。全流程时延需累计多次forward、路由、解码和条件处理。

**版本：** arXiv2512.07628v1，2025-12-08，17页；NeurIPS 2026已录用，正式论文集日期未知。

## [2025-12] MeshRipple / Frontier AR

MeshRipple: Structured Autoregressive Generation of Artist-Meshes

**元数据作者：** Lin, Junkai；Long, Hang；Guo, Huipeng；Zhang, Jielei；Yang, Jiayi；Guo, Tianle；Yang, Yang；Li, Jianwen；ZHANG, Wenxiao；Nießner, Matthias；Yang, Wei

**所读版署名：** Junkai Lin；Hang Long；Huipeng Guo；Jielei Zhang；Jiayi Yang；Tianle Guo；Yang Yang；Jianwen Li；Wenxiao Zhang；Matthias Nießner；Wei Yang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/MayMhappy/MeshRipple)

**方法：** half-edge BFS记录FIFO frontier与root，支持多twin与组件控制符N；face-level hourglass中frontier mask限可增长面，NSCA压缩/选择/局部窗口融合完整历史，pointer预测下一root偏移，推理仅采附着当前root的面。 坐标生成以9个scalar tokens组成一个三角面；正常root状态下，前两个顶点从root面选择一条反向有向边，第三顶点排除与前两点完全相同的坐标。component token可启动新连通分量。局部edge attachment、非零面积、闭合边界和全局交叉分别检查，便于区分结构约束作用的层级。

**实验协议与预算：** 约300K多源、500–20000面/组件和相交筛选，256bin、100类root头、[4,4,9]hourglass；40960点选16384条件点，1000面窗/20000生成上限，16A800/16天。artist300GObj+50Toys+50ShapeNet，dense500TRELLIS；距离1024点，消融128个5000面mesh，Table4资源表平均128迭代且窗长随规模变。 固定代码的root head先屏蔽超过当前可移动范围的offset，以temperature1/top-k1/top-p1取值；face坐标的提供配置为temperature0.7/top-k50/top-p0.95。wr_fix函数默认true，而该full-attention配置给false；开启时近期不合约束argmax比例>0.01会触发root移动干预，1000-token错误窗口和实际调用参数需随checkpoint保留。

**数据与任务：** Objaverse-XL/GObj/ShapeNet/Toys4K/3D-FUTURE；400artist保留与500合成dense总体分别记。跨来源成员重复独立控制；图生先TRELLIS输出mesh，再取点条件；3D-FRONT示例先壳/家具bbox后逐家具生成插入。 400 artist meshes和500 TRELLIS-generated dense meshes分别提供原始mesh IDs、point-sampling seed、量化版本及排除列表。多来源训练对象按规范asset ID与几何近重复查重；图像路径的TRELLIS资产、room shell和独立家具生成分别记录上游来源。

**指标：** CD显示值×10^3、HD、有符号NC，1024表面点；root对照MMD/1-NNA/COV；资源表为不同context/window下time和GB，完整资产生成耗时另计。局部root附着、组件控制和全局水密/自交分别测量。 Table4的5K/10K/20K/50K/100K context分别用1K/1K/2K/5K/5K face windows，128 iterations均值属于该resource配置。按相同context/window比较kernel时间和memory，再独立报告完整asset的prefill、逐token生成、point编码与上游TRELLIS时间；同时给出生成面数和frontier跨度分布。

**结果与消融：** dense CD48.73优于DeepMesh50.27，HD0.1057差于0.0893；artist46.68/0.0938。去root CD52.67→65.08；128-mesh消融中dense历史52.43/0.1025优于NSCA52.67/0.1058。5000面NSCA0.253秒/24.65GB对dense0.180秒/27.68GB；20000为0.398秒/30.16GB对0.419秒/38.15GB。50000 dense OOM；100000属于资源测试，主训练生成上限20000。 Table3由absolute coordinates改为index offset，MMD19.26→15.26、1-NNA71.71→50.73、COV47.56→58.29。Table4的20K memory从38.15到30.16GB，按原表计算减少20.94%；5K memory减少10.95%，time从0.180到0.253s增加40.56%。这些派生比例描述各自配置，不能代替单asset速度。

**适用条件：** FIFO frontier可能超过固定局部窗，NSCA历史检索提供额外上下文，任意拓扑完整性仍需独立检验。短上下文稀疏kernel省显存但更慢；100000资源测试与20000训练生成分别解释。图生含上游TRELLIS，场景示例分壳与家具；1024距离点可能漏局部缺陷。 16 A800×16 days给出256 GPU-days；与DeepMesh的128 A100×4 days=512 pretraining GPU-days及另列DPO比较时，硬件/利用率/训练阶段需一起保留。作者提供full-context10K与NSA20K两个profile，并说明NSA推理cache路径的速度条件；固定模型宽度、quantization、root干预和cache实现后，才能把resource table与实际推理延迟连接起来。

**版本：** CVPR 2026会议正文，13页；首稿2512.07514v1为2025-12-08，观察v2日期2025-12-09仅作版本记录；正式CVF版本的精确发行日未知。

**资源与许可:** 作者实现区分full-context与NSA模型，root offset采样与面坐标采样各有独立参数。提供的full-attention配置为128 coordinate bins、feature_dim768和10000面上限；正式实验给256 bins、embedding1024和20000面上限。比较时固定checkpoint、量化、宽度、context/cache路径和generation switches。

## [2026-06 · 会议月] WonderZoom

WonderZoom: Multi-Scale 3D World Generation

**元数据作者：** Cao, Jin；Yu, Hong-Xing；Wu, Jiajun

**所读版署名：** Jin Cao；Hong-Xing Yu；Jiajun Wu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/jin-cao-tma/WonderZoom)

**方法：** 输入图先重建E0，用户给zoom camera/prompt；粗层渲染经Chain-of-Zoom细化，再编辑出新结构。MoGe在已有深度有效mask上微调、SAM分段注册/Grounded-SAM隔离新物体；Gen3C补邻近camera视图，GeometryCrafter估视频深度。新pixel-aligned surfel追加到旧层，native scale=d/√(fx fy)，按parent/native/child的log插值调opacity。旧surfel冻结，新层只优化opacity/rotation/scale，position/color/native scale固定；Adam photometric loss0.8L1+0.2D-SSIM。 Eq4在相邻且对齐的scale下给出调制权重和为1。对同像素、单位kernel、无其他surfel的两层alpha合成，透射率为T=(1−o_aα_a)(1−o_bα_b)；当o_a=o_b=1、α_a=α_b=.5时T=.25，单层端点T=0。这是合成公式的条件示例，连续权重与恒定透射/颜色分别检验。

**实验协议与预算：** 8输入图含6真实/2合成，每图4新尺度共32新scene，E0到E4是同一层级序列；各法固定camera path与prompt。每新scene在9个sudoku式novel views测CLIP/感知质量；200个2AFC结果分zoom准确/视觉质量/prompt匹配，不当200独立scene或200人。对WonderWorld/HunyuanWorld/Gen3C/Voyager用官方实现，但3D与video输出接口不同。正文未给完整生成GPU/深度微调/新层迭代/调用与多尺度最坏预算，生成seconds和渲染FPS分开。 固定renderer的filter_scale、weight cutoff和focal mask后，沿scale边界测opacity、颜色、深度与有效primitive数。旧surfel保持、depth estimator微调、新surfel优化与辅助view生成各有成本；浏览器展示器和原生scale-aware renderer采用不同实现，演示FPS与论文Table3分开。

**数据与任务：** 测试8源图跨field/city/forest/underwater，其中sunflower/coral合成，其余真实公开图；32是生成的新尺度状态，9 view是同状态重复观察，原图/层级/视点应分层汇总。文本可插入粗层未含的新物体，细尺度没有真实对应GT。初始scene、prompt族、camera路径、生成器/预训练重叠影响比较；来源许可和发布scene/上游模型版本条件分别适用。论文及[作者项目](https://wonderzoom.github.io/)为入口；现有小规模例与任意尺度数的长期稳定性需分别测试。 32个新增scale状态×9个view设计上对应288个scene-view位置，按8个原始source hierarchy聚合，有效位置和失败另列。200个2AFC结果的参与者、每method/criterion分配与重复关系需对应原始记录，不能由77.8%等比例反推唯一票数。

**指标：** CS=CLIP对prompt，CIQA=CLIP-IQA+，QIQA/QIAA为Q-align质量/美学，NIQE↓；均为render语义/感知端点，另设真实几何/遮挡一致性。2AFC偏好与自动指标分列；Time是生成一个新尺度scene秒数，FPS/GB是给定多尺度表示渲染。Eq4相邻同位置surfel的log权重和为1，alpha前向合成还依基础opacity/颜色/排序，权重互补与最终像素恒定分别验证。

**结果与消融：** CS0.3432/CIQA0.7035/QIQA3.926/NIQE3.695/QIAA2.986，WonderWorld0.2687/0.5064/1.081/21.74/1.339。生成新尺度62.1s慢于WonderWorld9.3s、快于Gen3C306.7s；各链成本比较保留。对Gen3C 2AFC zoom准确77.8%/视觉83.8%/prompt96.1%。移除opacity调制7.96GB/1.4FPS，完整3.40GB/97.2FPS；深度注册和辅助view消融为图示形状/缺洞改善，未给独立数值表。 Table3的7.96→3.40GB相差4.56GB，按7.96GB算减少57.29%；97.2/1.4为69.43倍渲染FPS比。Table1的62.1秒是生成新scale场景时长，分别与9.3秒或306.7秒的对应流程比较，原生渲染比率和生成时长保留独立预算。

**适用条件：** 新细节受生成先验驱动，粗深度误差可传播到fine-tune/分段注册；单图和生成辅助视图的背面真实几何需独立观测。原层不重优化仍有深度微调/新surfel优化，62.1s生成与97.2FPS渲染对应不同步骤。log opacity和为1不单独保证alpha合成颜色/透射严格不变，需测多层排序、细节跨边界和新层数量增长。8源图/4新尺度/32状态与相关view样本限制长期无界推断；记录全链模型/视图/步数和内存增长。

**版本：** CVPR 2026正式正文，11页

**资源与许可:** 作者源码包括多尺度Gaussian模型、scale-aware opacity渲染和zoom/轨迹工具；完整生成、深度/视频模型及运行配置分别管理，源码及模型使用条件以各作者入口声明为准。 作者条款对自有代码未授予许可，上游组件另有非商业使用条件；使用与再分发需依各组件原始条款核对。

## [2026-06 · 会议月] Photo3D / Photo3D-MV

Photo3D: Advancing Photorealistic 3D Generation through Structure-Aligned Detail Enhancement

**元数据作者：** Liang, Xinyue；Ma, Zhiyuan；Sun, Lingchen；Guo, Yanjun；Zhang, Lei

**所读版署名：** Xinyue Liang；Zhiyuan Ma；Lingchen Sun；Yanjun Guo；Lei Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.pdf) · [Code](https://github.com/Liangsanzhu/Photo3D)

**方法：** DiffusionDB提示经LLaMA-3-8B转成对象描述，由Flux.1-Dev生成图、去背景后给TRELLIS产生mesh/SLAT/3DGS；四正交3DGS render拼图交GPT-4o-Image增强，构成Photo3D-MV。Ladapt取相同位置随机crop的CLIP cosine差；Lmatch对每个预测DINOv3 patch取全目标patch中的最大cosine，再平均。TRELLIS预测clean latent后解码render监督，θ与3D decoder共同优化；TexGaussian从给定mesh/文本出3DGS；Step1X-3D纹理模型以几何render条件预测四视图latent，冻结2D decoder后监督。三个接口分别保留几何/纹理与上游资产条件。 正式Eq3对每个predicted patch独立取target最大cosine再平均，允许many-to-one匹配；release TexGaussian grid训练路径调用greedy one-to-one matching，每次选最大pair后删除对应row/column。两者的目标函数、有效patch集合和归一化单位不同，需要分别命名实验profile。

**实验协议与预算：** 8 H20、AdamW。TRELLIS1.1B训100K步、batch1/lr1e-4；TexGaussian的Objaverse预训练文本模型训10K步、batch5/lr4e-4；Step1X纹理模型10K步、batch1/lr1e-4。输入输出512×512，DINO matching升到1024。测试从GSO/OmniObject3D/DTC审美筛400资产，另ImageNet审美筛1,000图，经Gemini-2.5-Flash抽取完整前景、BLIP-2生成描述。20人按1–5真实感评分，表注明每方法20对象；具体试次分配、训练batch全局/每卡、GPU小时及新图API成本未列全。 比较TexGaussian与其增强版时固定Step1X-3D生成的同一geometry，再改变texture训练；TRELLIS则同时更新flow与3D decoder，Step1X texturing保持2D decoder冻结。release示例还区分decoder checkpoint和可选DINO注入，记录此输入条件与正式训练配置的对应。

**数据与任务：** Photo3D-MV10K对象，覆盖LVIS1.2K类别中的373类；每对象4正交图与对应生成几何/latent形成关联监督，图数不当独立资产。增强图由GPT-4o生成，基础几何来自TRELLIS，并非真实隐藏面观测或全表面纹理真值。400实扫资产与1,000筛选ImageNet图为两个测试池，审美筛选/前景补全改变原分布；训练与测试实例/类别交叠和上游暴露未完整审计。原数据、API产物、模型/decoder和权重许可需分别核验，无数据/权重/媒体获取。 作者资源说明部分grid图与mesh的size/orientation可能错配；把原始grid、相机、mesh ID和任何重新编辑版本关联保存。外部400/1000测试总体与release grid训练的95/5 ID切分分别管理，并检查同源资产/生成prompt家族，避免用ID末段切分代替独立几何泛化检验。

**指标：** CLIP/KID比较render与输入图的保真/特征分布；MANIQA/MUSIQ估计render质量，NIMA/Aesthetic估计审美。Gemini-2.5作模型间pairwise胜率，人评1–5真实感；筛样审美分与终测审美judge相关，需保留筛选/未经补全输入的分组结果。单向最大patch匹配允许多预测patch复用同一目标patch，没有显式位置或一一对应约束；另测表面对应、轮廓、遮挡与新光照材质以检验结构/PBR保持。几何与外观指标、20评测对象/20参与者和胜率比较对的单位分开。 Ladapt的同位置crop保留局部空间对应，Lmatch则放松patch位置；分别加入目标patch覆盖率、重复匹配率和固定geometry的silhouette/depth/normal对照。保留被mask和空foreground跳过的view数，以区分per-view与per-patch平均。

**结果与消融：** ImageNet TRELLIS CLIP0.672→0.679/KID0.045→0.044/MANIQA0.438→0.470/MUSIQ69.108→72.385；实扫池CLIP0.853→0.864，KID0.002→0.002持平。表2去Ladapt的MANIQA0.308低于原0.438，去Lmatch为0.409，完整0.470；L2监督CLIP0.598/KID0.195，对完整0.679/0.044。Step1X实扫KID0.004→0.004、TexGaussian0.039→0.039同样按表精度持平。人评TRELLIS ImageNet3.4→4.4、实扫3.9→4.8，解释限定在相同筛选与评分协议。

**适用条件：** 四视图合成增强提供有限可见监督，背面/遮挡、完整纹理和PBR真实参数需独立证据。DINO最大匹配可容忍结构漂移或多对一对应，CLIP crop也依赖teacher语义；用固定几何、源输入和可见mask比较收益。ImageNet审美筛选及Gemini前景补全、增强teacher偏好影响泛化，需单列原始照片/未见类别。保留不同训练范式、batch口径和decoder更新范围，KID按显示精度不变的结果不写成所有指标同增；训练、图API和纹理烘焙成本分别计量。 正式单向patch目标与release greedy配对分别解释；release可按近白色foreground规则筛patch，训练ID切分、loss权重和对应checkpoint决定实际优化总体。对外观realism的收益，分别检验输入/novel views、未见geometry和relighting；完整surface/PBR正确性需要相应真值或受控测量。

**版本：** CVPR 2026会议正文，11页；首稿2512.08535v1为2025-12-09，观察v3日期2026-03-06仅作版本记录；正式CVF版精确发行日未知。

**资源与许可:** 作者提供TRELLIS推理和TexGaussian训练/推理实现。TRELLIS分别加载flow与decoder，DINO feature injection由独立开关控制；TexGaussian的grid训练区分shared CLIP crops、DINO matching和评估划分。比较时记录分支、具体版本、checkpoint和matching/mask开关。

## [2025-12] UniPart / Geom-Seg VecSet

UniPart: Part-Level 3D Generation with Unified 3D Geom-Seg Latents

**元数据作者：** He, Xufan；Wu, Yushuang；Guo, Xiaoyang；Ye, Chongjie；Zhou, Jiaqing；Hu, Tianlei；Han, Xiaoguang；Du, Dong

**所读正式版署名：** Xufan He；Yushuang Wu；Xiaoyang Guo；Chongjie Ye；Jiaqing Zhou；Tianlei Hu；Xiaoguang Han；Dong Du

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.pdf)

**方法：** Geom-Seg VAE保留整体L×d规模，SAM式prompt/anchor decoder+FPS/NMS分部；whole DiT生成整体latent，part DiT条件于图像/whole/part，联合预测L×2d全局与规范空间几何，前者估scale/shift组装后者。整体训练GT latent与推理生成latent的条件分布分开。

**实验协议与预算：** 300K ABO/Objaverse/Objaverse-XL部件对象，连接性标注/爆炸图筛选、winding修补与最近原面标签转移；Hunyuan3D-2.1初始化，8A800-80GB/batch32，AdamW weight decay0.01、CFG dropout0.1。合并全部部件评几何，归一[-1,1]、四个直角旋转取最好；mesh输入对手额外Hunyuan对象。主设置未列确切测试数/成员与完整分割量化。

**数据与任务：** 300K分部对象来自ABO/Objaverse/Objaverse-XL。原始/修补mesh、part与latent mask分别计；连接性标签经爆炸图筛选，winding修补填洞/闭合间隙，最近原面转移标签。跨来源重复、对象级划分和各源资产许可另记，修补可改变开口与薄层。

**指标：** 合并mesh CD×10^2/F1@0.1×10^2/IoU×10^2；VAE另用CD×10^4/F1@0.01×10^2；最佳四旋转与固定姿态另计，整体几何与部件边界/语义/运动分开测。

**结果与消融：** 合并对象CD0.72优于XPart0.82，F1 92.21优于88.90；IoU21.99低于XPart31.95及OmniPart27.94。VAE CD1.30略差Hunyuan3D-2.1的1.29，F1 80.89略高80.85；dual-space/local-attention/space-embedding消融为定性图。

**适用条件：** 合并整体几何留给部件对应/边界独立评价；姿态敏感任务保留固定姿态分数。整体VAE规模不变与两阶段/逐部件L×2d工作量分别计算。训练GT whole条件与推理生成条件不同；连接性标签与watertight修补影响部件定义，复杂结构可几何/语义失败。

**版本：** CVPR 2026会议正文，10页；正式PDF具体版本日未载，arXiv修订日单列。

## [2026-06 · 会议月] SceneMaker

SceneMaker: Open-set 3D Scene Generation with Decoupled De-occlusion and Pose Estimation Model

**元数据作者：** Shi, Yukai；Li, Weiyu；Wang, Zihao；Li, Hongyang；Chen, Xingyu；Tan, Ping；Zhang, Lei

**所读版署名：** Yukai Shi；Weiyu Li；Zihao Wang；Hongyang Li；Xingyu Chen；Ping Tan；Lei Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf) · [Code](https://github.com/IDEA-Research/SceneMaker)

**方法：** Grounded-SAM取mask，MoGe回投影scene/对象点；以10K去遮挡三元组微调Flux Kontext，生成完整物体图后接Step1X-3D生成器。pose flow matching从高斯噪声去噪R/T/S：rotation用6D，分别编码rotation/translation/size并拼geometry成每object4 token。局部self-attention约束单物体、global self-attention连接多物体；rotation cross-attend canonical crop/normalized点，translation/size attend scene图/点。冻结3D VAE、DINOv2、点encoder，训练pose MLP与DiT。

**实验协议与预算：** 去遮挡10K masked/text/target三元组，1K验证图/500余类别；图由GPT caption+FLUX生成，再用cutout/直角crop/brush模拟遮挡。室内MIDI3D/InstPIFu按roomID合并20K scene、1K留出，pose从零25K step；混入200K开放scene训练40K step并留1K开放test。每训练scene2–5物体；6/9物体仅图示泛化。GT mesh用于pose attention消融以隔离几何误差，Complete points为额外观测上界。主文未给全训练小时/GPU、种子及几何采点/阈值。 Table3比较同时包含25K步室内训练与40K步混合训练两个profile。保留各域的room/scene/asset ID、实际更新数和采样比例，再分别测试数据覆盖与训练预算。Table5的GT mesh和complete points各自构成输入条件，逐项与最终预测几何流程对照。

**数据与任务：** 开放数据以Objaverse90K筛选资产组合200K scene/8M image：排透明、缺BSDF/albedo、纯色或过暗材质，Polyhaven环境与纹理地面，并随机转物体。资产、scene、image单位区分，按scene留出不能自动消除资产族/生成教师泄漏。MIDI test1K、强遮挡室内1K、开放1K为不同评测组；真实图主要定性。作者[数据入口](https://huggingface.co/datasets/LightillusionsLab/SceneMaker)与论文提供资源路径，数据版本日、许可/原资产访问与精确拆分分别核定；不把发布集条目数混成论文训练数。 90K资产、200K场景和8M图像分别登记；同一资产可跨场景和view重复出现，测试按asset family及room来源审计。正式20K室内/1K测试与200K open-set/1K测试需对应实际loader的索引、对象列表和renderer版本，保留有效数、被过滤样本与失败分母。

**指标：** 去遮挡PSNR/SSIM针对合成target，CLIP针对类名；物体生成CD/F-Score/VolumeIoU与scene CD-S/FS-S、object CD-O/FS-O、bbox IoU-B分开。pose消融GT mesh与最终预测geometry有不同输入，Complete points是额外几何信息条件。几何阈值/归一与采点预算须固定；CD距离、F覆盖和bbox重合可出现方向不同的变化，分组记录室内/开放域及遮挡程度。无碰撞/沉降或下游任务成功指标，不能由pose IoU直接推出。

**结果与消融：** 去遮挡PSNR15.03/SSIM0.7566对Flux Kontext13.91/0.7309；物体CD0.0409/FS0.7454对Amodal3R0.0443/0.7124。MIDI scene CD0.051/FS0.5642/IoU0.671对MIDI0.080/0.5019/0.518。加开放数据使开放CD0.1538→0.0285，但室内CD0.0381→0.0470/FS0.6840→0.6312。GT-mesh pose消融完整CD0.0242/IoU0.7555；去LSA CD0.0293差但IoU0.7733更高，去LCA0.0274/0.7882同有取舍；Complete points CD0.0064/IoU0.8550为额外信息。 Table3室内CD-S由.0381变为.0470，增加.0089；FS-S由.6840变为.6312，下降.0528；open CD-S由.1538降至.0285，改善.1253。室内CD-O .0681→.0885与FS-O .6160→.6812方向不同，保留对象级端点。Table5移除LSA/LCA的IoU-B .7733/.7882均高于full .7555，而其CD-S更差。

**适用条件：** 去遮挡与单图3D补全学习合理先验，隐藏真几何需独立观测；混合开放数据的室内代价与开放收益一起报告。pose归一、估计depth和mask误差向布局传播；2–5物体训练之外的泛化仍需定量密集场景测试。GT mesh/完整点上界与最终pipeline拆分，局部attention的IoU例外保留。作者发布版声明Flux Kontext+Step1X-3D上游配置，所附pose YAML为16层/50step/sep_both；正文架构图24层与实验生成器配置按版本分别记录，端到端时间/显存/模型调用成本仍需补全。 将正式24层框图与固定release的16层、50步、sep_both配置分别保存，attention dispatch及实际checkpoint对应后再解释消融。release的去遮挡/geometry上游选择和depth/mask误差同样改变最终场景，完整评价应联合记录输入保持、碰撞/支撑与任务成功。

**版本：** CVPR 2026正式正文，11页

**资源与许可:** 固定作者源码包含pose encoder、DiT调度、attention接口、flow scheduler及开放集配置；发布说明使用Flux Kontext和Step1X-3D，上游去遮挡/几何生成/MoGe与完整block实现配置分别管理。

## [2026-06 · 会议月] AR3D-R1 / Hi-GRPO

Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation

**元数据作者：** Tang, Yiwen；Guo, Zoey；Zhu, Kaixin；Zhang, Ray；Chen, Qizhi；Jiang, Dongzhi；Liu, Junli；Zeng, Bohan；Song, Haoming；Qu, Delin；Bai, Tianyi；Xu, Dan；Zhang, Wentao；Zhao, Bin

**所读版署名：** Yiwen Tang；Zoey Guo；Kaixin Zhu；Ray Zhang；Qizhi Chen；Dongzhi Jiang；Junli Liu；Bohan Zeng；Haoming Song；Delin Qu；Tianyi Bai；Dan Xu；Wentao Zhang；Bin Zhao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.pdf) · [Code](https://github.com/Ivan-Tang-3D/3DGen-R1)

**方法：** ShapeLLM-Omni以文本语义计划引导3D token生成；Hi-GRPO先生成高层语义与粗形状，再以原prompt和高层计划生成低层视觉描述与精细对象。两阶段各自计算组内优势与损失，以Rhigh←Rhigh+λRlow把最终质量反馈到高层，L=Lhigh+Llow。HPS与UnifiedReward使用6视图最大值；第一阶段Qwen2.5-VL判类别，第二阶段判颜色/材质/纹理一致性，并由ShapeLLM对mesh采样点云判部件存在/完整性。第二阶段的明确衔接条件是文本计划，几何保持需独立检查。

**实验协议与预算：** 8,400短caption作训练prompt；每prompt G=8个描述，各生成3D对象，基础比较每轮1次policy更新。奖励、dynamic sampling、token聚合、KL/clip和Hi-GRPO逐步比较，不能把全部差值归给单个奖励。测试随机Toys4K800对象，以及同Toys4K来源的MME-3DR249困难对象；主文声明困难对象不用于既有生成模型/RL训练，完整族级交叠与预训练泄漏未独立核。每对象6视图用于reward；完整GPU小时、训练轮数/λ及所有算法超参未在所读会议正文列全。 固定group内prompt/description/asset顺序、有效样本与reward失败mask，再比较max/mean view聚合。单阶段release把semantic与mesh token拼接后按有效token总数平均loss；若两响应长度为1和9，其权重为.1/.9，逐响应平均则为.5/.5，这是给定长度的算例。两阶段方法还需分别对应high/low group和λ反馈，完整调用与GPU预算独立记录。

**数据与任务：** 8,400是训练文字提示数，800与249分别是随机和困难评测对象数，MME-3DR来自105类别Toys4K，按空间结构、机械可供性、生物有机形状、稀有世界知识与风格化划分5组。两种测试不是不同来源的独立跨域数据集；对象和6个渲染视角分开计量。训练caption来自多个3D数据源，完整提示/实例去重、设计族划分和上游覆盖未知；Toys4K、基座、reward权重与代码的访问条件/许可各自核验，无新数据/权重获取。 800对象和249对象均源于Toys4K；六view设计分别对应4800和1494个render位置，按object/source family聚合，未列ID交集时不把二者相加当独立资产。8400训练prompt、8条description/group、每description的对象和实际有效view各自计数，checkpoint前训练暴露与新RL prompt去重分列。

**指标：** CLIP测文本与渲染语义；KDincep/KDdinov2与FDincep测渲染特征分布，表中KD统一乘100，不能当未缩放值或几何误差。六视图HPS/Unified取max使最佳视角受益，另以Qwen多视一致性及点云部件judge覆盖空间端点；需要保留最差/均值视角、未见prompt和judge分歧。机械可供性类别上的渲染CLIP未验证关节运动、物理可行性或因果推理。固定生成基座、render/材质设置、提示集和训练预算比较奖励与算法。 release中的exp(ℓ−stopgrad(ℓ))前向值为1，对ℓ的导数为1，因此仍有policy-gradient信号；它与保留old-policy logprob并重复clip更新的算子不同。一次on-policy更新在ratio=1处的局部梯度应与重复更新/clip区间行为分开比较。reward函数异常在该选段给整个batch该分量常数.5；常数分量在group中心化时可抵消，需另报失败率与缺测情况。

**结果与消融：** 表1 CLIP22.7基座→24.0 HPS→24.6 HPS+Unified→25.2再加LMM3D；相应KDincep0.249/0.241/0.235/0.228。表2动态采样25.8，另加token聚合26.3，移除KL降25.9，保留约束并decoupled clip为26.5。表4 AR3D-R1在MME-3DR CLIP28.5/FD25.9，对ShapeLLM19.8/34.1与Trellis23.4/27.5；Toys4K29.3/20.4，对ShapeLLM22.7/27.7与Trellis26.8/23.1。三倍迭代出现退化，增强训练数据和更久训练的效果分开。

**适用条件：** 最大视图奖励可能掩盖坏侧面；多个learned judge仍可能共享偏差，需要独立几何/部件任务与未见来源验证。MME-3DR是同源困难集，CLIP改善的适用范围是渲染语义和特征分布；高低层文字规划没有自动保证局部顶点保持。单阶段policy-gradient源码的reward汇总、token损失和KL约定需与论文GRPO/DAPO及两阶段配置逐项对应，比较时固定实际实现和资源预算。权重/基座/辅助模块许可与全链渲染、judge和训练成本分计。

**版本：** CVPR 2026会议正文，11页

**资源与许可:** 作者代码提供单阶段生成/训练入口、reward接口、组内优势归一化、token损失聚合与KL项。

**固定版本协议：** [组内顺序与渲染预算](#ar3d-r1组内顺序与渲染预算)

## [2026-06 · 会议月] Particulate / PAT

Particulate: Feed-Forward 3D Object Articulation

**元数据作者：** Li, Ruining；Yao, Yuxin；Zheng, Chuanxia；Rupprecht, Christian；Lasenby, Joan；Wu, Shangzhe；Vedaldi, Andrea

**所读版署名：** Li, Ruining；Yao, Yuxin；Zheng, Chuanxia；Rupprecht, Christian；Lasenby, Joan；Wu, Shangzhe；Vedaldi, Andrea

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.pdf) · [Code](https://github.com/RuiningLi/particulate)

**方法：** Particulate从给定静态mesh推断部件分割、运动树及关节类型/轴/范围。坐标、法向和PartField特征组成点token，PAT交替part-query自注意与query-to-point交叉注意，避免密集点间自注意。监督头联合预测结构，以Hungarian匹配训练；旋转轴位置取逐点投票的逐坐标median。预测点标签映回原mesh face，最大生成树和可选连通组件细化形成可关节化资产；图像到几何来自独立上游生成器。 训练Hungarian cost对各GT part的点级log-probability求和；推理tree边用log-sigmoid权重进入maximum spanning arborescence。训练分配、tree解码与后续保留active parts的export属于三个接口，可分别核对分割、层级和导出asset。

**实验协议与预算：** 训练PartNet-Mobility/GRScenes的3800对象、50类，排除超过16关节part的对象。2048训练点一半均匀、一半来自二面角超过30度的锐边，推理102400点；150M参数、8块、8 H100/100K步/global batch128。测试PM七类及Lightwheel243对象/14类。正文指标采1000000表面点，DATA.md缓存配方100000点另列。比较连通细化/原始输出；PartField提供GT部件数、P3SAM提供GT点提示、SINGAPO best-of-10、AnyMesh获GT运动范围分别保留。

**数据与任务：** PartNet-Mobility沿用既有训练/测试split，GRScenes使用全部关节训练资产；合计3800训练对象/50类不等于各源全库规模。Lightwheel为独立243对象/14类关节估计基准，正文称CC-BY-NC但未指定许可版本。完整mesh点采样可访问外部图像不可见的内部表面。Hunyuan生成mesh例图用于展示上游生成加关节推断；完整图文到可交互资产量化总体另列。官方项目提供数据入口，数据与软件使用条件分别核定。

**指标：** 以部件质心距离作Hungarian集合匹配，分别在预测和GT两集合取平均；未匹配项gIoU=-1、mIoU=0、PC罚输入bbox对角线一半。静态分部与最大展开后的关节几何分开；OC为whole-object双向CD，PC为部件级CD。最大展开端点是运动代理，全路径碰撞、可达和操作成功独立测量。连通细化、点采样密度、树导出重连及特权输入随结果标识。 同时固定point采样seed、有效part mask、motion range来源及connected-component refinement，并保存rest-state与maximum-extent两份对应表。将paper的1000000点评价和DATA.md的100000点cache recipe保留为独立配置，实际使用者需明确选择。

**结果与消融：** Lightwheel静态连通细化mIoU/gIoU为0.576/0.332，对Articulate AnyMesh0.452/0.172；但PartField PC0.106低于Particulate0.168。最大展开OC为细化0.009、原始0.008。Lightwheel子集消融中完整模型静态mIoU0.551，去轴过参数化0.411、去PartField0.491；运动gIoU0.259、0.236、0.174分别列示。子集消融、完整基准和生成mesh例图对应不同总体。

**适用条件：** 主任务在已有完整几何上恢复关节结构，原生新形状由上游提供。训练部件上限16及运动树分布限制泛化；几何或轴预测误差可保留部件穿插。论文最大树删节点表述与作者评测导出跳过不可用query并重连祖先/后代的profile分别解释。高密度点与PartField特征成本计入整体推理；URDF输出和最大展开几何需要配合实际模拟、全路径物理性及操作任务评估。

**版本：** CVPR 2026正式11页正文，会议/论文集月2026-06；PDF独立发行日未知，首次2025-12-12沿既有arXiv记录。

**资源与许可:** 固定commit提供PAT、匹配、关节/树推断、训练/数据及评估组件；export对移除query做祖先/后代重连。完整模型依赖、PartField和运行环境分别配置，软件与数据使用条件各按作者发布。

## [2026-06 · 会议月] O-Voxel / SC-VAE

Native and Compact Structured Latents for 3D Generation

**元数据作者：** Xiang, Jianfeng；Chen, Xiaoxue；Xu, Sicheng；Wang, Ruicheng；Lv, Zelong；Deng, Yu；Zhu, Hongyuan；Dong, Yue；Zhao, Hao；Yuan, Nicholas Jing；Yang, Jiaolong

**所读版署名：** Jianfeng Xiang；Xiaoxue Chen；Sicheng Xu；Ruicheng Wang；Zelong Lv；Yu Deng；Hongyuan Zhu；Yue Dong；Hao Zhao；Nicholas Jing Yuan；Jiaolong Yang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS.2)

**方法：** Flexible Dual Grid用mesh—格边交点和Hermite法线激活dual四边面，以平面/边界/正则QEF定位顶点并按权重切三角。每active voxel存顶点、3方向相交flag与split weight；6通道材质为RGB、metallic、roughness、alpha。稀疏残差空间—通道捷径、ConvNeXt式block和early-pruning组成SC-VAE，以16倍空间下采样编码。先监督位置/连接/材质/占据，再加mask/depth/normal/PBR渲染；独立shape/material VAE与结构→几何→材质三段flow分别计成本。 shape与material使用不同SC-VAE；material decoder复用shape decoder的subdivision结构。空间到通道捷径把8个child特征堆叠后按组平均，缺失child补零；反向捷径以通道复制和重排恢复局部结构。

**实验协议与预算：** VAE从TRELLIS-500K筛PBR资产，16 H100/batch128；生成集扩至约800K，按资产渲染16图，DiT各约1.3B参数、32 H100/batch256。512³→1024³渐进，latent32³→64³。重建在Toys4K和90个复杂PBR Sketchfab留出资产评估；生成用100 AI条件图，约40人偏好。实验设置段把runtime标为A100：Table1仅decoder，Fig8完整1024³为20秒/增加计算为20＋3秒；固定commit README的1024³约17秒标H100，硬件和端点分列。 正式正文引言及当前作者project同时把512³/1024³/1536³的完整shape+material时间3/17/60秒标H100；实验设置段和Table1的A100标记保留。按段落、硬件、递归设置与计时边界匹配运行记录，Fig8的20和20+3秒单列。

**数据与任务：** 训练来自Objaverse-XL、ABO、HSSD中有PBR的TRELLIS-500K子集，再加TexVerse至约800K生成资产。16视图/资产是条件渲染数，非独立对象数。Toys4K及90 Sketchfab用于重建；100 AI图是生成条件而非100个有GT新对象。论文称测试未见，完整资产族/近重复划分ID和validation比例未列；合成条件图的新颖性需与训练对象语义重合分开核。官方[作者源码](https://github.com/microsoft/TRELLIS.2)为入口，MIT根源码条款、权重、数据和上游资产许可分列。首次2025-12-16；正式CVPR2026论文集为2026-06，所读PDF精确发行日未知。 作者project的材料说明限定其展示材料为学术研究用途；仓库根MIT许可与项目材料、模型、数据及上游资产条款按资源层分别核对。

**指标：** 全表面MD为双向point-to-mesh距离并含内部结构，外表面CD来自可见表面点；Table1两者显示值均×10^6，F1列字面标1e-8与1e-6，保留阈值约定并校准距离实现。法线PSNR/LPIPS、CLIP/ULIP2/Uni3D、偏好与PBR属性渲染各有端点。16倍是空间下采样；9.6K token及306K维latent不能与别法9.6K/77K当同容量。decoder秒数、完整采样、输入预处理及递归次数分别计时。

**结果与消融：** Toys4K1024重建MD0.0042/F1 0.971，decoder 0.301秒；512 Sketchfab全表面F1 0.613低于SparseFlex1024的0.684，分辨率分列。生成CLIP 0.894对TRELLIS 0.876、ULIP2 0.477对Hunyuan 0.474，偏好66.5%。256³消融中16倍/503 token的MD1.032，去残差1.747；32倍/118 token为1.405，去残差7.394。材质重建PSNR/LPIPS为38.89/0.033，shaded为38.69/0.026，缺匹配外部材质baseline。固定commit的1536 cascade可在49152 token预算触发后以128步长降低分辨率，比较时记录实际输出。 最低1024档会停止降级，即使token数仍超目标，实际token也需随输出保存。 固定source的cascade判断为num_tokens < max_num_tokens；相等时仍降低目标分辨率，1024下限优先结束循环。token目标49152是这一分支的控制条件，逐样本记录实际resolution/token数可识别不同输出预算。

**适用条件：** 适合原生mesh及PBR属性的紧凑建模与图像条件生成。边相交与有限格分辨率控制可表达细节，开放/非流形支持不自动保证任意亚体素薄层保真。early-pruning误差可丢弃后续结构；训练渲染切面提供内部监督，推断仍需独立内部/外部测试。三个生成模型、递归上采样和预算退分辨率决定完整成本；合成条件及总体偏好不替代资产族隔离或透明材质的物理测量。 固定release的shape-conditioned texturing路径把alpha写入baseColorTexture，但postprocess_mesh导出PBRMaterial时指定alphaMode=OPAQUE。透明属性的编码、输出文件的alpha字段及viewer的透明渲染分别测试；该结论限定此导出路径与固定版本。

**版本：** CVPR 2026正式会议正文，11页；精确发行日未知；首面自然署名与CVF元数据分列；正式版发行日与精确出版日未知。

**资源与许可:** 包含O-Voxel/FDG转换、稀疏shape/material VAE、flow及图像/纹理pipeline。cascade按token预算选择实际分辨率；配套CUDA扩展、模型、环境、数据及权重遵守各自条款。 固定版本的shape-conditioned texturing导出使用OPAQUE材质模式；按输出路径配置透明度，cascade按实际token与分辨率报告。

## [2025-12] MatLat / MatVAE

MatLat: Material Latent Space for PBR Texture Generation

**元数据作者：** Yeo, Kyeongmin；Min, Yunhong；Kim, Jaihoon；Sung, Minhyuk

**所读正式版署名：** Kyeongmin Yeo；Yunhong Min；Jaihoon Kim；Minhyuk Sung

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/KAIST-Visual-AI-Group/MatLat)

**方法：** 冻结albedo encoder，学习材质残差后验及五通道decoder；均值加残差、方差乘正倍率，KL同时约束标准正态和albedo后验。配对crop重建维持latent/pixel局部性；SD3.5-medium flow结合几何可见对应窗口CAA，生成六正交PBR视图投影到给定mesh。

**实验协议与预算：** 40723 Objaverse-XL PBR训练资产，每mesh26视图，Bootstrap3D/Cap3D caption；128保留mesh各20视图，同相机/随机HDR对照GT。VAE/flow200K/20K步，Frozen-VAE另分45K flow匹配所报整体训练计算；外部baseline沿用各自官方权重/默认配置，仅渲染评测共享。 20个评价视角由方位均匀的8个0°、6个30°、4个45°及±90°两极2视角构成，六面生成视角与此评价相机集合分别记录。

**数据与任务：** 40723资产、128保留mesh、每mesh20视图分别计；同对象视图相关。作者报告保留mesh不参与训练，跨源相似对象/预训练接触仍需成员级控制。对象/通道/相机/HDR及代码/数据/权重权利分开。

**指标：** CLIP空间FID、Inception KID、文本图像CLIP、roughness/metallic RMSE、c-PSNR与每PBR纹理秒数；正文将c-PSNR描述为可见对应pixel比较，详细聚合/eligible不在主文，不补造完整公式。 同一mesh的20幅渲染相关，置信度估计保留mesh级单位。

**结果与消融：** shaded FID3.083优于MaterialMVP6.309；metallic RMSE0.134略差0.133，roughness0.158差MeshGen0.143。单latent34秒对Frozen-VAE111秒；c-PSNR21.934对去CAA18.687及去locality19.437；shaded KID1.327差于Frozen1.052。

**适用条件：** 已知mesh提供几何及对应；通道误差/图像分布/文本/一致性端点分开。CLIP FID与Inception KID可偏好不同变体。固定源码采用缩放raw mean和相加logvar，连同裁剪记录参数映射；训练后分布恒等不能从KL鼓励相容直接推出。 固定commit的model.py默认scaled：均值为mu_base+30000×sigma_base×delta_mu，log-variance为logvar_base+delta_logvar并截到[-30,20]。以mu_res=30000×sigma_base×delta_mu、sigma_res²=exp(delta_logvar)可对应论文参数化；当base log-variance在该范围内时，零raw residual还原base posterior。逐配置记录此映射与截断，KL正则不证明训练后分布完全相同。

**版本：** CVPR 2026会议正文，11页

## [2025-12] MatSpray / Neural Merger

MatSpray: Fusing 2D Material World Knowledge on 3D Geometry

**元数据作者：** Langsteiner, Philipp；Dihlmann, Jan-Niklas；Lensch, Hendrik

**所读版署名：** Langsteiner, Philipp；Dihlmann, Jan-Niklas；Lensch, Hendrik

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.pdf)

**方法：** DiffusionRenderer预测各view的basecolor/roughness/metallic，R3DGS重建几何/normal；ray tracing将材质投到Gaussian，以footprint median聚合，逐材质softmax权重融合在观测值凸包内。材质L1训练merger，deferred PBR RGB L1/SSIM约束merger与环境光。 median先在各view的Gaussian footprint内压缩像素估计，再由各material channel独立归一化的softmax融合视图。这样保留每个channel自己的置信分配；相机覆盖与所有视图共同的偏差仍约束可恢复材料。

**实验协议与预算：** RTX4090，几何30K+材质10K步；ARIA17对象各100训练/200评测view。NAVI实物使用可用图，平均27view/对象；Table2另有ARIA/Stanford-Orb/NeRF-Synthetic子集，消融又是未列确切N的子集。ExtR3DGS加metallic，IRGS不适用该通道。

**数据与任务：** ARIA对象/各物体观测和测试view、NAVI实物、重光照/消融子集分别计。多实观测和逐对象优化重建，适合作给定mesh材质生成的逆渲染邻近比较；相机/normal/掩码/预测器/照明定义观测接口。

**指标：** 材质分通道及新光照PSNR/SSIM/LPIPS；零误差金属图PSNR可无穷，有限均值排除对应对象，另保留eligible总体。不适用通道与实测失败分开；优化迭代、各阶段和全流程时间分别计。 复用finite metallic PSNR时同时保存有效object名单及数量；按object汇总完整pipeline与单独geometry/material优化预算，并在同一relighting子集上比较材质通道和渲染。

**结果与消融：** ARIA重光照PSNR27.282优于ExtR3DGS25.483，basecolor21.341优于18.360；roughness15.331低于IRGS16.182，SSIM0.820高于0.744。有限metallic PSNR27.202排除无穷病例；独立消融子集Full29.164、Proj.Average25.555、Supervised24.809。

**适用条件：** 多观测重建和条件生成的供给信息/优化预算分别比较。softmax限制漂移，所有view共同偏差仍受凸包限制；小/扁Gaussian可漏ray。重光照外观与各材质真值分开验证，有限金属均值的排除对象/N和消融总体随结果记录。

**版本：** CVPR 2026会议正文，11页

## [2026-06 · 会议月] Muses / Skeleton-to-SLAT Composition

Muses: Designing, Composing, Generating Nonexistent Fantasy 3D Creatures without Training

**元数据作者：** Lu, Hexiao；Sun, Xiaokun；Cai, Zeyu；Guo, Hao；Tai, Ying；Yang, Jian；Zhang, Zhenyu

**所读版署名：** Hexiao Lu；Xiaokun Sun；Zeyu Cai；Hao Guo；Ying Tai；Jian Yang；Zhenyu Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.pdf)

**方法：** TRELLIS先生成源资产，Puppeteer给骨架/skinning。图清理后按根节点、方向、对称和分支规则分躯干/头/翼/腿/尾；Qwen-Plus输出旋转、平移、缩放和复制计划。skinning区域权重经近邻反距离归一转移到SLAT；先在16³结构空间插值，再融合64³稀疏latent的重叠权重和特征。粗资产渲染图经FLUX.1 Kontext改风格，固定粗voxel位置重生细节latent。骨架图、局部latent与最终decoder表面分别有保持条件。 区域weight先把joint skinning归并并归一化，再通过mesh顶点的k-nearest inverse-distance平均转到SLAT；overlap voxel以归一化weight融合feature。骨架复制约束处理prompt中的多头/多尾，fish-like结构可把整张cleaned graph赋为body；这些规则定义适用输入的骨架先验。

**实验协议与预算：** TRELLIS CFG5.0/25采样步，Puppeteer block depth1，Qwen-Plus与FLUX.1 Kontext；单RTX A6000声称单例低于1分钟，缺逐阶段/远程服务计时拆分。自动指标随机30样本；60名志愿者对10例选择视觉/文字偏好。稳健性每复杂度100骨架，关节数<25/[25,40]/>40和degree≥3节点数<3/[3,5)/≥5分层；分类和LLM失败分别统计，缺共同失败交叉表。 分别固定source assets、skeleton初始化与part labels，再比较LLM布局、skinning、16³/64³插值、image editing和最终SLAT refinement。记录每阶段成功条件、重试次数、生成/人工装配输入和remote调用耗时，保留A6000 under1minute声明的原计时范围。

**数据与任务：** 本方法免新增训练，使用预训练TRELLIS/Puppeteer/LLM/图像编辑先验；源资产及可骨架化类别决定适用范围。自动30例、人评10例/60参与者、3档各100骨架是不同统计单位，无法合并为独立生成资产总数。主文未给统一训练/验证/测试分割、prompt去重和完整源资产许可清单。作者项目为论文/示例入口，底座、生成资产及第三方模型各自授权；保持首次arXiv2026-01-06和正式CVPR2026-06两条时间线。

**指标：** CLIPScore和VQAScore衡量文字—渲染图一致性；主表视觉/文字数值为人评偏好比例，VQA1使用CLIP-FlanT5、VQA2使用ShareGPT4V。模块失败率需保留复杂度、每档分母及串行依赖；跨模块重叠未知时不能相加成整体失败率。表面CD、接缝几何、拓扑、关节运动和接触力学需另设端点，固定voxel支持与图像风格一致不直接保证这些属性。 若两个module在同一组100case上各自标注失败且事件可对应，则其union失败率界为max(pA,pB)至min(1,pA+pB)。由Table3边际值可条件性派生easy5–9%、medium7–12%、hard11–19%；这些是给定同总体假设的数学界，实测pipeline率仍需交叉表及stage gate的分母。

**结果与消融：** 主表CLIP.2878/VQA.9254，对OmniPart.2690/.8151；视觉偏好66.67%、文字85.40%。去LLM CLIP.2573/VQA1 .6967，去skinning.2664/.7090，64³直接插值.2695/.7326，full VQA2 .8496。分类失败easy/medium/hard为5/5/8%，LLM为4/7/11%；各为每档100例模块结果，整体约10%不能由这些边际表唯一确定。单A6000低于1分钟为报告条件，未给固定源资产/服务延迟下的逐阶段表。 Table2去几何对齐image editing为CLIP.2532/VQA1.7990/VQA2.7075，去style consistency为.2806/.8359/.7902；full为.2878/.9254/.8496。去interpolation实际上是在64³显式SLAT直接插值，与16³隐式结构先连接再解码的比较一起保留。

**适用条件：** 适合已有可用源资产和骨架的创造性组合；抽象无骨架对象、源模型失败和骨架初始化失败限制覆盖。固定SLAT坐标后重生特征仍经过decoder，需独立检查顶点/接缝保持与真实可动性。人评10例和自动30例支持有限比较，OmniPart人工装配与其他基线的输入/人工成本需分别计入；训练免适配与预训练模型调用、源资产生成和远程编辑预算分开。 Eq8在已有coarse voxel位置重新生成detail features，随后仍要decode。固定support、渲染图像结构保持、mesh vertex/normal/边界对应是不同层面的约束；通过同一组edited/unedited regions的world-coordinate误差、接缝和多view渲染检查最终编辑保真。

**版本：** CVPR 2026正式正文，12页；首稿/观察arxiv2601.03256v1 2026-01-06，v2日期2026-06-06仅为metadata记录；实际所读正式CVF版的发行日/精确出版日未知。

## [2026-06 · 会议月] Gen3R

Gen3R: 3D Scene Generation Meets Feed-Forward Reconstruction

**会议元数据作者：** Huang, Jiaxin；Yang, Yuanbo；Yang, Bangbang；Ma, Lin；Ma, Yuewen；Liao, Yiyi

**所读版本与署名：** CVPR 2026 CVF OA正文（12页） · Jiaxin Huang; Yuanbo Yang; Bangbang Yang; Lin Ma; Yuewen Ma; Yiyi Liao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/JaceyHuang/Gen3R)

**方法：** VGGT第4/11/17/23 block的2048维token经非对称causal adapter变成16通道几何latent；重建token及teacher相机/深度/点图，KL(qG∥qA)对齐Wan外观posterior。外观/几何沿width拼接并联合扩散，图像mask、text和可选camera控制输入；1-view、首尾2-view、all-view各1/3训练。分支decoder分别出RGB与VGGT几何，最终用生成深度/相机反投影为点云。几何latent参与去噪，支持未见区域补全与序列重建两种任务。

**实验协议与预算：** adapter用24 H20，560×560/25帧训练15K iter，per-GPU batch2/accum4得总192；49帧再6K，batch1/accum8。Wan2.1 I2V-camera模型49帧、8K iter、batch4、24 H20；text dropout20%、camera dropout50%。外观各抽RE10K/DL3DV 200 sequence且给camera；几何Co3Dv2/WildRGB-D各300、TartanAir80 sequence。全图重建沿用几何序列但移除camera条件。WVD为作者按相同训练策略重实现，其他baseline用官方实现；2-Stage为同训练集RGB生成再VGGT，保持条件/预算分别比较。

**数据与任务：** 10类混合数据合计>300K多视图scene：RealEstate10K、DL3DV-10K、ACID、TartanAir、KITTI-360、Waymo、Co3Dv2、MVImgNet、Virtual KITTI 2、WildRGB-D，带相机标定；MLLM生成text。RE10K沿官方train/test，其他约90% scene随机训练、余下test。训练几何来自VGGT teacher输出，scene与sequence/帧/点数量分开；跨数据源近重复、teacher预训练重叠与随机拆分种子未完整说明。各原数据许可/访问与版本分别适用，论文与[作者项目](https://xdimlab.github.io/Gen3R/)提供方法入口；聚合数据的独立许可/完整scene清单未列出。

**指标：** RGB用PSNR/SSIM/LPIPS与VBench I2V Subject/Background/Imaging Quality，外观与几何分开。点云先Umeyama对齐GT，再对双方FPS各20K点，测Accuracy/Completeness/CD，距离越低越好；配准后距离不评绝对尺度，单向精度与覆盖须并列。相机控制用AUC@30，同时涉及相对旋转/平移；有camera的生成与无camera的all-view重建保留不同条件。VAE-only重建、完整扩散与两阶段生成采用独立端点。

**结果与消融：** 1-view RE10K PSNR20.51对Gen3C20.26；2-view27.05低于LVSM29.58。1-view Co3Dv2 CD1.1047优VGGT2.3561，Completeness1.3811优4.3830，Accuracy0.8284差0.3291。all-view WildRGB-D CD0.1260差VGGT0.1165，TartanAir1.5101优1.5957但Completeness1.0959差0.8985。1-view去KL的RE10K PSNR16.31/Co3D CD1.9620，2-Stage17.38/1.6223，完整20.51/1.1047；RE10K camera AUC0.7443对去KL0.4100，显示分布对齐与联合生成在这些设置下有效。

**适用边界：** teacher监督可继承VGGT的漂浮/尺度偏差，adapter重建与生成纠错分别考察。生成未见区域可改善覆盖同时损失已见表面精度，按输入视角数与GT区域分组；Umeyama配准掩去绝对尺度误差。全图重建的几何指标存在数据集取舍；完整序列与camera辅助稀疏生成用不同信息。报告端到端采样步数、解码/反投影/过滤、内存和训练成本；多步扩散的feed-forward流水线不蕴含单步或实时。WVD重实现、数据混合/teacher重叠与场景拆分会影响可比性。

**版本：** CVPR 2026正式正文，12页

**固定版本协议：** [目标与训练分支](#gen3r论文目标与固定发布训练分支) · [源码与组件](#gen3r固定源码许可与组件) · [验证与恢复](#gen3r验证子集与恢复配置)


## [2026-06 · 会议月] Affostruction

Affostruction: 3D Affordance Grounding with Generative Reconstruction

**元数据作者：** Park, Chunghyun；Lee, Seunghyeon；Cho, Minsu

**所读版署名：** Chunghyun Park；Seunghyeon Lee；Minsu Cho

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/chrockey/Affostruction)

**方法：** 将多视RGBD的DINOv2特征按深度/相机融合到同一稀疏voxel，重合坐标均值加3D位置编码，条件化TRELLIS结构flow生成未观测表面，再经既有SLAT/mesh decoder输出完整对象。另一从头训练的CLIP文字条件sparse flow预测affordance logits，冻结结构模型/文本encoder，以BCE+Dice监督ε−velocity恢复目标。按热图可见性从40个半球相机中选下一观测；完整形状生成与后续功能grounding有各自端点。 固定release将各view的观测feature按voxel hash聚合并scatter-mean，再加3D位置编码。固定voxel域约束条件token上界，而DINO提特征、深度投影及合并仍随观察数增加；比较时分开记录这两类成本。

**实验协议与预算：** 重建训练用3D-FUTURE/HSSD/ABO和Affogato train，以Affogato train替换有来源重叠的Objaverse-XL；affordance仅用Affogato train。训练1M步、8A100、batch8/GPU、AdamW lr1e-4、10%无条件dropout，每轮随机1–8view。Toys4K评1250对象，Affogato partial只用首RGBD；complete输入GT形状。主动view用Furnitures test子集，初始view按GT热图可见性最低选择，再比较预测热图、随机和固定轨迹。RTX A6000时延分重建/affordance；论文重建5采样步对TRELLIS25步。 论文active-view的初始相机按GT heatmap最小visibility选出，随后用predicted heatmap选view；它定义困难起点的评测组。release默认voxel raycast，mesh backend另选；Blender c2w翻转索引1/2的列后求逆为OpenCV w2c，intrinsics按FoV归一化。 release README的affordance默认50 steps、CFG1.0、noise scale0.1和zero negative condition；论文Table4的5 steps属于reconstruction，对TRELLIS25。分阶段记录seed、noise和采样器参数再比较耗时。

**数据与任务：** 3D-FUTURE、HSSD、ABO提供对象/场景资产，Affogato train提供功能标注；明确避开与Affogato测试来源重叠的Objaverse-XL，但其余跨库重复和逐类train/val数未在主文细分。Toys4K的4000 toy对象中抽1250作重建评测，单位是对象；Affogato complete/partial共享test split和不同输入协议。固定release README列Affogato1000 test对象，partial默认每对象首query，可切all5queries，不能把query数当新对象。官方论文/项目入口https://chrockey.github.io/Affostruction/，上游数据、模型和机器人平台采用各自访问/许可；仓库根MIT文本署Microsoft，第三方和数据权利单列。 release partial默认每object首query，all_queries切换到全部5query；相同1000对象可有不同query权重。把Toys1250 object IDs、Affogato1000 object IDs和query/threshold/view序列分别保存，按asset族与数据来源核交集。

**指标：** 重建测volumetric IoU、CD、F-score@0.05，随机view半径2/FoV40°的RGB与normal测PSNR/LPIPS（-N为normal）。GT完整形状的grounding测aIoU/AUC/SIM/MAE；partial在整个对象含未观测区的点集上按0.1/0.2/0.3/0.4/0.5五阈值平均IoU/CD，同时受几何和功能定位影响。32.67是重建IoU，19.1是GT形状aIoU，9.26是单RGBD完整对象aIoU，各自输入/统计对象分开。报告重建/grounding时间和峰值显存；热图分数与真实操作成功率分别测量。 voxel backend将camera ray单位化，在0.4至3.6的ray-length区间有限取样，每voxel长度默认1个样本，按首个采到的occupied voxel累计probability；像素网格为R²，深度点数ceil((far−near)R q)+1。thin surface漏采及backend差异通过同camera/sameheatmap的score排序比较，避免把有限采样当连续mesh遮挡真值。

**结果与消融：** Toys重建IoU32.67/CD.2427/F.0997，对TRELLIS19.49/.3694/.0496和RGBD MCC21.11/.3299/.0648；RGB与RGBD条件分组。GT形状aIoU19.1优Espresso13.6，但AUC72.0低79.0、MAE.217高.111，保留取舍。Partial9.26/.1044对MCC+Espresso4.74/.1354。主动第二view aIoU9.2对随机6.2、第四12.4对11.0、第八13.3对13.2，预算增加后优势缩小。A6000重建4.74s+affordance2.46s=7.20s、峰值16.35GB，对MCC pipeline35.37s/4.36GB；更快同时用更多显存。 Fig4随机多view训练从single-view IoU33.32到8-view46.65，与主表单view32.67按各自run分开。固定README的released checkpoint为recon36.27/.2269/.1105、GT-geometry grounding19.3/72.7/.414/.207、partial11.56/.0988；这些是release profile，分别对照paper32.67/.2427/.0997、19.1/72.0/.426/.217和9.26/.1044。

**适用条件：** 适用于已知相机和RGBD的对象中心补全及功能区域预测；多对象演示依赖SAM3D拆分，并未联合验证多视主动捕获。固定voxel域约束条件token上界，逐view DINO编码和投影仍随观测增加。论文用mesh渲染热图选view，release默认voxel raycast、mesh为opt-in；有限采样射线与mesh表面差异需固定后比较。release README另报重建36.27和partial11.56，与论文32.67/9.26分列。遮挡几何误差会传播到功能热图，错误初始热图也会把后续观察导偏；机器人抓取成功需独立评测。

**版本：** CVPR 2026正式正文，11页；首稿及观察arXiv 2601.09211v1日期2026-01-14；正式版读版日/精确出版日未知，CVPR记录月2026-06。

**资源与许可:** 作者接口提供RGBD重建、text affordance、默认voxel与可选mesh视角评分，以及重建/affordance训练器。根MIT文本署Microsoft，数据、模型和机器人平台依各自条款；按backend、camera约定及checkpoint profile比较。

## [2026-01] ELITE

ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation

**元数据作者：** Kim Youwang；Lee Hyoseok；Park Subin；Gerard Pons-Moll；Tae-Hyun Oh

**所读版署名：** Kim Youwang；Lee Hyoseok；Park Subin；Gerard Pons-Moll；Tae-Hyun Oh

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.pdf)

**方法：** 离线FLAME追踪产生canonical UV颜色/geometry 6通道；Mesh2Gaussian U-Net以FiLM注入表情、jaw/eyes/neck/head姿态和平移，输出13通道UV-aligned 2DGS，参数为位置3/颜色3/旋转4/尺度2/opacity1。多视人脸数据训练以L1、LPIPS、depth distortion和normal consistency监督。Stage1用3真实帧微调，学习率为预训练0.05倍；SD-Turbo把退化avatar render与干净身份参考作为条件，单步增强新视角/表情。Stage2以Nreal+Ngen图继续微调，最终身份专属模型由FLAME驱动。 Stage1后的avatar rendering与同identity clean reference共同条件化single-step enhancer，增强图保留所采camera/driving信号，再进入Stage2重建loss。额外视角/表情监督来自条件生成先验，与真实video observations按来源分别计量。

**实验协议与预算：** MGPM在NerSemble-V2多视同步人脸视频训练，消融最大334身份，正文约400身份指数据集总体而非实际训练身份数。测试INSTA：每身份3监督帧排除末600帧，self re-enactment在600帧驱动上定量；cross re-enactment用其他序列驱动，主要可视。Stage2还使用生成图，Ngen及完整适配步数/硬件未在主文列出。每身份头像约20分钟，对CAP4D400分钟；单图增强0.3秒对18秒，为60倍，完整头像为20倍。离线追踪、先验/增强器训练和逐身份成本边界分别记录。

**数据与任务：** 输入单目人物视频与FLAME追踪结果，输出该身份可驱动Gaussian头像。NerSemble-V2为多视/多表情先验训练数据，334是最大训练ID消融；INSTA为说话视频测试，3真实监督帧、600 held-out帧与生成图是不同单位。主文未列INSTA身份总N、逐身份帧索引、Ngen和上游训练/测试身份相似性审计；按身份分组评测，不把600连续帧当独立人。FLAME、视频素材及SD-Turbo等模型的许可/访问分别处理。

**指标：** Self re-enactment用PSNR/SSIM/LPIPS及身份CSIM；最终avatar的CSIM与增强器生成图的身份CSIM分开。Cross re-enactment与未见视角/表情主要为可视检验，主文没有对应全量独立数值。每图秒数、每身份分钟和离线训练/追踪预算分别计。帧数/训练身份数消融显示质量—时间取舍，图形趋势保留为趋势，不读取未经表列的精确均值。 固定FLAME tracking、real-frame indices、clean-reference选择与generated-view/expression分布，分别比较enhancer图像CSIM、final-avatar CSIM及极端视角几何。按identity汇总self/cross re-enactment，给出真实帧、生成帧和离线prior/enhancer训练三个信息/预算来源。

**结果与消融：** Self re-enactment PSNR25.220/SSIM0.8771/LPIPS0.0732/CSIM0.7396，对SplattingAvatar24.838/0.8831/0.0893/0.6406，SSIM更低而其余三项改善。完整头像20分钟对CAP4D400分钟，即20倍；单图0.3秒对18秒，即60倍。增强图CSIM0.9725对CAP4D0.5037，与最终头像0.7396分列。最大334训练身份的消融趋势更佳，增加真实监督帧可改善质量并增加时间；3真实帧外仍有生成监督。

**适用条件：** 头像针对输入视频中的身份重建和个性化适配，先验学习、图像增强及新身份分布生成是不同任务。三个真实帧的协议还包含生成监督与离线FLAME追踪，需保留可观察信息与总预算。INSTA头部姿态变化有限，跨身份驱动的定性表现不能直接替代极端视角隐藏几何误差。非常规光照、眼镜及材质变化是正文指出的困难；图像身份相似度与真实几何/动画关节质量仍需独立检查。

**版本：** CVPR 2026开放会议版，11页；pp.40152–40162

**固定版本协议：** [适配配置](#elite作者实现与适配配置) · [帧划分与预算](#elite固定版本的帧划分与更新预算) · [初始化与指标](#elite初始化来源适配范围与指标处理)

## [2026-06 · 会议月] ShapeR / Metric Multimodal VecSet

ShapeR: Robust Conditional 3D Shape Generation from Casual Captures

**会议元数据作者：** Siddiqui, Yawar；Frost, Duncan；Aroudj, Samir；Avetisyan, Armen；Howard-Jenkins, Henry；DeTone, Daniel；Moulon, Pierre；Wu, Qirui；Li, Zhengqin；Straub, Julian；Newcombe, Richard；Engel, Jakob

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/ShapeR)

**方法：** Dora VecSet VAE将均匀/边缘采样编码成可变256–4096个64维latent，SDF decoder接marching cubes。FLUX型rectified-flow用稀疏3D ResNet点token、冻结DINOv2图像、Plücker rays、投影点mask及T5/CLIP caption联合条件化；先600K artist mesh组合噪声/背景遮挡增强预训，再以Aria Synthetic对象crop微调。逐对象生成完整形状并按输入点的尺度/位置还原，场景由独立对象组成；该latent形状生成端点保留在条件生成专题。

**实验协议与预算：** 先用visual-inertial SLAM、3D检测及SAM2清理bbox内误点，再选view并机器caption。训练每对象2视图，推理最多16张280×280图像。主评测为7段不同杂乱scene录制中的178对象；完整参考mesh由内部image-to-3D理想条件生成后人工修正/对齐。单图生成基线人工挑清晰view并交互SAM2分割，ShapeR用自动多视pose/度量点，输入条件分组比较。偏好表合计660 responses，81.11%是对Hunyuan3D-2.0的胜率，responses与参与者数分开。固定代码提供quality16views/50steps、balance16/25、speed4/10配置；论文主表未给对应端到端计时或训练GPU预算。

**数据与任务：** 600K artist-created meshes用于对象预训，Aria Synthetic Environments提供更真实遮挡和SLAM噪声的对象crop微调；该600K资产来源的逐库规模、许可与重叠控制未在主文细分。ShapeR Evaluation含7个实景序列、178对象完整参考mesh、校准图像/pose、SLAM点和机器caption；这是生成后人工校正参考，不能按178真实扫描mesh理解。官方入口为https://huggingface.co/datasets/facebook/ShapeR-Evaluation；数据与权重按各自数据卡/模型卡访问。官方数据卡元数据2026-01-21标CC BY-NC4.0且non-gated；评测集与训练资产逐对象去重和validation拆分未在主文细分；代码根CC BY-NC4.0及NOTICE依赖条款分别适用。

**指标：** 论文主表定义归一化空间的Chamfer ℓ2 Distance、NC和F1@1%，CD列显示×100；按论文条件读取2.375/.810/.722。固定代码evaluation/eval.py使用双向平均最近点距离L1、双方坐标乘2×max(bounds)，F阈值linspace(1/144,2,1000)[10]≈0.026895；其长度与归一化单位桥接决定可比性。保留论文主表与release评估约定的区别，跨实现排名先固定距离幂次、scale、点采样、F阈值和后处理；归一化分数与绝对尺寸误差分别报告。

**结果与消融：** 主表ShapeR CD2.375/NC.810/F1.722，对去SLAM点4.514/.765/.486；去点增强CD3.276、去图像增强3.397、去两阶段训练3.053，支持几何条件与噪声课程的互补。去point-mask时CD2.568/F1.701下降，但NC.813略高于full .810，改善按指标分开。对单图Hunyuan3D-2.0用户偏好81.11%，对TripoSG86.67%，4基线合计660 responses；这些是多视/度量点对人工选单图的条件差异实验，不能改写为同输入生成器排名。

**适用边界：** 适用于已有带尺度轨迹、对象检测和部分点观测的完整形状补全。SAM2仍用于预处理清理点，自动流程与无需分割输入的模型接口分别理解。人工修正的生成参考和归一化几何指标保留参考偏差与度量准确性边界；主表未独立量化绝对尺寸误差、材质、关节或真实物理交互。默认release以噪声起点沿0→1 midpoint积分，论文将噪声记z1、形状z0并用递减t加正步长，两种时间标号需显式换元再比较。源码只含选定推理/评估组件，上游MPS/检测、模型checkpoint、完整训练与预处理环境另计。

**版本：** CVPR 2026正式正文，12页

**评价协议：** [距离矩、尺度与阈值](#shaper距离矩尺度与阈值)


## [2026-01] ActionMesh / Temporal 3D

ActionMesh: Animated 3D Mesh Generation with Temporal 3D Diffusion

**元数据作者：** Sabathier, Remy；Novotny, David；Mitra, Niloy J.；Monnier, Tom

**所读正式版署名：** Remy Sabathier；David Novotny；Niloy J. Mitra；Tom Monnier

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/actionmesh)

**方法：** TripoSG VecSet/flow把N帧各T token展成NT全self-attention，加时间RoPE；已知mesh的clean latent置flow0、免loss并每步回填，其余帧masked生成独立shape。第二阶段冻结逐shape encoder，时序decoder读全序列及source/target时间、查询点/法线，输出reference顶点位移，保持连接。 时序decoder把源/目标帧时间作Fourier embedding并拼成额外token；训练query从源mesh表面采样，推理query为参考mesh的顶点，法线帮助区分空间靠近但拓扑分离的部位。

**实验协议与预算：** ActionBench128 Objaverse动画场景，32场景消融；Consistent4D/DAVIS为定性，DAVIS先分前景。主表所有时间单H100，约2分钟为视频到动画核心；文本入口另接图像/视频模型。训练总样本/GPU/步数主文未列。逐帧ICP、首帧全序列ICP与首帧对应跟踪分别评。

**数据与任务：** 128动画场景、其中32消融、每场景帧/mesh/采样点、真实video及前景mask分别计。保留动画资产ID、来源许可、train/test/来源家族排重；主文未给完整训练划分列表。reference帧选择、可见部件和外部生成video纳入条件记录。 ActionBench作者入口提供配对视频与动画点云的评测说明；参考帧选择应随资产ID固定，以比较遮挡/缺失部件的影响。

**指标：** CD-3D每帧独立ICP后CD；CD-4D仅首mesh求全局ICP后固定用于整序列；CD-M全局对齐后首帧近邻对应再双向跟踪距离。固定连接、对应质量、自交和实际物理分列；全attention的计算量随NT平方，FlashAttention优化实现/内存。

**结果与消融：** 主128场景CD3D0.053/CD4D0.081/CDM0.148，对SG4D0.056/0.170/0.348；单H100约2分钟对15分钟。32消融full0.050/0.069/0.137，去stageII的CD3D/CD4D仍0.050/0.069但CDM空；去I和II为0.050/0.187。

**适用条件：** StageII主要提供固定拓扑和运动对应接口，表中保留的表面距离不测这些收益。固定连接不支持拓扑变化；reference缺部件、遮挡仍会失败。文本/图像/video先验与完整耗时分开；长视频分块传递前块末mesh是条件递推，连续性/漂移和新语义长度另测。

**版本：** CVPR 2026正式正文，10页

**资源与许可：** 作者项目链接的仓库含actionmesh、inference和ActionBench入口及third_party子模块；LICENSE.txt为FAIR Noncommercial Research License，依赖与数据许可另列。

## [2026-02] ProCAD / Clarify Before You Draw

Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation

**元数据作者：** Bo Yuan；Zelin Zhao；Petr Molodyk；Bin Hu；Yongxin Chen

**所读版署名：** Bo Yuan；Zelin Zhao；Petr Molodyk；Bin Hu；Yongxin Chen

[Paper](https://proceedings.mlr.press/v306/yuan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26p/yuan26p.pdf) · [Code](https://github.com/BoYuanVisionary/Pro-CAD)

**方法：** 两Qwen2.5-7B分别做clarifier/coder；从程序+四视图生成文字，漏码/可重建检查与最多三次重试、专家补审；构造ASK/ACCEPT/修正JSON轨迹，均SFT而非已运行RL。

**实验协议与预算：** 10K清洁语料；coder训练1600/测试1000，2H200两epoch。clarifier6063/2469约半明确半模糊，GPT5mini模拟及Haiku外测；人测setup抽100case，标注者有原精确规范和参考图，IR有效分母/重复平均未列。 coder正文batch16、LR1e-5、200steps；clarifier另报367steps/同组hyperparameters。所读固定clarifier YAML是1.0epoch、device batch2/accum4，调用GPU数/override与论文训练映射未审，不推同一checkpoint。

**数据与任务：** DeepCAD衍生CadQuery/text pairs经过形状去重、代码泄漏过滤和几何完整性检查。仅保留对固定coder造成超质量阈值且至少10倍CD损害的扰动case；人工设置取100对象/cases，并非participant数量。有效IR分母/聚合和设计家族泄漏控制仍部分未明确。

**指标：** CD表值×1000↓，所选源码为双向平方最近邻均值半和；IR↓与成功几何CD分开；Efficiency是问题匹配/冗余得分，Resolution是澄清解决得分，均非实测时长。 固定作者源码的CD返回两向最近邻平方距离均值的半和；pipeline在GT与生成mesh各自调用normalize_mesh后采8192点。对应归一化与采样实现决定单位和随机性，比较时统一这些条件。

**结果与消融：** 同coder合成集meanCD2.69→0.63、IR2.3→0.9%；人测meanCD9.72→1.28，IR两者12.2%；setup抽样100case不当可直接还原12.2%失败计数的分母。 相同coder及几何/划分配平的无歧义1000任务中，作者pipeline mean CD0.108、IR0.9%，Text-CAD为3.054/14.5%；合成歧义、无歧义与人工交互人群分开。

**适用条件：** 用户可对清楚问题给出正确尺寸，默认至多一次批量询问。扰动须对既定coder造成至少10倍CD损害，故是筛选后的模糊分布；人测标注者持精确规范。IR12.2%的有效分母/重复平均未披露，不能反推100人或失败数。 pipeline分别对成功的original、misleading、clarified结果汇总CD，三个分支的成功集合各自记录。按相同UID、k和配置匹配比较，并同时报告总数、跳过数和执行成功数，可区分条件几何误差与覆盖率。

**版本：** ICML 2026正式正文，28页

**资源与许可:** 含AskAgent、pipeline、问题/几何评测与用户模拟；CD为两向平方距离均值的半和，比较时对齐定义。 selected快照无LICENSE成员，README中的依赖与Apptainer环境说明需按固定commit另核；训练YAML按实际1.0epoch记录。 已选固定源码包含pipeline、AskAgent、CD/问题评分、用户接口、clarification模板与SFT配置。CD docstring的双向和与实际return的除2分别核对；README声明Apache-2.0，独立LICENSE文件及执行/mesh helper的完整依赖清单另列。

## [2026-06 · 会议月] SAGE / Simulation-in-the-Loop Scene Agent

SAGE: Scalable Agentic 3D Scene Generation for Embodied AI

**元数据作者：** Xia, Hongchi；Li, Xuan；Li, Zhaoshuo；Ma, Qianli；Xu, Jiashu；Liu, Ming-Yu；Cui, Yin；Lin, Tsung-Yi；Ma, Wei-Chiu；Wang, Shenlong；Song, Shuran；Wei, Fangyin

**所读版署名：** Hongchi Xia；Xuan Li；Zhaoshuo Li；Qianli Ma；Jiashu Xu；Ming-Yu Liu；Yin Cui；Tsung-Yi Lin；Wei-Chiu Ma；Shenlong Wang；Shuran Song；Fangyin Wei

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.pdf) · [Code](https://github.com/NVlabs/sage)

**方法：** MCP agent调用房间初始化、Asset Placer/Mover/Remover：MatFuse生成墙地纹理，TRELLIS生成资产，VLM估计尺寸/质量/PBR，按floor/wall/on-top分类后DFS约束放置。视觉critic看top-down加4角视图提出增删移动；每次编辑后物理critic送Isaac Sim试运行，拒绝不稳定/碰撞候选并回传替代方案。之后分别增强对象pose、同类几何/纹理和背景layout，再经M2T2/Curobo抓取、RRT导航及执行过滤生成轨迹，用Diffusion Policy学习；mobile任务拆4个顺序policy并预测终止信号。 placement以floor/wall/on-top分支，mover先移除再复用placer，physics critic在编辑后反馈可替代位置/较小object；视觉critic使用top-down及四corner renders。

**实验协议与预算：** 代理/工具LLM为gpt-oss-120b，视觉为Qwen3-VL-30B-A3B-Instruct。主scene比较3房型各10 scene；critic消融3房型各5 scene，两个总体分开。Isaac稳定判据为120 simulation steps后对象位移>0.2m或转角>8°即不稳，碰撞另用trimesh。policy rollout在IsaacLab/L40S模拟，3个held-out scene各90随机初始状态；Pick-and-Place单policy，Mobile为4阶段。完整生成/仿真/模型/API训练预算、物性标定和全部种子/拆分未给全。 Pick-and-Place为mug→bowl，Mobile为导航到coke can、拾取、导航到另一desk、放置；Franka Panda与Omron LD-60硬件配置在simulation中分别设定。三held-out scenes各90初态，分scene汇总后再报mean。

**数据与任务：** 论文策略数据为>28K抓放演示/264独特对象，以及近50K移动操作演示/50 scene；演示、对象、场景与重复起始状态分开计量。作者[项目资源入口](https://nvlabs.github.io/sage/)另列SAGE-10k为10,000 scene、50房型/风格、565K生成对象，属于资源集合说明，不能替代论文50训练scene的任务协议。新资源具体版本日/许可与完整数据划分需核验；物体pose/类别增强共享原场景/生成教师，按场景与资产族控制泄漏。 SAGE-10k的10000scenes/50room styles/565K objects属于作者资源页集合；论文nearly50K demonstrations/50training scenes为任务数据，分别保存版本和划分。

**指标：** GPT-4.1对Realism/Functionality/Layout/Completeness评分；collision为3D mesh碰撞比例，stability为短时模拟后稳定对象比例，0.2m/8°/120step定义需随质量/摩擦/碰撞体保持一致。静态稳定接近100%不直接验证抓取可达、关节/可变形动力学或实机成功。policy成功在held-out scene与90初态上平均；privileged planner可见完整3D，learned policy看局部RGB-D。论文policy baseline去掉critic、以检索替代生成/固定pipeline模拟他法，与scene主比较的官方实现不是同一对照。 120simulation steps缺少同一段的timestep时，稳定测试时长不转换为秒；与Drake的秒数/位移阈值比较时同时固定mass/friction/collision decomposition及fixture welding。

**结果与消融：** 主scene平均对象48.2、collision1.9%/stability99.9%，对SceneWeaver24.4/32.8%/67.7%。15 scene消融无critic为35.3/7.8%/80.3%，visual-only50.1/3.7%/84.1%，physics-only36.8/1.9%/99.6%，双critic53.7/0.8%/100%。policy测试抓放50.0%对privileged57.7%，mobile46.0%对52.8%；训练抓放63.4%/mobile54.6%另列。cross-eval中SAGE训练策略在baseline1/2场景39.1%/24.7%，本场景46.0%；模拟与分布条件限定解释。

**适用条件：** 物性由VLM估计、稳定判据只覆盖指定短时刚体设置；应对长期动作、接触扰动与真实物性误差分别验证。轨迹过滤选择了规划/执行成功样本，数据数量与有效覆盖不同；3个held-out scene和90初态是分层单位，增强共享生成器先验。policy组件替代baseline和官方scene比较需分开，保持demonstration/scene预算。关节、可变形、户外及真实机器人闭环属于其他实验端点；全部critic/资产生成/仿真和动作规划成本都要纳入扩展性比较。

**版本：** CVPR 2026正式正文，11页；首稿2026-02-10；观察arXiv 2602.10116v2日期2026-02-20，所读正式版发布日未知。 正式记录月份2026-06，精确出版日未知；metadata姓前名后与首面自然姓名分别保存。

**资源与许可:** 作者project链接NVlabs/sage，client/server与IsaacLab/M2T2/matfuse-sd/robomimic接口可见；根Apache-2.0，README分别标注第三方BSD-3-Clause、NVIDIA与MIT条款。固定commit、selected source覆盖、依赖与paper实验对应需单独审查。

## [2026-02] BiMotion

BiMotion: B-spline Motion for Text-guided Dynamic 3D Character Generation

**元数据作者：** Wang, Miaowei；Yan, Qingxuan；Cao, Zhi；Li, Yayuan；Mac Aodha, Oisin；Corso, Jason J；Vaxman, Amir

**所读正式版署名：** Miaowei Wang；Qingxuan Yan；Zhi Cao；Yayuan Li；Oisin Mac Aodha；Jason J Corso；Amir Vaxman

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/wangmiaowei/BiMotion)

**方法：** 给定初始mesh和文本，将顶点相对初始帧的位移轨迹用16控制点的三次clamped B-spline及二阶差分Laplacian拟合。normal-fusion与分层控制残差编码压至512token，flow生成motion latent，再解码控制并按所需时间网格重采样；面连接保持初始mesh。训练含控制/重投影Charbonnier、KL和相邻相对位移距离变化项。 Charbonnier平滑常数1e-3；对应/相对位移距离/KL权重分别0.3/0.1/2e-5，CFG为3.0。样条解的二阶差分正则和VAE时间一致性项分别作用于控制点拟合与重建轨迹。

**实验协议与预算：** BIMO38944序列/3682790帧，原长5–200，留400设计验证；每步采4096点→512token、k=Tprime16。论文报告VAE/velocity均用8L40七天，未从该句推总计十四天。主生成20个无GT motion静态mesh，16帧固定视图VBench；两video baseline额外用Kling视频。20评者各10例、1–5分；效率单A100。 VAE采用Adam1e-4、weight decay0.01；velocity采用Adam1e-5，前1000 iterations从0线性warm-up。FP16与FlashAttention；CLIP ViT-L/14最长77 tokens，条件dropout0.1。8层cross-attention/8层self-attention与12层DiT分别计。

**数据与任务：** DeformingThings4D Animals、ObjaverseV1/XL构成BIMO；来自OmniMotionGPT的人工描述及GPT-5生成/审查caption，每序列三描述。训练序列/帧/400验证、20静态对象/16渲染帧、20评者/每人10例分别计；同对象motion/资产来源排重与许可另存。主生成对象没有GT运动。

**指标：** VBench OC/SC/TF/AQ/DD为渲染视频指标，人评TA/MP/ME；400验证上轨迹/实例平均L1，Table2显示×10^-2。秒/动画与峰值GB单列。Eq11文字把r定义于预测位移场的邻点L2距离，其相邻时刻变化与实际位置边长/应变分别测量。

**结果与消融：** A100生成4.383秒/1.246GB，对AnimateAnyMesh16.847/3.102；SC0.948对0.951、DD0.800对0.100。完整VAE重建1.078，对有normal/辅助损失但无B-spline行2.674；仅去normal1.328，去控制编码1.648，去对应损失1.303，去相对位移距离项1.349，单位均×10^-2。

**适用条件：** 任意T是同一控制轨迹的采样密度/长度接口，新增语义动作和长程规划需另证。固定拓扑不支持裂解/新增，高频需更多控制。VBench动态程度/人评不是接触或力学真值；打印位移距离项不等实际边长保持。不同baseline额外视频模型成本与核心动画时间分别计。

**版本：** CVPR 2026正式正文，13页

**资源与许可：** 作者项目链接的仓库提供B-spline VAE/DiT训练入口、mesh/GLB推理入口及配置；仓库标示MIT许可，PyTorch3D、FlashAttention和数据来源各有条件。

## [2026-02] TeHOR

TeHOR: Text-Guided 3D Human and Object Reconstruction with Textures

**元数据作者：** Nam, Hyeongjin；Jung, Daniel Sungho；Lee, Kyoung Mu

**所读版署名：** Nam, Hyeongjin；Jung, Daniel Sungho；Lee, Kyoung Mu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.pdf) · [Code](https://github.com/hygenie1228/TeHOR_RELEASE)

**方法：** GPT-4从输入图提取整体交互和接触部位描述。SmartEraser分别去遮挡，LHM初始化人体Gaussian、Multi-HMR初始化SMPL-X pose/shape；InstantMesh对象转Gaussian，ZoeDepth对齐对象位姿/尺度，去人物背景形成固定2D合成底图。200步联合优化前视RGB/轮廓重建、随机视角SDS、接触与穿透。式3只吸引距离小于10cm的接触部位，分母为全部候选人体接触点数。会议版mesh端点在5cm邻近Gaussian对应区域做接触调整；纹理、人姿和对象位置共同服务给定图像的重建。

**实验协议与预算：** Open3DHOI仅用于评测，超过2.5K图/133物类；BEHAVE官方test约4.5K图，数据集总体8人/20对象，与test图数分列。所有比较使用Multi-HMR人体、InstantMesh对象及ZoeDepth位姿对齐的相同初始化；按GT人体root平移对齐后评CD。主结果为接触调整后mesh，†直接用Gaussian中心、无SMPL-X接触F1。非接触子集由GT无物理接触筛选，精确N未列。固定源码配置200步、init_train_step50、512²训练/800²test，SDS/接触/碰撞在门控后启用；主文总耗时/硬件和上游预算未完整列出。 paper主表采用调整后的mesh，并仅在SMPL-X topology上计contact F1；Gaussian-center dagger分支只比较其已定义的CD/Collision。所读main调用postprocessing时沿默认top10/0.2，model分别平移全human/object vertices，需保留与paper接触区域顶点调整的版本对应。

**数据与任务：** 单张观察图及由其提取的描述，输出同一场景的人—物重建。Open3DHOI超过2.5K图与133类别，BEHAVE约4.5K测试图、总体8受试者和20对象均为不同单位；不把类别或帧当独立场景。论文未给测试对象级交叠清单、非接触子集N及所有先验训练数据的泄漏审计。文本来自VLM，human/object初始几何与背景来自不同上游模型；数据、SMPL-X、扩散和重建器分别遵循官方访问条款。

**指标：** CDhuman/CDobject以厘米对预测与GT表面比较，先做人体root位置对齐；Contact为SMPL-X表面距对象5cm内的顶点接触F1，拓扑需与GT对应。Collision按人体顶点落入对象mesh的比例评，沿用表中0.xxx数值，百分数换算另标。Gaussian中心†与mesh端点的几何误差分列，†无接触F1。输入视图重建、语义合理性、非接触子集和可执行物理任务分别评价。 active-contact集合非空时，Eq3可分为active点比例乘这些点的平均nearest distance；空集合时该loss为0。active比例与条件均距同时记录，区分局部接触范围和配准质量。10cm优化门限、5cm mesh/contact评价门限及release默认0.2坐标阈值分别保留，配齐坐标scale后再桥接。

**结果与消融：** Open3DHOI object CD16.701cm/Contact0.412，对HOI-Gaussian19.363/0.348；Collision0.047高于PHOSA0.044，优化前为0.040。BEHAVE object17.339/Contact0.412/Collision0.016，对HOI-Gaussian21.774/0.371/0.019；PHOSA Collision0.010。去文本object20.348、去appearance22.094、用CLIP替代18.504、去背景18.196，对完整16.701；各消融固定原表口径。非接触子集object17.546/Collision0.005。†人体CD4.403相对mesh4.941，不能直接与mesh接触F1组合解释。

**适用条件：** 输出针对观察到的人—物实例，评测目标是GT重建与接触；二维生成先验的作用与新资产分布生成分开解释。10cm外局部接触项不给吸引梯度，接触集合和初始化会影响收敛；语义合理性与物理零碰撞另有端点。固定2D背景随新视角合成可提供上下文，也需检查跨视几何。所读源码后处理以默认阈值0.2筛近点后分别平移整个人体/对象mesh；论文描述5cm接触区域的局部顶点调整，两者的坐标尺度和后处理结果应按版本重新对齐。

**版本：** CVPR 2026开放会议版，11页；pp.7100–7110

**资源与许可:** 固定作者源码提供交互优化入口、Gaussian模型、SDS guidance与参数配置；重建、接触与碰撞调用具有独立权重和启用阶段。

## [2026-02] BrepGaussian

BrepGaussian: CAD reconstruction from Multi-View Images with Gaussian Splatting

**元数据作者：** Yu, Jiaxing；Ren, Dongyang；Xu, Hangyu；Yang, Zhouyuxiao；Li, Yuanqi；Guo, Jie；Zhou, Zhengkang；Guo, Yanwen

**所读版署名：** Yu, Jiaxing；Ren, Dongyang；Xu, Hangyu；Yang, Zhouyuxiao；Li, Yuanqi；Guo, Jie；Zhou, Zhengkang；Guo, Yanwen

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.pdf) · [Code](https://github.com/yjx2851/BrepGaussian)

**方法：** 边缘检测提示SAM面片，2DGS先优化几何/edge值，再冻结几何学习16维patch特征，以hard-negative cosine-triplet聚合同mask实例。采样densified标签点，论文拟合平面/圆柱/球，再求交、裁切、布尔及拓扑调整恢复B-Rep。该流程是已有CAD的多视逆向恢复，完整形状来自观测与原语拟合。 Stage1 edge值沿RGB相同alpha-compositing路径接受监督；Stage2固定已有geometry后，仅用16D feature的归一化cosine距离与采样negative集合的hardest triplet组织patch identity。点云sampling与primitive-fitting继续使用前阶段确定的几何支持。

**实验协议与预算：** ABC-NEF每对象50图，SAM mask人工脚本修正约3分钟/对象；GT从ABC采20000点。分割baseline分别接同一重建densified点或GT点；Point2CAD分别接本文标签或PCER-Net标签。patch单向均值最近距阈值0.08，多对一可匹配；主文未列完整测试对象数、全链时间/硬件和拓扑有效率。

**数据与任务：** CAD对象、50观测view、每图mask/人工修正、GT20000点/重建densified点、面片/边缘分开计。保留ABC-NEF ID、mask版本、split/训练重叠和原语分布及许可。ABO/手机照片为定性实景，不直接加入主表总体；20/30/40/50视角消融保留观测预算。

**指标：** patch/edge Precision/Recall/F1按方向最近距阈值匹配，非一一分配，分割碎片与合并可能改变P/R。surface/curve CD按表×10^-2、HD×10^-1，类型分别比较；闭合/流形/拓扑及制造约束需独立指标。人工mask与自动SAM作为不同条件。 directional mean-nearest匹配按predicted patch或GT patch各自求平均距离，再以0.08阈值计precision/recall；小patch碎分与大patch合并会改变两方向分母。对照相同densified points/labels、手工mask版本及50views预算，另外报告一对一对应与闭合/流形/拓扑结果。

**结果与消融：** 主patch F1 0.9040、edge F1 0.9301；surfaceCD4.90对同标签Point2CAD3.38，curveCD5.01优5.42。去edge项surfaceCD4.63优full4.90，但curve5.83劣5.01。mask消融人工 F1 0.8941、fine-tunedSAM0.8621、vanilla0.8259；对应CD5.04/5.33/5.66，与主分割表0.9040分列。

**适用条件：** 人工约3分钟/对象与50view是输入成本，自动SAM消融单列。解析原语族限制复杂自由曲面；源选定拟合入口覆盖平面/圆柱，球和完整拓扑管线按具体版本对应。表面/曲线和分割/拓扑指标各有端点，真实scene定性与合成CAD主表分开。

**版本：** CVPR 2026正式正文，10页

**资源与许可:** 作者源码提供两阶段Gaussian优化、标签面片处理及平面/圆柱RANSAC拟合入口；SAM准备、custom rasterizer和其他依赖分别配置。

## [2026-02] CRAG / Joint Flow

CRAG: Can 3D Generative Models Help 3D Assembly?

**元数据作者：** Zeyu Jiang；Sihang Li；Siqi Tan；Chenyang Xu；Juexiao Zhang；Julia Galway-Witham；Xue Wang；Scott A. Williams；Radu Iovita；Chen Feng；Jing Zhang

**所读版署名：** Zeyu Jiang；Sihang Li；Siqi Tan；Chenyang Xu；Juexiao Zhang；Julia Galway-Witham；Xue Wang；Scott A. Williams；Radu Iovita；Chen Feng；Jing Zhang

[Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf) · [Code](https://github.com/ai4ce/CRAG)

**方法：** 共享TripoSG VAE的decoded latent编码可变大小碎片；SE(3)位姿flow与whole-shape flow每层经零初始化双向adapter交互，先组装warmup再联合训练。 三个模块均21层，assembly/generation/adapter宽768/2048/512、heads12/16/8；每part独立learnable pose token与decoded VAE几何token分开。joint adapter输出weight/bias零初始化后双向cross-attention耦合。 可选image由冻结DINOv2提取条件。

**实验协议与预算：** PartNeXt2–20部件，训练15563/组装评3903；生成任务另4626形状，不能混同。100K+150K步，32H200约3天。完整/缺件与有无参考图分别比较，补全基线获得GT预对齐额外条件。 CFG image-drop由0.1增至0.5，warm-up均匀采t。固定selected stage2 YAML为max_steps100000、batch4，并继承未含在selected的stage1配置；正文joint阶段150000步与该快照分别记录，完整override/global-batch/checkpoint映射另核。 正文两阶段global batch分别256/128，与selected batch字段分开。

**数据与任务：** PartNeXt从23519资产中取15563训练/3903组装评测形状，独立生成评测4626形状；Breaking Bad everyday与虚拟碎裂MorphoSource支持fracture任务，FRACTURA仅实扫定性。正文MorphoSource3347样本/10类，对表6的8个解剖组；1130/1015/489/198/173/129/125/88合3347，taxonomy映射未明。形状、fragment与碎裂augmentation分别计，完整资产重叠账目未明确。

**指标：** 组装RE/TE↓、PA（部件CD<10^-2）↑、全形状CD↓；生成CD-L1×10^-2、CD-L2/EMD×10^-3、F-score@1%/5%、解码失败率，任务与单位分开。

**结果与消融：** 无图PartNeXt完整PA61.67 vs GARF58.19，但CD3.31差于3.10；缺件BreakingBad PA92.03 vs85.55、CD0.52 vs3.43。固定有图条件组装支路PA62.29/CD2.69，联合生成后65.89/2.40。4626形状生成评测的TripoSG失败1157（25.0%），CRAG0%，质量均值分母另行核对。

**适用条件：** 组装评3903与生成评4626形状分开；图像、已知碎片与GT预对齐提供不同信息。PA/CD可能遗漏对称等价和语义错配，薄壳/TSDF细件/开放面有失效。合理补全不等真实缺失几何或无碰撞。解码失败率与几何均值分母分别报告；固定代码配置与论文训练步数分别留版本记录。

**版本：** ICML 2026正式正文，15页

**资源与许可:** 含双分支模型、fusion/attention、可变长VAE、SE3调度及训练评测。

## [2026-06 · 会议月] GIFSplat

GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views

**元数据作者：** Chen, Tianyu；Xiang, Wei；Han, Kang；Lu, Yu；Wu, Di；Liu, Gaowen；Kompella, Ramana Rao

**所读版署名：** Chen, Tianyu；Xiang, Wei；Han, Kang；Lu, Yu；Wu, Di；Liu, Gaowen；Kompella, Ramana Rao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.pdf) · [Code](https://github.com/terencepp/GIFSplat)

**方法：** AnySplat initializer去voxelization并部分微调，预测相机与初始GS。每步渲染view，用front-to-back alpha权重将输入/渲染特征残差归一化聚合到Gaussian；冻结DIFIX增强渲染后的特征差提供另一prior cue。共享head以局部3D window attention预测位置、scale、颜色和opacity残差，主设置迭代3次，推理只前向更新。任务定义是从未校准观测恢复同一scene的photometric一致GS，生成prior服务重建，不作为新资产/世界内容生成配额。 observation与prior cues各自按同一front-to-back可见权重聚合至Gaussian，并以权重总和加epsilon归一化。冻结image encoder/DIFIX保留feature residual接口；每步仍重渲染和抽取特征，局部3D window将像素证据关联到空间邻域。

**实验协议与预算：** 先训练initializer，再冻结并展开3步head监督，stage2权重[0.4,0.3,0.3]。训练使用GTpose监督，推理无需输入intrinsics/extrinsics。DL3DV按FLARE split在112未见scene用8输入/9目标、448×448；RE10K按NopoSplat设定用2输入/3目标、256×256并分small/medium/large overlap；RE训练模型在DTU用2输入/4目标跨域。全部实验4张H200141GB；DL initializer30K/head300K步，RE50K/100K。参数共享保持head大小，逐步渲染、特征提取和DIFIX调用预算随步数及view数增加；主文无完整端到端时延表。

**数据与任务：** DL3DV与RealEstate10K提供室内/室外scene训练及held-out NVS，DTU只作RE训练模型的域外评测；DL112的单位是未见scene，8/9和2/3、2/4分别是输入/目标view。保持官方FLARE/NopoSplat评测分割，不把跨view目标数当独立scene样本；训练scene总数、validation细分、跨库去重及各库许可未在主文完整列出。数据入口按论文引用的DL3DV、RealEstate10K和DTU官方资源，各自访问条件独立。资源包括CVF开放正文与已核作者实现，数据与权重按各自资源条款访问。

**指标：** PSNR↑、SSIM↑、LPIPS↓衡量held-out view渲染，固定输入view数、分辨率、overlap和pose条件后比较。RE的small/medium/large与average分开，DL和DTU跨域分别报告。观测残差、生成增强残差与真实几何误差是不同量；主表未独立测mesh/深度/材质精度。多步监督与共享参数不能推出每个scene每一步误差严格下降，时延还需逐步渲染/编码/DIFIX与初始化的统一硬件测量。 同时报告各step输入视图误差、held-out渲染、Gaussians可见权重覆盖和每步完整成本，按scene聚类比较。固定target/reference视图数量与prior调用后，再评价共享head在增加迭代时的PSNR/SSIM/LPIPS变化及隐藏几何误差。

**结果与消融：** RE average GIFSplat26.559/.867/.138（PSNR/SSIM/LPIPS）对无prior IFSplat26.291/.854/.145；small-overlap24.617/.827/.181。DL24.91/.824/.164，对AnySplat23.76/.762/.187；DTU20.214/.716/.251，对AnySplat18.122/.632/.276。消融无refinement24.901、无window25.327、无prior26.291、full26.559，按同表协议读取。3→4步GIF的PSNR26.559→26.561且LPIPS.138→.137，但SSIM.867→.865下降；IFSplat的LPIPS.145→.146变差，饱和与指标取舍明确分开。

**适用条件：** 适用稀疏观测下同scene重建和域外NVS，冻结DIFIX引入的合理细节仍需真实几何验证。推理无反传与一次网络调用分别计量，完整pipeline包含初始化、重复渲染/编码和增强器。Eq2的残差上标与Eq3使用不同，按Fig2和Eq5–6所示的当前状态→残差→下一状态理解，并保留原式；概念更新不提供单调收敛保证。正文列位置/scale/颜色/opacity残差；固定实现另含4维raw quaternion并在解码时归一化。论文结果表与源码配置分别记录，orientation效应按旋转开关与角距离消融比较。作者实现提供refinement与prior配置，实验比较按实际启用分支和checkpoint报告。

**版本：** CVPR 2026正式正文，10页

**作者实现配置：** 作者实现以AnySplat初始化并读取observation/prior两类feature residual。所见RefinementHeadCfg默认enabled=False、num_refine=3、num_blocks=6、state_channels=256、num_heads=4、window_size=128、grid_resolution=384，loss_weights=[0.4,0.3,0.3]；实验配置决定实际开启的branch。应固定配置、checkpoint、view与refinement轮数，再比较observation-only和带DiFiX cue的分支。作者自有源码声明CC-BY-NC-4.0，AnySplat派生部分与其他组件按各自许可；模型和数据条件独立核验。

## [2026-06 · 会议月] RnG / KV-3D

RnG: A Unified Transformer for Complete 3D Modeling from Partial Observations

**元数据作者：** Xiang, Mochu；Shen, Zhelun；Li, Xuesong；Ren, Jiahui；Zhang, Jing；Zhao, Chen；Liu, Shanshan；Feng, Haocheng；Wang, Jingdong；Dai, Yuchao

**所读版署名：** Xiang, Mochu；Shen, Zhelun；Li, Xuesong；Ren, Jiahui；Zhang, Jing；Zhao, Chen；Liu, Shanshan；Feng, Haocheng；Wang, Jingdong；Dai, Yuchao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.pdf) · [Code](https://github.com/XiangMochu/RnG)

**方法：** VGGT初始化的24层frame/global attention处理DINO源图token与Plucker目标ray token；camera head估源相机，两个DPT head输出目标RGB/point map。源query只访问源key，目标query访问源和目标key；缓存每层源KV后，后续只计算目标分支。该方向性让重建状态不随目标变化，支持观察对象的隐藏面补全。主文Eq3按乘法写mask，作者固定源码bool SDPA mask才提供实际屏蔽，二者字面运算需分开。 source KV的可复用性来自每层source只读source的信息流，target ray tokens读取cached source与本次target tokens。所读实现将source K/V存为BF16，并要求read-cache输入token数等于1029；架构约束、精度格式与目标分辨率分别记录。

**实验协议与预算：** 113.5K Objaverse训练对象，4个无位姿源视图/1目标构训练样本；GSO1030对象用4输入/10目标测试。分辨率256²、patch8，8 A800/40K步/batch96。15K消融仅44.5K对象，不能将主模型增益全归步数。相机光轴朝归一化中心、首帧定义坐标，GT尺度对齐后测点云。单目标85ms与构建源KV、全部10目标查询及点云融合分别计时；固定commit的1029目标token与当前分辨率对应。 固定source images、位置编码与eval mode时，比较一次source cache构建、多次target query与最终point fusion三个预算；更换source集合需重建state。Eq3的binary乘logits字面形式与bool SDPA的硬排除操作分开，源状态独立性以实际mask接口解释。

**数据与任务：** 训练用Objaverse LVIS/LGM筛选113.5K对象，测试Google Scanned Objects1030；对象、输入视图、目标查询和像素/点样本区分单位。GSO跨来源测试与渲染条件有明确界限，训练资产族近重复和完整validation split未列。官方[项目](https://npucvr.github.io/RnG/)及[作者源码](https://github.com/XiangMochu/RnG)提供入口，MIT根条款与VGGT/数据/权重条件分开。首次arXiv2026-03-01；所读CVPR2026正式11页正文、论文集2026-06，PDF精确发行日未知。

**指标：** RA@5/RT@5/AUC@30与source/target depth Rel/a1分组；新视图PSNR/SSIM/LPIPS和多视融合CD评估同一观察对象的恢复。GT相机和估计相机、已知/未知尺度、源与目标视角分别比。全attention与masked的图像分数比较不替代KV状态不变性；单目标内存/FLOPs/延迟不等完整mesh生成预算，CD也需配合遮挡区、对齐及融合协议。

**结果与消融：** GSO PSNR26.276/CD0.0067，对VGGT+LVSM19.394/0.0260；GT已知相机LVSM PSNR27.522更高，条件分列。缓存使单目标213→85ms、8.12→7.10GB，FLOPs12.26→2.29T。15K full-attention PSNR24.861略高masked24.856，mask的主要收益是方向性与复用。VGGT初始化15K为24.856，对scratch20.784；该差异与主模型113.5K/40K的规模效应各自分析。

**适用条件：** 适合静态物体无位姿视图的补全、新视图RGBD与可重复状态查询。主要定量针对同一观察身份的GT对齐重建，隐藏面推断与完整新资产分布生成有不同端点。光轴朝中心和尺度归一化约束真实场景外推；稀疏点图累积仍可能噪声或分层。固定实现把目标token1029写死，新的分辨率需更新mask与位置协议；85ms只衡量单目标查询，不当全mesh融合时间。

**版本：** CVPR 2026正式会议正文，11页；精确发行日未知

**资源与许可:** 包含源query对目标key的布尔屏蔽、BF16逐层KV缓存、VGGT聚合器、RGBD head、loss与训练入口。源缓存创建和目标读取分阶段使用，目标token预算与当前配置配套。

## [2026-03] FACE / Face ARAE

FACE: A Face-based Autoregressive Representation for High-Fidelity and Efficient Mesh Generation

**元数据作者：** Wang, Hanxiao；Guo, Yuan-Chen；Liu, Ying-Tian；Zou, Zi-Xin；Zhang, Biao；Quan, Weize；Liang, Ding；Cao, Yan-Pei；Yan, Dong-Ming

**所读正式版署名：** Hanxiao Wang；Yuan-Chen Guo；Ying-Tian Liu；Zi-Xin Zou；Biao Zhang；Weize Quan；Ding Liang；Yan-Pei Cao；Dong-Ming Yan

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.pdf)

**方法：** FPS点query编码VecSet，面9坐标MLP embedding进入causal Transformer、cross-attend全局VecSet；面内CausalMLP继续9坐标AR、联合CE。图像到VecSet另训350M flow DiT，100步Euler后逐面解码，非整mesh一次并行。

**实验协议与预算：** 500M ARAE，130K Objaverse<4000面、8192法向点、2048×64 VecSet、128bin；8A100-80GB/100K步，Muon学习率6×10^-4、weight decay0.1，top-1确定性解码。图像DiT350M、50K×10view、32A100/400K步，Muon学习率1×10^-4且无weight decay，100步Euler；测试500Obj/900Toys/100Famous。较小decoder做消融；large1.2B同时改380K内部集、65536点与1024bin。

**数据与任务：** 130K重建训练、50K图像latent子集、500/900/100测试总体及380K内部扩展集分别记录。作者称测试不参与训练；成员ID与跨源/同族重复控制另列。图生仅与EdgeRunner展示样例比较。

**指标：** 表面采样HD/CD；主评测未列确切距离采样数和平方/非平方约定。主Transformer N对9N坐标长度，压缩0.11；81倍为self-attention理论长度平方比，完整耗时含encoder、面内九步和图像DiT。

**结果与消融：** Toys4K HD/CD0.067/0.033对BPT0.091/0.037；压缩0.11对TreeMeshGPT0.22。较小decoder消融parallel HD0.426、CausalMLP0.103；ZYX-component CD0.045优于ZYX0.047，而HD0.110差于0.103。图生为定性展示。

**适用条件：** 每面一token对应主Transformer，面内九坐标仍因果预测；81倍attention理论比与完整实测加速分开。large同时改变数据、采样、分辨率与模型，无法单独归因规模；薄结构可被点采样遗漏。图像生成展示和重建表分别解释。

**版本：** CVPR 2026会议正文，11页；正式PDF具体版本日未载，arXiv修订日单列。

## [2026-06 · 会议月] PixARMesh

PixARMesh: Autoregressive Mesh-Native Single-View Scene Reconstruction

**元数据作者：** Zhang, Xiang；Yoo, Sohyun；Wu, Hongrui；Li, Chuan；Xie, Jianwen；Tu, Zhuowen

**所读版署名：** Xiang Zhang；Sohyun Yoo；Hongrui Wu；Chuan Li；Jianwen Xie；Zhuowen Tu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/mlpc-ucsd/PixARMesh)

**方法：** Grounded-SAM/DepthPro/DINOv2-register提供实例mask、深度与图像特征；局部3D点投到对应pixel后融合，实例latent再cross-attend全场景latent。每实例用统一CE自回归预测pose角点、separator和mesh序列，8个gravity-aligned box角点复用顶点词表，EdgeRunner/BPT pose为24/16 token。局部canonical mesh再变换到全局组装，仅前景实例。作者recover_box_transform先在XZ平面LS拟合，再分解yaw/逐轴正scale和translation；保持7-DoF约定，与无约束3×4仿射求解区分。

**实验协议与预算：** 3D-FRONT训练22,673场景图，资产来自3D-FUTURE且经planar decimation；对象评测100场景、scene评测156。8 H100、AdamW lr1e-4/500 warm-up/cosine；BPT约18h，EdgeRunner约2天。对象点BPT4096/EdgeRunner8192，全场景16,384；训练竖轴旋转[−45°,45°]、scale[0.75,1]、shift[0,0.2]及depth jitter0.02。real Pix3D/Matterport3D/ScanNet用PerspectiveFields估相机，仅定性结果。完整上游感知/逐实例AR/评测配准耗时与训练族划分需独立计量。 固定README训练先layout-only、再从该checkpoint训练完整AR序列；正文总训练18h/2days需与两阶段及各自预算对应。README object评估示例使用GT layout+GT mask+pred depth，scene示例为pred layout+pred mask+pred depth；区分这两个入口和各表行。

**数据与任务：** 22,673是训练场景图而非独立房间或独立物体，3D-FRONT包含超过16K个3D-FUTURE对象mesh；同一资产可跨图/房间，需按实例/资产族防泄漏。100/156分别为对象指标与场景指标使用的场景数，不当作同一测试总体。4096/8192对象点、16,384全景点和每mesh10K评测点的角色不同。mask决定哪些前景对象存在，未建墙/地；图像、资产与房间计数分开。源数据、Grounded-SAM/DepthPro/DINOv2、基座与权重权限各自核验；代码根LICENSE为CC BY-SA 4.0。 README flattened training按instance采样，以免多对象scene的个体采样权重降低；22,673仍是scene images，另存实例数、复用asset与room IDs。README评估提供undecimated GT与aligned DepthPro入口，训练planar-decimated目标和推断depth预处理按版本对应。

**指标：** mesh采10K点，F1阈值0.002；CD/CD-S按×10⁻³显示，F1是百分比。object评测先各自unit-cube归一化，scene评测组装后作global scale+translation对齐；这些端点不验证未经配准的绝对米制尺度/位置。CD-S为单向覆盖指标，方向与遗漏实例协议需固定。主表scene行用估计输入，object行的mask/layout输入按独立配置核对；表3用预测depth+GT mask，GT depth/layout组合是单独上界；不能把oracle结果当真实输入。对layout/shape联合与分开预测比较时，分别记录对象几何、场景覆盖、碰撞与上游检测。 固定evaluation helper用cKDTree返回Euclidean距离后按d²≤tau计算precision/recall，默认tau=0.002；对应距离半径是sqrt(tau)。get_normalized_pcd将最长bbox边缩为1，pose编码的[-1,1]空间另列。正文仅写threshold0.002，比较时须匹配平方约定、归一化与调用参数。

**结果与消融：** EdgeRunner主表scene CD98.8/F1 33.55%，对DepR153.2/25.00%；object CD4.04/F1 82.27%，弱于DepR2.57/89.66%。BPT scene CD98.4/F1 32.26%，object4.57/80.30%，两backbone取舍分开。GT mask协议下仅图像feature的object CD3.64/F1 84.64%优完整4.04/82.27%，但scene F1 44.67%低完整46.15%。误差分析GTseg使scene F1从33.55%到46.15%，全部GT为68.48%，其间不是主输入模型额外收益。 Table4 object的无GT输入行CD/F1为4.13/81.64%，GT layout行4.04/82.27%与主表object数值相同；固定README object入口也指定GT layout/GT mask。保留来源对应，并以exact run配置界定输入条件。Table2 joint与two-stage的scene F1为33.55/33.32%，object为82.27/80.85%，参数量与任务端点分列。

**适用条件：** 目标是观察场景条件下的mesh-native生成/补全与pose组装，和无条件新场景设计采用不同任务/泛化端点。上游mask漏检会直接漏对象，hidden形状依赖生成先验；前景实例几何没有证明完整房间或跨物体碰撞正确。绝对尺度需未配准相机/尺寸评估；主表、GTmask消融及全GT上界单列。源码yaw/scale角点分解约束与一般仿射不同，保持坐标/重力轴/角点顺序后比较。压缩率、训练小时和模型推断需包括感知及逐实例生成成本，不能当整场景单步完成。 corner恢复先在XZ拟合再平均两个yaw并取非负scale，退化box/corner顺序变化需单独测残差。evaluation.py中的object alignment helper允许rotation/scale/translation，主文scene只写global scale+translation；以实际caller核使用范围，保留对齐前误差与所用GT输入。

**版本：** CVPR 2026会议正文，11页；观察arXiv 2603.05888v1日期2026-03-06；正式所读版发行日与精确出版日未知，CVPR记录月2026-06。

**资源与许可:** 作者实现包含像素/点云条件、BPT/EdgeRunner模型及训练推断入口；角点还原约束yaw、正逐轴scale与translation。

## [2026-06 · 会议月] Pano3DComposer / Alignment-VGGT

Pano3DComposer: Feed-Forward Compositional 3D Scene Generation from Single Panoramic Image

**元数据作者：** Qiu, Zidian；Wu, Ancong

**所读版署名：** Zidian Qiu；Ancong Wu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf) · [Code](https://github.com/qiuzidian/Pano3DComposer)

**方法：** 全景mask经透视投影消除ERP局部畸变，默认TRELLIS生成canonical物体、强遮挡可选Amodal3R。Alignment-VGGT输入目标crop与生成物多视渲染、已知K/local camera，回归rotation/translation和各向异性scale，通过相对pose链合成object-to-world。离线优化生成形状到GT mesh的双向CD，或GT RGBD部分点的单向CD+mask，作为伪几何参数监督；训练含sign-aligned quaternion L1/平移/尺度与mask/CD。背景LaMa/DiT360修补后Flash3D式GS重建+Depth-Anywhere，再融合独立物体。C2F固定scale，逐步重渲染/预测刚体增量。 正文Eq8/10用squared Euclidean CD；GT depth点到generated shape的单向项约束visible surface。mesh变换vertices，Gaussian则同时按rotation/anisotropic scale变换covariance；分别保存geometry变形与rigid pose。

**实验协议与预算：** 3D-FRONT与Structured3D约30K room、1,200留出；前者mesh监督，后者GT depth+mask监督，真实全景泛化以定性为主。冻结DINOv2与VGGT frame-attention，batch1、lr1e-4 cosine，CD/PGD/mask权重0.1/1.0/0.1；单4090对齐2天，C2F总4 GPU-day。SceneGen用8×4090×7天适配panorama。C2F最多5步，估计panorama depth反投影点云的CD改善<0.001停止，单步无梯度优化但有反复渲染/网络推断。文本任务另经Diffusion360生成全景，前置成本单列。 固定selected release默认amodal3r、pose_fusion first、upright/refine True、maxsteps5/minimprovement1e-3、physics False、seed42；target depth最多随机取10000点。先local rendered views、后world crops输入depth-conditioned OmniVGGT；c2w/normalized K/ray length转z-depth接口与正文w2c公式分记。

**数据与任务：** 3D-FRONT提供房间/GT mesh，Structured3D提供photorealistic全景/GT depth；伪几何先拟合实际生成形状，避免直接沿用不同GT物体pose。room、object、rendered view与test panorama分别计量；room留出之外的资产族/近重复隔离、真图样本数和全部版本日未给全。论文30K/1,200协议与作者发布版README的6,240 train/200 test scene清单是不同记录，不能互换。原数据与生成器/背景模型分别保留访问和许可条件；[作者项目](https://qiuzidian.github.io/pano3dcomposer-page/)提供方法入口。 论文约30000rooms/1200holdout对release README6240training scenes/200test scenes，需scene→room→panorama/object ID映射及Structured3D来源区分；按room/scene分单位统计，沿各自source IDs建立来源映射。

**指标：** CD-S/CD-O↓分别测scene/object，F-Score-S/O↑与IoU-B↑分别测点集覆盖和bbox重合；正文未给全F阈值、采点数和归一尺度，跨论文比较需固定。GT mesh双向CD、GT depth部分点到生成物的单向CD和推断估计depth的停止CD使用不同信息。C2F固定scale的pose细化与真实几何改进分开；分阶段秒数按object/step计，背景/物体生成/对齐/refine总链成本与单次网络时长分别报告。 固定refine source在candidate CD≥best时丢弃candidate并停，正增益小于threshold时接受后停，scale保持不变；upright去pitch/roll但留yaw。physics启用后的translation可能再改变CD，返回best_cd来自contact之前，stages另存physics后CD，引用残差需注明阶段。

**结果与消融：** 3D-FRONT主配CD-S0.0787/CD-O0.0765/FS-S0.6923/IoU-B0.5679、20s；C2F0.0784/0.0762/0.6930/0.5699、24s。GT伪几何oracle CD-S0.0119/IoU0.8141，不能作为普通推断。背景修补0.02s/GS0.16s、物体生成约4s/对齐0.36s每object、refine0.18s每step。表3自身消融CD-S仅CD0.8688→加PGD0.1266→加mask0.1120；去camera0.1850，不混成主表0.0787同一次run。

**适用条件：** 伪几何训练依赖GT mesh/depth与离线拟合，需把监督/生成资产及预训练重叠隔离；单向partial-CD对未见背面约束弱。C2F使用估计depth监控，改善该残差与真实pose/尺寸正确性分别测。20s随物体数量、生成器与背景支路变化；真实全景/文本任务主要图示，缺完整碰撞、动力学或机器人任务协议。发布版多全景、默认Amodal3R/OmniVGGT/DepthAnything3、upright等接口与论文单全景默认TRELLIS/Alignment-VGGT/Depth-Anywhere应按版本分别对比。 paper single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere与selected release的depth-conditioned OmniVGGT/DA3、upright、multi-panorama和optional contacts分别对应checkpoint/config/split再比较。监督拟合、可观测depth残差与真实geometry/placement分别验收。

**版本：** CVPR 2026正式正文，10页；首稿及观察arXiv 2603.05908v1日期2026-03-06；所读正式版发布日与精确出版日未知，CVPR记录月份2026-06；metadata与首面自然署名分记。

**资源与许可:** 作者发布版支持Amodal3R/TRELLIS生成、深度条件OmniVGGT对齐、多全景与固定尺度C2F，提供可选upright/contact接口；这些配置与论文单全景实验分别记录，上游模型/权重/数据独立配置。 固定891facb51a68d228783681adb7d882aa07d60804 selected8成员含MIT LICENSE；Amodal3R S-Lab1.0 non-commercial与OmniVGGT MIT按README独立，

## [2026-06 · 会议月] MANSION / Verified Multi-Floor Layout

MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks

**元数据作者：** Che, Lirong；Wen, Shuo；Huang, Shan；Wang, Chuang；Yang, Yuzhe；Dudek, Gregory；Wang, Xueqian；Su, Jian

**所读版署名：** Lirong Che；Shuo Wen；Shan Huang；Chuang Wang；Yuzhe Yang；Gregory Dudek；Xueqian Wang；Jian Su

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf) · [Code](https://github.com/AgibotGeneral/MANSION)

**方法：** LangGraph分建筑规划、楼层bubble graph与切分seed节点；先从楼层轮廓扣除楼梯/电梯等垂直核心，再由MLLM按拓扑front逐房间给seed/目标面积。局部constrained growth生成候选，先过滤已实现拓扑关系，再按energy排序切分。实例化材料、门洞与物件时采用anchor组、matrix/paired关系和优先级放置，剔除不满足可达性/质量的对象。UseStairs/UseElevator封装楼层scene切换；task editor先查路径、表面/容器与目标物件再补前置条件，复用已生成楼体。 每步先在circulation hub拓扑前沿选一个room，再以seed/area做constrained growth；可行候选内的energy排序保持已实现relations。核心footprint从free region扣除，与高层连通图和可执行跨层skill分别核对。

**实验协议与预算：** T2D/RPLAN统一polygon→raster标签图比较micro/macroIoU；MA明确提供GT房间centroid seed与GT面积，端到端使用Moonshot-v1-8k或Gemini-2.5-Pro分别比较。ResPlan抽1K平面图并映射CHD类别，CHD保持zero-shot未重训，近50%样本超过8房。物件放置4房型×每法10 run，另52参与者偏好；跨楼检索/配送任务按1/2/4层设置各10 trial。完整LLM/API成本、随机seed、几何分辨率及训练/测试重复族控制未给全。 所选fixed core validator的max_rounds2、core_size2.0、enable_snap默认True；修复无结果或轮次上限可返回normalized cores，正常分支另有snap/quantize。实际experiment launch、core输出及最终reject检查需一一对应。

**数据与任务：** MansionWorld作者报告>1,000建筑、2–10层、>10,000房间，建筑/楼层/房间/任务变体是不同计数。官方[MansionWorld入口](https://huggingface.co/datasets/superbigsaw/MansionWorld)由作者仓库链接；场景资产、定制AI2-THOR、跨层技能与数据许可/版本需分别核验。T2D是RPLAN派生，ResPlan-1K是外部分布子集，MA几何监督不当纯文字输入；同楼任务变体需按楼体/资产族划分。物件剪枝后可达100%对应保留对象，未单独保证原始需求对象全部覆盖。

**指标：** microIoU汇总像素，macroIoU按房间类别平均；统一栅格化仍有有限分辨率效应，记录坐标与量化协议。放置表中#Obj为对象数、小物件括号另列，#CN为碰撞对象对数、#OB为越界对象、#Rch为floor-object可达百分比，不能混成同一比例。用户偏好Realism/Diversity/Layout与任务成功/检索进度/导航进度分开。跨层skill通过卸载当前floor并加载目标floor实现高层过渡，连续楼梯动力学与实机任务需独立端点。

**结果与消融：** T2D Gemini本法micro/macro69.98/66.40，低于CHD76.34/72.24；MA本法81.67/80.66，对CHD82.81/79.04，两个IoU取舍保留。ResPlan-1K端到端63.56/61.65，无hierarchical splitting45.65/42.42，CHD zero-shot29.36/22.25。4房型本法保留对象reachability均100%，Classroom对象57.3低于Holodeck64.4，多样性偏好45.1低于51.0。BUMBLE加object type单/双层任务成功均60%，4层所有方法0/10；可达性不等长程策略成功。 ResPlan-1K的MA micro/macro76.74/76.64与end-to-end63.56/61.65分列。single/double-floor object-type BUMBLE的retrieval/navigation progress90/70与80/60，task success均60%；四floor均0/10。

**适用条件：** 垂直核心对齐与拓扑过滤约束的是生成几何/高层图，可达物件剪枝可能牺牲需求覆盖。MA与文字端到端、CHD重训/零样本条件应单列；RPLAN派生与ResPlan的域差异、房间数和近重复影响泛化解释。AI2-THOR跨层skill是scene过渡接口，未覆盖连续楼梯运动或完整现实建筑规范。控制楼体、任务、资产/API与模拟器版本后比较结构、对象覆盖和最终任务；完整墙钟/API与场景编辑成本需另计。 固定source有core repair与fallback，hard geometric保障需把最终boundary/core overlap/connectivity验证连到实际产物。保留fallback并不说明本次报告场景发生错误；同一building生成的任务variants应按building分组。

**版本：** CVPR 2026正式正文，11页；首稿2026-03-12；观察arXiv 2603.11554v1日期2026-03-12，所读正式版发布日未知。 正式记录月份2026-06，精确出版日未知；metadata姓前名后与首面自然姓名分别保存。

**资源与许可:** 作者源码包含建筑program、垂直核心验证、拓扑规划、seed guidance与生成编排；定制模拟器、技能与场景资产各有独立接口。 固定8成员archive含Apache-2.0 LICENSE；部分规划/validator源码与定制AI2-THOR、资产、cross-floor技能执行覆盖分别核对。

## [2026-03] MV2UV

MV2UV: Generating High-quality UV Texture Maps with Multiview Prompts

**元数据作者：** Zhang, Zheng；Zhang, Qinchuan；Ye, Yuteng；Chen, Zhi；Ji, Penglei；Li, Mengfei；Zhang, Wenxiao；Liu, Yuan

**所读正式版署名：** Zheng Zhang；Qinchuan Zhang；Yuteng Ye；Zhi Chen；Penglei Ji；Mengfei Li；Wenxiao Zhang；Yuan Liu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.pdf)

**方法：** MV-Adapter先生成六view，冻结SDXL reference U-Net在t=0编码clean latent，逐block以reference attention条件UV扩散；坐标/normal经Fourier和共享encoder加到Q/K，并行UV self-attention连跨岛关系。位置是可学习偏置，与硬最近邻对应规则分开。

**实验协议与预算：** MaterialAnything/Objaverse约80K，合部件并xatlas重展UV，六768²view/1024²UV；lighting和MVAdapter redraw按所述20%概率增强。端到端200GSO/200DTC用生成多view；重建/冲突另用六rendered view、26周围测试view，backview以strength0.5重绘。遮挡仅10例；主文未列完整GPU/训练步/全耗时。 MV-Adapter redraw强度取[0.1,0.25,0.5]；照明增强与redraw分别有20%采样概率，联合抽样关系需由具体训练配置说明。两项实验保留生成条件和真值渲染条件的标志，KID显示单位为×10^-4。

**数据与任务：** 训练对象/UV岛/生成条件view/rendered目标view、两200对象测试、10遮挡例分别记；重展UV、规范ID、划分去重和上游许可随版本记录。生成条件与GT rendered条件难度不同，同对象视图相关。

**指标：** 端到端FID/KID，KID保留原文×10^-4显示约定；重建/冲突PSNR/SSIM/FID/KID另有总体。遮挡为选定mask/zoom区域，保存image/region采样、聚合和对象级不确定性。

**结果与消融：** 端到端GSO FID24.4对MVAdapter24.7，DTC26.4对28.4；10遮挡例FID67.5对123.6。rendered条件GSO换backview PSNR25.7→25.5、FID3.32→4.03；该设置去位置13.6、去reference18.9、去UVattention21.5对完整25.7。 渲染条件下DTC的back-view冲突将PSNR28.8→28.6、SSIM0.886→0.885、FID5.44→5.90；GSO的SSIM0.855→0.852。它们与单图端到端200+200对象的FID分别统计。

**适用条件：** rendered条件重建和单图经生成条件端到端分开；10例FID总体小且未给不确定性。几何attention偏置不保证精确对齐；SDXL VAE会模糊文字。前置多view与UV准备计入成本，RGB纹理评测和全PBR恢复分开。

**版本：** CVPR 2026会议正文，11页

## [2026-03] SwiftTailor

SwiftTailor: Efficient 3D Garment Generation with Geometry Image Representation

**元数据作者：** Pham, Phuc；Tran, Uy Dieu；Hua, Binh-Son；Nguyen, Phong

**所读正式版署名：** Phuc Pham；Uy Dieu Tran；Binh-Son Hua；Phong Nguyen

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/Qualcomm-AI-research/garment-gen)

**方法：** PatternMaker以InternVL3-2B配合AIpparel离散token和连续回归头生成纸样。panel重排为semantic/geometry/stitching三张对齐图，ViT-L/DPT从semantic图预测3D坐标图，边带L1、缝边CD与normal正则监督；随后remesh和显式stitch恢复连接。普通binary-panel mask与含panel类型的semantic条件分别消融。

**实验协议与预算：** GCD-MM官方train/val/test；每模型4A100约3天，λreg1/stitch1000/normal0.01、边带宽10/α100。主表直接评GarmentSewer输出，未再物理仿真。Table2全管线与Table4纸样条件构造消融总体分开；主文未列测试数量/计时设备。固定源码README另列500样本benchmark及H100结果，非自动等同论文样本。

**数据与任务：** 服装对象、纸样panel/边/缝对、图像/文本条件、构造重试次数分别计。继承GCD-MM划分和GarmentCodeData来源，保留ID/身体配置/纸样族排重与源许可。README500样本是仓库配置说明，选定归档没有该名单内容；论文精确对象数留空。

**指标：** 纸样Vertex/Rot/Transl L2及panel/edge/stitch准确率；网格MMD-CD/COV-CD、首次成功平均采样数、分阶段秒。Table4给定纸样构造CD/EMD/MMD/COV与全管线指标分开；连接、体碰撞、形变和布料物理分别评。

**结果与消融：** 全管线MMD5.31/COV0.68，对相同PatternMaker+GC6.82/0.54；两者首次成功采样数均2.98。时间9.93纸样+0.02构造+4.83后处理=14.78秒，对同纸样管线49.56秒。纸样生成stitchAcc85.1对73.0，编辑97.8对86.3。给定纸样Table4加入缝边项MMD7.38→3.36/COV0.58→0.88。

**适用条件：** 0.02秒覆盖构造网络，全链包含纸样与后处理；对同PatternMaker的总时间比约3.35倍，为49.56/14.78计算。构造模块比较的重试均2.98，不能将这项差异归给它。缝连接和可模拟接口与无体碰撞/真实布料响应分开。固定实现可在缝合异常时输出未缝合mesh，评测应记录输出连接状态及失败总体。 固定remeshing.py在sewing异常时仅记录warning并继续输出未缝合mesh；geometry-only边界方向fallback与该异常分支分开。统一返回文件路径不能作为所有seam成功、闭合性或动力学稳定的判据；逐例记录分支、未配对边界与身体碰撞，再统计成功率和运行时间。

**版本：** CVPR 2026正式正文，10页

## [2026-03] Points-to-3D

Points-to-3D: Structure-Aware 3D Generation with Point Cloud Priors

**元数据作者：** Xia, Jiatong；Duan, Zicheng；van den Hengel, Anton；Liu, Lingqiao

**所读正式版署名：** Jiatong Xia；Zicheng Duan；Anton van den Hengel；Lingqiao Liu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.pdf)

**方法：** 将部分点云体素化为64³占据，经TRELLIS结构VAE得到16³ sparse-structure latent。下采样观测占据作mask，已知latent与未知噪声组合后沿通道拼mask；替换输入projection并全量微调结构flow。25步补全后25步全1mask去噪细化，后续SLAT/资产decoder沿用。mask来自占据支撑，未将完整可见自由空间编码成传感器约束。

**实验协议与预算：** 3D-FUTURE/HSSD/ABO训练，每对象24 view、采50000表面点，由渲染深度和容差抽可见点。4A100/20K步/batch8，结构50采样步；Toys4K对象与3D-FRONT场景各分真partial点和单图VGGT估计点两条件。Pix3D只展示真实图定性；主文未列精确train/test对象数、几何F阈值及全链耗时。 使用同一部分点云体素定义VoxHammer的Unedited Region；相同50步预算内，结构inpainting和全局refinement的分配分别比较。4 A100、20K iterations、batch8是结构网络微调预算，SLAT生成与资产decoder另计。

**数据与任务：** 对象/场景、24条件view、50000采样点与可见子集、GT partial prior/VGGT估计、渲染测试view分别计。保留资产ID/划分/训练测试重叠和源许可；GT深度可见点比纯单图多观测，实测噪声/密度/传感器校准另作协议。

**指标：** RGB PSNR/SSIM/LPIPS、表列DINO(%)向下，CD/F-score和normal PSNR/LPIPS。全几何与可见支撑区域分开；保留距离尺度/F阈值/对应规则，主文未知项不补造。源观测误差、补全区域误差和边界误差各有端点。

**结果与消融：** Toys4K GT partial CD0.013/F0.964，对VGGT0.024/0.881、TRELLIS0.034/0.832；可见区CD0.007/F0.998。场景GT点CD0.025、估计点0.040。50步全补全normalPSNR25.88/F0.960，25+25细化27.10/0.963；主比较表F0.964与消融表0.963按各表保留。 30+20步的normal PSNR/F为26.89/0.963，25+25为27.10/0.963；两行F相同，法线质量随分配改变。表1为F0.964，正文段落另写0.963，按表格层级保存数值。

**适用条件：** GT partial、估计partial和纯图像接口分别比较，点数不等信息质量；可见区高F仍是阈值统计。压缩/下采样及全局细化都可能移动已观测几何，严格逐点保真需独立误差端点。真实传感器噪声/外点与未观测自由空间约束须实际测试；50结构步与完整SLAT/解码预算分列。

**版本：** CVPR 2026正式正文，12页

## [2026-03] CustomTex

CustomTex: High-fidelity Indoor Scene Texturing via Multi-Reference Customization

**元数据作者：** Chen, Weilin；Rao, Jiahao；Wang, Wenhao；Li, Xinyang；Cheng, Xuan；Cao, Liujuan

**所读正式版署名：** Weilin Chen；Jiahao Rao；Wenhao Wang；Xinyang Li；Xuan Cheng；Liujuan Cao

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.pdf)

**方法：** 已UV展开/分实例场景随机渲染RGB/depth/mask；IP-Adapter参考特征在cross-attention按实例mask融合。交替冻结LoRA更新UV hash-grid/decoder、冻结texture更新LoRA；冻结SR先验梯度与VSD联合更新texture，输出RGB diffuse/albedo。 Eq1将各参考的attention输出乘实例mask后求和并除以参考数N，mask作用位置与噪声级融合分别比较；这提供实例归属信息，像素级对应由另一个协议检验。

**实验协议与预算：** 同SceneTex的10个3D-FRONT场景，已给几何/UV/实例；5000预采相机、30000迭代，单A800每场景约48小时、4096²。前5000步禁SR，后权重1.2。外部单图baseline接拼图，本文接逐实例参考；文本比较另经论文GPT-4v参考prompt构造路线。 纹理场与LoRA的学习率分别0.001/0.0001；前5000步t均匀采样于[0.02,0.98]，随后逐渐移至[0.02,0.5]。GPT-4v路径按文中“reference image prompts”描述保留，额外图像生成后端及提示构造成本需随实验设置列出。

**数据与任务：** 10场景与实例/参考/相机/渲染图/迭代分别计；保留sceneID、实例参考分配、UV预处理和资产权利。逐实例接口显式给分配信息，拼图接口不同；主文未给大型独立holdout和完整材质通道GT评测。

**指标：** 图参考CLIP-I/CLIP-FID、文本CLIP-T/IS、Q-Align IQA/IAA；Q-Align为学习式评估而非人评人数。RGB/albedo与roughness/normal/metallic/重光照端点另测，同scene/object视图相关。

**结果与消融：** 图参考CLIP-I/FID0.797/106.229对SceneTex-IPA0.741/121.118；去SR0.736/118.247。feature-mask替为noise-mask0.743/111.205，逐参考替为拼图0.757/109.243；前者仍有mask、后者仍有参考。

**适用条件：** 每场景48小时、实例/UV供给纳入完整预算；与拼图baseline的条件接口差异随结果列出。文本路线另有参考构造及先验/成本。仅RGB/albedo，PBR通道与新光照另测，10场景和学习式外观指标的总体有限。

**版本：** CVPR 2026正式正文，11页

## [2026-06 · 会议月] TIGON

Text-Image Conditioned 3D Generation

**元数据作者：** Cen, Jiazhong；Fang, Jiemin；Li, Sikuang；Wu, Guanjun；Yang, Chen；Yi, Taoran；Zhou, Zanwei；Bao, Zhikuan；Xie, Lingxi；Shen, Wei；Tian, Qi

**所读版署名：** Jiazhong Cen；Jiemin Fang；Sikuang Li；Guanjun Wu；Chen Yang；Taoran Yi；Zanwei Zhou；Zhikuan Bao；Lingxi Xie；Wei Shen；Qi Tian

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/Jumpat/tigon)

**方法：** 两路DiT共享UniLat3D的16³ latent，每层通过零初始化线性桥交换特征，逐步平均两路velocity。图像条件提供局部外观，文本补充不可见区域的语义；独立0.5条件drop形成各25%的无条件、文本、图像、图文训练状态。先各自预训练，再联合微调全部参数。简单融合也依赖同一latent与采样时间约定，双路信息与网络容量需单独控制。 Eq7把对方同层特征经zero-initialized linear projection残差加到下一block输入；Eq8平均的是同一时刻/同一latent的两个velocity。条件dropout的独立性与共享noise/time conventions决定可比较的双分支消融。

**实验协议与预算：** TRELLIS-500K训练；图像分支采用UniLat3D权重，文本分支改CLIP编码器，1M步/batch256/lr1e-4，再50K步/lr1e-5，以64 A800、BF16、ZeRO-2训练。Toys4K与UniLat1K按front/top/bottom参考视角设置评估；主文未列每视图输出分母与聚合权重，单图与多图接口需分别记录。Table2按mesh/3DGS和条件组合分层；Table3固定图文输入比较bridge、joint fine-tuning和融合规则。完整训练耗时、NFE与双路推断延迟未列明。 固定release的joint pipeline用CLIP text与可配置DINO image条件；README准备DINOv3，pipeline还包含DINOv2分支、77-token CLIP截断，以及592图像编码路径。sampler的alternate状态每次调用切换，CFG interval内正负条件共用此次状态，跨run的起始状态需保存。将checkpoint选定的flow、bridge和sampler配置与正文双分支比较对齐。

**数据与任务：** 训练集TRELLIS-500K；Toys4K约4K对象/105类别，UniLat1K为500 Sketchfab＋500 Toys4K对象，后者与Toys4K有重叠，合并分析应按唯一资产去重。官方作者[项目](https://jumpat.github.io/tigon-page)与[代码](https://github.com/Jumpat/tigon)为资源入口；数据、权重和上游资产分别遵守许可，完整训练/验证/测试资产族划分与跨源去重ID未在主文列出。首次arXiv为2026-03-22，正式CVPR2026论文集为2026-06；所读正式PDF未标精确发行日。 仓库根源码许可为Apache-2.0；CLIP/DINO、渲染依赖、模型与原始资产依各自条款访问。

**指标：** CLIP与FDDINOv2基于生成/GT渲染；ULIP与Uni3D为图像—点云对齐，仅用于mesh输出。Table2跨模态信息增益与Table3固定输入架构消融分别比较，保持渲染、视角、输出表示和预训练条件。UniLat1K含Toys4K子集，不能把两表当独立重复；对齐得分也需与孔洞、法线、部件和任务可用性各自检验。

**结果与消融：** Toys4K的3DGS图文FD为61.59，对无bridge的SimFusion66.78；仅joint fine-tuning为66.04。自适应权重60.90略优默认平均61.59，attention融合62.00，比较需给出额外参数和波动。单图3DGS FD84.62，对UniLat3D85.30；mesh图文80.77，对单图UniLat3D109.68。UniLat1K图文3DGS为130.08，对SimFusion136.97。低信息视角诊断Table1的SimFusion82.40与Table2三视角汇总66.78分列；正文145.06与Table1文本154.88不一致，采用表中实际列值。 Table3在固定joint inputs下由SimFusion到joint-FT再到bridge的FD为66.78→66.04→61.59；AW的60.90与AT的62.00分列。低信息view诊断、三view总体、mesh/GS输出及image-text冲突例各自固定条件，报告每view分母及相同seed的误差分布。

**适用条件：** 适合低信息参考图像辅以语义描述的原生3D生成。固定同图文输入的消融有助分离桥接与额外信息，两路预训练和推断成本另计。清楚图像与文本冲突时，展示样例倾向图像；这项行为和稳定强制文本控制需不同端点。参考视角汇总细节、训练资产族隔离、实际调用模型版本与预算需要随比较公开，mesh与3DGS输出不跨表示混排。 release包含多种conditioning/trainer路径；单个mixin存在并不确定其参与了论文运行。按实际模型配置核bridge实现、条件dropout、共享latent与sampler调用次数，跨run固定或显式重置alternate状态。

**版本：** CVPR 2026正式会议正文，11页；精确发行日未知；观察arXiv 2603.21295v1日期2026-03-22；正式所读版发行日与精确出版日未知，CVPR记录月2026-06。

**资源与许可:** 作者提供联合条件pipeline、交替CFG、flow训练和VAE接口。共享latent的双路骨干、模型配置、渲染及数据预算与具体输出表示配套使用。 固定joint接口提供CLIP/DINO条件与alternate CFG；配置选择决定实际flow/trainer路径。

## [2026-06 · 会议月] TopoMesh / Topo-VAE

TopoMesh: High-Fidelity Mesh Autoencoding via Topological Unification

**元数据作者：** Luo, Guan；Li, Xiu；Chen, Rui；Yi, Xuanyu；Lin, Jing；Chen, Chia-Hao；Liu, Jiahang；Zhang, Song-Hai；Zhang, Jianfeng

**所读版署名：** Guan Luo；Xiu Li；Rui Chen；Xuanyu Yi；Jing Lin；Chia-Hao Chen；Jiahang Liu；Song-Hai Zhang；Jianfeng Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.pdf)

**方法：** Topo-Remesh用最近点相邻三角平面距离的最大值膨胀，结合GPU voxelization/flood-fill/ODC提面转成DMC。局部voxel-point cross-attention以共享query聚合格内点，稀疏VAE将occupancy拓扑与几何幅值/位移参数分开；mesh-level位置、连接与法线监督在统一目标上建立对应。训练使用GT occupancy teacher forcing与GT带状pruning；推断依赖预测拓扑。图像生成采用两阶段latent flow，以VecSet结构生成器替换TRELLIS第一阶段。 Eq9的L∞定义是对最近点相邻三角形所在平面的Euclidean距离取最大值，保留局部平面结构。用公式实现此距离，并按原始mesh→DMC目标→VAE输出分段测误差，可定位转换与生成各自的损失。

**实验协议与预算：** 320K Sketchfab训练，64 A800、lr0.0001；VAE batch64在32³/64³/128³各160K/160K/380K步，共700K；DiT batch512各200K/300K/300K步，共800K。重网格测试Objaverse/Thingi10K各500；AE用Dora L3-L4约1400及TopoBench1000。Table2除TRELLIS256³外均1024³。Table3 mesh-loss/render-loss前两行是单形状过拟合，后三行是Dora分辨率对照；生成另在Toys4K评估。 GT occupancy只在teacher-forced几何训练时提供；GT narrow-band pruning也属于训练设置，推断用预测结构。quad训练拆4三角、推断拆2三角，normal supervision按对应GT三角复制到成对预测三角。

**数据与任务：** Sketchfab320K训练mesh；重网格1000对象与Dora复杂形状1400、按锐边选的TopoBench1000是不同协议组。TopoBench来源Objaverse、Thingi10K、Toys4K，跨组可能共享资产，合并统计需ID去重。训练/validation/测试资产族分割、近重复ID与完整逐资产许可未在主文列出。官方[作者项目](https://logan0601.github.io/projects/topomesh/index.html)与论文为入口；源资产依来源条款访问。首次arXiv2026-03-25，metadata v2为2026-03-26；实际所读为CVPR2026正式11页正文，论文集2026-06，精确发行日未知。

**指标：** CD显示值×10^5、F1、绝对法线一致性ANC与F1-Sharp分列；F1-Sharp在二面角锐于30度的边角附近取点，锐边选样会改变评估总体。AE表同时保存latent数及每token维数；生成表用FID/KID而非重建CD。Table4 KID显示×10^3。重网格表均18.5秒与28.7MB、Fig6单例14.6秒、局部attention74GB→3.8MB分别计端点，局部map内存不作整模型峰值。

**结果与消融：** TopoBench F1-Sharp0.932对SparseFlex0.873，但CD1.882差于1.840、F1 0.917低于0.920；Dora F1-Sharp0.915对0.844。Table2 latent56006×8对SparseFlex244691×8，分辨率条件保留。Toys4K生成FID42.48/KID4.63，对Direct3D-S2的45.33/5.47。单形状render-loss/mesh-loss CD1.731/0.150，不能当总体AE增益；重网格均18.5秒与单例14.6秒分开。 Table1 Thingi10K的CD/F1/ANC为1.479/0.978/0.984，Objaverse为0.964/0.988/0.964；ManifoldPlus在这两个组的CD分别1.347/0.620，因此按锐边、法线、整体距离和耗时共同选择转换器。Sparc3D为作者重实现baseline，CPU/GPU设备标签保留。

**适用条件：** 适合把mesh-level监督用于锐边保留和原生3D latent生成。统一DMC是对重网格目标的对应，并需单独测原始资产转换误差；有限体素难以保留亚体素薄结构。GT拓扑和pruning训练、训练4三角/推断2三角的quad拆分与预测拓扑推断有条件差异。锐边提升、全表面误差、孔洞/连接性及生成质量分别报告；高分辨稀疏体素数量和两生成阶段影响完整成本。

**版本：** CVPR 2026正式会议正文，11页；精确发行日未知；首面自然署名与CVF元数据分列；正式版发行日与精确出版日未知。

## [2026-03] NAS3R

From None to All: Self-Supervised 3D Reconstruction via Novel View Synthesis

**元数据作者：** Huang, Ranran；Luo, Weixun；Mao, Ye；Mikolajczyk, Krystian

**所读版署名：** Huang, Ranran；Luo, Weixun；Mao, Ye；Mikolajczyk, Krystian

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.pdf) · [Code](https://github.com/ranrhuang/NAS3R)

**方法：** 共享ViT编码context/target，masked decoder使context只读context，target可读全部以估target相机。camera token预测内外参，正深度沿预测视线抬升Gaussian中心，RGB/LPIPS光度监督。测试只需context恢复scene；随机初始化与MASt3R/VGGT权重初始化分别配置，任务为已有scene重建/NVS。

**实验协议与预算：** RE10K/DL3DV训练，ACID/DTU/ScanNet++零样本及BlendedMVS下游深度/位姿。单A100，VGGT式224²或MASt3R式256²架构，默认两context；主点居中、横纵同FOV、同scene共享内参，初始相机为identity和图像尺寸焦距。默认NVS用预测target pose，GT内参-I及深度监督finetune另列；主文精确scene数/总训练步未列。 paper默认unknown intrinsics设置与known-intrinsics-I分别计。所读selected YAML的estimating_focal=false会让encoder沿context intrinsics lifting；匹配无内参监督主表时需固定对应experiment override和数据入口，结合estimating_pose、equal_fxfy与equal_view_intrinsics记录实际条件。

**数据与任务：** scene/video、context/target view、图像像素和深度点分别计。保存RE10K/DL3DV/跨域测试来源与划分、视频/轨迹去重、帧间距curriculum和许可。训练target图用于target pose预测，context Gaussian受mask隔离；预测相机与GT相机渲染是不同协议。

**指标：** NVS PSNR/SSIM/LPIPS；pose AUC@5/10/20度，整体误差为rotation/translation角误差最大；depth abs-rel及1.25内点率。相机、几何和渲染联合评价，尺度对齐/内参供给/预训练与上下文数随数值保留。 masked context-to-context路径约束单样本Gaussian状态的输入依赖；target图像仍用于训练target pose和photometric loss。以相同context数量/初始化/内参条件分别读取pose AUC、depth rel与NVS，测试camera-depth共同补偿和渲染质量之间的差异。

**结果与消融：** 随机初始化两图RE10K PSNR23.130对SelfSplat19.152；BlendedMVS depth rel0.206/内点71.4对SPFSplat0.255/60.3。VGGT权重初始化RE10K25.888、ACID LPIPS0.166对V2-L0.169；两到10图PSNR23.130→27.093。ScanNet++单换DL3DV训练poseAUC10为19.2→19.1，合并训练24.5。

**适用条件：** 架构复用与3D权重初始化分别记录；随机3D初始化路线仍使用LPIPS感知目标。共享内参/FOV假设、尺度歧义及Gaussian表面精度限制跨相机场景外推。GT内参或深度fine-tune增加监督，额外context增加观测；用各自协议解释收益。

**版本：** CVPR 2026正式正文，12页

**资源与许可:** 作者MIT实现包含NAS3R encoder、Gaussian CUDA decoder与训练/测试wrapper，支持预测/已知内参及初始化相关配置；backbone和其他依赖分别配置。

**固定版本协议：** [相机与分数协议](#nas3r相机优化与分数身份)

## [2026-06 · 会议月] Extend3D

Extend3D: Town-Scale 3D Generation

**元数据作者：** Yoon, Seungwoo；Kim, Jinmo；Park, Jaesik

**所读版署名：** Seungwoo Yoon；Jinmo Kim；Jaesik Park

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SNU-VGILab/Extend3D)

**方法：** 将TRELLIS sparse-structure与SLAT在x/y扩展a/b倍，以N/d或M/d滑窗取重叠patch；局部velocity逆映射后逐点均值耦合，结构阶段另用dilated sampling。MoGe-2单图点云体素化作初始结构，t_noise<t_start的under-noised SDEdit反复补缺。每个ODE步用Adam优化预测velocity：结构损失只在先验点对应体素上用负log sigmoid保占据；SLAT经全场GS渲染用LPIPS−SSIM贴输入图，跨patch共享全图反馈。固定预训练模型参数，仍有逐输入迭代生成/优化。 Eq10把encoded occupancy以t_noise混noise，标记为t_start后积分；t_noise<t_start改变noise幅度与solver时间标签的对应。Eq11只对observed prior locations给正occupancy信号；L_SLAT在输入camera下计算LPIPS-SSIM，全局render耦合patch。

**实验协议与预算：** 主设置a=b=2、division d=4；100宽场景输入图用估计camera渲染回输入view评RGB，UrbanScene3D45 image/GT mesh对评几何；10人对14 image/scene按几何、忠实、外观、完整性偏好。SynCity文本输入，对照先ChatGPT把keywords变image再给Extend3D；该图像生成阶段属于条件链。d=2/4/8消融与逐步加初始化/SS/SLAT区分；under-noise表用n_iter=1且无优化，0.6/0.8与等噪0.6/0.6、0.8/0.8及over-noise0.8/0.6分开。主正文未给完整硬件/迭代/时间预算，不能据training-free推断低成本。 d增大时stride减小并改变重叠重复计算；a=b=2的均匀滑窗每轴有(2-1)d+1个位置，d2/4/8对应9/25/81个patch pairs，未包括另行dilated branch或数据依赖empty-patch处理。这是按正文采样规则推导的逻辑patch数，实际吞吐另测。

**数据与任务：** 100宽场景输入图来自多类合成/真实来源，UrbanScene3D45带GT mesh图像用于独立几何评测；14人评场景和10参与者是分层单位。输入是单图+MoGe-2估计几何，输出宽场景结构/SLAT及可渲染3D；点先验覆盖已见表面，遮挡由生成先验补全。模型training-free指不重训TRELLIS，模型预训练数据与评测近重复需单列；100图与45对的重叠/拆分、资产族和具体版本未完整说明。原图/UrbanScene3D/预训练模型各自许可和访问条件分别适用。

**指标：** 输入视角LPIPS↓/SSIM↑/PSNR↑度量条件图重建，不能替代未见camera质量；几何CD↓/F-score@0.05↑保持GT配准/归一单位相同。正文未给全0.05阈值对应的物理单位及采点/配准细节，跨方法须固定。人评为四维win rate%，50%按平手解释；CLIP/HPSv3↑评文本/观感，Intra-LPIPS↓为同scene patch间距离，独立于精确几何。latent36倍扩展是表示范围，物理覆盖需在标定尺度另测。

**结果与消融：** 主配LPIPS0.240/SSIM0.611/PSNR20.4、CD0.0086/F0.694；仅SS优化0.400/0.333/13.8、0.0078/0.708，SLAT改善图像同时几何退步。d=2/4/8的CD0.0088/0.0086/0.0079，F0.692/0.694/0.699，成本另计。under-noise0.6/0.8的CD0.0078/F0.680，对等噪0.6/0.6为0.0081/0.657。对TRELLIS几何偏好50.0%为平手，忠实66.4%/外观67.1%/完整62.1%；SynCity CLIP0.251→0.276/HPS3.254→3.519/IntraLPIPS0.631→0.571含上游图像条件差异。 Table5 patch-flow-only→+initialization→+SS→+SLAT的CD为0.0348/0.0083/0.0078/0.0086，F0.261/0.693/0.708/0.694。full d2/4/8 LPIPS0.251/0.240/0.237、PSNR19.8/20.4/20.5，和patch预算联合比较。

**适用条件：** 先验结构损失只保观测正占据，负空间/厚度依赖生成器；单图深度尺度和投影对齐会影响patch对应。输入视图渲染约束可改善纹理并降低GT几何分数，分别报告可见/遮挡区域和未见视角。under-noising的补全是经验策略，遮挡仍可能不完整；街景vanishing point引起x/y尺度不平衡。SLAT优化显存高，预训练冻结仍需SDEdit/每步Adam和可能的ChatGPT图像生成；应按场景面积、patch/overlap与求解步数报告全链预算。 实际物理覆盖仍依赖monocular depth/camera scale；36×表示扩展与主设置a=b=2分开。由patch数不能直接推wall-clock或显存，需分SS/SLAT、稀疏占据和per-step Adam iteration。

**版本：** CVPR 2026正式正文，10页；首稿及观察arXiv 2603.29387v1日期2026-03-31；所读正式版发布日与精确出版日未知，CVPR记录月份2026-06；metadata与首面自然署名分记。

**资源与许可:** 作者project链接SNU-VGILab/Extend3D，当前含extend3d.py、example.py、app.py及trellis/utils，根MIT LICENSE已看；README给a=b=2的24GB VRAM/CUDA≥12.4准备条件。源码入口与TRELLIS依赖分别适用各自模型及第三方条款。

## [2026-04] HandDreamer

HandDreamer: Zero-Shot Text to 3D Hand Model Generation using Corrective Hand Shape Guidance

**元数据作者：** Rosh, Green；Kukreja, Prateek；SR, Vishakha；H, Pawan Prasad B

**所读版署名：** Green Rosh；Prateek Kukreja；Vishakha SR；Pawan Prasad B H

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.pdf) · [Code](https://github.com/SamsungLabs/HandDreamer)

**方法：** 在指定MANO姿态下，以多视轮廓/opacity损失初始化NeRF，再用文本与同视角投影手骨架条件的SD1.5/ControlNet1.1做SDS，配合平方根timestep退火。CHS在生成阶段约束opacity与MANO silhouette；论文给λmax/min15000/1000、tmax/min600/300，另用image与zvariance损失权重0.01/100。固定源码将CHS写为单次cur_mano_wt×MSE，权重15000−14000sqrt(global_step/max_steps)；warmup为深度mask内RGB MSE，与正文轮廓初始化分列。先验约束和二维教师条件共同确定可行手形。 固定source的loss_l2_mano为opacity与MANO mask的MSE，经cur_mano_wt只加权1次；比较CHS时以展开后MSE的总系数、跨像素/view reduction和实际step网格为准。初始化损失与生成期校正损失分别记录。

**实验协议与预算：** 正文使用A6000 48GB，2000步初始化约15分钟，8000步SDS约45分钟/30GB；同姿态初始化可跨prompt复用，换姿态需重审。定量45个prompt对应45模型，等间隔视角5400渲染，每模型120视图；FID参考由预训练扩散模型生成。人评50人、年龄21–35、30prompt、8方法，盲测随机顺序视频，1最差至8最佳。固定源码配置总24000步、warmup2000，README另称10000步约45分钟；成本与正文2000+8000协议分别列。mesh导出约300K顶点后还需独立rig。

**数据与任务：** 文本输入加指定MANO pose/shape，输出NeRF与可导出mesh。45个文本条件/3D模型、5400渲染视图、30个人评prompt、50参与者是不同单位；人评与定量prompt重合关系及完整逐题清单未在主文列出。该方法依赖已训练的SD1.5/ControlNet1.1与MANO先验，没有本轮新训练扩散基础模型的3D配对训练集；渲染相关性与上游先验数据覆盖应纳入评测。MANO模型、扩散权重和threestudio依赖分别按官方访问和许可处理。

**指标：** CLIP-L14衡量文字与渲染一致性，FID比较渲染与扩散生成参考分布，HPSv2为学得的人偏好代理；人工另评geometry、texture、text consistency，1–8高分优先。三组件消融报告CLIP-L14，并用侧视图展示形变。物理手形、关节/指骨正确性和跨视一致性需几何端点，图像分布分数与主观排名各有范围；多视图按45个模型分组。

**结果与消融：** 主表CLIP28.63/FID254.62/HPSv2 0.241，对CFD26.62/262.83/0.223。消融无三组件26.40，仅骨架26.67，骨架+初始化28.48，完整28.63；去骨架27.07，去初始化28.02。沿该嵌套路径，加初始化CLIP增1.81，再加CHS增0.15，侧面几何改善另见Fig9，不能将增量当彼此独立效应。50人/30prompt/8方法的Fig8中三项人评均最高，主文无精确均值/误差条。定量5400视图来自45模型；约300K顶点mesh支持rig后的动画示例。

**适用条件：** MANO与骨架使任务条件更强，文字可生成的手形受初始姿态和人体先验约束；多模态score动机用于解释初始化，未提供一般SDS全局收敛或所有视角无Janus的充分条件。FID参考是扩散生成图，反映与该参考分布的接近程度；真实扫描几何、遮挡指骨及可动画关节需另测。固定源码24000步/RGB warmup与正文10000步/轮廓初始化分别构成版本协议，CHS MSE单次加权可从源码核对，最终渲染收益仍取决于完整依赖与训练设置。mesh导出和rig均在NeRF优化之外。 式5在L_chs定义内含lambda，式7再次乘lambda；对照源码时需明确weighted-loss记号、L2范数与MSE的对应及reduction，才能把打印公式映射到实验配置。

**版本：** CVPR 2026开放会议版，11页；pp.8846–8856

**资源与许可:** 固定作者源码提供NeRF训练system、MANO轮廓修正、骨架guidance调用和配置；CHS MSE以单个退火系数加入损失。

## [2026-04] Image-Guided Geometric Stylization

Image-Guided Geometric Stylization of 3D Meshes

**元数据作者：** Choi, Changwoon；Lee, Hyunsoo；Jambon, Clément；Vinker, Yael；Kim, Young Min

**所读版署名：** Changwoon Choi；Hyunsoo Lee；Clément Jambon；Yael Vinker；Young Min Kim

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/changwoonchoi/GeoStyle)

**方法：** 用4–12张风格参考图做rank16 DreamBooth LoRA适配SDXL；以500个render–latent对拟合4×4仿射颜色映射，替代原VAE encoder的反传路径。逐面3×3 Jacobian经面积加权Poisson最小二乘恢复顶点。PartField分部后拟合OBB，以球形辅助mesh和每部件scale/rotation/translation优化粗结构，再约束辅助与目标的8角cage系数；权重按λ6(1−0.99t/N1)衰减，粗阶段末为初值1%，细阶段移除cage项。可选PCA反射配对，约束中点共面及配对连线沿法向。 cage系数差按每个part的顶点数归一再对part平均。式10最小化1−|normal与归一化pair方向的内积|，因此约束pair方向沿反射平面法线；该项与midpoint共面项共同作用。

**实验协议与预算：** 源mesh通常2K–20K顶点；4–12风格图训练rank16 LoRA，近似encoder拟合500图-latent对，逐资产进行粗/细两阶段优化。比较Paparazzi、Neural 3D Renderer、MeshUp、Text2Mesh、TextDeformer共5基线/6方法：后两者用同组图像CLIP替换文字embedding，MeshUp先Textual Inversion再DeepFloyd-IF。32参与者各对8样本、3标准排序后转高分优先得分；样本是形状/风格任务，不把受试者或视图当独立mesh。主文未列完整GPU、LoRA/粗细迭代预算、总耗时、源mesh/风格图访问与划分清单。

**数据与任务：** 输入为既定三角mesh和4–12张风格图，输出保持面连接关系的风格化mesh；2K–20K为每mesh顶点数，500为近似encoder拟合的图-latent对数，8为人评任务样本数，32为参与者数。参考风格、源形状及PartField语义部件来自不同处理阶段；主文没有公开完整训练/验证/测试与跨风格泄漏排除清单，素材授权按来源分别核对。原论文给出GeoStyle项目入口，定量复核以会议正文为准。

**指标：** 人评包括geometry alignment、content preservation与aesthetic style transfer；排名转换为降序分数，Fig6为6方法图形汇总。近似encoder、cage和symmetry消融为图示；文本+图像条件与局部选区编辑亦为定性。比较时补充选区外顶点位移、翻面/自交率及源拓扑保持，区分固定连接、有效曲面和风格感知。主文没有给三项汇总的精确表格数值、置信区间或误差条。

**结果与消融：** 32人/8任务比较中，Fig6的几何风格对齐与审美迁移由本方法得分最高；内容保持的部分基线更高，原形保持与大幅风格形变存在取舍。Fig4/8显示原SDXL encoder的结构变化较弱，近似encoder配合Jacobian可进行较大形变；去辅助cage出现失真，可选对称项改善所示对称目标。粗阶段末cage权重为初值1%，细阶段移除。Fig9联合图像/文字改变内容并迁移风格，Fig10在选定部件传梯度；没有从柱状图读取虚构精确均值。

**适用条件：** 固定三角连接允许大幅几何编辑；自交、翻面和非选区严格不动需要独立几何端点。选区Jacobian的梯度经过全局Poisson求解，可影响外部顶点，局部梯度mask与硬边界约束应分别解释。仿射颜色近似的像素/latent空间对齐、4×4拟合误差、8角cage坐标具体求解和PCA阈值在主文未完整定义；对称项按式10使连线沿法向，适用于目标保留反射对称的场景。跨骨干和基线适配会影响人评差距，LoRA提取风格及逐资产优化均需计入成本。

**版本：** CVPR 2026开放会议版，10页；pp.19972–19981

**资源与许可:** 作者项目链接的仓库含src、configs、scripts和安装/运行文档；PartField、diffusers与渲染依赖各自条件单列。

## [2026-06 · 会议月] HOG-Layout / Hierarchical Force Optimization

HOG-Layout: Hierarchical 3D Scene Generation, Optimization and Editing via Vision-Language Models

**元数据作者：** Jiang, Haiyan；Zhang, Deyu；Weng, Dongdong；Song, Weitao；Duh, Henry Been-Lirn

**所读版署名：** Haiyan Jiang；Deyu Zhang；Dongdong Weng；Weitao Song；Henry Been-Lirn Duh

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.pdf)

**方法：** Qwen3-Embedding-4B把规则块嵌入1024维FAISS库，检索top3规则给LLM规划对象/房型/尺度与功能group。VLM读带坐标网格的俯视图逐组放置，同组优化后供下一组；支撑面定义parent/level，先预测XY/yaw，再由parent和对象尺寸定Z。SBERT top60资产经CLIP和size重排。按同层水平/跨层垂直/旋转约束累积力，Euler更新pose；水平死锁加侧推、垂直死锁缩Z。净力残差小或到迭代上限停止；支持add/delete/move后的重新优化。 retrieval后用actual asset dimensions替换预测size，再优化support hierarchy。deadlock依据窗口内累计movement>D1且起终点净movement<D2检测；横向施垂直推力，纵向直接缩Z。需把该调整后dimensions与用户目标size共同保存。

**实验协议与预算：** SceneEval-100为100文本scene/10房型/3难度，统一GPT-4o和3D-FUTURE/Objaverse资产；LayoutVLM用本方法同一对象列表与text，检索条件共享。GPT-5评SP 0–100，LONG-CLIP-L评图文。编辑基于10scene/30指令，5简单scene对象<5、5复杂scene对象>7，每scene增删移。15人评价每方法10scene，7分量表，均值±离散度按原表报告；受试者与场景为不同重复单位。完整硬件/API/token、种子及端到端计时边界未给全。 rule/asset检索、VLM分组生成与Euler solver分阶段计时。SceneEval common GPT-4o用于generation，GPT-5是evaluator；human7-point量表保留其独立端点。Table4 fixed object-list retrieval experiment与Table1全generation分别列出。

**数据与任务：** SceneEval-100提供室内text描述与约束；3D-FUTURE和Objaverse提供检索3D资产，输出为对象ID/位置/yaw/尺度/支撑关系组成的新布局及渲染。100评测scene、30编辑prompt与15受试者各自计量。方法不训练新的布局生成网络，使用预训练LLM/VLM与规则/资产检索；规则库覆盖、资产族近重复与benchmark重叠需随检索语料固定。论文给出各原资源引用，完整规则库/资产子集、版本日和许可/访问条件需按原资源确认。

**指标：** CNT/ATR度量对象数量/属性，OOR/OAR度量对象间/建筑关系，均为百分比↑。COLob和COLsc分别为对象/场景碰撞百分比↓；SUP/NAV/ACC为支撑、导航、可达↑，OOB越界↓；SP与CLIPsim、生成秒数分别记录。Eq10净力/力矩先在各对象上求范数再求和，小残差可能含相反约束抵消；与每项约束满足率分开。支撑/碰撞代理和VLM语义评分与动力学/机器人闭环用不同验证端点。 Euler静态force/torque residual按各object先求和再取norm；对每个collision/boundary/support constraint独立报violation，可检验opposing force cancellation。edit completion latency按操作及对象密度分布记录。

**结果与消融：** HOG的OOR43.09%/OAR75.74%，LayoutVLM38.09%/61.99%；COLob5.28%/COLsc16.00%对29.44%/55.00%，时间70.44s对321.47s。ATR60.01%低于LayoutVLM61.79%，OOB2.45%高于Holodeck0.34%，NAV97.15%低于LayoutGPT99.52%。去HierOpt碰撞36.46%/65.00%，换GradOpt11.64%/28.00%且147.93s，体现优化器取舍。人评合理5.33±0.88/语义5.75±0.87；复杂add23.93±6.15s，简单18.39±1.38s，编辑延迟随操作/对象量变化。 Table4 CLIP/CLIP+SBERT/CLIP+SBERT+SIZE的CNT/ATR为75.34/63.05、76.30/61.13、77.86/64.21；与主表77.84/60.01保持表级范围。Move simple/complex15.64±1.55/16.35±3.58秒，Delete15.55±1.14/18.99±11.56秒；Add原值分列。

**适用条件：** 净力平衡与单项约束满足分开，碰撞场景16%保留为实际残余；父子支撑和AABB投影简化了形状接触/稳定性。垂直死锁缩Z可改变对象尺寸意图，应同时评几何保真/约束完成。固定对象列表给LayoutVLM影响检索与布局归因，ATR与导航/越界存在指标取舍。编辑仅10scene、15人主观评价需报告场景/人重复与误差含义；70.44s生成和23.93s复杂add不能换成帧率保证。需拆API、检索、渲染和优化成本，跨资产/房型/新规则测试泛化。

**版本：** CVPR 2026正式正文，11页；首稿及观察arXiv 2604.10772v1日期2026-04-12；所读正式版发布日与精确出版日未知，CVPR记录月份2026-06；metadata与首面自然署名分记。

## [2026-06 · 会议月] FreeScale / Certainty-Aware View Graph

FreeScale: Scaling 3D Scenes via Certainty-Aware Free-View Generation

**元数据作者：** Jiang, Chenhan；Chen, Yu；Zhang, Qingwen；Song, Jifei；Xu, Songcen；Yeung, Dit-Yan；Deng, Jiankang

**所读版署名：** Jiang, Chenhan；Chen, Yu；Zhang, Qingwen；Song, Jifei；Xu, Songcen；Yeung, Dit-Yan；Deng, Jiankang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/mvp-ai-lab/FreeScale)

**方法：** 从真实多视图重建GS，在128³相对voxel中累积opacity/(Gaussian体积+ε)作certainty。10轨迹模式和anchor/jitter给>2000候选camera，用投影视锥内certainty加权min/max WIoU建viewgraph/去冗余；BRISQUE/black/depth过滤和向anchor插值纠正pose，DIFIX3D单步修图并由graph选参考。graph课程先高overlap后低overlap训练LVSM，或选互补视图为同场景GS提供质量衰减伪监督。核心任务是既有场景的view数据扩增与重建增强。

**实验协议与预算：** LVSM用4输入/2target，DL3DV训练1,900 scene、官方110 test，过滤图像/COLMAP不匹配/损坏；OOD Mip-NeRF360+Tanks16 scene。小motion最大frame距≤20，大motion最小frame距≥20，帧距与物理基线分开。逐scene重建按轨迹前70% DL3DV、前80% Tanks训练，Nerfbusters沿官方protocol；虚拟pose生成不使用test camera分布。Table5 feed-forward消融只训练8K iter，与主表run分开。稀疏初始化用5% train，10/20/40/50%总体数据密度是另一消融。 同一view graph承担不同选择目标：reference selection取高重叠以相容地修图，新增pseudo-target取低重叠以补充覆盖，feed-forward batch按overlap课程调难度。所读WIoU实现对非负weighted masks求min交集与sum减交集的union，并在分母加1e-6。

**数据与任务：** 输入为带pose的真实scene image sequence和重建GS，输出free-view image/pose对，供原scene/NVS模型训练。DL3DV、Mip-NeRF360、Tanks&Temples、Nerfbusters数据来源/版本和许可分别适用；scene、实拍view、生成view与训练batch分开。作者定义将离散采集Sk扩成同scene Fk，缺完整合成view数量/每scene分布、资产/区域近重复和预训练重叠说明。保持官方test场景及时间拆分，避免图/参考检索读到test images/poses，质量过滤选择偏差单列。

**指标：** PSNR/SSIM↑、LPIPS↓度量目标view渲染，Time以分钟记录逐scene重建；未提供独立mesh/深度GT误差。certainty是opacity/volume启发式分数，WIoU投影mask不自动代表遮挡真值或校准概率。不同数据组、小/大frame motion、zero-shot模型与逐scene训练保留独立协议；表5随机FV的PSNR小升与LPIPS变差并列。报告图生成/过滤/DIFIX/训练全链预算与实际新增view单位。 在固定real训练views、pseudo-view数量和DIFIX reference预算下，分别比较图选择的重叠分布、quality-filter保留率与后续PSNR/LPIPS。frustum mask刻画投影域，真实遮挡可见性与certainty校准另设GT几何或held-out观测检验。

**结果与消融：** 大motion DL3DV LVSM PSNR18.75→21.45、LPIPS0.352→0.247；OOD Mip13.88→17.27/Tanks13.89→14.67。逐scene DL3DV PSNR19.18→19.57、SSIM0.714→0.723、LPIPS0.233→0.219，时间35.19→37.22min；DIFIX variant LPIPS0.211更低但PSNR19.12。表5 8K训练LVSM baseline17.75→随机FV18.68→graph19.11，不能替主表21.45；逐scene随机FV PSNR19.20但LPIPS0.240差于0.233，graph0.219。

**适用条件：** 重建geometry和DIFIX生成伪标签可传播错误，选择高certainty/过滤低质视图会改变训练覆盖；视锥overlap与真正可见表面需分开。新camera数据不等新三维对象/世界内容；PSNR收益解释为同scene NVS/重建改进。frame距20可对应不同速度/视差，官方zero-shot与时间外推train/test不可混合。逐scene耗时增加及参考修复预算应与额外view数量匹配，概率校准、GT几何和鲁棒外推另测。

**版本：** CVPR 2026正式正文，11页

**资源与许可:** 作者源码包含viewgraph WIoU、candidate camera/质量筛选、Gaussian field/trainer与camera接口；上游DIFIX3D、LVSM、输入重建数据与完整训练配置独立管理。

## [2026-04 · 首次预印本] ArtiCAD

ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation

**元数据作者：** Shui, Yuan；Guan, Yandong；Zhang, Zhanwei；Hu, Juncheng；Zhang, Jing；Xu, Dong；Yu, Qian

**所读版署名：** Yuan Shui；Yandong Guan；Zhanwei Zhang；Juncheng Hu；Jing Zhang；Dong Xu；Qian Yu

[Paper](https://arxiv.org/abs/2604.10992) · [PDF](https://arxiv.org/pdf/2604.10992v2)

**方法：** ArtiCAD由Design先指定connector局部frame、语义和关节树，Generation分别生成带connector的FreeCAD部件，再以确定性solver对齐装配。connector在局部几何生成时细调实际位置，重复/镜像部件经刚体变换派生。Review从多视图和运动关键帧评判，CODE/DESIGN路由只回滚受影响部件或上游计划。FAISS Good/Issue经验供Design正反检索，Generation只取Good案例，API文档另库；经验更新发生在任务间，模型权重保持固定。

**实验协议与预算：** 默认Gemini3Flash，120任务由90开放设计和30 Fusion装配组成，后者2–6部件；开放90含50可动/40静态，输入text/image/both比例30/30/40。单VLM基线也允许最多5修复重试。3个judge按1–5给几何/细节/运动分，静态Motion默认5但不纳入其average。Success仅指全部部件存在且有效编译。CADPrompt200用同Gemini3Pro、Refine-2，1000点ICP后unitcube；ACD354按bbox对角线归一后ICP，协议与native尺寸保持分开。 评测复用经验库时固定初始Good/Issue集合、任务顺序及每次写入后的检索snapshot；对称derived parts沿相同刚体变换同步几何和connector。记忆增量、geometry生成和deterministic assembly分别计成本，匹配相同backbone与5次repair上限。

**数据与任务：** ArtiCAD-Bench120的开放设计无唯一GT几何，Fusion30有装配/逐部件参考图；CADPrompt200测单部件文本生成，ACD354测单图可动容器，三者任务和计数单位分开。动态Good/Issue库会把先前任务信息带入后续任务，需固定任务顺序、初始库和检索快照并检查测试泄漏。数据来源、Fusion/原数据许可、VLM访问和FreeCAD版本分别核，论文project提供资源入口，当前未核作者源码。多视图/关键帧是judge观察数，不作独立物体样本量。

**指标：** Geometry/Detail/Motion是judge Likert分，compile Success与几何/运动正确性分开。3-rater mean ICC(2,3)>0.81与Krippendorff alpha0.58–0.64描述judge一致性，不作工程真值。CADPrompt失败PCD/HD记sqrt(3)、IoGT0，IoGT是bbox overlap而非完整solid IoU；ICP/unitcube移除姿态/绝对尺度差。ACD resting CD/IoU和movable type/F1分开，joint类型正确也不保证轴线/连续路径正确。静态Motion默认值和是否参与均值保留，重试成本另记。 树结构的名义自由度按Fixed0、Revolute/Slider1、Cylindrical2、Ball3逐关节求和；限位、几何一致性与碰撞通过附加检查评价。connector条件独立式作为生成分解假设，分别记录局部frame配准成本、受影响part重试和全assembly的实际查询预算。

**结果与消融：** 120任务Flash full/同模型single几何3.41/3.06、Detail2.92/2.58、Motion3.82/3.53、Success100/99.2%。去经验平均迭代3.1→4.4但Detail2.94略高full2.92，收益并非各端点单调。去rollback Success95.0%也同时去视觉验证，属于组合消融。CADPrompt meanPCD0.034对single0.044，IoGT0.897对0.873；ACD restingCD0.030对PAct0.036、movableF1 0.841对0.450。跨方法模型/表示和对齐条件保留，有限编译率不直接当真实装配成功。

**适用条件：** 关节树限制排除闭链，树拓扑与frame/尺寸一致、连续无碰撞、静力稳定及真实载荷各需检查，不能由无环直接推理全部约束可满足。文中connector使重试从指数转线性的说明依赖条件独立和重试分布假设，未据此采用通用复杂度保证。motion主要看有限关键帧，judge一致性不替代力学验证。去rollback同时去VLM验证、经验库随任务更新、不同backbone和归一化会影响归因；保留120有限测试与全部编译成功的实际口径。

**版本：** arXiv 2604.10992v2，19页，2026-04-14。

## [2026-04] LaviGen / Dual-Guidance Self-Rollout

Repurposing 3D Generative Model for Autoregressive Layout Generation

**元数据作者：** Feng, Haoran；Niu, Yifan；Huang, Zehuan；Sun, Yang-Tian；Guo, Chunchao；Peng, Yuxin；Sheng, Lu

**所读正式版署名：** Haoran Feng；Yifan Niu；Zehuan Huang；Yang-Tian Sun；Chunchao Guo；Yuxin Peng；Lu Sheng

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/fenghora/LaviGen)

**方法：** LaviGen复用TRELLIS结构VAE，论文3B DiT从头训练、冻结Qwen2.5-VL-7B。当前scene/object/noise latent联合处理，4D RoPE identity位给scene/noise为0、object为1。学生在自身累积scene上rollout，论文以终局holistic和逐物step-wise教师共同监督。相邻scene占据差定位新增区，再ICP拟合给定家具mesh的旋转/尺度/平移。 论文式7/8分别对最终累积场景和每一步对象上下文做distribution matching，式9等权相加；式10打印teacher score与learned critic score之差，再链式传到student输出。

**实验协议与预算：** 约500K ObjXL/ABO/3D-FUTURE/HSSD资产作base20epoch，约15K3D-FRONT/InternScenes scene作teacher20K步、distill5K步；顺序可由语义编码或用户指定。LayoutVLM同benchmark的8–10对象布局，CF/IB/Pos/Rot/PSA均0–100；43评者各10题，共430回答。主文未列完整测试scene数、硬件及ICP计时边界。

**数据与任务：** 训练资产、约15K场景、测试布局、8–10对象/布局、43评者/430回答分别计。保存源资产许可、scene家族与训练测试重叠、给定家具及初始scene、摆放顺序。输出占据用于布局和资产配准，家具几何来自条件资产。

**指标：** CF碰撞自由、IB边界内、Pos/Rot文本位置/旋转一致、PSA物理语义复合分数；无GT时GPT-4o结合顶视/侧视评分，人评偏好另列。逐布局/对象分母及碰撞阈值随协议保留，秒包括哪些生成/配准步骤需明确。

**结果与消融：** full CF97.3/IB98.6/PSA78.8、24.3秒，对LayoutVLM81.8/94.9/58.8、75.5秒；Pos76.9低于LayoutGPT80.8，Rot77.1低于78.0。仅identity-aware CF89.1/144.1秒，加入holistic行79.5/24.5，再加step-wise为97.3/24.3。人评物理/语义/总体52.1/33.5/55.6%，43人430回答。

**适用条件：** 累积占据和给定mesh配准分别评，不把布局当全新纹理资产生成。训练额外教师/critic、采样与ICP纳入预算。论文Eq10为近似score更新，训练版本、启用分支和checkpoint对应关系决定实现所代表的配置；误差累积/物理可行性用实测端点评价。 比较双教师消融时同时指定启用的scene/object损失、score参数化、student输出梯度路径和对应checkpoint；末态布局指标与训练梯度检查分开。

**版本：** CVPR 2026正式正文，13页

**资源与许可：** 作者实现含layout Transformer、推断pipeline、逐对象训练/蒸馏及Apache-2.0 LICENSE；结构VAE、配准和训练资产使用各自资源入口。

**固定版本协议：** [源码与组件](#lavigen固定源码许可与组件入口) · [训练与导出](#lavigen训练分组与导出版本)

## [2026-12 · 会议月] Dream-Cubed

Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes

**元数据作者：** Merino, Tim；Earle, Sam；Iwai, Ryunosuke；Togelius, Julian；Cetin, Edoardo

**所读版署名：** Tim Merino；Sam Earle；Ryunosuke Iwai；Julian Togelius；Edoardo Cetin

[Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1) · [Code](https://github.com/SakanaAI/DreamCubed)

**方法：** Dream-Cubed直接生成32³ Minecraft类别block ID。共用约280M参数、25层/宽768/8 head DiT，以AdaLN注入biome及时间；比较MD4 masked类别扩散和固定16维block名称embedding上的v-prediction DDPM。MD4每步仅更新mask位置，未mask块保持，支持用户block硬条件；论文通过逐窗生成并固定重叠block扩展世界。原生block同时表示几何、外观和游戏功能，省去学习式几何codec接口。

**实验协议与预算：** 每biome生成100样本，15类合1500渲染图；以validation参考计算FID，并减去100 held-out chunks的真实参考FID。MD4/DDPM在patch2同骨干比较，MD4另有patch4。附录训练batch512/4 H100，patch2为20 epochs、patch4为160以配平patch-token数量；CFG丢条件0.2、采样scale4.0。训练文字报告约192 GPU-hours覆盖全部模型，逐模型分配未列。19名校内Minecraft熟悉者做2AFC、可转动视图；同一人的重复trial保留聚类关系，512模型对模型trial用于FID一致性。 patch2/4分别为4096/512个patch token；20/160 epochs配平token暴露量时，patch4重复看chunk的次数为8倍，attention/MLP成本与实际GPU时间仍各自记录。2AFC每侧展示同一来源4个chunk，trial是来源集合比较；相同biome、参与者和重复抽样的依赖保留。

**数据与任务：** Minecraft1.12.2的32³ chunk为资产单位，core词表117 block，另6个人作地图加入358762 chunks、扩为177 block。p3 overview报告core1667781 chunks；Table1的15行合计1846052，其中Village178271，除去该行合1667781。Natural小节1521781加Cave146000也等于overview；这些来源口径分别列示，唯一去重core总数及集合重叠未建立。人作地图经作者允许采集，数据与游戏素材/代码许可分开；官方仓库链接原始数据入口。

**指标：** 调整后per-biome FID为生成FID减真实参考FID，测渲染外观分布；block频率/词表覆盖、内部空心、地下结构、通行及操作任务另测。2AFC报告胜率、trial数与参与者数，不将trial等同独立参与者。FID与人评的关联以同一生成样本和biome差值分层；CFG典型模式偏好与真实性分别解释。训练预算、chunk采样和世界扩展H100耗时分别列示。 逐biome的真实参考FID在同一比较中固定后，减去它保持该biome的模型排序；跨biome平均还需固定类别集合和权重。固定源码的calc_fid先取两目录FID，再对成功返回的biome求算术均值，缺少参考目录时跳过该类；所读路径未执行真实参考FID相减。结果同时记录raw/adjusted口径、实际类别覆盖和缓存参考统计，避免将运行输出直接对照Figure2。词表覆盖和JS统计排除air，地下结构、通行与用户条件正确率各用独立端点。

**结果与消融：** 正文MD4 patch2/DDPM patch2平均FID为59.26/59.29，Table5、8、9沿用这组未减参考值；Figure2的调整后均值为13.36/13.38，MD4 patch4为14.28。正文patch4平均FID60.64、Village patch2/4为61.65/78.27，分别保留原指标口径。MD4 patch2相对DDPM patch2人评胜49.4%（158 trials），相对真实chunk胜67.1%（173 trials），评价同时要求biome符合性。512模型对模型trial中低FID组获选54.3%；FID差至少15时为66.1%（109 trials）。Table8/9的MD4在1000/100/10步平均FID59.26/79.55/174.53，DDPM为59.29/55.15/65.79；采样步数改变两族模型的比较。Table10/11非air词表覆盖MD4/DDPM patch2为.503/.304，block名称分布JS为.011/.022。5×5世界每例H100推理超过1小时，4×4及用户block例图提供有限尺度扩展示范。

**适用条件：** 渲染FID覆盖外观而内部/地下/可达性需真实block级测量；CFG会加强biome原型，19名熟悉用户的重复偏好试验支持有限人群判断。core概述与逐biome表的计数口径需保留原始来源，不据此反推唯一无重叠总量。滑窗重叠一致性与长期可玩规划是独立端点；用户条件另含air以防图案被埋。旧版游戏及词表压缩限制内容表达，地图/渲染/全部训练环境与代码组件各有资源要求。 15类基础模型与Table5人作增强后的21类均值覆盖不同类别集合；59.26与87.69的整体差不能单独归因为加入人作数据，先在共同15类逐项比较。固定MD4选段只更新mask位置，能解释已给定token保持；空mask训练回退、末步强制揭示与采样回退还需按实际调用配置复核。

**版本：** arXiv2604.22847v1，2026-04-22；NeurIPS 2026已录用，正式论文集日期未知。

**资源与许可:** 固定commit含MD4/DDPM/DiT、图像FID、voxel特征FID及block统计，根代码Apache2.0；图像和voxel特征指标分别配置。地图、渲染、模型及完整采集/训练环境各按其条件配置。

## [2026-07 · 会议月] CADFit / Residual Program Fitting

CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization

**元数据作者：** Ghadi Nehme；Eamon Whalen；Faez Ahmed

**所读版署名：** Ghadi Nehme；Eamon Whalen；Faez Ahmed

[Paper](https://proceedings.mlr.press/v306/nehme26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/nehme26a/nehme26a.pdf) · [Code](https://github.com/ghadinehme/CADFit)

**方法：** CADFit恢复给定mesh的可执行CadQuery程序：从平面簇/轴向切片形成草图，拟合line/arc/circle，DINO加3层MLP估计草图兼容性。对extrude/revolve参数作有界扫描，以单侧CD约束候选，再按体积IoU贪心添加和反向剪枝。欠拟合残差UNION、过拟合残差CUT，结合fillet/chamfer细化；CAD内核拒绝执行失败操作。学习先验负责筛选候选，几何优化负责恢复目标程序。 外层分别拟合under-residual与over-residual，再以UNION/CUT接回已有程序；内层bounded sweep用单侧surface CD保留几何相容候选，IoU greedy与backward pruning控制集合。两层预算、kernel有效性与输入mesh质量共同决定恢复成本。

**实验协议与预算：** mesh-to-CAD使用DeepCAD复杂test 300、Fusion360 Gallery 300、ABC每档300对象，STEP face窗口1–15/16–150/151–1500。image-to-CAD每ABC档150对象、每对象1张isometric图，先Hunyuan3D再水密处理/Taubin平滑/简化。CD/IoU前作刚体及全局尺度对齐，GT归一化[-1,1]³。无先验消融随机100 loops；方法段按兼容概率独立抽样，表4讨论用ranked subset，两种选择语义需分别指定。内核调用、候选预算和上游图生费用分别计量。 以同一输入mesh对照paper的probability inclusion、Table4 ranked subset与所读commit的optional threshold filter。release默认filter关闭、beam refinement开启，beam width12/depth8；记录这些profile后再比较903.7/311.8s及候选预算。

**数据与任务：** DeepCAD官方test中按STEP face挑选复杂300形状；Fusion360 Gallery 300形状尽量均匀覆盖face复杂度；ABC各Easy/Medium/Hard 300对象，图像输入另各150对象。对象、STEP解析face与输出三角face分别计量。上游图生mesh与原始CAD目标是不同几何参照。先验从优化程序使用的草图生成正负标签，精确训练/测试重叠控制需按原始数据说明核对。项目链接提供实现入口；数据访问许可按DeepCAD/Fusion360/ABC各原始发布执行。

**指标：** 对齐后对称CD、体积IoU及无效程序比例IR分别衡量表面误差、实体匹配和执行有效性；程序长度与运行秒数另列。对齐移除了绝对pose/scale误差，IoU匹配不能识别唯一设计历史。表3在复杂DeepCAD的300对象上比较IoU与有效程序长度，mesh输入和image输入使用不同测试样本数；候选选择、搜索与上下游成本保持显式。

**结果与消融：** ABC Hard mesh-to-CAD IoU 0.662对Cadrille 0.438、CD 0.032对0.040，IR 0.000对0.013。image-to-CAD Hard IoU 0.380对CAD-Recode 0.237、CD 0.041对0.074。先验使Hard时间903.7→311.8s、IoU变化+0.2285，Easy时间303.0→213.3s、IoU变化-0.0033。复杂DeepCAD表3中同时赢IoU和长度69.8%，只赢IoU 25.3%，只赢长度3.9%，均未赢1.1%；这些汇总按表中四舍五入百分比保留。

**适用条件：** 输入目标几何决定优化目标与残差，支持可编辑程序恢复及逆向建模；图像任务的形状先验来自上游生成器。有限操作集、草图可提取性和水密布尔条件限制恢复范围，设计意图、全局最短程序及制造约束需独立检验。论文概率筛选、表格ranked描述与具体release筛选/搜索配置应分别记录；运行时需固定候选量、先验开关与搜索策略。对齐分数与上游生成时延分别报告。

**版本：** ICML 2026 PMLR306正式PDF，25页；论文集2026-09-29出版，所读PDF独立发行日未知。首次2026-05-02沿既有arXiv记录。

**资源与许可:** 固定commit选定草图提取、primitive拟合、搜索、CadQuery及pipeline组件，CC-BY-NC-4.0。先验筛选接口可选，默认关闭；搜索另有默认启用的beam refinement。依赖、先验实现/权重与运行环境分别配置，比较时固定release profile。

## [2026-05] PhysForge / KineVoxel Injection

PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World

**元数据作者：** Yunhan Yang；Chunshi Wang；Junliang Ye；Yang Li；Zanxin Chen；Zehuan Huang；Yao Mu；Zhuo Chen；Chunchao Guo；Xihui Liu

**所读版署名：** Yunhan Yang；Chunshi Wang；Junliang Ye；Yang Li；Zanxin Chen；Zehuan Huang；Yao Mu；Zhuo Chen；Chunchao Guo；Xihui Liu

[Paper](https://proceedings.mlr.press/v306/yang26cf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26cf/yang26cf.pdf)

**方法：** Qwen2.5VL结合图像/可选mask和TRELLIS初始voxel-PartField特征规划bbox、父子/关节型与物性；独立MLP将8维轴/原点/限位作为KineVoxel，与几何CFM联合去噪，kinematic loss权重10。 PartField后的位置感知3D卷积输出512维embedding；KineVoxel在下采样后沿sequence拼到geometry latent，再进入middle transformer。66个新增词元由64坐标词元和2个box分隔词元组成，每bbox使用6个坐标词元。

**实验协议与预算：** PhysDB150K Objaverse对象的人机注释不含精确全量轴；连续关节训练另用PartNet/Infinite-Mobility。评PartObjTiny200、PhysXNet1000、PhysDB1000、关节340；mask与GT部件数条件分列。

**数据与任务：** PhysDB含150000个有部件结构的Objaverse对象、七个大类，属性与joint type由模型标注并经人工筛正；PartNet-Mobility/Infinite-Mobility提供数值关节监督。不同评测任务分别200/1000/1000/340对象或cases；训练评测完整资产重叠控制、split身份及访问/许可在所读设置中未明确，数据来源与标注单位分别保留。

**指标：** 几何在[-0.5,0.5]归一后计CD/F1，结构计bbox/voxel IoU；属性沿用论文MAE编码与文本CLIP相似度，joint-axis/pivot按共同五类和全类别分开。绝对尺度MAE在PhysXNet单位cm、PhysDB单位m；分类物性MAE需结合其编码解释。

**结果与消融：** PhysXNet表值CD9.21 vs9.81，绝对尺度MAE11.04 vs25.83cm；PhysDB尺度MAE0.37 vs1.08m。340关节对象全类axis/pivot0.164/0.096 vs ArticulateAnything0.694/0.197；无mask bboxIoU36.32低于有mask42.95%。 全类别joint-axis/pivot的完整0.164/0.096，对去joint-type embedding为0.292/0.141、去独立kinematic encoder为0.204/0.120；共同5类的完整0.101/0.071另列。

**适用条件：** 150K为物性/关节型注释对象数，精确连续轴另由Mobility数据监督。VLM物性及功能文本CLIP不量测实物动力学。Material/Affordance MAE依赖属性编码；几何归一化分数与绝对尺度误差分别解释。mask、GT部件数及预生成voxel改变输入条件。下游图例展示仿真导入，未给系统任务成功率或碰撞率。

**版本：** ICML 2026正式正文，10页

## [2026-06 · 会议月] GaussianZoom / Geometry+Semantic LoD

GaussianZoom: Progressive Zoom-in Generative 3D Gaussian Splatting with Geometric and Semantic Guidance

**会议元数据作者：** Shi, Jiale；Hu, Jiarui；Yang, Zesong；Luan, Kaixuan；Bao, Hujun；Cui, Zhaopeng

**所读版本作者：** Shi, Jiale；Hu, Jiarui；Yang, Zesong；Luan, Kaixuan；Bao, Hujun；Cui, Zhaoepng

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.pdf)

**方法：** 从有pose的LR图像用RaDe-GS建立初始几何/深度，用深度重投影替换DLoRAL光流feature warp；粗视图+放大视图送VLM推断材料/纹理prompt，条件化多视SR。每级新建细高斯并冻结旧层，ψ=d/f记录创建尺度，Eq9以max(0,1−|log_s(ψ′/ψ)|)调opacity。HR生成监督、bicubic降回LR的观测约束和几何正则共同训练；持久3D高斯承载生成细节，分层切换与源场景几何真实性分别量测。

**实验协议与预算：** Mip-NeRF360原图约3000×4000，LR1/8→HR1/2；Tanks&Temples1/4→1，均4倍。每8帧留1测试，其余训练；64倍ROI取相机frustum交集，测试focal1→64轨迹。初始RaDe-GS30K iter，DLoRAL为SR骨干，Chain-of-Zoom微调的Qwen-VL-2.5-3B-Instruct生成prompt；每级s=4，loss权重HR0.6/LR0.4/geo0.05，单RTX4090。SuperGaussian对照以BasicVSR替换原VideoGigaGAN，需固定该替代配置；SRGS/Sequence Matters依各实现生成SR图再训练GS。完整耗时/显存/各级迭代与VLM调用预算未列全。

**数据与任务：** Mip-NeRF360与Tanks&Temples提供真实多视图/相机及可降采样参考图；输入和监督的分辨率、视点留出分别固定。帧间相关性与同场景重复分开于独立scene，正文没有完整scene数/各级ROI图像数。4倍HR有参考；16/32/64倍生成细节无对应真值，样本域限于相机视锥交集。原数据的许可、访问和版本条件分别适用，论文及[作者项目](https://zju3dv.github.io/GaussianZoom/)为方法入口；分层高斯与预训练SR/VLM的版本、许可各自管理。

**指标：** 4倍报告PSNR/SSIM↑、LPIPS/FID↓，FID比较渲染与GT图特征分布。16/32/64倍使用CLIPIQA/MUSIQ↑、NIQE↓，只评价无参考感知质量；与真实高频几何/材质恢复分别验证。SR序列FVD↓用于时序/跨视分布一致性代理，不能直接替代几何对应/遮挡错误测量。LoD核验时固定ψ=d/f与s=4、创建/渲染camera及各层opacity组合；Eq9对ψ′/ψ的对数距离对称衰减，单primitive权重在1达峰，4与1/4为0。

**结果与消融：** 4倍Mip PSNR27.16/SSIM0.781/LPIPS0.261/FID19.38，对Sequence Matters26.95/0.771/0.276/26.64；Tanks23.40/0.812/0.265/14.91对23.39/0.806/0.270/15.92。64倍CLIPIQA0.436/MUSIQ42.21/NIQE5.53，对SRGS0.346/17.27/15.54。FVD完整Mip107.99/Tanks79.98，去depth warp为168.36/180.45。VLM和LoD消融以图展示语义/跨尺度变化；高倍无GT，1024倍仍有语义弱纹理。

**适用边界：** 低清几何误差会传给warp和生成监督；深度一致性、感知锐度与真实性分别评价。高倍细节受VLM/生成器先验驱动，外推区域由视锥交集限定。LoD比较固定创建/渲染camera和各层opacity组合：在距离d保持不变、渲染焦距变为创建时2倍的条件算例中，ψ′/ψ=1/2；s=4时Eq9给该primitive的权重为1/2。这个对称窗口的单primitive权重、正文尺度方向描述与实际跨层优先级分别对应，再检查相机轨迹、深度边界和遮挡。全链报告新层高斯数、旧层冻结、SR/VLM与各级重建成本，并保留SuperGaussian替代骨干的具体配置。

**版本：** CVPR 2026正式正文，10页


## [2026-05] SphericalDreamer / Panorama Fusion

SphericalDreamer: Generating Navigable Immersive 3D Worlds with Panorama Fusion

**元数据作者：** Antoine Schnepf；Karim Kassab；Flavian Vasile；Andrew I. Comport

**所读版署名：** Antoine Schnepf；Karim Kassab；Flavian Vasile；Andrew Comport

[Paper](https://proceedings.mlr.press/v306/schnepf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/schnepf26a/schnepf26a.pdf) · [Code](https://github.com/AntoineSchnepf/SphericalDreamer)

**方法：** 文本生成多全景，SAM/depth边界选前景并补背景；球状点云开口变形形成胶囊连接区域，以FluxFill补RGB、kNN图Dirichlet调和深度对齐，再只提升新区域并组装。 在合成区域反投影点及窄边界点上构造按距离倒数加权的k-NN图，以位移差平方和最小化并固定边界位移；解的是平滑位移场。有效Dr区域直接保留原深度，只有补洞区域lift新点。

**实验协议与预算：** 主评N3全景，场景尺度对齐后每场景20旋转/20平移/20组合相机，以透视相机量化；户外自然场景为主。A100的Table10报告总39m19s，包含视频渲染2m36s，调和融合14m41s。

**数据与任务：** 主文各方法使用同组text prompts，需image的基线接收相同prompt生成的Flux图；附录表4列6条命名prompt，重复seed/每表生成world计数未明确。每scene的20旋转/20平移/20组合camera共60为重复视图；N=3–7为构造panorama数。独立Replica2K表评估深度估计模块，不能把其数据集名称当本轮实测样本数；完整生成世界无配对3D真值。数据/模型/输入图/代码的访问与许可分别核。

**指标：** BRISQUE↓、非背景像素Coverage↑、长路径渲染、总时长 深度补洞另计边界两侧绝对差的Depth Transition Score与补洞内窄带GT误差MAE；Replica2K计AbsRel/RMSE/SI-RMSE及delta阈值。局部边界平滑、模块深度精度与整世界几何/可走性分别评估。

**结果与消融：** 组合轨迹Coverage0.999 vs WonderJourney0.404/LayerPano3D0.594；BRISQUE41.73 vs61.68/76.74。无HB用插值时Coverage0.9835/BRISQUE45.4247，完整HB+LDP为0.9993/43.4709（独立消融表）。 补洞表8的HB transition/窄带MAE为0.00328/0.00079，对interpolation0.00389/0.03067；Replica2K模块表9的AbsRel/RMSE/SI-RMSE为0.1605/0.6008/0.2039。独立协议与主世界BRISQUE表分别解释。

**适用条件：** Coverage表示投影非背景像素，不测地面可走性、碰撞或真实几何。背景使用逐行最大深度，平面建筑/室内易曲面失真；调和位移能对齐边界但不保证全局刚性或无自交。Table10总预算含渲染，不能当纯生成或纯渲染速度。

**版本：** ICML 2026正式正文，30页

**资源与许可:** 作者项目链接的实现含pipeline、src、configs、harmonic_blending及分阶段生成/渲染入口；360MonoDepth、rasterizer、simple-knn与FLUX等依赖/模型分别配置并遵循各自许可。

## [2026-06 · 会议月] ViLearn / Visibility Learning

ViLearn: Accelerating Training Convergence of Image-to-3D Generation via Visibility Learning

**元数据作者：** Chen, Rui；Zhang, Jianfeng；Lin, Jing；Yi, Xuanyu；Liang, Yixun；Luo, Guan；Li, Xiu；Li, Zeming；Tan, Ping

**所读版署名：** Rui Chen；Jianfeng Zhang；Jing Lin；Xuanyu Yi；Yixun Liang；Guan Luo；Xiu Li；Zeming Li；Ping Tan

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.pdf)

**方法：** 按条件相机从GT表面渲染可见点，利用预训练VecSet decoder的点query/shape-token key attention，对每点取argmax再去重为VST，其余IST。VAPE仅改变MM-DiT的Q/K编码：VA-RoPE让图像token和VST用类别位置m=0，IST用n=50；VA-LPE分别加共享可学习ev/ei，values不加该编码。推断无GT可见性，按训练统计将前1/3 token设visible、后2/3 invisible；2048例为1–683/684–2048。这是分组先验而非推断时显式可见检测；同类共同旋转保留dot product，异类旋转的作用需结合实际Q/K测量。 同组Q/K旋转的dot product由正交性保持；跨组为q Rm Rnᵀ kᵀ，任意给定向量可增加或减小。实测约减半属于特定m=0/n=50及模型分布下的attention行为，应按head、layer、visibility pair同时记录logits与softmax mass。

**实验协议与预算：** AdamW lr0.0001、32 A800、BF16。0.39B消融用270K样本约8天，1.1B规模用1.1M样本约17天，同规模baseline保持训练条件。消融token进度为256(0–20K步)→1024(20K–40K)→2048(40K–110K)；大模型80K–110K再到4096。评测1,100输入图=Hi3DEval510+AI590；可见分组在数据准备中预先计算，训练与预处理/大模型上游成本分计。全局batch、完整数据划分/种子与总活跃GPU小时未列全；比较到达特定指标的训练步数。 25K时处于1024-token阶段，110K时为2048-token阶段；在scaling末段进一步用4096。110/25=4.4是不同progressive阶段到同一指标阈值的step比。报告每段实际batch、平均step time、VG预处理和已消费samples/tokens后，可再求wall-clock或训练FLOPs成本比。

**数据与任务：** 270K/1.1M是训练数据样本规模，0.39B/1.1B是模型参数量，256/1024/2048/4096是形状latent token数；visible-point query数与shape token数分开。1,100评测图包含510 Hi3DEval多物体组合与590 AI角色/动物图，不保证等量独立资产或完全无训练族重叠。GT可见表面与固定相机只在训练预处理使用，推断1/3比例来自训练统计。完整资产版本、实例/族/类别划分、上游预训练暴露和各源许可/访问条件需分别核验。

**指标：** Floaters统计3D mesh不连通组件，表中聚合计数不是成功率百分比；小组件阈值/清理规则需固定。IS-AS用MoGe-2估计输入法线，与mesh从512 canonical viewpoints渲染的normal图作DINOv2 cosine并取最大；它允许最佳旋转对齐，应另报输入相机固定视角结果。GP/GD由人类/GPT-4o评分训练的模型对360°render评几何合理性/细节，不能代替隐藏表面GT。收敛加速以同指标门槛的训练步数计，不混入每步成本、推断时延或完整预处理成本。 IS-AS为512个canonical views中的最大相似度，固定input-camera score与best-view score可分开报告，并统计winning view偏离真实camera的角度。Floaters需固定mesh清理/小组件阈值，再与原始component计数、hidden-region geometry和GP/GD评价对应。

**结果与消融：** 0.39B小模型VA-RoPE约25K步达到baseline110K步的Floater/IS-AS水平，步数比4.4×；VA-LPE早期较慢但最终可比，普通RoPE无可见先验更差。1.1B表1 IS-AS0.702/Floater31.5/GP5.988/GD2.688，对baseline0.656/74.8/5.826/2.623，Hunyuan3D2.0为0.699/32.7/5.949/2.668。大模型Floater指标到达步数加速4.4×，IS-AS为2.4×，各指标门槛分开。训练同为32 GPU、8天/17天按模型规模；这些比较不直接给推断速度或所有系统成本倍率。 由Table1显示值计算，Floaters从74.8到31.5为相对减少57.89%；IS-AS从.656到.702为绝对+.046、相对+7.01%。这些final-step差值与4.4×/2.4×到阈值的step比例分开；原文57.8%和7%为作者汇总展示。

**适用条件：** 训练visibility由GT几何和相机提供，而推断固定比例不保证每个token对应真实可见表面；对遮挡重、截断、多物体与不同视角单列性能。RoPE同类dot product保持，跨类Q/K可增可减，经验attention减弱不当逐项数学保证。IS-AS在512视点取优可掩盖输入姿态误差，MoGe法线和learned GP/GD judge也各有偏好；另用固定相机与真实隐藏几何核验。对齐预处理、token进度、batch、单位步耗时后比较训练效率；公开表中的步数优势与相同墙钟训练预算分别保留。 固定first-third分组是generation的visibility prior；用不同遮挡比例、前后面和token数的条件采样，检查visible/hidden重建误差及比例偏移。其适用性由training cameras与形状分布共同约束，不能由总体IS-AS最大值单独确定。

**版本：** CVPR 2026会议正文，11页

## [2026-06 · 会议月] Thoughtful3D

Think-Then-Generate: Structural Chain-of-Thought Reasoning for Consistent 3D Generation

**元数据作者：** Liu, Xinyue；Liu, Jin；Wang, Hongbo；He, Ran；Huang, Huaibo

**所读版署名：** Xinyue Liu；Jin Liu；Hongbo Wang；Ran He；Huaibo Huang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.pdf)

**方法：** 3DBlueprint-CoT先将prompt拆为对象、可测属性与抽象概念，再规划通常3段逐渐复杂的子prompt，以过渡窗口平滑混合。3DRefine-CoT让MLLM描述并评分各render，将低于阈值的目标视图与高分参考视图对照，生成多轮负prompt；对目标图加噪/DDIM得到多个修正候选，多MLLM各投最高分候选，由最高票者提供MSE图像监督。另用U-Net image-query/text-key关联选择每个词的Top-K特征，添加跨视特征接近项，与SDS及修正监督组合。该接口在生成时调用外部推理、图像教师和renderer。 Consensus Selector让每位judge先选自身最高分候选，再以票数argmax决定输出；这是相对多数选择。给定5位judge对4候选投票为2/1/1/1时，2票即可胜出，该条件例不代表论文实际judge配置。

**实验协议与预算：** 文字评测100个ChatGPT生成prompt，每对象均匀360°方位16视图平均CLIP；图生任务从GSO/Objaverse-XL共选50对象，每个单张256×256输入。5个text-to-3D基线与2个image-to-3D基线沿官方或threestudio默认配置，控制相同参数/seed；新增MLLM调用、DDIM候选、轮数/阈值、transition窗口、λ与Top-K仍需独立预算。用户研究30参与者看每对象120帧旋转视频，评对齐/画质/多视一致性；完整量表锚点、实际试次分配、误差条与端到端时间未在所读正文列全。 候选数n、judge数m时，一次选择涉及m×n个候选评分和m张票；实际调用批处理与缓存可改变请求数。控制候选/反思轮数、teacher版本、平票规则和调用成本，再比较规划、修正与特征约束。

**数据与任务：** 100是文字prompt数，16是每对象CLIP评测视角，50是从两3D数据源共同选取的对象数而非每库50；256×256为图生输入分辨率。30是参与者数、120是每对象转台帧数，3是人评维度，不能乘成独立资产。文中2个Google Images高分辨率示例用于定性展示，与上述有几何GT的50对象分开；输入/样本ID、完整随机划分和上游覆盖未列全。ChatGPT、MLLM/图像教师版本、数据集/资产/API使用条款各自核验。

**指标：** 文字分支用CLIP ViT-B/32、B/16、L/14，按16视图平均衡量渲染语义；均值提高可由整体语义/外观改善产生，需另测最差视角、重复部件与跨视对应。图生分支用CD/VolumeIoU测几何，PSNR/SSIM/LPIPS测视图质量；比较前固定坐标归一化、采样、相机与材质条件，具体全套细节未列全。跨视U-Net特征相近是语义代理，不能直接当GT几何对应或隐藏面保证；人评的对齐/画质/一致性与几何指标分别报告。 若同一词选到的两组标量特征为[0,1]与[1,0]，按rank直接相减的Euclidean距离为√2，按最优配对则为0；这是集合重排的条件算例。实现比较需明确view轴、token轴、Top-K排序、可见性及对应关系。

**结果与消融：** GaussianDreamer的CLIP B32/B16/L14从21.45/26.71/27.33到24.65/29.15/30.39；去Blueprint、Refine、featurealign后L14为27.56/29.11/29.42，对完整30.39。Wonder3D图生CD0.1335→0.1297、VolumeIoU0.4025→0.4343、PSNR16.050→16.353、LPIPS0.2047→0.1965；Zero123 CD0.1521→0.1398、IoU0.3203→0.3714。表中人评是独立主观端点，未给足够试次/区间支持按对象或参与者推断显著性；相同seed比较没有控制新增教师计算量。 在该GaussianDreamer消融中，完整L14相对去Blueprint、Refine、feature分别高2.83/1.28/.97；这些是固定实验的模块移除差值，完整相对baseline为3.06，模块交互使各差值无需相加。

**适用条件：** 规划、反思与投票由外部模型执行，所述改进适用于该推断/优化流程；生成器内部结构推理、CLIP语义与几何保持各有评价端点。prompt混合固定嵌入和时间约定：Eq2定义S_o/S_a/S_h，Eq6采用S_c，需明确S_c与已定义符号的对应。跨视特征比较分别标明B个视图、N个图像特征、M个文本特征和Top-K轴；正文Q为B×N×D、文本K为B×M×D、所选查询为B×K×M×D，而Eq13的配对求和上限写为N，数值算子需给出实际视图索引、词/特征顺序、对应与可见性。多judge可能共享偏差或平票，具体tie-break、阈值与候选预算影响输出。50对象的图生几何与100prompt文字分支分别解释，隐藏面正确性另设测量；全链计入MLLM、图修正、render和优化成本。

**版本：** CVPR 2026会议正文，11页

## [2026-06 · 会议月] OMGTex

OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance

**元数据作者：** Xiao, Zitong；Qiu, Yuda；Ye, Zisheng；Han, Xiaoguang

**所读版署名：** Xiao, Zitong；Qiu, Yuda；Ye, Zisheng；Han, Xiaoguang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.pdf) · [Code](https://github.com/XZT24/OMGTex)

**方法：** FLUX.1-dev的条件LoRA以flow matching学习脸图到对应UV纹理；专用纹理landmark detector与规范位置的平方L2能量在推理中提供迭代梯度修正。CANVAS先用AvatarTex的3D几何/NICP配准、投影/补全和StyleGAN优化制备配对，再经FLUX.Kontext增强与艺术家修订。编辑通过single/double stream特征替换及分组中间层监督分离身份、风格和局部区域，主任务为对应脸纹理重建。

**实验协议与预算：** FFHQ随机1000测试、LPFF1000、CANVAS专用500样本；统一FLAME UV及FreeUV几何，在渲染空间比较PSNR/SSIM/LPIPS/FID。训练总pair数、身份级train/val隔离、算力和精确采样步数主文未知。报告OMGTex7s对AvatarTex90/Soap360/FreeUV20，主文未列统一硬件和全部预处理边界。Fig1注明将输入眼镜裁剪叠到展示render，展示加工与UV模型输出分开；该说明不用于推定所有定量表是否采用叠加。

**数据与任务：** CANVAS是多风格脸图—UV配对数据，来源含已有脸纹理、AvatarTex几何辅助、Kontext增强和人工艺术家修订；FFHQ/LPFF为真实脸测试来源。500 CANVAS test是样本数，身份和风格家族的独立性、源pair兄弟分组及训练总量未完整说明。推理脸图输入免额外geometry，训练标注构造和统一渲染仍各有几何条件。arXiv v1首次提交2026-05-25，所读正文为CVF正式2026-06会议版；原数据、底座和衍生纹理许可分别适用。

**指标：** 主表渲染PSNR/SSIM/LPIPS/FID与landmark L2分别测外观和UV组件位置；固定canonical UV/共享几何后解释不同方法。RGB贴图、可重光照PBR、遮挡补全和局部编辑保持分别评估。频率SNR描述信号可观测性，训练梯度还取决于损失/时间权重，单一自然图像能谱无法唯一决定高频监督强度。one-stage指流水线组织，精确NFE和gradient修正次数需随配置报告。 结构引导可按同一landmark detector报告UV landmark L2与rendered指标，再按identity/源pair family汇总。canonical energy的实测改善、自然图像频谱假设及实际loss/time weighting分别记录，比较gradient guidance与ControlNet时固定backbone和采样预算。

**结果与消融：** CANVAS PSNR27.22/SSIM.77/LPIPS.26/FID43.55，对FreeUV24.46/.75/.31/50.89。去gradient为25.16/.73/.30/50.19、landmark L2为2.98，对full1.35；ControlNet25.93/.75/.29/48.64、L2为2.64。FFHQ full29.75/.82/.18/28.12低于优化AvatarTex30.03/.85/.16/22.15；LPFF full28.92/.80/.23/36.78。风格/眉嘴编辑以定性为主，有限图示未给整套局部保持成功率。

**适用条件：** 适合由观察身份恢复canonical脸UV，以及该身份的风格/区域编辑。规范UV、专用landmark和训练数据几何构造是结构先验；渲染提升不直接证明新物体几何、PBR分解或任意拓扑迁移。主评测为同身份重建，编辑分布和局部保真另行验证；固定训练/测试身份家族和共同渲染几何，再比较风格泛化与遮挡恢复。保留7s报告条件，采样步数/硬件未知时不据one-stage断言1NFE。

**版本：** CVPR 2026正式正文，10页

**作者实现配置：** 作者infer.py示例使用FLUX.1-dev、单条件LoRA、512×512输出、cond_size=512、max_sequence_length=512、25步、guidance_scale=3.5，gradient_guided_refine=False。以该开关和实际checkpoint明确纯扩散输出、gradient-guided texture alignment及后续texture optimization的比较配置。仓库提供两类checkpoint说明，质量与风格泛化应按所选版本报告。作者自有源码root MIT；EasyControl及FLUX模型条件分别核验。

## [2026-06 · 发表] Nestwork

Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

**元数据作者：** Miao, Shuhan；Cao, Biru；Zhuang, Junling

**所读正式版署名：** Shuhan Miao；Biru Cao；Junling Zhuang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.pdf) · [Code](https://github.com/shuhanmomo/Nestwork)

**方法：** 房屋/房间/家具三类节点与五关系HetGAT VAE联合编码局部box、朝向、类别、家具DeepSDF码。decoder给定拓扑，以6共享slot、32维投影及MLP关系场恢复edge embedding；GT几何边只进入encoder。冻结AE后单DDPM用50%类别mask训练；邻域semantic cross-attention、house box和可选BERT结构化图摘要作条件。shape码近邻检索家具再缩放摆放。 LRF的slot softmax温度0.7；训练前半段切断decoder损失经边embedding到encoder的梯度，另用L1监督几何边特征，KL/LRF权重1e-4/0.1。

**实验协议与预算：** 3D-FRONT6813房屋过滤成HG-FRONT3111图、70/15/15划分；AE400epoch、DDPM2000epoch/200步，单A10040GB。HouseDiffusion重训250K步接DiffuScene，在RoomGraph条件比较，均报3seed均值±标准差。每布局8个256²类色view；边界修整/加门窗只用于可视化，不入指标。 AdamW的初始学习率1e-4、weight decay1e-4，ReduceLROnPlateau factor0.5/patience100/min LR1e-6。BERT为冻结的768维文本条件；它与house几何embedding经独立MLP及可学习系数组合。

**数据与任务：** 3111房屋图与原6813房屋、room/furniture节点、8渲染view/布局、10随机布局/输入、3训练seed分别计。输入提供节点数、类型与拓扑，mask仅减少类别信息。源3D-FRONT/3D-FUTURE权利和家具shape-code覆盖分别记录；文本先解析成图，解析误差主文未单列。

**指标：** 类色渲染FID/KID(表KID×100)，家具对非零3D IoU碰撞率，adjacent/far边满足百分比；walk为房间收缩0.3m且家具footprint扩0.3m后的最大连通自由区/总自由区，按屋聚合。类别KL、10样本box大小/位置m/yaw弧度多样性另列。

**结果与消融：** RoomGraph FID7.26±0.43/约束91.91±1.01%/walk88.69±0.31%，两阶段41.90±0.40/78.60±0.56/86.26±0.44；碰撞10.91±0.21%高于9.84±0.08%(GT9.80%)。FullGraph碰撞11.21%；去cross-attention碰撞69.28%而walk91.13%，full为11.21/88.58。去LRF碰撞21.54、walk81.29%。

**适用条件：** 图节点/连接是输入，拓扑条件与新建节点规划分别评。局部box坐标应配合实际包含率，功能可用性/碰撞/连通自由区各有端点；高walk可伴随家具堆叠。SLN-Box64维与TripletGCN/HetGAT128维消融保留容量差。展示后处理和未经修整的指标各自呈现，文本解析需独立验证。

**版本：** CVPR 2026正式正文，11页

**资源与许可：** 作者Python预处理实现构建HG-FRONT图、解析家具/房间与审计边界。仓库MIT LICENSE与ATISS派生文件的NVIDIA Source Code License分别保留，数据另用原来源条款。

## [2026-06 · 会议月] Semantic Bias Mitigation

Multimodal Semantic Bias Mitigation for Diverse Text-To-3D Generation

**元数据作者：** Min, Yukuan；Yang, Muli；Zhang, Jinhao；Wang, Yuxuan；Zhu, Yihang；Yan, Jiexi；Deng, Cheng

**所读版署名：** Yukuan Min；Muli Yang；Jinhao Zhang；Yuxuan Wang；Yihang Zhu；Jiexi Yan；Cheng Deng

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.pdf)

**方法：** 先对同一prompt生成多个mesh，以3D质量评估器计算局部/全局平均分；分数对评估器文本token嵌入的绝对梯度沿维求和，并聚合为word importance。保留高importance词wh和低importance词wl，让GPT-4扩写上下文，再人工移除重复或不合适提示。CFD生成有纹理mesh，HPSv2排名筛优，将扩写语义与资产构成many-to-many训练对微调TRELLIS-text。梯度发生在评估器文本支路，衡量分数敏感性；未知理想质量ϕ没有独立真值，使用该代理比较词语覆盖与输出质量。 词重要性由评估器分数对text embedding的梯度构成。记录tokenizer、subword到word映射、embedding尺度和跨mesh聚合次序；先逐样本取绝对梯度再平均，与先平均有符号梯度再取绝对值具有不同含义。正文关于average gradient的节省计算说明，需要对应实际算子后再比较重要性分布。

**实验协议与预算：** MATE-3D160prompt分8类overall质量，T3Bench300prompt分单物体、带环境单物体、多物体3组。T3评测512×512渲染，5焦距3.0/4.0/5.0/6.0/7.5；A6000-48GB上采用TRELLIS训练策略。表4完整100%样本/4扩写约25h，100%/1扩写13h，低分或梯度hard50%/1扩写10.5h。时间涵盖合成样本与微调的报告设置，不是单资产推断；具体训练pair数、步数、采样seed、人工筛选工作量及评测prompt隔离未列全。 对相同mesh构造最小文字替换，比较评估器敏感性；另以固定seed和生成预算实际改变prompt，检查局部部件与关系是否改变。将保留wh/wl、GPT-4扩写、人工过滤、CFD教师、HPS选样和student微调逐阶段登记，测试prompt及其扩写同属一个source family划分。

**数据与任务：** 160与300是评测prompt数，8与3是各自协议组数；扩写数0/1/4、训练样本50%/100%与最终独立资产数分开。MATE四单物体组为Basic/Refined/Complex/Fantastic，四多物体组为Grouped/Action/Spatial/Imaginative。CFD是合成资产教师，GPT-4与人工筛选共同决定文字池；新增pair总数、来源prompt族、训练/验证/测试去重和上游重叠未完整提供。评估器、CFD、TRELLIS、HPSv2及生成图/mesh各自访问许可需分开核查，未获取数据集或权重。

**指标：** MATE-3D各组overall质量平均分与T3Bench质量/对齐分是不同量表；后者将原质量[−2.5,2.5]、对齐[1,5]转换到[0,100]。词importance是评估器分数对token embedding的敏感度，不能从梯度幅度推出生成器的因果偏差或理想ϕ误差。固定评估器和render/焦距比较，并引入独立judge、人工部件核对和未见语义族；质量/对齐分、梯度分布与GPU小时分别记录，不当表面拓扑或几何真值误差。 MATE的160个prompt和8协议组保留逐组有效数，T3的300个prompt和3协议组另列；固定5个焦距和512×512渲染后，再比较外部judge和人工部件检查。按word长度、token切分和prompt类型汇总gradient，结合实际生成变化解释敏感性。

**结果与消融：** MATE表1 TRELLIS-text Basic7.39→8.19、Fantastic6.24→6.95、Imaginative5.57→6.25；T3多物体Quality39.2→46.7/Alignment17.8→28.3/Avg28.5→37.5。表3无梯度引导Basic4.15、仅wh7.68、完整8.19，扩写与保留核心词的影响需分开。表4完整25h的Basic/Refined/Spatial/Imaginative为8.19/7.83/6.92/6.25，而CFD教师20h为8.34/7.92/7.08/6.67；13h一扩写为8.07/7.81/6.63/6.22。10.5h梯度hard50%为7.92/7.67/6.57/6.19，对score hard50%7.87/7.63/6.44/6.15。 25h到10.5h的表列时间差为14.5h，按25h计算减少58%；该比较同时改变4→1扩写及100%→50%样本。相同1扩写下，13h到10.5h减少2.5h、19.23%。同为10.5h/50%的hard选择中，gradient相对score的Basic增量为.05、Spatial为.13；完整调用、编码和人工成本仍需对应这些profile。

**适用条件：** 梯度代理依赖评估器和当前生成样本；ϕ未知时无法单靠平均质量或词梯度估计绝对统计偏差。提示扩写、人工筛选、CFD教师、HPS选样与微调共同改变训练分布，需固定样本量/预算作模块比较。评测与增强prompt的隔离和语义族交叠未核独立划分，评估器也与优化信号相关。25h学生在表列4组仍低于20h直接教师，适合考察偏好迁移/部署摊销而非整体成本支配；新增调用、资产编码与人力应计入全链成本。

**版本：** CVPR 2026会议正文，10页

## [2026-06 · 会议月] MeshFlow / MeshVAE

MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer

**会议元数据作者：** Li, Weiyu；Toisoul, Antoine；Monnier, Tom；Shapovalov, Roman；Ranjan, Rakesh；Tan, Ping；Vedaldi, Andrea

**所读版本与署名：** CVPR 2026 CVF OA正文（10页） · Weiyu Li; Antoine Toisoul; Tom Monnier; Roman Shapovalov; Rakesh Ranjan; Ping Tan; Andrea Vedaldi

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/meshflow)

**方法：** 每顶点连续位置/法线和邻接embedding表达三角mesh；TokenMerge/TokenSplit与cross-attention压缩约4倍，mask去除padding。基于embedding的space-time分数阈值恢复edge，三条边闭环生成face，平均顶点法线定朝向。条件RF联合去噪全部顶点与连接，点云和顶点数作条件；训练后段logit-normal采样参数1.0/0.5偏向细节。原生连接监督、表面几何和恢复拓扑分别验证。

**实验协议与预算：** 约600K私有专业资产；VAE233M、encoder/decoder各8层/1024维；DiT427M、18层/1024维。Toys4K点云条件测试，GT采5000点，正文称各比较模型未在该测试集训练。Table2的CD/HD×100，计时沿FastMesh多对象batch平均口径；其AR数字多从FastMesh表引用。主文硬件、完整训练GPU时和具体batch分母未列。正式正文默认修补k<5边界环；固定commit的run调用decode_latent默认fill_holes=False，20为关闭状态下潜在max_cycle_size，按实际profile分组。

**数据与任务：** 训练为约600K专业艺术家私有mesh，正文没有可公开下载的完整训练集与族级split ID；Toys4K为标准测试源，输入GT表面点为形状条件，不能把条件信息隐去比较无条件生成。训练/validation/测试去重与许可证须随数据使用单列。官方[作者源码](https://github.com/facebookresearch/meshflow)采用FAIR Noncommercial Research License v1，2026-05-26更新；研究用途、上游组件与受控权重访问条件分别保留。首次稿件日未知，正式CVPR2026论文集2026-06；所读正式PDF精确发行日未知。

**指标：** 生成CD/HD×100及平均输出顶点数，AE重建CD与编码压缩率、边F1分别计量。预测法线使NC异常偏高，作者未报告NC；表面距离不覆盖翻面、孔洞和连通错误。Table3各值×100，边F1 88.82与92.65分别对应4倍/2倍压缩。正文Eq2写d≤τ，但Eq4正边loss与固定源码extract_mesh为d>τ，精确连接复现先固定分数方向，保留原始两种写法。

**结果与消融：** Toys4K生成CD2.45/HD6.40/1.2秒，FastMeshV4K为4.05/10.22/6.60秒，平均输出顶点710.8对1040.6；表中两时间之比5.5是批量口径自身算术。VAE重建CD1.29略差EdgeRunner1.21，压缩率0.014对0.47。4倍压缩边F1为88.82%即0.8882，2倍为92.65%即0.9265；文中约0.89与实际值一致。TokenMerge/FPS/Q-former边F1为99.78/60.18/49.47，采样策略与压缩设置分开。

**适用边界：** 适合点云条件下的艺术家式三角mesh生成及连续AE。三个edge形成环时，需满足不存在非face三环的输入范围假设；洞补和normal定向改变最终输出。CD/HD与latent紧凑性不能替代完整拓扑评价。保留既有邻接方向定义差异；使用明确阈值和raw/repair开关后再比较。主表计时、Figure7逐对象展示和摘要倍数有不同端点，不能混作统一速度排名；权重/配置和私有数据限制独立复现。

**版本：** CVPR 2026正式会议正文，10页；精确发行日未知


## [2026-06 · 发表] C3G

Learning Compact 3D Representations from Feed-Forward Novel View Synthesis

**元数据作者：** An, Honggyu；Jung, Jaewoo；Kim, Mungyeom；Kim, Chaehyun；Jeon, Minkyeong；Han, Jisang；Fukuda, Kazumi；Narihira, Takuya；Ko, Hyunah；Kim, Junsu；Hong, Sunghwan；Mitsufuji, Yuki；Kim, Seungryong

**所读版署名：** An, Honggyu；Jung, Jaewoo；Kim, Mungyeom；Kim, Chaehyun；Jeon, Minkyeong；Han, Jisang；Fukuda, Kazumi；Narihira, Takuya；Ko, Hyunah；Kim, Junsu；Hong, Sunghwan；Mitsufuji, Yuki；Kim, Seungryong

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.pdf) · [Code](https://github.com/cvlab-kaist/C3G)

**方法：** VGGT多视角特征与2048个可学习Gaussian queries拼接后经过2层全自注意力，每个query解码一个Gaussian。渐退低通稳定早期photometric监督；feature分支复用geometry注意力并学习feature value变换与输出head，将多视图encoder特征聚合为可渲染Gaussian features。 所选InstillAttention在同一normalized geometry stream上计算q/k，分别以geometry v和feature another_v调用attention；这将相同层的空间权重用于两种value。feature stream有自己的projection/residual路径，几何对应与语义内容可按层单独比较。

**实验协议与预算：** 输入图像无位姿，训练及target rendering使用已知目标相机。224x224、SH degree0、450K steps、每GPU batch8/8 H100；decoder/encoder学习率1e-4/1e-6。前4K steps低通scale由10降至0.3。RealEstate10K按12/24/36视图评价，ScanNet/Replica feature lifting使用两输入图；逐scene优化基线使用全scene图像，信息预算单列。TTO densification与feed-forward输出分别计量。

**数据与任务：** RealEstate10K用于多视图novel-view synthesis；ScanNet/Replica用于两视图semantic feature lifting；VGGT/DINOv2/DINOv3 features用于correspondence。PCK按0-15、15-30、30-60和60-180度视角变化分层。源数据集完整规模与实际评价split数量分别记录。

**指标：** PSNR/SSIM/LPIPS；Gaussian数/存储/渲染FPS；分割mIoU/Acc；PCK@10px。 容量比较固定input view数、encoder、query数与TTO预算；在同一target-view集合报告Gaussian数、representation MB、PSNR、mIoU、accuracy和LPIPS。feature分支配置与geometry训练日程分开，补齐冻结规则和checkpoint来源后再比较完整训练成本。

**结果与消融：** RealEstate10K的36视图feed-forward结果23.812dB/2K Gaussians，TTO结果30.250dB/26K。ScanNet target-view LSeg mIoU为0.513对LSM0.503，accuracy为0.783对0.793，LPIPS为0.285对0.250。存储4.1对61.5MB，渲染785.35FPS。单独query-count消融设置下2048 queries的PSNR20.625，4096 queries为19.012。

**适用条件：** 主要任务为输入条件重建与semantic lifting，可用作scene representation预算的邻近比较。36视图TTO densification将2K Gaussians增至26K。rendering FPS按纯渲染计，feature extraction/scene reconstruction预算独立；representation存储与peak GPU working memory分开。增加input views和逐scene优化改变信息/计算预算；surface metrics、segmentation与correspondence各有测量端点。

**版本：** CVPR 2026正式正文，11页

**资源与许可:** 含Gaussian查询编码、geometry/feature头与训练入口；渲染速度与完整处理链成本分别计量。

## [2026-06 · 会议月] FISHuman

FISHuman: Fine-grained Single-image 3D Human Reconstruction via Multi-view 4D Remeshing

**元数据作者：** Liu, Hanxi；Men, Yifang；Lian, Zhouhui

**所读版署名：** Liu, Hanxi；Men, Yifang；Lian, Zhouhui

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.pdf)

**方法：** Wan2.1双流LoRA先学习RGB/normal各自分布，再每4个共享DiT块替换1个cross-modal模块；第二阶段训练以30%概率关闭跨模态attention。输入观察图、估计normal和DWPose，A-pose可先用独立repose模型。canonical mesh以normal/轮廓可微渲染优化并split/collapse/flip；独立view-index MLP预测offset，坐标输入detach。Laplacian与边长差ARAP限制形变，在各view形变表面上学习同一UV；最终用front-view形变mesh。

**实验协议与预算：** THuman2.1筛1559扫描，每个25视图480p RGB/normal；2A100训练，AdamW lr1e-4，完整训练时长/LoRA rank未知。先300步static mesh，再200步canonical/offset联合优化、500步UV；Lap/ARAP权重.4/.03、TV.5。2K2K随机100对象、Sizer50测试，任意姿态定量；A-pose转换比较以定性为主。Human3Diffusion训练含2K2K，基线数据隔离条件分列。单A6000视频5min、remesh2min、UV10s，共430s。

**数据与任务：** THuman2.1训练扫描、2K2K/Sizer测试对象与SHHQ/自采真实图定性分开。每scan的25个RGB/normal view为相关配对观测，未提供完整身份级跨库去重/validation比例和合成view训练隔离清单。推断的背面与遮挡部位由视频先验补充，其后mesh拟合仍针对输入身份。数据、Wan2.1、repose模型和外部rig工具有各自许可/访问条件；CVF2026-06，首次稿/正式PDF具体日未知留空。

**指标：** 几何CD/P2S以厘米、NC另计；渲染PSNR/SSIM/LPIPS刻画同输入身份的外观恢复。4D中的索引为view，评价应分canonical mesh、各view形变和最终front-view输出，不据view-dependent offsets解释真实时间动作。共享连接/UV对应与唯一canonical分解分别验证；同一形变结果可由canonical与offset补偿得到，需明确锚定条件才能比较canonical语义。可编辑外观、标准rig和实测动画稳定另设端点。 detached canonical coordinates控制offset网络的反向梯度接口，canonical与offset仍通过deformed rendering联合受监督。复用时分别导出canonical、各view deformation与front-view mesh，按相同normal/silhouette监督比较regularization和锚定条件。

**结果与消融：** 2K2K CD.817/P2S.778cm、NC.858、PSNR24.49/SSIM.917/LPIPS.086，对PSHuman1.133/1.062、.828、23.03/.906/.105。Sizer CD1.243/P2S1.161、NC.768、PSNR20.38，对PSHuman1.570/1.462、.753、19.61。去CMA PSNR23.14/SSIM.9064/LPIPS.1015，去4DR23.87/.9142/.0970，full24.49/.9173/.0858。视频/几何/UV阶段5min/2min/10s分别计，不概括为一次前馈。

**适用条件：** 适合单图人体身份的高保真逆恢复与遮挡面补全；视频先验提供生成指导，3D阶段以当前case的渲染/normal拟合为目标。view形变吸收指导差异，真实人体动作与canonical唯一性需独立约束。front-view mesh导出、A-pose外部转换和标准rig预算分别报告；主表任意姿态误差与动画/换装定性属于不同总体。保留约7min10s流程及训练/测试重叠条件，真实动作重建和新身份分布覆盖未由该主表直接评测。

**版本：** CVPR 2026正式正文，12页

## [2026-06 · 会议月] Circular-DPO

Circular-DPO: Aligning Multi-Stage 3D Generative Models via Preference Feedback Loop

**元数据作者：** Li, Zejian；Ma, Jiarui；Xu, Han；Zheng, Weiting；Zhu, Yangrui；Meng, Chenye；Chen, Pei；Yang, Ling；Yang, Zhiyuan；Yang, Changyuan；Yang, Guang；Koh, Immanuel；Sun, Lingyun

**所读版署名：** Zejian Li；Jirui Ma；Han Xu；Weiting Zheng；Yangrui Zhu；Chenye Meng；Pei Chen；Ling Yang；Zhiyuan Yang；Changyuan Yang；Guang Yang；Immanuel Koh；Lingyun Sun

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.pdf)

**方法：** TRELLIS先生成稀疏体素索引，再生成SLAT；离散索引使末阶段DPO梯度无法直接更新结构flow。Circular-DPO先用人类排序资产训练GL，再将优化GL与原GL按相同prompt生成资产配对，解码后体素化/编码到稀疏域，给GS做DPO。外部reward的候选全对比较win count转为P=2C/[N(N−1)]、G=2^P−1，质量差w1>0才保留；w2=sigmoid(rw−rl)/数据均值，放在DPO的logsigmoid内部缩放margin。接口传递的是重新构造的资产偏好数据；图中回路不等可微穿过离散化。 Eq8保留原式P=2C/[N(N−1)]。若C表示单asset相对其余N−1个候选的获胜数，则P的上界为2/N，G=2^P−1随候选组大小缩放。τ=0时w1的正负由排序决定；记录候选数、tie处理与获胜计数定义，再解释其“概率”和gap量级。

**实验协议与预算：** DreamReward初始1,000提示×每题9个排序资产，按同prompt高低名次取pair。离线固定数据上的一轮GL→资产重采样→GS优化，未评估无限多轮自改进。测试100prompt：30来自3DRewardDB，70由Gemini2.5Pro基于全库扩写；语义独立性需按来源/族去重。20位有3D建模经验参与者各评6个随机资产，按5维作5级评分并选总体偏好；120个参与者–资产评估不是120个保证唯一资产。所读正文没有完整硬件、训练时长、具体pair数/过滤保留率或不确定性区间。 w2=σ(reward gap)/E_D[σ(reward gap)]进入βT乘子的logsigmoid内部。保存归一化使用的D、过滤前后样本、βT及margin分布；同一D上的平均权重为1这一条件，与当前batch或过滤后子集的平均值分开核对。比较循环反馈时匹配两阶段更新量、解码/voxelize/encode次数与保留pair数。

**数据与任务：** 1,000是初始偏好prompt数，9是每题排序资产数，未提供固定实际训练pair数；100是测试prompt数，30/70按原库与生成扩写分组。DreamReward与3DRewardDB的具体实例/文本交叠、全部train/validation/test划分和上游预训练覆盖未在所读正文完整列明；用同源语义簇控制泄漏。20是参与者人数、6是每人评估资产、5是评分维度与量表等级。论文题名和正式元数据采用Jiarui Ma，实际会议PDF首面写Jirui Ma，分别保留版本署名；数据和基座许可另查。 1000×9对应9000条prompt–asset排名记录，实际unique asset数、抽样pair数与w1过滤后的保留数分别登记。为同一pair保存原资产、SLAT与sparse再编码ID，追踪结构信号在转换后的保持；100个测试prompt按原始来源和语义家族分组。

**指标：** ImageReward、HPSv2、Reward3D及CLIP从渲染/多模态评估偏好和文字一致性；五维人评涵盖text-asset alignment、3D plausibility、texture/geometry details及text-geometry alignment。固定prompt、renderer、视角与基座比较GL、GS和数据回路，完整渲染视角/随机seed协议未列全。评分模型用于pair筛选/加权可能与终测judge相关，应保留独立人评及几何validity；这些reward不直接给出GT拓扑或物理可用性。负数reward用原始分数/差值解释，避免无依据的相对百分比。

**结果与消融：** 表1 TRELLIS IR−0.4596/HPS0.1991/R3D−0.7137/CLIP0.3183，完整方法−0.3146/0.2024/−0.5607/0.3290。表2无bridge IR−0.3663，仅GS DPO−0.3748，仅GL DPO−0.5512；后者低于原−0.4596。去w1为−0.3246，去w2为−0.4908，过滤/可靠性权重各自作用有区分。MVDream分支R3D−0.1047虽优原−0.4292，仍低DreamReward0.2733。图7报告69%偏好本法/31%基线；分母和参与者/试次聚类未列全，不把比例改写成确定人数。 TRELLIS主表的IR、HPSv2、R3D与CLIP绝对变化分别为+.1450、+.0033、+.1530、+.0107。表中负reward保留原值与差值，配对报告每prompt的提升/退步及几何有效率；仅GL DPO的IR−.5512低于baseline−.4596，说明各阶段收益需分别检查。

**适用条件：** 优化模型的样本仍要经过外部reward筛选，正负质量差不能由模型身份直接保证。w1保留率、w2所用归一化数据域、视角/渲染和训练预算影响可比性；固定离线一轮的结果不能外推无限循环收益。测试扩写来自全库，需核查语义重叠及judge偏好；69%人评的试次分母和评分依赖需保留。仅末阶段DPO可降IR，MVDream亦无全部指标领先；负reward的正文相对提升百分比与表值未桥接，比较保留表中原始值。

**版本：** CVPR 2026会议正文，10页

## [2026-06 · 会议月] GenNOCS/GenOmni

Breaking the 3D Dataset Bottleneck: Fast Scalable Generation of Aligned 3D Assets from Scratch for Category 6D Pose Estimation and Robotic Grasping

**元数据作者：** Guillaume, Duret；Mazurak, Danylo；Zara, Florence；Peters, Jan；Chen, Liming

**所读版署名：** Duret Guillaume；Danylo Mazurak；Florence Zara；Jan Peters；Liming Chen

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf)

**方法：** 类别文本先由LLM扩写几何、SD3.5-medium生成图并人工过滤；DepthFM估深度，SD3.5深度ControlNet用同父模板扩10种纹理，Hunyuan3D-v2.0转mesh。BlenderProc实现完整合成与真实背景/阴影混合渲染，导出RGBD、mask、NOCS与6D标注。SAPIEN以V-HACD碰撞分解、类别尺度/密度和pile/packed布局生成抓取监督；资产生成、渲染域和策略训练分别计作用。

**实验协议与预算：** 每类100深度模板×10纹理形成1000输出；GenNOCS6类6000mesh/600K图，GenOmni153类153Kmesh/1.2M图。主表100K图的5个数据消融用DualPoseNet测REAL275；完整数据+refinement的58.49另列。抓取只选每类100、共600mesh训练，比较native/randomized纹理的交叉条件。实机36unique对象/108pose估计，检测与grasp分别给百分比，真实抓取试次分母未知。筛图<10min/类与完整NOCS约2h人工分别保留；image→mesh<1min与全流程约3min/资产是不同计时范围。 Table5的约100K-image对照先固定DualPoseNet与REAL275 test，再分别改变mesh来源和shadow。texture训练/测试跨域实验保留native→native、random→native、native→random、random→random四格；真实抓取按category另列attempt/success和detection条件，避免把108 pose estimates作为所有grasp分母。

**数据与任务：** GenNOCS3D/6D、GenOmni3D/6D把mesh、类别和标注图数量分开；同100深度父模板的纹理兄弟应按模板分组检查泄漏，实际train/val父ID和类别隔离未给完整清单。混合渲染复用真实RGBD背景/深度和阴影，合成目标标注与真实像素来源分别说明。NOCS REAL275为下游测试，仿真抓取和实机6类不是同一总体。作者项目是数据/论文入口，具体数据/底座模型/素材许可各自确认；正式CVF2026-06，首次稿与正式PDF具体日未知留空。 同一depth parent派生的10个texture siblings应整组划分；将parent ID、prompt、过滤选择、geometry生成seed和real-background ID随mesh/image传递。保留完整153类别生成总体与6类别grasp subset的独立清单，再检验未见parent、背景和类别的泛化。

**指标：** 规范朝向一致率按NOCS/Omni类别分别报告，未给统一角度容差/抽样置信区间；位姿按对称性aware旋转/平移阈值及IoU50/75评分，Avg是10个异质阈值指标的算术均值，不是单一pose正确率。仿真用grasp success、双向表面误差bi、体素IoU；真机检测与抓取分别保留各自分母语义。模板相关几何多样性、规范朝向、下游重建/抓取和源资产质量应分别量测。

**结果与消融：** 深度条件NOCS朝向97%对文本57%，Omni153类96%。约100K图mixed+shadow Avg34.75对全合成33.10、无shadow30.83；完整训练+refinement58.49属于另一协议。native仿真grasp.8679/IoU.475对CenterGrasp.7896/.314；random训练/测试grasp.8784，而native训→random测.8264略低于CenterGrasp.8271。实机laptop三模型抓取均0，即使两个定制模型检测100%；bottle NOCS抓取46%低于baseline50%，保留类别取舍。 由Table5原值计算：generated meshes加shadow的Avg增量34.75−30.83=3.92，原NOCS meshes为33.24−29.07=4.17；有shadow时替换mesh为34.75−33.24=1.51。它们是该训练协议下的score差，无法把full-data/refinement58.49的差额单独归于mesh或shadow。

**适用条件：** 适合类条件对齐资产和任务数据生成；预训练模型、人工筛图与真实背景均属于输入条件。1000输出共享100深度父模板，数量不等独立形状样本。本文全数据、100K消融、仿真纹理交叉和实机百分比不混用；87.8%属于仿真。朝向标准、父模板划分和真实grasp分母约定限制泛化比较。 real laptop在两个custom模型detection100%而grasp0%，可将定位成功与可执行抓取分开诊断；每类样本数、几何质量、碰撞proxy和gripper约束共同决定此结论的适用范围。对齐率需要明确rotation tolerance、对称处理及独立parent分母，才能与下游pose/grasp成功率比较。

**版本：** CVPR 2026正式正文，10页

## [2026-06] MeshWeaver

MeshWeaver: Sparse-Voxel-Guided Surface Weaving for Autoregressive Mesh Generation

**元数据作者：** Xu, Jiale；Zhao, Wang；Shan, Ying

**所读正式版署名：** Jiale Xu；Wang Zhao；Ying Shan

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.pdf)

**方法：** BPT邻面patch遍历，顶点分两级16×8 voxel index；PointNet+稀疏shift-window encoder给多尺度特征，取代静态token embedding。层级cross-attention限制父voxel子域，推理logit屏蔽空voxel；训练subvolume pruning、推理缓存cross-attention KV。

**实验协议与预算：** 800K多源mesh、1000–16000面，600M/24层LLaMA3-style、7bit、16×8分层；8GPU每卡batch4、200K步约2周，AdamW学习率1×10^-4余弦降至1×10^-5，GPU型号未列。Toys4K统一seed和temperature0.5；缓存吞吐单独取200mesh，同GPU。

**数据与任务：** 训练合并Objaverse++/ShapeNet/3D-FUTURE/HSSD/ABO；Toys4K来源4000mesh/105类，与实际eligible输出数分开。点/法向与表面占据体素均是条件信息；跨来源重复和训练测试成员另记。

**指标：** CD按原表×10^-1列保留显示值、HD、有符号NC及绝对NC；压缩L/(9N)，N为三角面数；200mesh上的token/s另计编码和完整资产耗时，独立检查自交/流形/水密性。

**结果与消融：** 原表CD/HD0.116/0.087对Mesh-Silksong0.140/0.106；有符号NC0.732低于0.734，绝对NC0.914高于0.900；压缩0.18。关scaffold HD0.090，关VF+CA为0.138；缓存26.8→30.7token/s约14.5%。

**适用条件：** 先匹配表面占据、点/法向信息、面数范围与训练预算，再解释压缩收益。占据约束定位顶点，连边自交与全局拓扑仍需独立测量；7bit限制细节。压缩和token吞吐分母不同，前置编码和上游图生另计。

**版本：** CVPR 2026会议正文，11页；正式PDF具体版本日未载，arXiv修订日单列。

## [2026-06] IterCAD (Hu et al.)

IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing

**元数据作者：** Tao Hu；Jiaxin Ai；Licheng Wen；Xueheng Li；Shu Zou；Siqi Li；Nianchen Deng；Xinyu Cai；Hongbin Zhou；Pinlong Cai；Daocheng Fu；Yu Yang；Hairong Zhang；Botian Shi；Xuemeng Yang

**所读版署名：** Tao Hu；Jiaxin Ai；Licheng Wen；Xueheng Li；Shu Zou；Siqi Li；Nianchen Deng；Xinyu Cai；Hongbin Zhou；Pinlong Cai；Daocheng Fu；Yu Yang；Hairong Zhang；Botian Shi；Xuemeng Yang

[Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [PDF](https://aclanthology.org/2026.emnlp-main.1466.pdf) · [Code](https://github.com/KnowledgeXLab/IterCAD)

**方法：** OCCT绘工程视图与尺寸反馈，Qwen3.5-4B先20K专家/8K on-policy纠错SFT，后2K难图GSPO；CD/format/progress复合reward。GVPM按连续执行失败/几何停滞切prefix，截后token并对masked轨迹负advantage截0。 视觉render作为RL/inference对话observation；reward由几何、format与progress组成。progress要求至少2个可执行turn、首turn有效且CD单调下降至阈值；GVPM对截断轨迹保留prefix的负advantage钳为0。

**实验协议与预算：** 使用20K专家与8K on-policy SFT轨迹，再以2K困难drawing任务做RL；8张A100，SFT3 epochs，RL轨迹组8、最多5交互turn、GVPM window2。评测1000 drawing、200 editing、8046 Text2CAD parts和200 CADPrompt instructions；各模型配平agentic prompt、sandbox、feedback与turn上限，CD在居中/单位bbox对角线几何上算。SFT/RL学习率1e-5/1e-6，format/progress权重0.5/0.2；几何reward在delta_min与delta_max间分段线性。附录D称全部IterCAD-Draw为pass@2，重复候选的选择/聚合需与实现对应。

**数据与任务：** IterCAD-Draw有1000测试drawing任务，IterCAD-Edit有200个Fusion360历史衍生editing任务，Text2CAD为8046parts，CADPrompt为200instructions。训练单位28K轨迹与2K RL任务分别计；附录C.1报告Draw/Edit测试实例排除，脚本跨split精确/近重复检查未发现重叠，打印最小normalized CD为1.10。该值的尺度与主表CD×1000分别记录；公开split-ID与外部基准/预训练重叠需独立核验。

**指标：** IR；成功执行样本的Mean/MedianCD（表值×10^3）；全样本CD-TR/AUC-TR：x=-log10τ∈[1,5]、401等距点、梯形积分除区间长度4，失败/缺失/非有限/负final_cd保留分母且不召回；平均轮次。

**结果与消融：** Draw agentic的IR为0.30%、AUC-TR0.61，Qwen3.5-4B基座为64.60%/0.24；加入GVPM使AUC-TR0.58→0.61、平均turn2.51→2.97。Edit AUC-TR0.54对GPT-5的0.79；Text2CAD mean CD10.92对CAD-Coder6.54，IR0.64%对1.45%，各任务人群分开。Hard以CD>0.01定义failure，86/500=17.2%，与执行IR分开。去RL/推理视觉AUC-TR0.57/0.60对完整0.61；visual是observation，非额外reward。

**适用条件：** 平均turn近3不能推出多数首turn成功。选择性prefix和单侧advantage钳制是有偏训练启发，尚无无偏信用分配保证。可执行单part几何与制造意图、装配功能及可维护feature tree分别验收。附录D称全部IterCAD-Draw结果pass@2；比较采样预算需明确候选选择/聚合与评测实现。

**版本：** EMNLP 2026正式正文，22页

**资源与许可:** 正文作者代码仓库包含train、eval、安装文档与Apache-2.0许可说明；训练与CAD reward/evaluation使用分开的环境，bundled ms-swift保留原许可。

## [2026-06 · 首次预印本] Instruct-Particulate

Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control

**元数据作者：** Ruining Li；Yuxin Yao；Matt Zhou；Chuanxia Zheng；Christian Rupprecht；Joan Lasenby；Shangzhe Wu；Andrea Vedaldi

**所读版署名：** Ruining Li；Yuxin Yao；Matt Zhou；Chuanxia Zheng；Christian Rupprecht；Joan Lasenby；Shangzhe Wu；Andrea Vedaldi

[Paper](https://arxiv.org/abs/2606.14699v1) · [PDF](https://arxiv.org/pdf/2606.14699v1)

**方法：** Instruct-Particulate对给定mesh及kinematic condition预测表面part标签和joint轴/限位。condition包含part文字、已指定树/类型和可选点，消除异质标注的粒度歧义。表面点/法线/PartField编码为shape token，part token结合CLIP与点，query依次cross-attend shape/part而不做query自注意力。逐query预测轴方向、最近轴点和上下限位置，先聚合轴再拟合运动范围。image模式先由外部HY3D3.1重建mesh；本文学习模块提供静态资产的可动结构恢复。 part tokens通过self-attention与shape cross-attention聚合结构；query tokens只从shape/part读取，使固定条件下的query分批推理有清楚的信息流边界。运动解码先平均预测child-part queries的axis direction/closest-point votes，再用forward kinematics拟合上下限，segmentation归属误差会改变拟合样本。

**实验协议与预算：** v1为17页。16 Blackwell GPU、100000训练步/global batch128；10240 shape点压至2048 token，6层/dim768，训练4096 query、推理102400 query。loss方向/轴点/限位权重5/5/10。训练源采样权重0.17/0.10/0.18/0.22/0.33，非按物体数均匀。Lightwheel243分image-only、GT mesh、GT mesh+kinematic/点三种输入；前两种也调用VLM构造condition，image额外用HY3D3.1。数据消融取每run最佳checkpoint，选择标准/验证与测试隔离规则需要补充校准。 同caption的对称部件保留point prompts；数据增强分别drop text与point，确保每part至少保留一种条件。训练用GT part assignment路由joint loss，推理改用预测segmentation后聚合；与102400/4096的query容量变化及best-checkpoint选择分别比较。

**数据与任务：** Table4列PartNet-Mobility2300、GRScenes1800、generic part-segmented117000、伪kinematic parts27000、Articraft10000。前两类和agent来源提供可动监督，117000仅caption/parts，27000多视颜色分部投回3D且遮挡区域可未标，不能把总物体数当完整joint真值数。伪资产432类，agent200类；Lightwheel243物体/14类独立作评测口径。需固定原资产ID、来源划分、类别/家族重叠、VLM/标注版本及许可；作者project给原资源入口，本文不赋予合并资产统一许可。

**指标：** 不同part数先按质心距离Hungarian匹配，匹配gIoU≥0才计有效pair，precision/recall与几何指标分开。rest-pose gIoU/PC/mIoU描述分部，articulated gIoU/PC/OC在所有可动joint到预测上限时测，OC是整物体Chamfer。AE为轴角误差，LE为位置误差；上限单姿态不检验整段轨迹碰撞或静力稳定。GT condition/点与VLM condition提供不同信息预算，固定输入组后解释数值。计入外部mesh生成/VLM调用、密集query与几何拟合，feed-forward网络不等全pipeline一次调用。

**结果与消融：** mesh模式mIoU0.724/OC0.004对Particulate0.576/0.009、AE13.9对20.9；GT condition+点mIoU0.821但OC0.006，端点非全优。image LE0.139劣SINGAPO0.077，尽管mIoU0.405高于0.182。加27000伪标后PC0.032→0.009但AE12.3→13.1，再加10000 agent后AE11.0；分部监督与joint真值贡献不同。Table2/3 full mIoU0.825与Table1 GT模式0.821分别保留，按各自checkpoint/条件报告，不将最佳run选择当独立测试保证。

**适用条件：** 学习输入的mesh表面已给定，输出在其上分part并赋joint参数；image到新几何由外部生成器负责，模块效果适合与静态资产可动化/恢复比较。树/type条件不能当模型无条件发现真实关节的证据，局部mask错误会传播到轴投票。作者说明资产缺物理属性、mesh可不完整/面数过高，导出可动格式后仍需仿真准备和物理检查。大规模异质弱监督不等全joint监督；最佳checkpoint选择需独立验证，GT/自动条件、外部生成器/VLM版本和成本分别固定。

**版本：** arXiv 2606.14699v1，17页，2026-06-12。

## [2026-12 · 会议月] Mesh BDF

Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation

**元数据作者：** Song, Gaochao；Weng, Haohan；Zhang, Luo；Zhao, Zibo；Gao, Shenghua

**所读版署名：** Gaochao Song；Haohan Weng；Luo Zhang；Zibo Zhao；Shenghua Gao

[Paper](https://neurips.cc/virtual/2026/poster/154136) · [PDF](https://arxiv.org/pdf/2606.31777v2) · [Code](https://github.com/gaochao-s/MeshBDF)

**方法：** Mesh BDF在每个三角面定义最大重心坐标场，值域[1/3,1]，共享边上连续；有限非退化曲面上的连续/Lipschitz性质与离散codec精度分开。沿dual-contouring网格相交边采样3通道BDF，以NMS找顶点，BDF引导flood-fill前沿相遇恢复边，再由3/4边环组face。单独训练BDF VAE及图像/形状latent条件flow，冻结已有形状/材质VAE和flow；新连接结合继承几何/PBR材质形成资产。 flood-fill使用有向权重exp(alpha·BDF差)及super-source Dijkstra；按不同owner相遇边恢复wireframe。soft BCE只在有效交点算，以权重总和归一；归一BDF>0.999时加大vertex权重。

**实验协议与预算：** 筛选TexVerse约180K训练资产；8张H200、batch 8，BDF VAE训练16小时、flow训练24小时，学习率1e-4、weight decay 0.01，CFG条件丢弃0.1。上游先验预训练另计。Toys4K分200对象0–10K face和100对象0–40K face两组；每mesh采30K表面点。先从输入图像生成TRELLIS.2 dense mesh，AR基线接收该mesh表面点，BDF还接收其shape latent；几何参照为同一生成dense mesh。另取100输出、约8K–12K face，与QEM配平输出face数。 同版表5按512/1024 cascade报告：sparse4/4.1秒、shape2.7/16.2、material1.9/8、BDF2.7/13.5、decode1.1/1.7、flood1.7/8.7；合计14.1/52.2秒、peak7086/9841MB，排除I/O。表内未明确计时GPU，训练H200与该推理配置分开。

**数据与任务：** TexVerse约180K训练资产，输入含表面几何、连接和材质；训练BDF标签仅在相交网格边定义。Toys4K评估的200对象和100对象是两个复杂度组，其交集大小未报告；额外QEM评估100个输出，分别保留对象、输出face与30K采样点单位。作者项目及仓库提供方法和codec入口，数据访问及许可按TexVerse/Toys4K原始发布条件执行；主几何表使用生成dense参考，原始艺术资产对应的泄漏/形状准确率需独立测量。

**指标：** 主表CD显示列标×10^-3，保留原数值；HD及绝对normal consistency评估生成dense参考的表面保持。顶点重建F1按0.5/1/2/3 voxel长度阈值，和30K表面采样指标分开。同face预算QEM表控制输出复杂度。BDF标签归一化为(3x-1)/2，仅对有效相交边算BCE并加重顶点邻域；该监督信号与最终闭合性、流形性、面朝向及原始物体准确率分别测量。

**结果与消融：** 0–40K-face组主表显示CD 0.123对MeshRipple 15.584，HD 0.051对0.299，normal consistency 0.884对0.818。同face数QEM比较中1024-cascade CD 0.075对Open3D 0.112，512设置0.082，dense自比较0.052。0.5-voxel顶点F1为解耦BCE 0.599、解耦MSE 0.493、联合VAE 0.368，对应CD 0.006/0.008/0.032。以上分别测生成dense几何保持、复杂度配平和自编码顶点重建，保留各表显示倍率及阈值。 另列GT-shape条件的表6：0–40K组CD显示0.121、HD0.049、NC0.903；GT低模编码shape latent与主表生成dense mesh条件分开，保留CD倍率。

**适用条件：** 主几何参照为TRELLIS.2生成dense表面，数值量化其几何保持；原始物体准确率需要独立参照。AR表面点与BDF额外shape latent的信息接口应分别控制。没有网格边相交的小face可丢失，自交可破坏flood传播，有限分辨率影响连接恢复。总成本包含冻结形状/材质模块及新BDF模型；公开实现入口为codec，生成VAE/flow训练与完整推理分别有其资源需求。解码manifold检查开关需与输出拓扑统计共同报告。

**版本：** arXiv 2606.31777v2，2026-12-03；NeurIPS 2026已录用，正式论文集日期未知。

**资源与许可:** 固定commit提供BDF编码/解码及传播辅助实现，根代码MIT；解码调用o_voxel外部扩展。codec与生成模型训练/推理接口分开。 固定selected codec中contour传播为有向Dijkstra；graph导出中的mani_check按边计数筛部分quad，输出流形性仍以独立统计评估。selected未覆盖o_voxel扩展及生成训练环境。

## [2026-07 · 会期] XSpecMesh / Multi-head SD

XSpecMesh: Quality-Preserving Auto-Regressive Mesh Generation Acceleration via Multi-Head Speculative Decoding

**元数据作者：** Dian Chen；Yansong Qu；Xinyang Li；Ming Li；Shengchuan Zhang

**所读版署名：** Dian Chen；Yansong Qu；Xinyang Li；Ming Li；Shengchuan Zhang

[Paper](https://proceedings.mlr.press/v306/chen26dn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dn/chen26dn.pdf)

**方法：** BPT隐藏状态接D个条件cross-attention预测头。先用骨干生成序列蒸馏各头，再联合rank16/alpha32 LoRA；骨干cross-entropy权重50，head loss权重0.8^d。接受骨干概率超过delta的连续候选前缀，从首个拒绝处重采样；推理前合并LoRA。

**实验协议与预算：** 约10K Objaverse shape，两A800约8小时：head-only30 epochs后joint10 epochs，D=4、delta=0.5。200个测试参考mesh由Hunyuan3D2.0/TRELLIS仓库示例图和上游模型生成，每个参考/输出采1024表面点算CD/HD；RTX3090测完整mesh序列。人评70名参与者，每问卷20 cases，共1400 responses。AdamW betas0.9/0.99、梯度范数clip1.0；head阶段cosine LR5e-4→5e-5，joint阶段1e-4→1e-5。上游prior预训练预算单列。

**数据与任务：** Objaverse约10K训练shape、200个上游生成的测试参考mesh，难度约20%/40%/40%。参考mesh由仓库示例图合成；参与者、问卷case、回答和mesh是不同单位，资产级重叠来源未完整注明。

**指标：** CD/HD越低越好；SCR为每解码步接受token数，单步延迟与完整mesh序列延迟分列。watertight/two-manifold ratio越高越好，boundary/nonmanifold edge ratio越低越好；人评对匿名打乱的mesh及wireframe作偏好选择。

**结果与消融：** 完整序列257.6→151.4秒，直接比约1.70；SCR和单步时长给约1.71。CD0.1165→0.1168、HD0.2223→0.2261；SCR2.021，单步40.51→47.83ms。watertight和two-manifold ratio均0.04；MLP+LoRA CD0.1267。boundary-edge ratio0.0362→0.0320、nonmanifold-edge ratio0.0076→0.0052。概率树Ks4将SCR提到2.036，但单步49.08ms、speedup1.68；独立采样为2.021/47.83ms/1.71。每步接受更多token仍可能增加完整解码耗时。

**适用条件：** 阈值接受与骨干适配改变采样行为；原分布严格相等需独立证明，质量接近按实测理解。低表面误差与封闭流形拓扑分别评价；合成参考保真和真实资产精度分开。更多head增加验证开销，完整序列时长不含上游图生mesh、点采样和纹理。

**版本：** ICML 2026正式正文，18页；首稿2025-07-31；观察arXiv 2507.23777v2修订2025-08-06；所读正式版发布日未注明，论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 会期] FutureCAD / BRepGround

Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding

**元数据作者：** Jiahao Li；Qingwang Zhang；Qiuyu Chen；Guozhan Qiu；Yunzhong Lou；Xiangdong Zhou

**所读版署名：** Jiahao Li；Qingwang Zhang；Qiuyu Chen；Guozhan Qiu；Yunzhong Lou；Xiangdong Zhou

[Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf) · [Code](https://github.com/JohanStackk/FutureCAD)

**方法：** Qwen2.5生成带自然语言primitive query的CadQuery程序；BERT编码文本，UV-Net/GNN编码UV-grid face/edge几何，self/cross-attention融合后分类当前中间B-Rep的操作数。程序生成器先SFT再GSPO。论文成功执行的reward为1-min(CD,0.2)/0.2，invalid为零。

**实验协议与预算：** 约140K CAD entries，train/validation/test为90/5/5，约28K含高级操作；评测输入detailed description。SFT3 epochs，每prompt RL8 rollouts，grounder40 epochs；Fusion360 OOD仅标准操作。每shape采2048表面点，center后按最大radius归一化；主表高级操作容许部分primitive执行失败。Qwen2.5-7B-Instruct的SFT/RL LR为1e-5/1e-6；BRepGround宽1024、8 fusion layers/8 heads/FFN4096、AdamW1e-4及decay5e-5。selected YAML与40 epochs及fusion/optimizer设置对应，device1/batch32是快照默认，尚未对应完整论文launch。

**数据与任务：** FutureCAD解析ABC/Onshape人工CAD，经图像相似性去重，区分标准和chamfer/fillet/shell子集；code/rendering生成详细描述与primitive query。DeepCAD与其同源，源集合重叠使其不能作独立OOD测试。附录测试/子集分母与约140K/28K及headline split需对应，不从近似总量推精确数量。附录C将7168例称advanced test samples；正文约140K总量/28K advanced、90/5/5划分与该7168人群的映射未注明。附录另报strict多2例invalid、四舍五入IR1.01%；需严格/宽松invalid精确分子及人群对应以核对这些陈述。

**指标：** 生成/精修command F1、grounding retrieval/mAP/F1；双向均方CD之和以x1000显示；kernel invalid ratio。selected evaluator仅对valid算CD，各command-F1组取valid且该组score>0者，保留各组纳入数；lenient部分操作有效与全部操作成功分列。evaluator分别输出f1_included、使用lower median，并要求prediction IDs恰等于选定split；比较指令覆盖、几何和invalidity时保留对应分母。

**结果与消融：** 高级操作IR1.01%对SFT42.67%，mean CD71.39对85.15；refinement F1为85.35对SFT91.44。grounding F1为50.23%；标准子集median CD14.68对CAD-LLaMA37.47。高级IR按主表所述lenient协议理解。

**适用条件：** 低invalidity需分别核全部所需primitive执行、设计意图与制造有效性。valid/positive-F1聚合使用不同人群。高级baseline经扩展重训，其他方法仅标准交集。程序与grounding错误可能级联，合成detailed description与自由用户请求的条件不同。

**版本：** ICML 2026正式正文，16页；首稿2026-03-12；观察arXiv 2603.11831v2修订2026-04-26；所读正式版发布日未注明，论文集出版2026-09-29与会议2026-07分记。

**资源与许可:** selected7成员含query/selector、reward wrapper、fusion、evaluation和grounder配置。无LICENSE成员，README声明MIT及UV-Net第三方说明位于selection外，许可与依赖覆盖另核。成功执行后wrapper返回0.1+0.9*reward_linear_cd，论文给纯几何reward；导入geometry helper、训练launch/checkpoint未含在selection内，不能据wrapper推论文实际使用该混合。CadQuery OCP与pythonocc经BRep序列化桥接；完整graph builder、service、training和CAD执行环境需另核。

## [2026-07 · 会期] TextMesh4D / JDF

TextMesh4D: Zero-shot Text-to-4D Mesh Generation

**元数据作者：** Sisi Dai；Xinxin Su；Kai Xu

**所读版署名：** Sisi Dai；Xinxin Su；Kai Xu

[Paper](https://proceedings.mlr.press/v306/dai26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/dai26h/dai26h.pdf)

**方法：** NeuS及image/multi-view diffusion prior初始化几何，经面积加权Poisson least-squares与纹理优化得到canonical Jacobian offsets。动态阶段固定face connectivity和UV appearance，以video-score guidance优化动态Jacobian offsets和rigid transforms。全局正则为canonical Jacobian的Frobenius偏差e^r*r，局部ARAP维持邻域刚性。r是每face动态减canonical Jacobian的Frobenius norm，对faces/frames求和exp(r)*r；局部ARAP用cotangent edge weights与SVD估计rotation，全局rigid motion另优化。

**实验协议与预算：** 每prompt静态与动态合计约1.5小时，一RTX A5000约24GB，Adam LR0.01。CLIP采多个camera views和times；人评31名参与者、48 prompts、1–5评分及five dimensions。官方rerun、作者reimplementation、project demo分列，zero-shot/data-driven与text/image/video/3D输入分组。静态3D/2D prior权重0.7/0.3→0.5/0.5；动态global/local/smoothness/dof为0.1/0.0001/0.1/0.1。附录含camera-conditioned LoRA VSD、相邻frame的L1 Jacobian/translation/rotation平滑；单prompt优化成本包含该适配。

**数据与任务：** baseline论文prompt集合的并集，人评报告48 prompts；参与者、prompt、rendered view、video frame及rating分单位。主比较缺真实4D ground-truth轨迹/测量动力学；baseline来源和输入modality各异，每prompt优化不等新训练一个4D generator。

**指标：** 多view/time CLIP alignment；GPT-4V选择率按对应比较集合计；人评1–5量表覆盖appearance/structure/motion/text alignment/overall。每prompt优化时间/显存与数据集预训练预算分列。

**结果与消融：** CLIP32.32对4D-fy31.03；人评overall4.5对2.4，1–5量表；GPT-4V overall选择率43.19%。独立消融比较集合的完整模型77.3%，去global为7.4%、去local为10.3%，不同集合选择率分列。CT4D另用论文图及GPT-4V比较，overall preference80.7%，不具主表同一人群或匹配官方rerun。主表人评appearance4.8/structure4.2/motion4.6/text4.3/overall4.5。

**适用条件：** 固定face connectivity/UV限制真实拓扑变化，Poisson恢复最小二乘可积vertex配置，任意目标Jacobian可有残差，碰撞自由需另测。CLIP/视觉偏好与物理运动准确性分别验证；GPU requirement混合训练与单实例预算，128 GPU对one GPU不能直接推加速比。附录ARAP用平方L2范数，cotangent权重及拟合local rotation有几何条件；排序时保留source variant、rater与比较人群。

**版本：** ICML 2026正式正文，17页；首稿2025-06-30；观察arXiv 2506.24121v3修订2026-06-16；所读正式版发布日未注明，论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 会期] TIMI / ISG+SGU

TIMI: Training-Free Image-to-3D Multi-Instance Generation with Spatial Fidelity

**元数据作者：** Xiao Cai；Pengpeng Zeng；Ji Zhang；Heng Tao Shen；Jingkuan Song；Lianli Gao

**所读版署名：** Xiao Cai；Pengpeng Zeng；Ji Zhang；Heng Tao Shen；Jingkuan Song；Lianli Gao

[Paper](https://proceedings.mlr.press/v306/cai26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26n/cai26n.pdf)

**方法：** 将3D-to-image cross-attention投影到instance mask形成instance probability，在早期layer/step对空间加权negative-log separation objective反传；3D Gaussian平滑梯度，按alpha乘latent standard deviation约束peak，momentum0.9。generator权重固定，推理仍对attention objective求导。每mask权重沿latent tokens归一化，instance probability是投影到mask的attention mass；全局peak scaling约束momentum前瞬时更新，与独立per-instance几何敏感度度量分开。

**实验协议与预算：** Hunyuan3D2.0默认pipeline、Grounded-SAM mask；early layer l<=4、denoising step t<=15，alpha0.1、Gaussian sigma1.5、epsilon1e-6。主集合为30个3D-FRONT相邻多实例scene、20 real images、20 FLUX.1-Kontext stylized images；另500 cases给marginal95% CI，并用TRELLIS transfer测backbone依赖。

**数据与任务：** 30 synthetic3D-FRONT scenes、20 Real-Data images、20生成stylized images；另500-sample extended evaluation及TRELLIS transfer。scene/image/instance/sample分单位；扩展集确切构成、split overlap和主观研究参与人数未明确。

**指标：** scene/object CD及F-score；LCD为centroid集合的双向nearest-neighbor Euclidean距离；SSR=min(Npred,Ngt)/max(Npred,Ngt)度量数量一致。形状、位置、对应关系分别报告；marginal95% CI未提供paired-difference不确定性，保留总生成时间。

**结果与消融：** 30 scenes的SSR0.809对Hunyuan0.697，scene F-score0.458对0.450；59.2对54.2秒。scene CD0.0424高于MIDI0.0409。500 cases的SSR0.705+/-0.020对0.695+/-0.019，95% CI且无paired-difference interval；TRELLIS scene F-score0.221→0.273。component ablation的baseline→ISG-only→full SSR为0.697→0.674→0.809；ISG-only令object F-score0.339→0.351、scene F-score0.450→0.448。alpha0.2相对alpha0.1改善LCD0.598→0.523，但object CD0.0855→0.1001；默认设置是多指标折中。

**适用条件：** Training-free推理仍含mask、attention反传和额外计算；SSR数量一致需另配instance identity、geometry与placement。平滑需要latent-index到3D-grid的mapping，所读设置未给backbone-specific实现。保留几何退化和不确定性条件。

**版本：** ICML 2026正式正文，12页；首稿2026-03-02；观察arXiv 2603.01371v2修订2026-06-15；所读正式版发布日未注明，论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 会期] SceneSmith / Designer-Critic-Orchestrator

SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes

**元数据作者：** Nicholas Pfaff；Thomas Cohn；Sergey Zakharov；Rick Cory；Russ Tedrake

**所读版署名：** Nicholas Pfaff；Thomas Cohn；Sergey Zakharov；Rick Cory；Russ Tedrake

[Paper](https://proceedings.mlr.press/v306/pfaff26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pfaff26a/pfaff26a.pdf) · [Code](https://github.com/nepfaff/scenesmith)

**方法：** 房型→家具/墙顶→支撑面小物；designer修改、critic观测、orchestrator回滚。静态物走GPTImage1.5/SAM3/SAM3D，关节物从ArtVIP检索；碰撞投影优化后Drake重力稳定，分阶段压缩记忆。 agent与辅助VLM采用GPT-5.2，designer/critic high reasoning、planner low、辅助medium。rollback恢复scene state同时保留agent context；支持局部placement的SE(2) canonical frame。

**实验协议与预算：** 210prompt=179房间/31多房；205完整参与者、3051有效比较。Drake COL为对象穿透>1mm比率；STB在5秒/1ms步长下测<1cm位移及<0.1rad旋转，墙顶固定、地毯排除；baseline补V-HACD/统一密度物性。 独立机器人测试100scenes、300state judgments。 物性估计看6视图、19 material types，per-link masses受总质量约束、惯性按uniform density计算。V-HACD hull上限furniture128、wall/manipuland64、ceiling16；baseline统一density1000kg/m3。SNOPT只优化translations，separation tolerance1e-5m；gravity settling后移除fallen objects，记录保留数量。

**数据与任务：** SceneEval及room type/density/theme/multi-room补充prompt；ArtVIP articulated assets、generated static meshes、HSSD retrieval ablation。prompt、room、scene、object、participant和pairwise response分单位；on-demand synthesis本身不证明generator/policy训练数据完全独立。 210prompts中room为94 SceneEval、50 type、25 density、10 theme，另31 house；house比较仅适用支持multi-room的方法。

**指标：** pairwise realism/faithfulness，faithfulness排除ties后计算win-rate分母；SceneEval requirements、对象比例OOB、明确阈值下Drake COL/STB。NAV/ACC测scene usability，robot success和judge-label agreement分列；研究cost与concurrent-throughput time同时记录。 人类研究用two-sided binomial、28tests的BH FDR、95% Wilson CI；300 judge states中299一致，99.7% agreement与task success分别计量。selected agent碰撞检查的floor tolerance0.05m、当前manipuland/support tolerance0.02m是构建反馈配置接口，benchmark的1mm COL需独立evaluation调用。

**结果与消融：** 房间71.1物体，COL1.2%/STB95.6%；house STB79.8%。NoCritic偏好差异未显著且成本13.98→4.24美元，物体71.1→54.0；25并发/8L40S设置每scene平均3h26m vs1h40m。机器人成功16% vs退化12%，NAV97.6%。 NoCritic比较realism51.8%（CI45.2–58.4）、faithfulness47.5%（40.4–54.8）；未显著保留其power条件。研究setup designer占cost75.9%，mean13.98美元/3h26m的尾部max101.93美元/15h45m。

**适用条件：** 流程内含碰撞投影/Drake settling，关节物从ArtVIP检索。物性为估计，baseline统一密度与支持分类也影响仿真；稳定阈值和墙顶固定条件应随分数报告。NoCritic未显著不等统计等价；成本为论文研究设置，吞吐并发时长不当优化后的单scene延迟。生成新mesh未建立生成器/策略训练集完全去泄漏。 agent-feedback筛选、post-processing solver和最终benchmark evaluator按不同调用范围保存；fallen-object removal可能改变requested coverage。生成资产保留共享教师先验，检验训练重叠需asset/policy provenance。

**版本：** ICML 2026正式正文，69页；首稿2026-02-09；观察arXiv 2602.09153v2日期2026-05-30，所读正式版发布日未知。 论文集出版2026-09-29与会议2026-07分记。

**资源与许可:** 固定selected源码含asset router、physics工具/验证、碰撞工具和记忆摘要模板；MIT许可，生成服务和资产依赖分别配置。 固定8成员archive含MIT LICENSE，配置/完整生成服务与最终evaluation harness需分别核对。

## [2026-07 · 会期] SPADA / Test-Driven CAD Assembly

SPADA: A Verifiable Test-Driven Agent for Controllable Parametric CAD Assembly Generation

**元数据作者：** Keyou Zheng；Xuyang Su；Jiewu Leng

**所读版署名：** Keyou Zheng；Xuyang Su；Jiewu Leng

[Paper](https://proceedings.mlr.press/v306/zheng26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26q/zheng26q.pdf)

**方法：** spec抽取参数/接口/约束，inspect提供编译日志/几何/渲染，agent生成自测并修补；公开benchmark固定黄金verifier作最终评价，PR均分与严格APR分开。

**实验协议与预算：** OpenSCAD、CadQuery、Build123d的10000 part/1700 assembly任务，default Gemini-3-flash-preview。500-assembly反馈消融与100-part/100-assembly self-refinement subsets分别于full tests计量；200任务审计verifier tests，2000 surface points经ICP rigid alignment后测CD/HDD。 API配置temperature0、max output8192 tokens、每task wall-clock300秒，平均4.1轮；编译timeout默认60秒单列。正文的default backbone与同PDF200-task Qwen3-VL-30B-A3B/16-bit LoRA SFT/RFT/DPO适配实验分列。

**数据与任务：** SPADA-Bench-Verified源于公开human CAD programs，经过token-shingle LSH去重、executable filtering、description/interface rewriting及difficulty filtering。CADPrompt为独立benchmark。task、part、assembly、assertion和reviewed test各自计量；改写description后仍需检查source-code pretraining overlap。 200K executable-program候选池经筛选形成11700任务；part按OpenSCAD/CadQuery/Build123d为6824/2107/1069，assembly为1183/347/170。论文称逐task保存redistribution-compatible license metadata，实际资产许可/访问按发布包核验。专家研究100 assembly、5位专家、796 pairwise judgments；training适配200-task split独立于verifier audit的200任务。

**指标：** IR↓、IoU↑；CD为双向非平方Euclidean均值半和、HDD为最大最近邻距离，表尺度10^-3；PR为任务内测试均值，APR为可执行且全部benchmark测试通过的任务比例。

**结果与消融：** 全assembly APR20.4→41.9%、IR5.4→2.4%；parts APR52.3%。500assembly消融APR11.2→39.7%；CADPrompt IoU95.4%是另一任务。verifier审计200任务的测试准确率98.5%，不等200任务全通过率。 Table9按1–3/4–6/7+ constraints的620/710/370任务，APR52.4/40.1/27.6；同PDF200-task适配中one-pass SFT→RFT→DPO的APR6.5→9.5→11.0，SPADA loop对应20.5→22.0→23.0。

**适用条件：** agent自测与benchmark固定golden模板来源/用途分开，测试覆盖内通过不等完整制造认证。源程序LSH去重、描述改写和难度筛选不证明pretraining源码无重叠。ICP后的表面精度与绝对定位/装配关系分别评估，迭代/API预算另计。 spec会给未指定参数选可行默认值，需区分用户约束和模型补全默认。测试生成失败的minimal fallback仍需在固定benchmark suite下验收。temperature0的API设置应连同backend版本与wall-clock保存，不能据此推出跨服务逐字节确定性。

**版本：** ICML 2026正式正文，26页；所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。 首稿日期与规范arXiv ID未注明。

## [2026-07 · 会期] SAMT / Face-Specialized Mesh+Texture

SAMT: Generating Structured Avatar Meshes and Textures from a Single Image

**元数据作者：** Muyu Wang；Jianzhe Gao；Xingping Dong；Yujia Wang；Wenguan Wang

**所读版署名：** Muyu Wang；Jianzhe Gao；Xingping Dong；Yujia Wang；Wenguan Wang

[Paper](https://proceedings.mlr.press/v306/wang26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26bf/wang26bf.pdf)

**方法：** uniform/sharp-edge表面点由DoraVAE编码成2048个64维token；先通用assets预训练image-conditioned DiT，再联合优化backbone与rank32 LoRA适配脸mesh。生成azimuth0、+/-45、+/-90、180度的六视脸图；Powell按silhouette IoU优化全局scale/translation，逐视配对normal/canonical-coordinate render，再super-resolution与UV baking。 DINOv2条件图为518x518。uniform与sharp-edge两套点分别取16384，先经各自FPS anchors/cross-attention再合并。对齐优化只含positive scale和translation，依赖canonical frontal orientation；每个视图的normal/canonical-coordinate map与对应face prior配对。

**实验协议与预算：** 从Ava-256、FaceScape、NPHM整理35K watertight heads，覆盖1300+ identities与每身份20+ expressions。joint adaptation backbone LR5e-6、LoRA2e-4。50例测无GT point/image/text similarity；RenderMe-360样本测CD和F1、threshold0.01。texture比较固定无纹理mesh与input image；冻结backbone的LoRA与joint optimization分列。 AdamW采用cosine schedule。正文给脸域35K mesh，通用Objaverse-XL预训练与脸域适配分别计；所读设置未给epochs、batch、GPU和端到端时延。

**数据与任务：** Ava-256、FaceScape、NPHM供35K cleaning/cropping/watertight head meshes及multi-view images；identity与expression mesh分单位。五十例portrait测similarity，RenderMe-360测geometry，选用test数量未注明。所读设置未给完整identity-level leakage control、expression split与license/access记录。 head mesh通过cleaning、torso cropping、completion确保watertight，再统一scale/坐标。portrait相似度中的文字由GPT-5.2生成；来源许可和identity-overlap需沿原数据集分别检查。

**指标：** Geometry CD和F1 threshold0.01；ULIP/Uni3D point-cloud到image/text similarity。固定mesh texture测CLIP、FID-CLIP、CMMD与ArcFace distance，ArcFace越低identity越近。GT geometry与无GT semantic populations分列。

**结果与消融：** Geometry CD0.105对TRELLIS2 0.116、F1 0.216对0.183，Uni3D-I0.323对0.327。冻结DiT LoRA的CD0.116，joint rank32为0.105。固定mesh ArcFace0.316对Hunyuan3D2.1 0.329；alignment-only0.324、multi-view-prior-only0.319。 Table3中无adaptation/DiT-only/frozen-rank32/joint-rank16/joint-rank64/joint-rank32的CD为0.120/0.110/0.116/0.115/0.108/0.105。Table4 foundation→full的CLIP/FID-CLIP/CMMD为0.823/33.410/2.985→0.839/32.211/2.805。

**适用条件：** 所选训练同时更新backbone与LoRA；单图接口后包含multi-view generator、alignment、texture diffusion、super-resolution与UV baking。structured geometry与固定animation rig/对应topology需分别核验。directional illumination会烘焙进texture，occlusion/extreme profile影响未观测surface；relightable PBR与完整identity-disjoint evaluation另设要求。 Powell的silhouette目标检验projection alignment；单独保留identity distance和无纹理geometry，便于判断相似度变化来自pose/scale配准、域适配还是texture。

**版本：** ICML 2026正式正文，12页；所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。 首稿日期与规范arXiv ID未注明。

## [2026-07 · 会期] HiCAD / CMTA+SARL

Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning

**元数据作者：** Qingwang Zhang；Jiahao Li；Xiangdong Zhou

**所读版署名：** Qingwang Zhang；Jiahao Li；Xiangdong Zhou

[Paper](https://proceedings.mlr.press/v306/zhang26de.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26de/zhang26de.pdf) · [Code](https://github.com/zqwlearning/HiCAD-Code)

**方法：** 从CadQuery、rendering与geometric attributes创建complete descriptions，随机删句得到partial descriptions；交错训练sketch-only、complete-text、sketch+partial-text、sketch+complete-text SFT。GSPO每query采十个program，valid reward为0.2/(1+face-graph GED)+0.8*IoU，invalid execution为-0.1。 CTD由Qwen3-VL-32B读取code/render/geometric attributes，最长300 tokens。PTD对M句取k均匀分布于1至M-1，随机删除k句且保持余句次序；GSPO采用length-normalized sequence ratio与组内reward normalization。

**实验协议与预算：** Qwen3-VL-4B起点，四A100-80GB上两SFT epochs，LR从1e-5降至RL的1e-6。DINOv3 similarity>0.99去重，保留DeepCAD train/val/test82075/4536/4015。100 human sketches由选中test-object rendering手绘；specialist同数据适配，general VLM用two-shot。 每device SFT batch8，warmup10%、BF16、DeepSpeed ZeRO3；visual encoder冻结，projector及LLM更新。SARL每task选20000样本，GSPO其余参数沿默认。general VLM仅评500随机test样本，2-shot从独立500条training knowledge base按DINOv3或CodeBERT检索。CAD-Coder从头训，Cadrille沿已RL训练weights继续适配，baseline初始化分记。

**数据与任务：** HiCAD扩展DeepCAD/CAD-Recode，加入synthetic sketches、complete descriptions与删句partial descriptions。82075/4536/4015是train/val/test entries，模态数量分开；human drawings为100 known test objects。sketch embedding去重是一项控制，完整design-family leakage equivalence需另核。 sketch画布512x512，HLR visible edges绘线，hidden edges参与framing。论文Algorithm1每polyline Subdivide/Jitter；固定作者工具的jitter为opt-in、默认False，实验preprocessing launch、seed和实际输入文件需对应。selected data loader直接读已发布PTD，不在test动态删句。

**指标：** IoU↑、IR↓、CD×1000 mean/median↓、face graph GED reward

**结果与消融：** 草图+部分文本IoU76.03/IR0.42%，vs CMTA72.39/1.07%；真人草图IoU43.27/IR3.00%，加完整说明73.37/0.00%。同一消融的单文本medianCD0.29→0.30，收益按指标保留。 主表sketch-only IoU/IR69.49/0.37与ablation full69.09/0.22分别记录；CTD-only主表74.27/0.17与ablation73.79/0.30也分别记录。

**适用条件：** 删句模拟incompleteness，真实design intent分布需单独评估；complete descriptions用GT code和geometry。graph adjacency与volume overlap测结构/几何，mechanical function和equivalent feature history另设要求。主表/消融单模态值按来源分开；human sketches是known rendered targets的重画。 general VLM的test子集、specialist数据规模及初始化影响跨模型排序；匹配test IDs后比较。人类sketch是已知target的图像重画，开放设计意图需另设用户任务及约束可接受性评测。

**版本：** ICML 2026正式正文，15页；所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。 首稿日期与规范arXiv ID未注明。

**资源与许可:** 作者固定commit 839b9b2992ed9b9aa4a5b49009ecaabc0f6245e9的selected5文件覆盖README、inference、data loader、PTD和sketch工具；未包含CMTA/SARL trainer或完整GED/IoU reward。所选archive无LICENSE成员，依赖/模型与数据条款分别核对；只作源码阅读。

## [2026-07 · 会期] DoSs / Superquadric Diffusion

Rethinking 3D Shape Generation: Diffusion over Superquadrics

**元数据作者：** Zhiyang Liu；Wanze Li；Yuwei Wu；Chengran Yuan；Jiawei Sun；Rui Zheng；Marcelo H Ang Jr

**所读版署名：** Zhiyang Liu；Wanze Li；Yuwei Wu；Chengran Yuan；Jiawei Sun；Rui Zheng；Marcelo H Ang Jr

[Paper](https://proceedings.mlr.press/v306/liu26eo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26eo/liu26eo.pdf)

**方法：** 每个128 slots存translation、6D rotation、axis lengths、two shape exponents和existence，共15个float32值；zero padding和existence保留变长cardinality，volume sorting抑制permutation歧义。去噪后解析采primitive surface、剔除overlap内点，再FPS；clamping参数支持约束采样。

**实验协议与预算：** ShapeNet Chair/Airplane/Car先Marching-Primitives拟合。category-specific模型4000 epochs、batch64、一RTX4090，每类约2小时/2GB；采样100步、batch1，解码2048表面点。表中计时来源混合，baseline多为RTX3090而训练/setup为RTX4090。Adam LR1e-4，existence threshold0.5；另class-conditioned joint模型约8000 objects、一RTX4090训练6小时，每类评1000个生成objects，category index经3-layer MLP。

**数据与任务：** ShapeNet Chair/Airplane/Car的预拟合primitive decomposition；所读主设置未给per-category train/test数和资产级拟合质量过滤。Airplane/Chair/Car提取primitive数P90为17/36/38，max52/123/100，均低于128-slot cap；joint模型约8000训练objects与逐类数量分开。许可/访问按ShapeNet，primitive fitting和label error属预处理。

**指标：** 基于CD的1-nearest-neighbor accuracy以接近50%为佳，coverage越高越好；diffusion-state bytes和denoising time分列，point sampling/overlap filtering影响分布指标。

**结果与消融：** 128x15 float32为7680 bytes即7.5 KiB，表标约7 KB；所述设置去噪0.6秒。Chair 1-NNA/COV53.80/51.31对DiT-3D49.11/52.45，Airplane61.92/46.77。Chair existence消融1-NNA93.32→58.36，最终volume-ranked模型53.80。joint模型Chair/Airplane/Car的1-NNA/COV为55.70/50.19、60.20/45.36、61.11/47.78。Table2最终Chair COV51.31，邻近sorting文字为51.13，保留来源层次，引用标明表值。

**适用条件：** 有界光滑primitive词汇限制thin structure、sharp edges和复杂topology，参数非唯一与拟合误差影响监督。0.6秒未含primitive fitting及任意分辨率采样/FPS；硬件混合时分列计时，不能作受控全链排序。Gram-Schmidt需非零且非共线向量，过度clamping可退化assembly。

**版本：** ICML 2026正式正文，18页；首稿2026-06-08；观察arXiv 2606.08957v1修订2026-06-08。 所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 会期] ZoneMaestro / Zone-Graph+Z-GRPO

Orchestrating Spatial Semantics via a Zone-Graph Paradigm for Intricate Indoor Scene Generation

**元数据作者：** Meisheng Zhang；Shizhao Sun；Yang Zhao；Ziyuan Liu；Zhijun Gao；Jiang Bian

**所读版署名：** Meisheng Zhang；Shizhao Sun；Yang Zhao；Ziyuan Liu；Zhijun Gao；Jiang Bian

[Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf)

**方法：** Zone inventory→intra-zone graph→global topology→boundary；GT场景反向生成monologue，SFT与边界/区域凸包/资产voxel碰撞奖励GRPO两轮交替，筛选RL布局回灌。

**实验协议与预算：** Zone-Scene10K=8500/500/1000，InternScenes来源不交叠；8A100 Qwen3-8B，两轮各SFT2epoch/GRPO40步。SCALE由22050图像/指令筛至824，生成时只文字。人评排序10人，独立指令研究30评者/20case。 RL从训练集取5120例、每cycle2560。 同PDFTable11：SFT global batch8/gradient accumulation8，GRPO batch32/group8，AdamW SFT1e-5/GRPO5e-6、KL0.04，boundary/zone/collision weights1.0/0.5/2.0。two alternating cycles与self-distillation rounds3分别列出，需schedule对应后核总预算。

**数据与任务：** Zone-Scene-10K/InternScenes；SCALE824 SCALE附录greedy text-embedding-3-large去重threshold0.8，正文写CLIP；还含cache augmentation及balanced sampling。最终824=563 geometry constraints+261 controls，focus235/149/129/104/82/75/50合824；Table10中间dedup counts合1324，original行合22043，与raw22050及最终824分别保留阶段/来源。

**指标：** OOB/Col为体积数值↓（所读主表未注明统一量纲）、物体数；GPT4omini六维1–10分、人类名次↓；0.05m占据网格NAV/WFR/ACC/MCW/REACH/E-NAV；生成成功和LLM调用。

**结果与消融：** SCALE OOB/Col0.09/0.04、23.35物体、98.7%生成成功/一次LLM调用；ACC0.43低于ReSpace0.56，NAV0.97低于部分baseline1.00。30评者/20case指令研究Avg88.3%、κ0.63，与10人偏好排序分开。 Table4 zone-SFT→full asset count30.96→23.35、OOB0.21→0.09、collision0.13→0.04、Structure6.23→5.19；Table5去collision reward使Col0.04→0.11。Table6 ReSpace同数据retrain的average5.81→6.09，Table7独立50-case stress的full average6.57。

**适用条件：** 边界由zone布局推导，与给定精确固定建筑壳的任务条件分开。调用次数不含资产检索/渲染/训练总成本。逆推monologue是GT派生监督，非观测真实推理；生成图像和VLM筛选不验证物理可行性。体积罚、占据网格和机器人任务成功使用不同单位/端点。 architecture derivation与固定building shell条件不同；reverse-engineered narrative是GT布局监督。CLIP/text embedding阶段、raw/中间/最终ID与distillation schedule保持明确配置条件，防止把不同采样群体作共同分母。

**版本：** ICML 2026正式正文，49页；首稿2026-05-04；观察arXiv 2605.02537v1日期2026-05-04，所读正式版发布日未知。 论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 发表] LabBuilder / LabForge+LabGen

LabBuilder: Protocol-Grounded 3D Layout Generation for Interactable and Safe Laboratory

**元数据作者：** Jianbao Cao；Zhangrui Zhao；Bohan Feng；Zixuan Hu；Rui Li；Haiyuan Wan；Chenxi Li；Jingyuan Li；Wenzhe Cai；Lei Bai；Wanli Ouyang；Lingyu Duan；Di Huang；Minting Pan；Sha Zhang；Xinzhu Ma；Shixiang Tang；Dongzhan Zhou

**所读正式版署名：** Jianbao Cao；Zhangrui Zhao；Bohan Feng；Zixuan Hu；Rui Li；Haiyuan Wan；Chenxi Li；Jingyuan Li；Wenzhe Cai；Lei Bai；Wanli Ouyang；Lingyu Duan；Di Huang；Minting Pan；Sha Zhang；Xinzhu Ma；Shixiang Tang；Dongzhan Zhou

[Paper](https://proceedings.mlr.press/v306/cao26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26ad/cao26ad.pdf) · [Code](https://github.com/che-0212/LabBuilder)

**方法：** LabForge把资产几何/语义/风险注释和检索上下文编译成协议；LabGen房间→桌面初始化，FastRepair几何修复与LLM pose调整，先减硬违规数、同数时增分才接受。以机器人半径膨胀占据栅格、A*诊断端点/边界/断连，再同步移动工作台及桌面物体；布局与策略导航分开评。

**实验协议与预算：** 同30筛选实验/注释资产池；Holodeck+额外给相同结构协议，其他baseline导航按其接口不适用。知识库176实验室实体与30流程任务分开。规划半径0.3m，策略成功阈值0.5m；步骤转换/整协议导航分列，停止可按可达/平台期/迭代上限，预算随运行记。

**数据与任务：** LabForge176注释实体含试剂/仪器/房间设施，非176独立mesh；实验库七类反应，benchmark30流程。KB条目/所需资产/生成布局/转换/策略episode分别计；主比较表未列重复生成次数、独立holdout和完整资产许可清单，按来源版本记录上游访问权。

**指标：** OB/CN为每布局违规数；Asset为场景全部所需资产齐全的二值均值。Step Nav聚合有序转换，Prot.Nav要求全过；化学分数先乘资产齐全再跨场景平均，附录另有几何eligible、关键类worst-three和储存/玻璃平均。语义0–10；策略SR/SPL目标0.5m。

**结果与消融：** OB/CN0.07/0.17、资产0.833、步骤0.966、整协议0.867。去导航细化步骤/协议0.870/0.533，OB/CN仍0.07/0.17；NavDP SR/SPL0.439/0.367→0.517/0.446。Glass0.364；细化Flam/Glass从0.736/0.367变0.725/0.364，导航提高与各约束取舍同时保留。

**适用条件：** 模型内布局几何、注释风险关系和导航条件分别解释；设备规格/机械臂操作/法规覆盖/实体执行另需验证。A*可达与学习策略成功是不同端点；资产和导航独立平均不能确定联合成功率，需同场景结果。baseline不适用格与零分区分。 当asset与protocol-navigation率使用相同场景总体时，联合通过率的Fréchet界为max(0,a+b−1)至min(a,b)；以0.833与0.867代入约为0.700–0.833，受报表舍入影响。相乘需要额外独立性假设，step-weighted的0.966不能代替场景级protocol率。

**版本：** ICML 2026正式正文，29页

## [2026-07 · 会期] HIVE-3D / Hierarchical Voxel SR

HIVE-3D: Hierarchical Voxel Enhancement for High-Quality 3D Scene Generation

**元数据作者：** Bin Zang；Wenting Zheng；Xiaoliang Luo；Zhiyuan Fang；Shi Li；Lvchun Wang；Wei Yu；Yi Zhao；Tian Xie；Yuchi Huo；Rengan Xie

**所读版署名：** Bin Zang；Wenting Zheng；Xiaoliang Luo；Zhiyuan Fang；Shi Li；Lvchun Wang；Wei Yu；Yi Zhao；Tian Xie；Yuchi Huo；Rengan Xie

[Paper](https://proceedings.mlr.press/v306/zang26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zang26c/zang26c.pdf) · [Code](https://github.com/xbdff/HIVE-3D-Code)

**方法：** 先TRELLIS生成coarse scene；Florence2/SAM2产生hierarchical image regions，cross-attention将mask映射到sparse voxel components。冻结structure-flow，训练projection/cross-attention adapter注入coarse voxel及增强crop；Amodal3R补遮挡component，scale估计/RANSAC放回coarse layout。attention matching平均head0/4/12；coarse64³ voxel编码16x16x16x8后reshape为16个2048维token。scale取新旧surface到centroid平均距离比，再用FPFH/RANSAC无缩放rigid registration。

**实验协议与预算：** 10000 Objaverse-XL训练assets，每asset24 views，4 RTX4090；image condition518x518，sparse VAE编码coarse voxels。3D-FRONT及real photographs测single-image scene，recursion depth与voxel condition分别消融。主设置未给精确评测数/训练步，正文内附录补训练schedule：100000 iterations、total batch24、4 RTX4090约3 days，AdamW LR1e-4/decay1e-2、CFG dropout10%、EMA0.9999。RANSAC voxel0.0156、normal radius0.0312、FPFH radius0.0780、200 neighbors、correspondence threshold0.0234、edge similarity0.9、3-point sample、100000 iterations/confidence0.999。

**数据与任务：** Objaverse-XL10000训练assets、每asset24 rendered views；3D-FRONT和real scene photographs用于评测。assets、image-voxel pairs、scene components与完整scene分单位。

**指标：** scene CD、F-score、volumetric IoU及average scene-generation time；rendered SSIM/PSNR/LPIPS/CLIP用于visual ablation，registration appearance与显式transform error/物理有效性分列。

**结果与消融：** TRELLIS→作者模型CD0.0038→0.0035、displayed F-score81.29→84.34，但IoU0.8603→0.7449，主表runtime6.3→36.5秒。depth1→3使PSNR10.13→11.89、LPIPS0.38→0.41；独立voxel-SR消融LPIPS0.35对无SR0.38。附录runtime node/depth1/1→4/2，segmentation+SR0.00→19.35s、generation59.3→98.1s，所述scope包含loading/initialization；与主表36.5s平均的population/cache/timer对应另核，列有重叠时不能直接相加。image-space SSIM/LPIPS0.79/0.33对TRELLIS0.80/0.31，PSNR13.39对13.31。

**适用条件：** 检测、分割、crop增强、completion、registration带来误差和成本；局部细节需另验occupied volume与物理placement。初始coarse layout可保留全局错误，scale/registration是实际流程，recursion depth同时改变detail和预算。作者release的public demo说明flat-root component configuration；论文recursive hierarchy需独立对应release/experiment。主表与含initialization的附录runtime按各自scope理解。

**版本：** ICML 2026正式正文，19页；首稿2026-07-15；观察arXiv 2607.13468v2修订2026-08-10。 所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。

**资源与许可:** 作者project链接HIVE-3D仓库，含hive_3d、trellis及Gradio实现目录；public demo说明flat-root scene输入，SAM2/Grounding DINO及可选HYPIR。根许可为PolyForm Noncommercial1.0.0，bundled components/models各有条款；固定commit覆盖、recursive composition、训练launch和依赖覆盖另核。

## [2026-07 · 会期] GIFT / Geometric Feedback Tuning

GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback

**元数据作者：** Giorgio Giannone；Anna C. Doris；Amin Heyrani Nobari；Kai Xu；Akash Srivastava；Faez Ahmed

**所读版署名：** Giorgio Giannone；Anna Clare Doris；Amin Heyrani Nobari；Kai Xu；Akash Srivastava；Faez Ahmed

[Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf)

**方法：** CAD-Coder按8/16/32/64/128预算采CadQuery程序，用training STEP geometry验证。0.9<=IoU<0.99候选作为原图新target；0.5<=IoU<0.9 near miss重渲染为input、配原GT program。联合原始/alternative/denoising likelihood，执行offline supervised bootstrapping。

**实验协议与预算：** GenCAD-Code/DeepCAD用163K训练image/program pairs、8K test，另400 realistic OOD images；训练集扩约370K。最多10 epochs，连续两次epoch无提升early stop，通常3–4收敛。执行程序，按inertia-tensor trace居中/缩放、align principal axes，再取axis permutations最大IoU。single-sample generation与GT-oracle best-of-k分列。 Table12训练配置为AdamW LR2e-5、cosine、每GPU batch4、BF16、8 A100 80GB；其中IN test精确列7355，正文概述8K，保留两层来源。Appendix F从80000训练images出发，在29组temperature/top-p配置下生成约1000000 raw programs，再分FULL/FAIL/SRS与balancing。

**数据与任务：** GenCAD-Code/DeepCAD含163K训练、8K测试image/code pairs；约370K augmentation examples、400 OOD image cases。生成program及near-miss render增加examples，独立source designs按原设计ID计。所读设置未明确完整design-family leakage/access/license记录。 Table11五预算input数量10000/10000/40000/10000/10000，选后program数量10000/20000/120000/60000/120000，后者合计330000；这些阶段计数与最终370K augmentation总数分列。Appendix F写SRS只留single best，正文/Algorithm1允许区间内每candidate入集，且边界0.9包含性写法不同；实际selection、balancing、设计ID和7355测试子集需逐阶段对应。

**指标：** 惯性归一化及principal-axis permutations后的IoU-best；各sample budgets平均geometry quality与oracle best-of-k。BLEU/METEOR/ROUGE测program-string similarity，与可执行geometry分列；每值保留table及sampling population。 所述约80%是达到所示质量的inference候选预算变化；分列offline采样、CAD kernel CPU验证与training成本。IoU阈值通过同一geometry normalization计算。

**结果与消融：** Table2单采样IoU0.698→0.779、十采样0.807→0.819；Table3另给GIFT单采样0.777、十采样0.820；Table4跨方法单采样SFT0.691/GIFT0.782。各表值分开，差异原因未明确，不混作同一实验数列。 同页Table5中SFT0.698、naive AUG0.710、GIFT-REJECT0.742、GIFT-REJECT+AUG0.745、GIFT-FAIL0.761、GIFT0.782，表间0.732/0.742等差异保留各自标签。

**适用条件：** 离线候选生成与CPU CAD验证有一次性成本。近错渲染配原GT是去噪目标，输入几何与GT不要求完全相同。IoU-best居中、惯性尺度归一化及主轴排列取最大，绝对方向/尺寸另评。best-of-k需GT oracle，不代表无GT部署选择能力；各表单次结果不一致处保留，程序意图/可维护性需独立指标。 从训练STEP取得的几何反馈有明确监督来源。复现输入增强时应保留near-miss shape与原GT design的配对ID；可先比较相同base model、训练token与kernel调用预算，再比较single-shot输出和oracle曲线。

**版本：** ICML 2026正式正文，35页；所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。 首稿及观察arXiv2603.27448v1日期2026-03-28；正式首面Anna Clare Doris，元数据Anna C. Doris分层保留。

## [2026-07 · 会期] CG-MLLM / TokenAR+BlockAR

CG-MLLM: Captioning and Generating 3D content via Multi-modal Large Language Models

**元数据作者：** Junming Huang；Chi Wang；Letian Li；Guangkai Xu；Donglin Huang；Hao Chen；Qiang Dai；Weiwei Xu

**所读版署名：** Junming Huang；Chi Wang；Letian Li；Guangkai Xu；Donglin Huang；Hao Chen；Qiang Dai；Weiwei Xu

[Paper](https://proceedings.mlr.press/v306/huang26be.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26be/huang26be.pdf) · [Code](https://github.com/dreaming-huang/CG-MLLM)

**方法：** TokenAR/BlockAR由Qwen3-VL初始化，以mixed causal/block-bidirectional attention支持顺序text及parallel geometry block，block内geometry token共享position index。冻结64维Hunyuan3D-2.1 SpatialVAE、downsampling factor20，latent block生成geometry，另由Hunyuan material generator给材质。

**实验协议与预算：** LLaVA-OneVision图文任务与Trellis500K/高aesthetic Objaverse++/MIX geometry训练，Toys4K holdout；16 H20，geometry512→4096 tokens、condition dropout0.9→0.1、LR1e-4→5e-5。采样50 steps/CFG7.5；100 questionnaires约2400 evaluation points，不推100独立参与者。主训练max sequence budget36864→51200；独立8-GPU cost table固定每GPU20480 tokens，geometry512→4096时total samples300→100、3D samples118→32，memory75→43GB带batch条件。

**数据与任务：** Trellis500K与Objaverse++/MIX geometry assets、LLaVA-OneVision图文、Toys4K heldout。asset/rendered image/short synthetic caption/questionnaire/rating分单位，完整资产级leakage audit未给。Objaverse++筛aesthetic score3；初始预采124928 uniform及124928 importance points，最终只用uniform points。数据源许可/访问与模型仓库分开。

**指标：** rendered p-FID/p-KID越低越好，CLIP-IQA+、MUSIQ、CLIP alignment、人评越高越好；captioning用BLEU-1/ROUGE-L/METEOR，image-input与3D-latent-input组分开。

**结果与消融：** p-FID12.55对ShapeLLM-Omni13.11、TRELLIS7.36；CLIP alignment84.47对Hunyuan3D-2.1的85.11。image-input caption BLEU-1为13.51对Qwen3-VL-2B3.13，独立3D-latent-input3D-LLM为16.91；geometry-token512→4096消融p-FID15.61→12.55。inference table的geometry512/4096/5120 tokens为12/35/45秒、9/11/12GB，与8-GPU training-step table分母不同。

**适用条件：** material由外部generator提供；image captioning与latent-geometry captioning的输入信息不同，训练caption多为短合成文本。固定每GPU token预算时geometry tokens增加会减batch，memory趋势按匹配batch解释；AdaLN/importance-point负结果限所测配置。

**版本：** ICML 2026正式正文，16页；首稿2026-01-29；观察arXiv 2601.21798v2修订2026-05-15。 所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。

**资源与许可:** 作者project链接CG-MLLM仓库；所见root有modeling、hy3dshape、PointBERT、inference及training相关路径，project所链tree README说明inference release。root列Apache-2.0，BAGEL/Hunyuan组件另有条款。geometry-latent captioning、可选PointBERT与image-input的接口分开，固定commit/checkpoint和训练覆盖需分别核对。

## [2026-07 · 发表] A3PL / GCO

Bridging Tokens and Geometry: Token-wise 3D Supervision for CAD Generation

**元数据作者：** Yijia Guan；Jianhua Sun

**所读正式版署名：** Yijia Guan；Jianhua Sun

[Paper](https://proceedings.mlr.press/v306/guan26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26g/guan26g.pdf)

**方法：** A3PL通过拉伸/scale/rotation/translation将草图参数提升三维点；Eq2用目标token数值乘其预测概率。草图损失给目标拉伸，拉伸损失每次仅替换一个目标参数；ESAug采样其他合法上下文。GCO训练遮结构token loss、推理确定性补全，数值CE与点损失分别保留。

**实验协议与预算：** 五个DeepCAD来源任务/模型：DeepCAD序列、Text2CAD/CADFusion文本、Drawing2CAD SVG、DeepCAD-LFA点云；8RTX3090，各基线原设置。两几何权重10，ESAug概率分别0.7/0.5/0.1按任务配置；主设置未列统一成员划分、N或CD无效输出eligible规则。 附录D在同一正式PDF内给出分任务预算：DeepCAD用Adam/0.001、2000步warmup、1000 epochs/batch512；Text2CAD用AdamW/0.001、160 epochs/batch512、最长512 tokens，双方均只用expert-level prompts。Drawing2CAD用Adam/0.001、200 epochs/batch512、2000步warmup。CADFusion以LLaMA-3-8B和1024 tokens为基础，LoRA rank/alpha均32；AdamW/1e-4、40 epochs后接5轮“5 epoch视觉反馈+1 epoch序列学习”，batch8。DeepCAD-LFA用8192点、KNN16、decimation4、4层32/128/256/512维LFA及8层decoder，AdamW/0.001、150 epochs/batch128、前15 epochs按曲线数渐进、ExponentialLR0.999。

**数据与任务：** 五任务共享DeepCAD来源，非五套独立来源语料；输入模态/表示分别记录。新实验保留规范对象ID、预处理、划分、文本/视图衍生和上游权利；确切split计数及CD无效样本处理留未知字段。 正式PDF附录G按曲线数分层：1–10为easy、11–20为medium、超过20为hard；test约5.8k/1.5k/0.7k条。它们是同一test的复杂度分组，不能据此反推出各任务训练集规模或跨衍生集去重。

**指标：** primitive/extrusion F1、mean/median CD显示×10^3、IR；表示不同的DeepCAD/Drawing2CAD baseline F1空格与0分区分。语法符合、实体可执行、设计忠实度分开，距离采样/norm/invalid处理随协议记录。

**结果与消融：** Text2CAD mean CD30.50→22.78、IR3.57→1.96；Drawing2CAD108.80→21.59、IR20.31→1.52。Table3取整DeepCAD CD：baseline7.1、A3PL单8.9、GCO单9.6、组合6.8；CADFusion GCO21.4差于baseline20.8，组件语法收益与几何收益不逐项单调。

**适用条件：** Eq2目标概率/数值乘积与全词表数值期望定义不同；训练需要配对目标几何，推理不提供GT。确定性结构填充之外，数值参数、实体执行和设计意图另检。点代理覆盖特定草图/拉伸参数，组件收益依任务及组合而变。

**版本：** ICML 2026正式正文，20页

## [2026-07 · 会期] 3D MeanFlow / PointPlug

3D MeanFlow: One-Step Point Cloud Completion and Generation via Average-Velocity Transport

**元数据作者：** Haowen Zhong；Jiujun Cheng；Haowen Wang；Chao Wei；Lu Yang；Qichao Mao；Shangce Gao

**所读版署名：** Haowen Zhong；Jiujun Cheng；Haowen Wang；Chao Wei；Lu Yang；Qichao Mao；Shangce Gao

[Paper](https://proceedings.mlr.press/v306/zhong26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26b/zhong26b.pdf)

**方法：** permutation-equivariant网络学习interval-average velocity，以JVP构造stop-gradient consistency target并加Chamfer shape正则；one-step X0=X1-vbar，可few-step composition。PointPlug用completion前proposal feature预测收益，每frame最多two个car RoIs，completion几何仅refit box/score。completion mask抑制observed-point更新；附录256维invariant prior，pointwise decoder宽3→128→256→512→256→128→3；JVP state/time-pair/prior tangents为(v_miss,0,1,0)，prior固定。

**实验协议与预算：** ShapeNet Airplane/Chair/Car各训练独立模型；每test shape20 partial views、每view200 visible points、输出2048 points并对partials平均。自有batch-1/A800逐shape forward时间与主表继承baseline时间分开；nuScenes/KITTI car-only completion测完整pipeline逐frame延迟。Adam LR1e-4、beta1=0.5、decay0、LR factor0.998、clip1、batch64/2500 epochs、decoder EMA0.9995。附录匹配A800/batch1/2048-point rerun中PointFlow/PVD/DPF-Net/PSF为0.184/20.37/0.227/0.061s，3DMF为0.005/0.013s。PointPlug逐detector训练ACG，附录inference同时列pre-completion BEV-IoU和独立predicted-IoU feature；前者runtime reference/estimator及train/test feature mapping需明确，才能验证无oracle部署条件。

**数据与任务：** ShapeNet分category train/test shapes，每test shape有20个200-point partial、2048 output points；nuScenes validation/KITTI test测detection。shape/partial/frame/proposal-RoI分单位。footprint table给2458 training shapes/352 test shapes、该配置8.5 training hours，未注明是全部类别合计。CID normalization用training split统计，各detector独立CID/ACG；frame/scene分离与runtime feature可用性是比较条件。

**指标：** completion CD按x1000、EMD按x100显示，越低越好；unconditional generation1-NNA接近50%为佳。detection用AP/NDS及完整逐frame延迟，逐shape sampling forward另计。

**结果与消融：** one-step0.005秒，Airplane CD0.639对PointFlow0.403；five-step0.013秒/CD0.369。FSHNet pipeline123→129ms、mAP68.1→68.5，completion cap K=3时mAP67.9。shape-loss lambda0→2令one-step Car CD1.529→1.224，lambda5退化1.431。ordering stress的1NFE CD matched1.224、10随机输入permutations为1.225+/-0.002；order-sensitive baseline1.276→1.640+/-0.429。Car step消融5/10/100 steps对应CD0.975/0.982/1.235、13/27/189ms，NFE更多并非各指标单调改善。

**适用条件：** one-step质量随category/metric变化；学习average-velocity是近似，训练恒等式需另验实际轨迹精度。point sets不含mesh connectivity/texture，跨论文时间硬件各异。PointPlug需已有proposal、保持scene point cloud，50m外改善与nuScenes官方0-50m aggregate分开。completion文字称velocity supervision仅missing points，pseudocode却将unmasked v target传给抽象metric，需实际loss mask；主文与附录time-pair sampling需同一明确sampler。inference feature vector保留pre-completion BEV-IoU，需runtime可观测估计或reference，报告的detection收益本身不能证明该访问条件。

**版本：** ICML 2026正式正文，29页；首稿日期未注明。 所读正式版发布日未注明；论文集出版2026-09-29与会议2026-07分记。

## [2026-07 · 期刊出版月] Nexus

Nexus: Native Mesh Generation with Diffusion

**元数据作者：** Wang, Hanxiao；Liu, Ying-Tian；Guo, Yuan-Chen；Feng, Qi-Yuan；Zou, Zi-Xin；Liang, Ding；Zhang, Biao；Cao, Yan-Pei

**所读版署名：** Wang, Hanxiao；Liu, Ying-Tian；Guo, Yuan-Chen；Feng, Qi-Yuan；Zou, Zi-Xin；Liang, Ding；Zhang, Biao；Cao, Yan-Pei

[Paper](https://doi.org/10.1145/3811344) · [PDF](https://arxiv.org/pdf/2607.13563)

**方法：** 按八叉树深度分解顶点分布，一个共享flow网络在每个已占据parent上预测8个child占据，以depth embedding/3D RoPE及点云VecSet或图像DINOv3作条件，叶中心为9bit量化顶点。拓扑VAE用vertex–face关联图和交替SAGEConv/Transformer编码，再分开edge/face embedding：edge判据space²−time²>0，face以空间/时间平方三角面积差>0验证。顶点条件的latent flow生成拓扑，先恢复边，再查闭合3-cycle并验face，避免全triplet枚举；face仅在已确认边上接受。 edge与face使用分离的embedding channels，分别计算一阶space²−time²与二阶三角形area²差；训练edge候选按TP/TN/FP/FN分组等权，face用全positive及采样negative。edge-first闭合三环只约束face-edge相容，manifold/方向与closure另设检测。

**实验协议与预算：** 训练约1M个Objaverse/XL mesh（<20K faces），留出500 Objaverse和900 Toys4K（<4K faces）。点条件8192表面点+normal，图像512×512；评测bbox归一[-1,1]后采50K表面点。32A100训练vertex400K、topologyAE50K、topologyflow200K步；每树层DPM-Solver20步，topology另20步。主文称≤20K faces约60s/单24GB GPU，树层、拓扑、orientation后处理与完整预算需分别计。用户研究1221个成对comparison，单位与参与者/资产数分开。

**数据与任务：** 约1M Objaverse/ObjaverseXL训练mesh按<20K faces筛选，Objaverse测试500取自非训练部分；Toys4K测试900且<4K faces，作者称两测试集均不入训练。数据资产逐项许可、跨库内容去重和validation拆分未完整列出。真实图主要为定性，50随机图生结果为展示样本，不当独立几何GT测试集。正式入口DOI10.1145/3811344，ACM TOG45(4)Article71，出版元数据2026-07-03；所读arXivv1为2026-07-15/13页，registry页码1–14与该PDF分页分开。论文CC BY4.0，数据/代码/模型采用独立条款；Code入口空。

**指标：** 点条件用50K表面点CD/HD，edge-only采样的ECD另列；图条件同时报CD/HD及ULIP/Uni3D图像–3D embedding余弦。AE的edge/face precision/recall/F1测连接恢复，生成质量与其分开。人评以1221对比较估Elo和偏好率；Elo1440.4不是样本数。NC原文定义为相邻face normal平均dot，却列[0,2]范围及1.5441，跨法法向排名需先明确单位/变换；此处采用CD/HD/ECD和明确的AE连接指标比较。

**结果与消融：** 点条件Toys CD.027/HD.071，对BPT.037/.091；Objaverse.031/.104对BPT.043/.126。图条件CD.0681/HD.2309优TRELLIS.0802/.2503，ULIP.1438/Uni3D.2738对.1317/.2510。AE50K face F1.99994、edge1.00000属于重建；8K消融full face.99985对无split.98016及Euclidean.85948。密度512→16384点时CD.0355→.0231；noiseσ.003使.0233→.0256，标准化坐标下读取。人评Elo1440.4/偏好93.0%基于1221对比较，参与者人数未知。

**适用条件：** 适用于原生triangle mesh的点/图条件生成，顶点仍9bit量化，误判边会漏掉后续face候选，face-edge一致性与流形/封闭/法向正确分别验收。模型未预测face normals，定向修整计入后处理。NC的dot定义、方向和数值范围需校准，不能用1.5441作法向优越性判断。图生语义、点条件retopology及高F1 AE重建各有条件，不能相互替代。连接图候选稀疏会降低实际成本，但三环枚举最坏情形仍受图密度影响；60s不是所有预算的固定时延。 GCN消融的edge F1在Table9为0.80327、相邻正文为0.88448，两个读值与各自位置同时保留；该单值归因需要明确版本/设置。独立CD/HD/ECD、image embedding与明确的AE split/Euclidean表值保持各自比较条件。

**版本：** arXiv v1,2026-07-15,13页；ACM TOG45(4)Article71出版登记2026-07-03，publisher页码1–14另记

## [2026-07 · 首次预印本] Meshy T2

Meshy T2: Fast Native Mesh Generation with Flow Matching

**元数据作者：** Xu, Jiale；Liang, Rendong；Long, Yuhao；Shen, Siyuan；Xian, Zangyueyang；Wu, Xiaofei；Xu, Zeyi；Hu, Yuanming

**所读版署名：** Jiale Xu；Rendong Liang；Yuhao Long；Siyuan Shen；Zangyueyang Xian；Xiaofei Wu；Zeyi Xu；Yuanming Hu

[Paper](https://arxiv.org/abs/2607.28675) · [PDF](https://arxiv.org/pdf/2607.28675)

**方法：** Mesh VAE每顶点保留一个32维连续token，位置不量化、重合顶点保持独立；256³稀疏voxel汇聚表面/法向上下文后，用graph/self-attention编码。decoder以time²−space²正logit判边，以root/prev/next三角色embedding、10次Sinkhorn和单fan线性分配恢复有向face；NULL扩展表示开放边界，非流形训练输入先拆边/点修复。生成先由64³ occupancy scaffold的flow确定粗形，再用DINOv3图像/scaffold/顶点槽预算条件的mesh flow产生latent，Sobol最优传输分配RoPE坐标，existence通道删除pad。

**实验协议与预算：** 115个对象、建筑、生物和角色参考照片；GT几何由Meshy6生成并降到100K triangles。可设预算的方法约4K faces/2K vertices。Retopology中MeshyT2/MeshFlow用图像+高模，AR用高模或MC预处理；image-to-mesh只给图像，AR采用图像→dense mesh→artist mesh两阶段。几何用10K表面点/bbox归一；FD固定正面相机wireframe渲染对照片。成功要求20min内、无CUDA错误且至少一个triangle，时间为成功样本中位；成功率、计时边界和剔除样本同时报告。主文无完整训练资产清单、GPU/步数与同硬件预算明细。 图像条件768×768以16大小patch形成2304个token，粗结构16³潜网格提供4096个条件token；mesh-flow阶段的voxel encoder按0.25倍学习率微调。把这些条件token、33通道含existence潜变量和输出mesh规模共同计入显存与吞吐预算。

**数据与任务：** 115资产是策划评测集，包含照片及同厂Meshy6产生的100K-triangle参考，数据来源与真实扫描几何分开；训练artist mesh的总规模、许可、train/val/test去重和115样本的来源分布未完整列出。方法训练mesh flow时scaffold来自GT体素化，推理来自首阶段生成，保留条件分布差别。原文Lighthouse照片单独标CC BY-SA4.0，仅适用于该照片。资源入口为arXiv2607.28675，首次2026-07-28、所读v3为2026-08-12；正文开放访问与代码/权重/训练资产的许可范围分别核查。

**指标：** CD/HD由10K均匀表面点测平均/最大偏差，NC取双向最近邻face normals的绝对点积均值↑。FD按Inception-v3和DINOv2分别报告；它们是wireframe分布对参考照片的距离。非流形边均值是count，位置编码消融的非流形edge ratio是比例；tri-to-quad为Blender默认可合并三角形百分比，均与语义部件/关节可用性分别测。N个latent槽只保证保留顶点数≤N；训练pad比例p给出期望范围[N/(1+p),N]，学习到的existence选择本身不强制下界。面数随Euler特征和边界改变。 位置编码消融曲线的阴影是10步窗口内min–max包络，曲线使用10-tap EMA；推断不确定性时需另配独立训练或重采样统计。重拓扑的绝对NME、VAE验证的NME比例与跨face预算的输出规模分别列示。

**结果与消融：** Retopology CD.020/HD.044/NC.860、非流形边均值.14、tri-to-quad70.1%、中位3s/100%成功；MeshAnythingV2 CD.037/HD.151、tri-to-quad75.0%，几何与四边化能力有取舍。Image-only中位6s/100%成功，TripoP1为12s；DINO FD2312.01优Tripo2442.27和MeshFlow2577.00，Inception255.77则略高Tripo255.76及MeshFlow254.06。SobolOT消融CD.0070对indexPE.0127、HD.0225对.0783、非流形比例.0043对.0102，均为VAE验证端点。

**适用条件：** 适合紧凑图生mesh和给定高模retopology；生成同厂GT会影响基准的几何偏好。连续坐标/无焊接和VAE表示能力，需与采样网格的拓扑有效性分别验证。闭合单连通genus0三角mesh才有F=2V−4；一般用F=2V−2χ−B（B为边界边数），多component/孔洞/开放边界会改变面预算。连接分量与可编辑语义part/装配接口分别定义。跨法速度比较需统一成功截止、计时范围及成功样本统计；保留T2自身3s/6s协议，不扩成所有输入/硬件的加速保证。

**版本：** arXiv v3,2026-08-12,17页；首次2026-07-28，预印本单列

## [2026-08 · 首次预印本] RA-CAD

RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation

**元数据作者：** Yan, Shuhao；He, Changhao；Hu, Peng；Peng, Xi

**所读版署名：** Shuhao Yan；Changhao He；Peng Hu；Xi Peng

[Paper](https://arxiv.org/abs/2608.05714) · [PDF](https://arxiv.org/pdf/2608.05714v5)

**方法：** RA-CAD以同一policy生成参数序列、读取执行结果、产生post-execution critique再改写。状态明确含文字目标、当前code、执行状态/错误和critique；执行器属于环境，生成/批评是policy动作。先CCB监督冷启，再FAO对完整Generate–Execute–Critique–Rewrite轨迹做GRPO，终局reward给全部policy code与critique token同一组优势。critique可接受结果并停止或引导下一轮，不需要独立critic/value模型；终局目标优化批评的任务效用，内容事实正确性需另外评价。

**实验协议与预算：** Meta-Llama3-8B以LoRA冷启9epoch、r/alpha32、lr1e-4；FAO lr1e-6、每输入8轨迹/batch16、最多5turn。终局奖励0.1基本sketch-token平均F1+0.9exp(-gamma CD)，gamma1；不可执行时CD项0，KL beta1e-3、clip下/上0.2/0.3。主文报告2张RTX4090并括注48GB，未据此推断每卡显存。Repeat-5取首个可执行样本，Turns-5可用反馈继续改写；匹配执行预算与几何选择规则，8-shot通用模型和专域训练分条件比较。 AppendixD的每input采样8条轨迹，16个prompt合128条，mini-batch8、每GPU micro-batch4；prompt和每turn response各上限1024 tokens，超长序列报错。主文命名AgentLightning，附录描述verl与异步vLLM，训练环境匹配需记录两处接口与版本。

**数据与任务：** CADFusion和Text2CAD转成统一参数序列，删除GT无法实例化样本后约20000/60000例，train/val/test保留90/5/5。Text2CAD仅用intermediate描述，不能混入更详细level当同输入比较。基本line/arc/circle和extrusion的F1计量不同，代码序列、CAD物体和文字标注版本分别保存。需公开cleaning后ID、家族重复与划分映射以核泛化/泄漏；原始数据入口和访问/许可沿两数据集官方发布，本文未给完整派生集许可条款。

**指标：** 主表所有指标乘100，保留该倍率再解释平均/中位CD、IR和token F1，不能和其他CAD论文未归一指标直接排大小。Avg F1只平均line/arc/circle，Ext F1另列；CD度量实例几何，IR度量执行无效比例。终局reward的exp(-CD)使用奖励定义中的距离尺度，未直接把展示表值代入指数。批评接受/迭代次数与最后模型质量分别计量，奖励改善不能验证每条批评事实正确；文字+执行诊断条件也与图像输入方法分开。 policy对每条轨迹内code和critique token使用同一个组相对优势，并按该轨迹生成token总长归一化。训练把连续参数量化到6bit的0–63范围；按源数据坐标/挤出范围解量化后计算执行与几何指标。把可执行性、token匹配、最终几何和critique语义分别设为评价端点。

**结果与消融：** CADFusion RA-CAD AvgF1/CD/IR85.04/29.04/1.05，对CADFusion Repeat-5 84.35/40.43/3.15；Text2CAD76.57/33.35/0.89，对Hu等IterCAD77.16/37.81/1.49，F1未全优。固定G&R只学critique时CD36.97/IR4.42，固定critique只学G&R为32.72/7.05，几何和执行改善方向不同。去critique CD44.24/IR11.46同时退为单轮，不能纯归因批评文本。无CCB IR100说明冷启必要性；同一policy联合优化取得该任务下较好几何/执行组合。

**适用条件：** 输入是文字、参数序列及执行状态/诊断，未直接观察渲染视觉；有限sketch/extrude语法限制广域CAD代码推广。去critique连同多轮控制改变，需要固定轮数/预算来单独测试批评质量；通用模型8-shot与任务训练模型不是等训练条件。清理不可实例GT会改变样本分布，90/5/5比例不足以替代家族泄漏审计。缺逐轮收敛、语义批评准确率与作者实现核查，终局F1/CD反馈不能推出每步推理或工程意图正确。

**版本：** arXiv 2608.05714v5，24页，2026-11-28。

## [2026-08 · 首次预印本] IterCAD (Wu et al.)

IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views

**元数据作者：** Wu, Yuchuan；Niu, Ke；Yu, Haiyang；Chen, Zhuofan；Xue, Xiangyang；Li, Bin

**所读版署名：** Wu, Yuchuan；Niu, Ke；Yu, Haiyang；Chen, Zhuofan；Xue, Xiangyang；Li, Bin

[Paper](https://arxiv.org/abs/2608.24020) · [PDF](https://arxiv.org/pdf/2608.24020v2)

**方法：** IterCAD由Wu等把带尺寸正交图到CadQuery建模为REVISE/STOP程序修复，与Hu等EMNLP同名方法分别识别。状态为原始图及此前think/decision/code历史，先生成初稿，再学修订和正确停止，最后优化完整轨迹。ShapeSpec在workplane、profile、extrude、cut、hole和edge finish上注入一或两处语义扰动，过滤退化/不变情况，生成仍可执行的错误几何；正确或等价状态监督STOP。主文状态未列外部执行反馈或新增render观察，机制描述保持该信息边界。

**实验协议与预算：** StageI8960图-代码pairs与StageII22000修订/停止样本来自同一SFT split；StageIII4480样本与前两阶段分离。Qwen3.5-9B和Qwen3-VL-8B各阶段1epoch、lr1e-5，GRPO每样本4rollout、最多4turn。终局STOP缺code时回溯最近有效code。Eq2的state由原始正交视图和已有think/decision/code历史构成，推理期逐轮新观测的接口另作定义。Eq10以Rfinal加format/syntax/decision项组合奖励，三项权重分别为0.10/0.05/0.20，约束格式、语法与停止/修订决策。主文给出组合及各项作用；数值比较需明确Rfinal几何函数、“充分好”的STOP阈值、训练/测试ID以及推理计时范围，分别记录训练reward、执行评估和推理观测。

**数据与任务：** 全部实验在CADExpert正交带尺寸图到可编辑CAD代码任务，IterCAD-RS为中间状态监督而不是独立跨域测试。8960源pairs和22000派生样本非互不重复物体，4480另分RL数据也需物体家族级划分/泄漏控制。扰动涵盖body、cut、hole_pattern、edge_finish及额外modifier，保持可执行使学习聚焦几何错误和适时停止。主文未给完整test规模、派生关系清单或数据访问/许可展开，沿CADExpert原始入口核实。

**指标：** IoU报告体积重叠，Mean/MedianCD报告点云几何差，Exec计可执行比例，均需保留数据子集和失败处理/归一化口径。STOP累计比例按turn分析计算预算，终局effective code回溯与最后一条code文本不同。99.33%是有限测试执行率，不能推出尺寸公差、建模意图或真实工程可用的等价成功率。主文给单轮/多轮平均时间但未给硬件、计时范围或同步细节，速度数字只作该报告内上下文；完整reward/决策阈值和CD尺度需实现校准。

**结果与消融：** Q3.5 IoU91.61/MeanCD0.5387/MedianCD0.1038/Exec99.33，对CME80.71/1.00/0.11/98.25。Q3VL85.10/0.8564/0.1069/97.31，Exec低于CME98.25，几何和执行端点分开。full单轮/多轮Q3.5 IoU89.91/91.61，Q3VL83.17/85.10；S1+S2多轮Q3VL28.30低于S1单轮37.37，修订监督收益依赖后续轨迹训练。Q3.5累计STOP turn2/3为90.8/98.9%，Q3VL88.4/96.5%，说明多数轨迹提前终止；收益同时包含训练配方和推理修订。 主文Fig3的Q3.5平均时延由单轮0.338s增至多轮0.397s，Q3VL由0.258s增至0.435s；两者配合各自累计STOP曲线阅读。该时延保留为原文局部报告，硬件与计时边界需另行匹配。

**适用条件：** 单CADExpert及可执行ShapeSpec扰动限定任务分布，真实执行报错、多物体装配和跨域图纸另设测试。主文state为原始视图与自生成历史，执行评估和推理期工具观测分别解释；具体reward、决策阈值与观测接口按对应版本固定。相同backbone的阶段/多轮消融用于分析训练配方和推理修订的贡献，跨模型主表按各自配置比较。99.33%执行率、IoU91.61及原文局部时延各有独立含义；跨系统计时需匹配硬件、同步和范围。

**版本：** arXiv 2608.24020v2，9页，2026-09-05。

## [2026-09 · 首次预印本] CADWorld

CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design

**元数据作者：** Dong, Zihan；Liu, Yuanzhe；Ma, Zhiyuan；Zhan, Qishi；Kong, Dehan；Li, Guohao；Li, Kaixin

**所读版署名：** Zihan Dong；Yuanzhe Liu；Zhiyuan Ma；Qishi Zhan；Dehan Kong；Guohao Li；Kaixin Li

[Paper](https://arxiv.org/abs/2609.16251) · [PDF](https://arxiv.org/pdf/2609.16251v2) · [Code](https://github.com/Zdong104/CADWORLD/tree/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a)

**方法：** CADWorld把设计指令、可选原生初始文档、参考图和任务专用检查封装为FreeCAD交互任务。agent观察截图/近期轨迹并发鼠标键盘序列，结束后host解析保存的FCStd及辅助输出，逐项检查实体、尺寸、约束、特征历史、装配joint及工艺/仿真结果。全required checks通过才成功，连续几何误差只供诊断；11类first-applicable失败归因区分未保存、结构、几何和过程，保留中途UI原因不可识别的边界。

**实验协议与预算：** 200任务/7agent共享Ubuntu22.04的Docker/QEMU/KVM环境，最多100 GUI model steps、上下文10近期turn；一step可含多个动作，不能把平均动作104.6与步上限混同。主GUI排除直接文件/FreeCAD脚本权限；terminal50任务子集另评估。VM默认64GB磁盘/8GB RAM/8CPU，1920×1080截图。专家87%是单名专家参考pass；provider reasoning、坐标转换和开放模型serving配置不同。需固定VM、FreeCAD、任务/检查版本、预算及模型接口再比较。 输入打包把precondition文件先装入VM，再经截图呈现；image/file受限模型采用当前截图、压缩轨迹或带标签的多图参考。将观测打包、动作序列长度、允许接口与原生artifact evaluator一起固定，比较GUI持续状态和terminal代码接口的条件。

**数据与任务：** 200任务覆盖11工作流和183知识点，来自FreeCAD能力、教程/文档和人为补覆盖，约1300人工时。Sketch63/Part77/Assembly25/CAM15/FEM3，其余17为外观、点云、宏、测量、mesh和TechDraw；100任务有precondition，122是指令图片数。190覆盖任务加10短任务构成评测suite，类别非均衡。原生任务、VM和参考资源走作者项目入口，代码/VM/FreeCAD/任务资源许可分核；无训练集分配或基础模型泄漏的完整审计。

**指标：** Success/Score是全检查通过的二元量，几何近似不提供partial credit。Appendix E把Finish定义为没有normalized execution error，含成功例；Table3 caption“finished but wrong”的表述与此不一致，使用具体字段定义，避免把Finish当互斥失败率。分别报告all-run/finish-only/success-only token、动作、费用和时间，时间仅排除固定启动grace；11诊断类按首个适用检查分配，F11是评估基础设施不可用。token含provider报告的reasoning，unknown成本留空，低动作数配成功分母解释。 AppendixE把Finish定义为该episode归一化execution error为空，Success/Score定义为所有任务检查通过。Fin./Succ.效率分别在这两个筛选集合计算；给出17.5% success与62.5% Finish时，按同一200任务总体解释二者。

**结果与消融：** GUI最高GPT5.4 success17.5%、Finish62.5%，Opus4.8 success16.0%；全部agent在CAM/FEM/TechDraw均0，专家参考87.0%。GPT平均动作104.6与success-only46.9，失败长轨迹拉高总均值，动作/step单位分开。terminal50子集Opus8/50、GPT7/50，总7模型30/350=8.6%，不能把该子集与GUI200直接解释为接口因果效应。较强模型保存后仍常失败于特征结构/几何/过程，评估原生参数和历史可区分视觉相近产物。

**适用条件：** 检查约束任务指定的原生特征、步骤和尺寸，几何等价但不同构建树可能被判失败；这适用于保留可编辑工程流程的比较。200任务中Sketch/Part较多，小类别和单专家参考限制总体推断。明确目标/提供资产覆盖的是封闭任务，开放需求澄清和设计权衡需另设。GUI与terminal权限/子集不同、模型接口和上下文非完全匹配；现有Harbor adapter包含verifier调度但依赖外部原生getters/metrics与任务VM，选中源码不代表完整运行或论文环境。

**版本：** arXiv 2609.16251v2，24页，2026-09-21。

**资源与许可:** 含Harbor adapter、GUI agent/轨迹及verifier；GUI/terminal接口、原生getters与任务VM按具体版本使用。

## [2026-09] DirectUV

DirectUV: Image-Conditioned UV Texture Generation with Surface-Aware Positional Encoding

**元数据作者：** Lin, Jiantao；Xu, Yingjie；Sheng, Mingzhi；Wei, Yangkai；Chen, Hao；Chen, Ying-Cong

**所读版署名：** Jiantao Lin；Yingjie Xu；Mingzhi Sheng；Yangkai Wei；Hao Chen；Ying-Cong Chen

[Paper](https://neurips.cc/virtual/2026/poster/153147) · [PDF](https://arxiv.org/pdf/2609.34651v4)

**方法：** 冻结FLUX.1-dev VAE，以rectified flow生成UV latent；CLIP全局特征调制AdaLN，DINOv2 patch进入joint attention，粗UV latent与噪声latent按通道拼接。CCM将每个UV texel映射到mesh的xyz，SAPE只在Q/K旋转位置编码中读取该坐标。24个120维head按xyz各40维、三级采样4:4:16分配；每head只取一种粒度，输出投影再混合。6个MMDiT与12个single-stream block；几何对应直接进入去噪中的相对相位。

**实验协议与预算：** TexVerse/PartNext/Objaverse合并筛约100K textured meshes，1024×1024纹理/CCM，过滤过多面、低质UV及严重碎片。四个方位0/90/180/270度、仰角5度；每步随机0/1/2/4投影视图并混合shaded/albedo扰动。8 A800、batch16/GPU、170K步。测试200个GSO对象，论文声明与训练不重叠，同mesh/单张正面参考；全方向albedo渲染含上下视角。另有418个held-out TexVerse对象按UV岛数分组。推断Kiss3dGen多视图→粗UV→28 Euler步；单A100-80GB、batch1的1024²去噪36.40秒/18.04 GiB，512²为13.38秒/15.20 GiB，计时只覆盖去噪。 8-bit AdamW的LR1e-5、weight decay1e-4、betas(0.9,0.999)、gradient clip1.0，使用bf16与gradient checkpointing。冻结FLUX VAE作8倍空间下采样、64 latent通道；noisy/coarse UV沿通道拼成128输入、64输出。DINOv2 ViT-L/14带registers，CLIP为ViT-B/32。

**数据与任务：** 训练单位为约100K有纹理mesh，来自TexVerse、PartNext、Objaverse；测试GSO 200对象，UV岛分组77/48/23/46/6，合计200。高岛数泛化组为held-out TexVerse 220/134/64对象，合计418，分别10K–20K/20K–50K/>50K岛。每对象多视图渲染相关，不能作为新增独立对象；六对象最高GSO岛数组另记48渲染。论文给出训练排除声明，精确对象ID与验证集规模未列；源资产与模型访问/许可各按官方条款处理。

**指标：** 全局albedo PSNR/SSIM/FID/KID；表1 KID按论文列值保存，表8明确KID×10^4，跨表比较先统一倍率。接缝协议匹配同一表面边两侧内移一texel的UV条带，GT-referenced discrepancy为预测跨缝RGB跳变幅度与GT幅度之差的绝对值，RGB归一化[0,1]。按投影覆盖union mask区分visible/unseen并报告区域PSNR/SSIM/LPIPS增量；岛数分组比较逐图指标并保留对象N。

**结果与消融：** GSO PSNR25.13/SSIM0.9527/FID39.17/KID30.03，对Hunyuan3D-2.1为24.74/0.9450/39.872/33.34。无SAPE、CCM通道拼接、单层、多层PSNR分别23.82/23.97/24.36/25.13；接缝PSNR11.30/12.11/16.70/21.35，GT差异0.18/0.14/0.10/0.09。0/1/2/4粗投影视图PSNR23.07/25.08/25.11/25.13，FID70.92/50.43/42.17/39.17；首视图贡献大部分像素增益，后续视图继续改善分布指标。相对2D RoPE，多层unseen/visible的PSNR增量1.39/1.14；覆盖像素上相对直接粗UV增益1.11dB。1024²多层/2D RoPE去噪36.40/35.99秒，峰值均18.04 GiB。

**适用条件：** xyz相对相位提供ambient三维坐标先验；沿表面测地连通、相近薄层和跨部件边界仍需独立测试，内容相关Q/K也参与attention。高岛数分组和细长sliver/低效packing是不同退化轴，后者可导致模糊与串色；各岛数组对象组成不同，FID/KID受小N影响。36.40秒仅为28步去噪，上游视图生成、投影和mesh处理另计。输出为RGB/albedo纹理，粗投影视图为可改写条件；完整PBR通道、严格几何恢复和端到端预算需分别评价。

**版本：** arXiv 2609.34651v4 · 24 Nov 2026，18页

## [2026-10 · 首次预印本] SightCAD

Look Where You Can: Active View Selection for CAD Reconstruction under Occlusion

**元数据作者：** Bali, Kartik；Guru, Mahish；Borjigin, Yiderigun；Starostina, Alexandra；Cyron, Christian J.；Aydin, Roland

**所读版署名：** Kartik Bali；Mahish K. Guru；Yiderigun Borjigin；Alexandra Starostina；Christian J. Cyron；Roland Aydin

[Paper](https://arxiv.org/abs/2610.11954) · [PDF](https://arxiv.org/pdf/2610.11954v1)

**方法：** SightCAD从已取得的36张已校准候选图中选择K张供CadQuery生成。冻结DINOv2逐图编码，跨view transformer结合pose预测logits，训练无放回采样、推理top-K。先SA-max蒸馏selector和混合视图SFT，再以组相对奖励训练selector、对组内最佳subset作generator SFT，最后冻selector做generator GRPO。奖励为执行后solid IoU，无效代码−0.5；梯度不穿过离散选图和CAD内核，模块分阶段分配信用。

**实验协议与预算：** K为1–5，generator由cadrille/Qwen2-VL约2B初始化。SA-max用GT表面8000点raycast和可见面积阈值0.01定义可行性/覆盖；训练GT可见性gate不当现实传感能力。联合阶段G4/4GPU/global batch64、generator后训G8/每GPU12/温度0.9、KL0.02；每阶段1epoch。policy-neutral固定同generator，co-adapted每policy/K有配套generator。真实工业输入加align-net和20°格点吸附，canonicalization另含SAM/曝光/背景合成，额外模块与输入改变需计量。 联合阶段的generator监督门限采用每view覆盖0.05、累计覆盖0.3；SA-max可行性门限0.01作用于候选view。区分visibility gates、选择策略及最终几何评价。推理generator输入K图，selector仍编码完整36图。

**数据与任务：** CAD-Recode523K与Text2CAD44K物体嵌入7种SceneNet房间、floor/wall/corner三遮挡；每placement渲染36张256×256图，图像数与物体数分开。policy测试4000物体，固定placement；跨方法DeepCAD/Fusion各100，T-LESS30合成/138真实多视图集合，MP6D20合成/200真实集合。真实和canon是同捕获集合的不同像素协议，不能合计为新物体。保存物体ID、训练/测试与家族重叠、相机/anchor/scene版本，原数据许可和图像访问条件沿官方来源核查；真实相机pose使用GT注释。

**指标：** IR计执行失败或空solid；median CD乘1000与mIoU仅有效例，mIoUeff给失败0。policy比较共享canonical frame和绝对尺度；跨方法各自单位立方归一化，剔除绝对尺度差，不能混作尺寸精度。K只限送generator的视图，不含selector看完36图的采集/编码成本。成对4000对象bootstrap95%区间与Wilcoxon检验表征固定测试集合；已共同适配generator的增益与固定policy-neutral的选图增益分开，raw-real/canon输入条件分别报告。

**结果与消融：** K4共同适配learned/SA-max mIoUeff60.52/55.16，policy-neutral47.81/46.30；后者差1.5点95%区间[0.7,2.3]，前者5.4[4.8,6.0]，不能把全部收益归选图。DeepCAD68.49对cadrille47.09。T-LESS原真实8.26低于CAD-Recode25.66；canon后32.48为不同输入协议。MP6D真实25.58、IR0.50%；后处理对齐/吸附和GT相机注释条件保留。低IR说明可执行代码比例，几何保真/绝对尺寸/现实主动采集分别评价。 AppendixTable8在同一4000对象上配对比较，floor/wall/corner分组为1305/933/1762对象。K4的policy-neutral差1.5个百分点、区间[0.7,2.3]与co-adapted差5.4、区间[4.8,6.0]分别报告，保留选择视图与适配生成器两种作用。

**适用条件：** 方法学习的是既有候选集合的子集选择，所有36图已编码，不等只采K张的在线相机控制。训练/仿真可行性由GT几何场景构造，真实相机pose依赖注释，部署需替代这些观测和对齐假设。先selector RL+generator SFT再冻结selector做RL，没有端到端可微CAD路径。跨方法单位归一化不检验绝对尺寸，canon提升包含输入域改变。单物体sketch/extrude prior、合成房间与额外align-net限制真实遮挡/复杂曲面/装配推广；输入部分图像的隐藏几何推断应与完整目标mesh恢复分任务。

**版本：** arXiv 2610.11954v1，38页，2026-10-08。

## [2026-12 · 会议月] StructParts

Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation

**元数据作者：** Zhao, Yiqun；Huang, Binbin；Duan, Haobin；Zhao, Zibo；Gao, Shenghua

**所读版署名：** Yiqun Zhao；Binbin Huang；Haobin Duan；Zibo Zhao；Shenghua Gao

[Paper](https://neurips.cc/virtual/2026/poster/153133) · [PDF](https://arxiv.org/pdf/2610.21850v1) · [Code](https://github.com/zhao-yiqun/structparts-code)

**方法：** StructParts先用Hunyuan3D生成粗mesh、P3-SAM标注part，给每个part的latent同时定义归一化局部128³和共享全局512³坐标；21层DiT交替局部part内和全局part间attention，各层保留DINOv2图像条件。以flow matching微调整体形状先验，继承几何细节和整体布局。合并/拆分scaffold标签后重采样选定part latent，未选token保持固定。 flow定义Zt=tZ0+(1−t)noise，预测Z0−noise。偶数层part-local、奇数层shape-global；最后6块的FFN使用8 experts/top-2，VAE也按512 token进行part尺度微调。

**实验协议与预算：** PartVerse-XL约36K对象/240K部件，经cuBVH水密重建，每对象24条件视图；8张H200训练4天、40K步，分配预算768 H200-hours。PartObjaverse-Tiny的200对象UID从训练排除。GT-layout协议按GT部件bbox分别归一化[-1,1]，预测scaffold协议按整形状归一化[-1,1]；两种协议分别报表。同预算X-Part使用相同Hunyuan初始化、数据、每part 512 token和768 H200-hours；另列作者发布X-Part的约2M训练对象/128 GPU设置。 DiT hidden2048/16 heads，global RoPE base40000；AdamW学习率1e-4/decay0.01、bf16/gradient clip1.0。相同768 H200-hours下保留STRUCTPARTS40K与X-Part28K步，另列20K checkpoint。

**数据与任务：** 训练单位为PartVerse-XL约36K对象及240K部件，条件图像每对象24视图；测试为PartObjaverse-Tiny的200对象和额外ABO固定200对象。GT部件标签用于GT-layout测量，预测条件来自Hunyuan3D/P3-SAM；UID隔离针对PartObjaverse-Tiny测试对象。测试组与view、part计数分别保留。作者项目页提供数据和处理说明入口，数据许可及访问要求按各原始数据源核定。 paired bootstrap按对象重采10000次、对象内全部配对part随对象保留；类别taxonomy未对齐，UID零重叠与语义类别重叠分开。

**指标：** 按GT-layout部件归一化坐标报part CD及F@0.05/0.10；分别报GT-layout组装形状和预测scaffold整形状CD/F-score。几何扰动以bbox对角线的5%法向噪声控制，标签扰动以边界体素20%改变测量。GPU分配用H200-hours，整体系统成本另含粗mesh生成、分割和编辑重采样。part级、对象级指标与计算预算分列，保持各表CD的原始显示尺度。

**结果与消融：** GT-layout主表part CD为0.107，同预算X-Part为0.169，发布版为0.114；F@0.05/0.10分别0.67/0.77、0.55/0.69、0.63/0.75。预测scaffold整形状CD为0.045对发布X-Part 0.043，F@0.05为0.63对0.65，F@0.10均0.83。GT-layout消融组装CD为0.008，对仅local RoPE的0.054；该表与预测scaffold的0.045分开解释。5%几何噪声使整形状F@0.05从0.63降至0.51；20%边界标签扰动使part F@0.05从0.67降至0.58。 同profiler的forward/backward成本为92.7对137.4 TFLOPs/object；20K checkpoint平均CD0.129，对X-Part28K的0.169。正文按对象bootstrap的95%区间解释比较，只有F@0.05区间排除0，其他指标的较优点估计与显著性分开。

**适用条件：** 输出依赖上游mesh与分割质量；局部噪声和边界标签扰动覆盖特定错误分布，自然缺部件/拓扑错配需另测。固定未选latent的编辑协议应配合未编辑表面位移、接缝和碰撞测量，才能判断资产层保持程度。GT-layout部件、GT-layout组装与预测scaffold整形状分别评价。分配训练预算不含上游先验预训练，实际系统时延需累计粗生成、分割、采样与解码。

**版本：** arXiv 2610.21850v1，2026-10-15；NeurIPS 2026已录用，正式论文集日期未知。

**资源与许可:** 固定commit提供推理、attention、varlen DiT、预处理及配置组件，Tencent Hunyuan3D2.1 Community许可含地域/用途条件；依赖和模型各遵其条款。 固定selected入口要求用户提供分割scaffold与前景mask；packed varlen实现按part/object切换序列边界，基础dit_part、训练和上游mesh/分割的完整依赖另核。

## [2026-12 · 会议月] HilbertGen-3D

HilbertGen-3D:Hilbert--Multifractal Conditioning for Topology-Aware 3D Generation

**会议元数据作者：** Zhang, Ziyi；Li, Shixuan；Nakahira, Yorie；Bogdan, Paul；Qu, Guannan

**所读版本与署名：** arXiv 2610.22720v1（2026-10-15） · Ziyi Zhang; Shixuan Li; Yorie Nakahira; Paul Bogdan; Guannan Qu

[Paper](https://neurips.cc/virtual/2026/poster/152101) · [PDF](https://arxiv.org/pdf/2610.22720v1) · [Code](https://github.com/shixuanli01/HMC-DiT3D)

**方法：** HilbertGen-3D将归一化体素质量沿Hilbert曲线重排，分窗Transformer编码多尺度序列；q=1/2/3广义维数经MLP形成全局条件。几何patch与HMC序列通过128个Perceiver瓶颈latent融合，全局描述调制AdaLN，DiT-3D预测点云噪声。训练从干净形状提取条件；生成分别使用训练集bank抽样或独立条件VAE生成原始条件，经过相同encoder。Hilbert序列提供空间排序，广义维数描述质量跨尺度统计。

**实验协议与预算：** ShapeNet的Chair/Airplane/Car为主实验，点云2048点配置，32³体素、patch4、1000 DDPM步；batch512训练10000 epochs，HMC尺度3/4/5、窗口64、瓶颈深4。条件VAE latent64、batch256另训2000 epochs，beta0.05。主表bank/VAE分列；Airplane消融batch128/2000 epochs，敏感性用4 seeds 0/11/12/13、validation N664。源码另有reference/test条件默认入口；复现bank/VAE表时显式选择对应条件来源，并固定评估split和分组协议。

**数据与任务：** ShapeNet全库概述为51127形状/55类；本文主比较训练Chair/Airplane/Car，Lamp/Vessel在同PDF附录，类别范围与全库规模分开。推理bank仅从训练split建立；VAE学习训练形状条件分布，评估参考split单列。代码配置每形状采2048点，validation脚本从每文件10000:12048区间取点，并作8对8组及3次置换平均；该接口与主表/敏感性设置分别标识。作者仓库提供方法实现入口，ShapeNet访问及许可沿原数据发布条件。

**指标：** CD/EMD定义生成与参考点云之间的距离，再计算1-NNA及COV百分比。1-NNA按距50%的绝对差判断分布可区分性，低于50时仍按距离解释；COV为参考形状被生成集覆盖的比例，单独量测几何质量。主表bank/VAE、较小消融及validation分组统计分开。Hilbert重排保留已体素化质量，广义维数对排序不变；孔洞、连通性及Betti/persistent-homology需要独立拓扑测量。

**结果与消融：** Chair VAE的CD/EMD 1-NNA为50.25/48.42，TopoDiT为48.87/46.53；COV为54.32/54.83，对TopoDiT 56.67/57.12，bank则57.62/57.98。Car VAE 1-NNA为51.14/49.81，bank COV56.82/57.86；条件来源在分布匹配与覆盖之间有不同取舍。Airplane消融去全局embedding的EMD 1-NNA53.58，比完整53.66更近50；去瓶颈的CD 1-NNA60.00对完整55.57，COV55.92/55.83对60.98/59.27。

**适用边界：** 质量密度统计与空间序列在不同轴向、采样密度和归一化下需校准，有限尺度描述不会自动给出拓扑同胚保证。bank是非参数条件库，VAE是学习先验，reference条件是另一输入任务；三者各用明确来源及split比较。主实验类别有限且采用长DDPM采样；瓶颈latent数不代表全部HMC提取、encoder和采样开销。点云分布指标与可编辑mesh、材质、物理及下游任务分别评价。

**版本：** arXiv2610.22720v1，2026-10-15；NeurIPS 2026已录用，正式论文集日期未知。

**固定版本协议：** [条件来源与样本身份](#hilbertgen-3d条件来源与样本身份)


## [2026-10 · 首次预印本] BrickWright

BrickWright: Agentic Creation of Physically Feasible Brick Builds

**元数据作者：** Pun, Ava；Dai, Kevin；Chen, Sally；Jones, Maxwell；Liu, Ruixuan；Deng, Kangle；Liu, Changliu；Agrawala, Maneesh；Ramanan, Deva；Zhu, Jun-Yan

**所读版署名：** Ava Pun；Kevin Dai；Sally Chen；Maxwell Jones；Ruixuan Liu；Kangle Deng；Changliu Liu；Maneesh Agrawala；Deva Ramanan；Jun-Yan Zhu

[Paper](https://arxiv.org/abs/2610.31651) · [PDF](https://arxiv.org/pdf/2610.31651v1) · [Code](https://github.com/AvaLovelace1/brickwright/tree/cea7e4cf66948ebf37ff231a5c91a07270353d6a)

**方法：** BrickWright让预训练编码agent用BrickLayer从固定库件生成新组合。检索覆盖17000+ LDraw部件，BrickNet注释提供typed connector；相对摆位、连接和层级子构建替代逐件绝对矩阵。agent写create_build与自测，固定碰撞/悬空检查和自定义测试组成反馈，render供视觉修订再finalize。碰撞mesh内缩0.1mm容纳紧配合，悬空以接地连接或向上支撑可达性判断；关节树支持指定参数pose，连通组件策略由任务/自测决定。

**实验协议与预算：** BrickNet-512文本、4 agent backend均用High reasoning，每例5美元预算，超预算取最新完成产物。基线有通用文件/脚本权限，BrickWright限build.py、工具和text-only explore，接口权限需一并记录。主表为潜在false-positive经LEGO专家复查后的数值，复查包括≤0.2mm位移可解碰撞和缺connector注释情况。“去validator”也去render/内置物理检查，仍可自写检查；不能只归因单模块。固定commit代码MIT，零task-specific微调，外部库/渲染资源条款另记。 主表人工复核对可由最多0.2mm位移解决的collision及缺connector标注情况按已定规则处理；例如Codex(Sol) collision-free增加1.4个百分点。自动验证器规则、人工复核规则及原始/复核后计数构成不同评价层。

**数据与任务：** 512提示来自对人类砖块构建的VLM描述；LDraw17000+是库件数，生成part数/独特part-ID/连接组件均为不同单位，不能作提示样本数。图条件、场景、最多29667砖的示例、编辑、关节和受限库件扩展为定性展示。需固定512提示ID、各agent版本/种子、catalog和connector版本及人类复查规则；公开提示与基础模型训练重叠未给完整审计。数据/几何入口沿BrickNet和LDraw原始发布，代码MIT不自动覆盖库件、渲染器及商标的许可。

**指标：** 主表分别计valid、collision-free、floater-free和component数，再用VQAScore/PE/SigLIP2测提示相符；几何可行与语义保真分开。valid@k为前k次validate至少一次所有固定和自测通过的比例，不等第一次生成成功率；最终valid率可包含更多修订。token统计含cached input与reasoning/output，费用为2026-10含cache折扣，时长按完整每提示运行。物理检查覆盖容差碰撞/支撑/连接，静力稳定、载荷、真实装配顺序和连续运动碰撞需独立端点。 Table2按failed validate calls统计syntax/runtime/physical/custom类型；collision/floater/connectivity的分母是physical-test失败子集，同一call可有多个物理标签。将调用级失败频率与prompt级final validity、valid@k以及人工复核后的总体分别保存。

**结果与消融：** Luna基线/full valid0.086/1.000、part21.1/27.4、VQA0.6504/0.6945；去validator VQA0.6975高于full，提示保真并非所有配置单调增。4 backend full最终valid均1.000，有限512提示和复查口径保留；Luna valid@1/5仅0.268/0.814，说明更多修订的贡献。Astra full时间267秒/1.28美元，对Codex244秒/1.21美元；part89.3对75.5。固定连接/验证闭环改善可行性，预算和质量端点各自报告。

**适用条件：** 有效率由库件、connector完整性、0.1mm内缩容差和接地/向上支撑规则定义，有限测试的100%不推出任意提示保证。单组件对单对象合理，多对象场景可有多个组件；连通性不是固定validator强制的通用一组件约束。关节树pose与闭环机构/连续路径不同，稳定性和实际搭建序列尚需力学/规划验证。去validator同时去视觉render，模块归因需匹配观察工具。图条件与约29000砖大场景仅定性，商业agent版本/价格/缓存和库版本影响可移植比较。

**版本：** arXiv 2610.31651v1，20页，2026-10-22。

**资源与许可:** 含连接/碰撞验证、几何与agent接口；LDraw部件和渲染另配，离散姿态验证不等连续路径或力学稳定。

## [2026-11 · 首次预印本] Parametric CAD Bench v3

Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings

**元数据作者：** Chen, Mei；Xia, Yu；Mao, Haipeng

**所读版署名：** Mei Chen；Yu Xia；Haipeng Mao

[Paper](https://arxiv.org/abs/2611.02659) · [PDF](https://arxiv.org/pdf/2611.02659v1) · [Code](https://github.com/gNucleus-AI/freecad-validator/tree/e4c421239759826a40f361bd8319ed366a48a65d)

**方法：** Parametric CAD Bench v3研究原生参数CAD生成的交付评估：文本创建30、同agent先建base再编辑30、工程图40，要求FCStd实体和feature结构。隔离verifier分别测几何与规格；几何由表面类型面积、体积、总面积、惯量与face-center ICP组合，OBB/实体/feature完整性先gate。规格按失败/不可测参数预算扣分，几何与规格用harmonic mean，编辑任务再对base/target两奖励取harmonic mean。

**实验协议与预算：** 固定2026-09-24快照、13完整model-agent系统，每task取一个final trial；FreeCAD1.1.0、Harbor0.23.0、schema1.3、validator0.6.0/v2 scorer分别为版本标识。参考和grader与agent隔离。95%区间为100任务样本均值±1.96标准误，模型配对按taskID，非重复运行方差；不同harness版本、预算和image bridge配置仍混杂。成本按完整100任务API支出/0–100分数，时延含setup/agent/verifier，不能视为模型单次推理。

**数据与任务：** 100任务按30/30/40加权，创建编辑各有base和target，共130参考文档；100最终reference统计687 feature对象，不能把文档/对象数当任务数。Generic Part::Feature也计feature，数量不证明可编辑性。输入工程图含尺寸/截面/视图，完整规格和参考仅grader可见；create-edit不提供外部CAD起件，两份交付不证明继承历史。公开任务带来泄漏风险，需记录训练来源未知、taskID、版本和家族相关性。官方cadbench.ai/Harbor/HF分别提供协议/运行与数据入口，许可和访问条件按实际版本核查。 100个最终参照的特征统计均值6.87、中位数6、范围1–20；编辑组base/target均值2.47/5.60按各30份文档计。pattern按一个feature计，保留原生对象定义及参照构造选择。

**指标：** 主指标为mean continuous task reward，perfect仅reward恰1，scored/positive/exception数分开。OBB误差≥10%、面数>5000或face/vertex相差>50%触发几何0；体积0.1%误差满分、1%归0。规格默认失败预算min(n,10)，n≥10时每错0.1；H(g,s)任一0则0，强几何不能补规格0。配对95%区间反映固定task样本差，≤0.05奖励差仅为描述相似，不证明统计等价；成本/分数是观察比例而非提升一分的边际成本。 几何通过gates后先按0.05/0.175/0.175/0.10加权surface-type/volume/area/moments并除以0.50，再乘0.50+0.50qICP。该乘数的保底在完整gates通过后适用；结构或OBB gate触发时g=0。base与target各自H(g,s)再作一次调和平均，使编辑评价同时约束两个交付物。

**结果与消融：** 快照最高均reward61.03%，drawing84.66、create-edit39.69%，均非Pass@1。同Opus5.5的两agent均差3.08点，配对95%区间[−1.15,7.31]跨0，版本/配置未完全控制。1300 final trials中393为0，其中326含几何0、33仅规格失败、23最终异常、7缺输出、4scorer崩溃；几何0的326内含50双轴0，不能重复加。五个全系统零分任务都属create-edit，零分不等全部执行失败，整体能力与任务家族分别解释。

**适用条件：** 几何gate依赖面拆分/feature构造，合法等价几何可能得不到g=1；规格检查覆盖编码维度，不能认证全部功能、未来编辑或制造性。两阶段构造不测试外部文档维护，也未证明base历史被复用。100精选单body任务不覆盖assembly mating/FEM/完整曲面，任务家族依赖限制泛化。未知训练语料/公开资产与provider实现变化限制污染判断；单次finaltrial不能估计run-to-run鲁棒性。同名CADBench/BenchCAD/CAD-bench是不同基准，原快照与后续榜单/验证器版本需分开。

**版本：** arXiv 2611.02659v1，31页，2026-11-02。

**资源与许可:** 作者验证器提供几何、完整性、ICP与规格检查，Apache2.0；论文基准固定validator0.6.0和v2 scorer。

## [2026-11] Split-and-scale

Split-and-scale Latent 3D Representations

**元数据作者：** Chan, Dorian；Kocabas, Muhammed；Zhao, Xiaoming；Tuzel, Oncel；Chang, Jen-Hao Rick

**所读版署名：** Dorian Chan；Muhammed Kocabas；Xiaoming Zhao；Oncel Tuzel；Jen-Hao Rick Chang

[Paper](https://neurips.cc/virtual/2026/poster/153852) · [PDF](https://arxiv.org/pdf/2611.16126)

**方法：** LiTo表面lightfield的Perceiver在归一化子块上复用：将每个非空子区域平移缩放至[-1,1]³，分别编码/解码，再逆变换拼合。全场render损失仍前向所有有效块，每步仅部分块保留激活反传。生成先预测4³占据，再按raster顺序每次8块做conditional flow，条件为已生latent/占据/image，平均4轮。 图像与历史voxel context分别使用key/value和output projection，两个cross-attention输出相加；coarse occupancy经self-attention输入。shape/GS/flow-point输出各自保留decoder接口。

**实验协议与预算：** Objaverse-XL/TRELLIS子集80/10/10。重建从美学最高1000个测试对象中随机取200，1036²、150视图回投影取16M点、100监督视图。生成用美学最高2000测试对象，另分input/horizon/random camera；CFG3，450K步/batch256。作者明确这些测试对象在TRELLIS及TRELLIS2训练集中。 occupancy模型训练100K步、0.5阈值取active voxel；生成DiT hidden1152、16 heads。LiTo生成基线240K步与AR450K步处理的完整对象数据量不同，需同时保留预算与每步target范围。

**数据与任务：** 训练/验证/测试对象、200重建/2000生成对象、150输入视图、100监督视图与16M采样点分别计。LiTo按本题划分留出不代表其他baseline也留出；美学筛选与跨模型训练暴露随结论保留。Gaussian外观、mesh decoder和flow点云分别描述，源资产权利/渲染许可另核。

**指标：** LPIPS/PSNR/SSIM；mesh与flow点云CD分别报告。生成FID与表列KID10^-3，input/horizon/random相机分组。Table1显存及单forward+backward时间为训练步，非每对象生成耗时；FLOPs按backward为forward两倍估计。

**结果与消融：** 32768推断token重建LPIPS0.091，对LiTo8192扩至32768的0.106；直接训练32768的LiTo0.084。训练峰值73.51GB/1.32秒每步，对8192版68.22/1.18及大版145.58/3.54。生成inputFID17.98对16.78、horizonFID6.26对6.33、randomKID1.83对1.77；按相机和指标分别取舍。 在44K步重建消融、n=4时，完整recipe的LPIPS0.107，关闭scaling为0.161；该消融与主表0.091的训练设置分开。

**适用条件：** 适配80GB为单设备显存门槛，实际多设备总训练预算另计；所有有效块仍需前向。表面主导的有效块O(n²)依赖数据假设；细分增加输出Gaussian数及渲染成本，独立块可能有高光接缝。后生块不能修改先前块，重复/不对称属生成失败端点；重建扩容和全局生成一致性分别测。

**版本：** arXiv 2611.16126v1 · 2026-11-12，20页

## [2026-11 · 首次预印本] CADMAGEDDON

CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference

**元数据作者：** Pavlov, Oleg；Gavrilov, Nikita；Kabisov, Soslan；Savrasov, Gennadii；Kuznetsov, Andrey；Konushin, Anton；Zhemchuzhnikov, Dmitrii

**所读版署名：** Pavlov, Oleg；Gavrilov, Nikita；Kabisov, Soslan；Savrasov, Gennadii；Kuznetsov, Andrey；Konushin, Anton；Zhemchuzhnikov, Dmitrii

[Paper](https://arxiv.org/abs/2611.22563) · [PDF](https://arxiv.org/pdf/2611.22563v2) · [Code](https://github.com/kulibinai/cadmageddon/tree/368fb87d5ff4c773c0c9ba79a4743c1ade50e813)

**方法：** CADMAGEDDON从完整目标mesh恢复可执行CAD。几何工具先修网格、对齐主平面，并拟合命名截面、线弧、层高、解析面和孔组；VLM选实体名字、操作和布尔关系，拟合值提供数值。每次构造一个feature，执行后以missing/extra体积和局部表面偏差校验，可undo/drop/replace；driver按目标mesh的最小残差选择保存版本。CadQuery与FreeCAD后端共享测量接口，生成可编辑构造序列。

**实验协议与预算：** Qwen3.8-27B FP8/vLLM、温度0.2、250K context，报告运行用4GPU tensor parallel。主表每part一次尝试，DeepCAD/BenchCAD30命令，其余60；截断回复15K→30K重试另计。BenchCAD-2公开23例取最多5次最佳，Qwen Code为2次，私榜28例/四视图输入不同。Fig3曲线按GT挑预算内最佳版本，是上界；实际driver按输入mesh残差选。单48GB可容纳模型与报告多GPU质量/成本分开，MIT代码的CAD内核/推理服务条件需配套。 driver在模型声明DONE后，以连通误差patch覆盖至少1%的target surface作为继续条件；clean residual还约束微小fragment总体积至多0.2%。budget内返回missing+extra volume最小的已保存版本，评估GT和预算曲线oracle selector分别记录。

**数据与任务：** DeepCAD/Fusion360/MCB各300、BenchCAD1000、CADENA-Bench60，另BenchCAD-2公开23。前三组按face-count三分位各取100，BenchCAD随机抽样；CADENA按6家族各10、筛5–95百分位，4参考mesh修复后主表计入，附录另报56未修复例。全部输入为CAD导出的干净单件mesh；训练语料污染、真实扫描缺损与装配泛化另查。完整样本ID、修复版本、原frame和许可随原始数据入口保存；同一part的多次attempt和保存版本不能作独立资产数。

**指标：** 参考bbox最长边归一化到1，在参考frame比较。IoU/GMS仅在有几何输出例上平均，IR另给；CD为8192表面点的对称距离、跨part中位数乘1000。BenchCAD官方64³体素IoU按交付STEP计失败0，与Table1自有IoU分开。BenchCAD-2为0.8校正128³体素IoU+0.2 Betti拓扑项，并报sF1、≥0.9例数及全部attempt成本。输入mesh残差不使用GT程序；Fig3的GT最优预算曲线与实际交付平均有不同选择器及失败分母。 Table1对CADENA/CADFather/StepCAD预测mesh统一重评分，CADFit则导入既有per-part metrics并按外部固定计算预算处理超时。比较时记录metric来源、返回geometry的条件分母、IR与全部尝试成本，结合volume残差和surface-type GMS评估恢复质量。

**结果与消融：** MCB IoU/GMS0.933/0.818对CADFather0.862/0.705，IR0.67%；BenchCAD自有IoU0.999与官方STEP体素0.991分列。BenchCAD-2 CadQuery/FreeCAD分数0.933/0.925，均20/23≥0.9；各自最多5次与Qwen Code最多2次的0.790不当同预算消融。Fig3前10命令DeepCAD/BenchCAD的GT-best IoU0.980/0.966为上界；给定目标mesh的残差选择、参考surface质量和实际单次交付分别衡量。模型可本地放置不等主表在单GPU测得。

**适用条件：** 恢复对象的完整mesh已给定，目标为既有形状的参数构造恢复；新资产形状分布、遮挡补全与缺件生成另设任务。只在CAD导出干净单part验证，未覆盖扫描噪声/缺区域/assembly。数值以literal写入，圆角/倒角可由显式solid表达，原始设计意图和参数依赖恢复另验。初始截面步长、工具能命名的几何限制表达能力。跨榜图像/mesh、公开/私有子集与best-of预算不同，不能归因模型规模；多GPU长context的30–60交互成本需完整报告。

**版本：** arXiv 2611.22563v2，18页，2026-11-18。

**资源与许可:** 作者提供agent及几何测量/检查接口，MIT许可；CAD内核与模型服务按作者配置。

## [2026-11 · 首次预印本] Spe3DUp / Faithful Trajectory Distillation

Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation

**元数据作者：** Liangchao Xu；Jiaye Fu；Youtian Lin；Feihu Zhang；Yao Yao

**所读版署名：** Liangchao Xu；Jiaye Fu；Youtian Lin；Feihu Zhang；Yao Yao

[Paper](https://arxiv.org/abs/2611.34141v1) · [PDF](https://arxiv.org/pdf/2611.34141v1)

**方法：** Spe3DUp分别加速粗几何与细化：先把teacher CFG速度回归到单条件分支，再让同起点、图像和粗几何的student一步匹配teacher多Euler步区间终点。细化null-image分支仍保留粗几何voxel anchors。解码复用低分辨标量场，仅在近表面/符号不一致区域重算，并在预算未收敛时回退更多查询。mesh按空间分区做保护边界QEM，再拼接与全局简化，联合减少采样、解码和交付处理瓶颈。

**实验协议与预算：** Hunyuan3D-2.1粗形接UltraShape细化，teacher50/50步且双CFG，student10/5步、无runtime CFG。主DMD训练约570 A800 GPUh，FTD约1300，延长DMD1400另作预算实验；同teacher粗形隔离refiner效应。全链时延用L20，解码子配置Field时间用A800，CPU简化16workers，硬件/阶段要分列。主文将数据和interval网格设置指向附录；精确样本数、teacher子步与版本设置需随目标实验配置提供。

**数据与任务：** 输入为参考图像，粗形输出mesh再供细化；训练数据latent/图像对、训练/验证/测试数量和完整划分在主文未列。真实参考图像对应资产重建与类别层面生成分别定义，不能以摘要的输入一致性替代泄漏审计。正文描述同测试集的粗形/全链/固定teacher粗形实验，应保存资产ID、参考mesh、相机、归一化和seed对齐后再汇总。基础模型数据与条件编码器来源沿原始论文追溯；数据规模、许可、访问条件和模型权重条款未核字段留空。

**指标：** CD表值乘1000，F-score阈值0.01，法线一致性、silhouette IoU与ULIP-2分别衡量几何和图像对应。固定teacher粗形的refiner表与各自产粗形的cascade表不同；silhouette示例经pose/scale对齐。解码表以原始decoder输出为参考的表面偏差，与到真实目标的CD分开，Field时间/整体时延也分开。单DiT倍速、匹配后处理下5.9全链倍速和对原始teacher7.7全链倍速各有基线，不能将阶段10.0/19.9倍直接汇总成总速。 noise-to-data路径为x(t)=(1−t)ε+tz，学生从同一x(a)出发，以(b−a)v的一步更新对齐教师区间端点。细化的null-image分支继续携带同一粗几何；按同图像、同粗几何和同起点组织配对。

**结果与消融：** 全链teacher/FTD CD15.7/15.2、F0.575/0.583，IoU0.839/0.837；不称所有指标超teacher。DMD换同teacher粗形后CD29.1→15.9，定位粗形误差；FTD同粗形为15.4。单蒸馏端到端2.7倍，加解码/简化对原teacher7.7倍，匹配处理为5.9倍。A800 Field复用11.1秒/偏差6.59×10⁻⁴，重算12.3秒/1.52×10⁻⁴；16worker简化53.2→7.8秒。DMD延长570→1400 GPUh全链CD29.1→46.9，只解释该训练recipe。 Table3原始/加速decoder的CD均0.0356，F@.01为0.2621/0.2620；Table4采用原始decoder输出作为deviation参照。固定教师粗几何时，延长DMD训练后的细化CD为15.8，完整cascade为46.9，分别定位局部细化和上游粗生成的变化。

**适用条件：** 匹配teacher区间终点是条件轨迹训练目标，有限步student与teacher全分布严格等价需额外证明。主文无完整样本数、划分和误差条，小幅teacher差值不能作显著质量超越。主DMD预算低于FTD，延长训练对该recipe的劣化不推广到所有分布匹配方法；重用teacher粗形显示级联上游错误。解码重算回退与分区QEM的实际预算、边界/拓扑质量应随相同目标面数共同报告；L20全链和A800 Field子实验不拼成同机时延，完整参数需匹配相应实验的附录配置。

**版本：** arXiv 2611.34141v1，11页，2026-11-25。

## [2026-11 · 首次预印本] TOPFlow

TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation

**元数据作者：** Zhang, Kaiyi；Hao, Dehao；Weng, Haohan；Yang, Xianghui；Chen, Zhuo；Quan, Long

**所读版署名：** Kaiyi Zhang；Dehao Hao；Haohan Weng；Xianghui Yang；Zhuo Chen；Long Quan

[Paper](https://arxiv.org/abs/2611.37005) · [PDF](https://arxiv.org/pdf/2611.37005v1)

**方法：** TOPFlow将每个父体素的8子占据建模为255种非空模式的联合后验。空间条件树保留完整先前决策，分支logits加合法完成数log-offset，使零logits对应模式均匀先验；完整模式似然训练。共享DiT特征上批量评估127树状态，枚举后验均值驱动连续flow，逐层细化后以Nexus连接模型成mesh。数量K、粗分配L和细布局三个温度分别变换同一后验的条件因子，固定后验下保留相应边缘分布。 每个父节点的非空占据分布包含255个模式；补全数量的log偏置使零初始化分支沿路径相消，得到均匀的完整模式分布。训练按完整路径求和active决策损失，保留每个模式的似然权重。

**实验协议与预算：** 约1.17M筛选Objaverse/XL资产，1024³量化、深度10，8 H20约6天/350000更新、global batch128、AdamW10⁻⁴。输入16384或40960带法线表面点；每层20 Euler，CFG2，Toys/Obj无最终数量条件，DenseMesh数量条件4000。Nexus为匹配重实现，额外参数只计vertex denoiser。温度先在128开发对象搜索125组合，再将固定选择报告于不相交256对象；4复杂度组、10000次分层配对bootstrap给95%区间，分别看顶点DCD与最终mesh。

**数据与任务：** Toys4K1068、Objaverse500、DenseMesh222个测试对象按UID排除训练。前两组来自既有mesh，DenseMesh是生成式模型输出的稠密资产；表面同时提供条件点与比较参考，任务为点云条件紧凑mesh生成。附录将参考最长bbox边归一化为1.98，UID种子源42；温度开发128与报告256对象互斥，并按参考顶点复杂度均衡。需保存实际对象ID、参考mesh/法线预处理、基础生成器版本及许可；资产、条件点、生成mesh和采样查询各有计数单位，数据集入口由论文追溯原始发布者。

**指标：** mesh CD为双向未平方点到连续三角面距离均值，乘1000；采样HD乘100，NC取法线绝对内积、忽略朝向，每个mesh表面100000面积均匀查询。V2S直接测生成顶点到参考表面；DCD对唯一顶点按最近匹配重数惩罚局部集中，指数距离系数1000。表面F-score用每个mesh表面20000点、阈值1/128，为4最细体素宽度，表值百分比且依赖连接模型。温度配对区间以对象重采样，顶点指标、mesh指标与分辨率/条件输入共同记录，跨论文DenseMesh表需重新匹配评测集合和归一化。 在t≤1−δ时，附录给出局部速度误差上界16KL/δ²；有限步积分、温度和guidance后的生成质量通过独立实验评价。指标采用最长参照包围盒边1.98的归一化，100000个面积均匀表面查询使用由42导出的UID种子。

**结果与消融：** Toys16K CD/HD1.66/4.35对Nexus2.67/8.47；40K DCD0.262对0.317，但Toys自身40K mesh CD2.07高于16K1.66。Flat MLP离散后验CD2.48，空间树111为2.14、000为2.07，分开检验监督/结构/温度。独立256对象报告000相对111的DCD差−0.05853，95%区间[−0.06577,−0.05118]；联合调温J对000差−0.000274，区间[−0.002533,0.002061]跨零。J仍有较低mesh CD2.29对3.01、HD5.35对6.49，顶点与mesh端点可分化。

**适用条件：** 有限255项求和对已学局部后验精确，真实后验估计、有限积分和连接仍近似；同后验因子温度的边缘保持性质在轨迹更新后不能直接当最终数量保证。零温依次选条件最大值，带并列时保留混合，不保证全模式MAP或最小几何误差。逐层同步阻止跨深度异步细化；点云含参考表面与法线，单图遮挡泛化需另设实验。独立报告支持低温DCD趋势，联合调温对顶点DCD的优势区间跨零；mesh质量与数量控制应分别验收，完整成本需包括连接和参考预处理。

**版本：** arXiv 2611.37005v1，21页，2026-11-27。

## [2026-11 · 首次预印本] Rattan

Rattan: Growing Meshes with Structured Discrete Flows

**元数据作者：** Hao, Dehao；Zhang, Kaiyi；Weng, Haohan；Ye, Junliang；Gao, Xiangjun；Zhao, Zibo；Chen, Zhuo；Guo, Chunchao；Quan, Long

**所读版署名：** Dehao Hao；Kaiyi Zhang；Haohan Weng；Junliang Ye；Xiangjun Gao；Zibo Zhao；Zhuo Chen；Chunchao Guo；Long Quan

[Paper](https://arxiv.org/abs/2611.36991) · [PDF](https://arxiv.org/pdf/2611.36991v1)

**方法：** Rattan把顶点和连接分为两种连续时间马尔可夫链。Octree Flow在255非空子模式间展开八叉树，目标剩余子树规模决定事件强度，均匀拓扑顺序允许跨深度推进；Generator Matching学习强度λ和模式Q。Edge Flow从空图仅插入边，每无向边速率为两端λ×邻居pointer之和，稀疏状态配合候选softmax竞争。训练时GT事件可直接采样，推理用冻结速率tau-leap；边温度调整条件信念，最后以3-clique提取面。 Edge Flow的两个端点提议相加形成对称边率，定向训练目标将每条目标边的率各分一半。附录把方向目标拆成pair目标和端点分配KL项，最优强度对应条件期望缺失度的一半。

**实验协议与预算：** 约1.17M Objaverse-XL筛选mesh、少于8K顶点，1024³/深度10。Octree500000/Edge200000更新，global batch128，点云模型8GPU、图像模型16GPU；点云40960/16384点加法线，图像DINOv2-L518×518。Octree用50物理时间网格、ε0.05、M128、模式温度0.1；边50步、β0.3。Toys/Obj CFG0、Dense1、图像2。附录missed-expansion准则以预测均值代入并舍去后验方差，冻结速率采样属于近似；Nexus两阶段为匹配数据/网络/预算的控制重实现。 Dense Mesh的222个对象中，主表按BPT成功集合使用共同195个对象，另外保存Rattan的222个成功覆盖。自适应τ-leap的missed-expansion准则由预测一阶矩构造；后验二阶矩与实际NFE另行审计。

**数据与任务：** 训练与测试严格分离；Toys4K1068与Objaverse500对象筛至不超过4000面，64–8136顶点。DenseMesh基准有222个约500000三角面的生成资产；BPT在27例无有效mesh，Table1全部方法仅在共同195例上比较，Rattan自身222例均成功。222库存、195比较子集和27失败例分开，不能称Table1覆盖全部222。GT顶点连接实验、预测顶点完整mesh、单图定性各自计量。保存完整ID/失败规则/上游生成器版本，图像与点云条件分列；原数据和模型许可及访问条件沿论文原始入口核查。

**指标：** CD为100000点对连续三角面的对称未平方距离乘1000，HD采样最大值乘100，NC使用绝对法线内积；评估在归一化[−1,1]³坐标。GT顶点上的Edge F1=100×2|E∩Egt|/(|E|+|Egt|)，与面朝向/流形及完整mesh质量不同。训练加速4.9–12.0倍按达到固定指标的更新数，需另核每步时间和VAE训练成本。H20表的NFE/秒仅覆盖顶点生成；主表控制相同输入与匹配Nexus，其他基线条件接口不同，跨论文DenseMesh按实际195子集重评。

**结果与消融：** Toys40K完整CD/HD1.46/3.88对Nexus2.24/7.32；GT顶点Edge F1为88.3对85.3。Nexus顶点接Edge Flow的CD2.37高于原2.24，HD6.45低于7.32，阶段交换有不同收益。Uniform跨层顶点136.6 NFE/5.15秒、breadth-first89.2/3.49秒；对应CD1.46/1.75，质量/预算成对。GT图像连接消融β0.5/0.3/0.1的F1为83.0/83.2/83.7，CD2.98/3.44/3.59；提升边F1伴随表面误差变化。不得将顶点5.15秒或更新数加速当完整端到端成本。

**适用条件：** 纯插入图不能撤回早期误边，3-clique可含非真实面环且未指定朝向；法线NC忽略绕序，流形性、法向、穿插和可编辑性需独立端点。稀疏状态规模不等候选pointer计算完全线性；跨深度tau-leap的均值准则舍去方差，不能作全局误差保证。多数定量来自参考表面条件，图像演示的遮挡推断需同输入基准。DenseMesh共同195例须与222例成功率分列；固定点数、顶点/连接组合、温度、基线重实现与全链预算后再比较，跨论文同名数据集也需核实际子集和归一化。

**版本：** arXiv 2611.36991v1，19页，2026-11-27。

## [2026-11 · 首次预印本] Workflow-CAD

Mining and Simulating Engineer Workflows for Agentic CAD Modeling

**元数据作者：** Fan, Sunqi；Yin, Runqi；Chen, Lingshan；Liu, Zhiguang；Rao, Yongming；Xu, Qunce；Hu, Shi-Min

**所读版署名：** Sunqi Fan；Runqi Yin；Lingshan Chen；Zhiguang Liu；Yongming Rao；Qun-Ce Xu；Shi-Min Hu

[Paper](https://arxiv.org/abs/2611.38444) · [PDF](https://arxiv.org/pdf/2611.38444v1) · [Code](https://github.com/workflowcad/Workflow-CAD/tree/042fda41a171add7d7237bf849123dc22c4b7399)

**方法：** Workflow-CAD从原生feature tree与assembly关系提取工程意图级动作：约8500部件归并25建模workflow，配8种profile与1视觉工具；约97800装配提取20动作及pose/view共22工具。共享坐标、语义reference、profile预检把动作映射到SolidWorks原生操作，执行后验证体积/连通性/实体数并rollback。装配以接地、joint、闭环和耦合策略组织，finish需保存状态并通过采样运动或指定pose/自由度检查。 part接口共26个callable workflows，包含25个建模workflow与1个inspection；8种profile primitive属于共享参数schema。assembly的20个动作加pose/visual工具形成22个接口，按各自计数单位比较工具覆盖。

**实验协议与预算：** 主比较用Qwen3.8-Flash-Next-FP8、温度0/medium、禁cache；part最多40调用，assembly每part40及装配100调用，SolidWorks2025。Atomic API是一次性完整计划，无中间观察/修复；Workflow是闭环，0.78对0.21包含交互策略差异。另有固定同loop/backend/预算的专家设计与数据挖掘workflow对照。人类为3名机械研究生各做200任务、每题2小时，输入相同但工具/时间预算需分别记录。代码PolyForm Noncommercial1.0.0、基准CC BY-NC4.0，商业软件许可另备。

**数据与任务：** Workflow-CAD-Bench共200任务＝100文本部件、50三视图、50运动装配，装配含629组件出现次数。约50案例由专家直接做，其余约150由LLM在持续专家指导下构造，每例至少一次复核，文字/图纸从完成模型导出。workflow挖掘来自CAD-1K/Fusion360/AutoMate；案例构造覆盖与真实用户泛化分别评价。外部Text2CAD从DeepCAD测试去重后按序列长度分层取200；固定ID、与挖掘库的重叠和提示生成模型版本须记录。任务、部件角色与原始CAD模型单位分开，原始数据条款与基准非商业许可分别追溯。

**指标：** Pass@1要求一次自主多轮运行交付物通过全部检查；加权几何/结构分数与core-form率分别报告，评估只读最终CAD与rubric。33装配驱动旋转输入，常用121帧/1圈，两个多周系统361帧/3圈；原生穿插只查13帧。另17装配各3指定pose，关键点通过后才给无碰撞/稳定信用。三视图用silhouette/depth/thickness投影并搜索24正向轴旋转，不含镜像。Text2CAD IoU含失败零分，CD/HD仅成功例，需同时列成功率和超过固定cube的例数。 主assembly失败分层按先part generation、再structure、再motion的首次失败归类：50任务中25通过，1/8/16分别落入三类。motor组按121或361帧计算轨迹，interference仅13帧；pose组按3个配置计算，两组分别保留gate和覆盖率。

**结果与消融：** 同主骨干装配pass0.50对CADDesigner0.28、motion68.3对36.3，平均tokens2691.0K对4373.2K；整体pass0.78对0.69。三视图完整/无canonical frame/无语义reference为0.84/0.64/0.70，postcheck+rollback移除为0.80。固定loop的专家设计/数据挖掘workflow整体0.60/0.78，但工具覆盖也改变。Text2CAD均200例成功，IoU0.186对0.185、CD44.2对43.1；高通过率与表面距离收益分别解释。原文oracle/负控检验评估器的缺陷敏感度，独立复现需匹配环境。

**适用条件：** Atomic与闭环对照同时改变动作粒度、观察和恢复，单项贡献由同loop组件消融更清楚。采样运动与13帧穿插检查覆盖有限，动力学、载荷和连续碰撞另设验证。基准由同工作流可构造oracle保证覆盖，不等真实工程任务覆盖；专家设计与挖掘目录的操作集合也不同。系统限原生参数solid/机制，不覆盖完整曲面/钣金、CAM或仿真。用户协作和修改既有CAD未纳入基准；环境版本、商业软件、预算与案例ID需配套，重复运行不确定度和生产部署需独立评估。

**版本：** arXiv 2611.38444v1，47页，2026-11-28。

**资源与许可:** 固定commit042fda41a171add7d7237bf849123dc22c4b7399选定装配评测脚本与许可文档；代码PolyForm Noncommercial1.0.0，benchmark CC BY-NC4.0；SolidWorks2025采用独立软件许可。 解析自检用合成运动帧、轮廓相交与rubric核对测例；装配重评分经原生服务读取已保存装配体；STEP离线复核更新零件分数并沿用保存的装配与运动结果。三类脚本分别服务测例一致性、原生装配评估和零件补评。

## [2026-12 · 会期] SILSA

SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation

**元数据作者：** Tianjiao Yu；Xinzhuo Li；Yifan Shen；Ying Shen；Kiet A. Nguyen；Adheesh Sunil Juvekar；Ismini Lourentzou

**所读正式版署名：** Tianjiao Yu；Xinzhuo Li；Yifan Shen；Ying Shen；Kiet A. Nguyen；Adheesh Sunil Juvekar；Ismini Lourentzou

[Paper](https://neurips.cc/virtual/2026/poster/149726) · [PDF](https://arxiv.org/pdf/2610.02201)

**方法：** 每轴128个宽8的重叠窗口，PointNet式maxpool汇聚带法线和相对深度点，得到384 slice latent；空窗口用learned embedding。散射融合至16³，再稀疏上采样256³、DualMC提面。VAE用render/KL、单向pred→GT或对角线的PH匹配及相邻Betti转变监督，离散计数用STE。VAL每次velocity从零初始化、跨Transformer块累积读写，DINOv2条件flow生成。

**实验协议与预算：** Trellis500K训练；200随机Toys4K资产和50真实图像，作者声明与训练无重合，具体成员/检查方式主文未列。VAE训练显存以batch4/单A100测，Table3推断标为端到端每shape秒，完整计时边界/采样设置需随实现核对。所读v2为2026-11-25；NeurIPS poster2026-12-12，正式论文集日期未知。 同一已归档v2正文附录B补充：每mesh200K oriented points，latent C=512；VAE以AdamW1e-4、batch16、8 A100训5 epochs，损失权重depth1.0/normal0.5/mask1.0/KL1e-4/topology0.1。每轴拓扑采128截面、occupancy温度0.02。Flow含24层、hidden1024、16 heads、VAL16³，AdamW2e-4/cosine、batch256、8 A100训300K步；推理50 Euler步后冻结VAE解码。表3 memory的batch4是测量设置，不替换训练batch16。

**数据与任务：** 训练mesh、每轴窗口/384token、16³anchor、256³解码网格、200测试对象、50真实图分别计。保持源ID/资产许可/归一化/训练排重和测试图像来源；真实图缺少GT几何时，不把它们自动加入需要GT的拓扑统计。主文未逐项给两个测试群体的指标样本对应。 训练来源为Objaverse-XL/ABO/3D-FUTURE/HSSD；384×512为196608 latent标量，token数与标量数、每mesh200K点、128采样截面分别计量。

**指标：** 重建CD/F@0.01/0.005/IoU/平均Betti误差；生成CLIP/FD/KD/PSNR/LPIPS/COV/MMD。PSNR用dB差描述；KD持平单列。显存、固定token及表列秒/shape分别记，仍有三维体解码与提面成本。拓扑平均误差和逐对象精确拓扑正确率分别测。

**结果与消融：** VAE CD0.59/Betti1.582，对SparseFlex0.61/1.743；384token、17.4GB、0.34秒/shape。生成PSNR32.74对26.31，差6.43dB；FD10.16对10.31、KD均0.08。VAL CD0.72对direct-attention0.74，IoU89.11对89.13；每轴256与1024窗口的Betti1.53/1.77。去拓扑损失Betti4.43，完整1.58。

**适用条件：** 正文明确PH不直接罚未匹配GT feature；缺失由render及发生转变时的Betti项补约束。切片转变不能唯一确定完整3D拓扑，STE提供近似梯度。VAL记忆只跨当前velocity内的块，非跨整个ODE轨迹持久缓存。固定少token仍需体解码；更多切片或更细anchor在不同指标间取舍。

**版本：** arXiv 2610.02201v2 · 2026-11-25，26页

## [2026-12 · 首次预印本] Wayfarer / Consistency-driven Expansion

Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation

**元数据作者：** Zhaorong Wang；Xingchao Yang

**所读版署名：** Zhaorong Wang；Xingchao Yang

[Paper](https://arxiv.org/abs/2612.04915v1) · [PDF](https://arxiv.org/pdf/2612.04915v1)

**方法：** Wayfarer用累积3DGS世界的重投影颜色、深度与法线作为全景生成条件；按放大率0.8/2将区域分成保留、补细节和新生成。深度相符时回贴保留像素，SAM3实例与VLM对象/全景检查驱动局部修复。深度对齐后融合新Gaussian，并以历史自由空间剪枝避免遮挡旧观察。世界检查结合旧位置远场PSNR及路线VLM复核，失败则修复或缩短步长；生成场景支持全向观看与相机路线扩展。

**实验协议与预算：** 每步候选距离为当前非天空中位深度的1.5/1/0.5倍，最多2轮修复；新Gaussian若侵入旧径向深度0.9倍以内则删除，旧远场PSNR下降阈值1dB。24合成输入各扩一步、12户外子集，同一路线/相机评；每段13位置×4朝向、8侧向held-out相机与输入相机。5长路线输入按各方法适用路径，在初始非天空中位深度归一距离上匹配；近段0–3、远段3–10。报告生成/检查/优化/修复的全部调用，统一硬件与端到端成本表未在所读范围给出。 magnification以此前观察同一表面的最近camera距离除以新camera距离，0.8/2阈值分别控制keep、detail与create区域；paste-back还要求深度相容。world check以更新前的既有world为保持参照，0.9 radial-depth pruning同时用于初始化和densification后。

**数据与任务：** 评估单位分别为24两全景场景、12户外场景、5长路线输入、8消融世界及4自由空间剪枝场景。人评27参与者覆盖7场景，每对手8问题：4路线视频与4截图；sharpness/fidelity各216回答、stability/completeness各108，合648维度判断。参与者、场景、问题和维度判断分别计量，重复评分按人/问题聚类。系统使用现成图像生成器、VLM、PaGeR/WorldMirror与ArtiFixer，无新增训练集；外部模型/API、生成素材与输入图像的访问许可分别保留。

**指标：** Start PSNR/LPIPS测输入视图保持；CLIP-IQA+/Q-Align测无参考渲染外观。Coverage为不透明度至少0.5的像素占比，不能直接当新区域几何真值。远场PSNR测已观察位置保留，VLM一致性与人评按问题/模型版本记录。长路线表按配对距离范围取样，Wayfarer在不同对手配对中的样本和数值可不同。用户overall按648维度判断汇总，27参与者仍为聚类单位；静态可探索世界、光照、物理与交互各设评价端点。 将输入保持、历史world更新前后far-field保持、沿route外观和opacity覆盖分开计量。用户研究每opponent的648项来自27人×(4视频×4方面+4截图×2方面)，按participant和question聚类统计；各方面216/108使用不同分母。

**结果与消融：** 两全景start LPIPS0.110对HY-World2.0 0.120，PSNR29.87对30.61；无ArtiFixer时LPIPS0.101/PSNR30.05。长路线配对远段CLIP-IQA+0.452对HY0.342，对加修复HY0.416；近段修复HY0.498、Wayfarer0.490。累积消融PSNR27.37→31.87→33.27→33.09→32.73，avg IQA0.389→0.486→0.498→0.496→0.515。剪枝将最差旧远场下降1.66dB降至0.88dB；对HY的人评sharpness97.7%、overall85.2%，维度分别解释。

**适用条件：** 新区域主要由无参考外观和VLM判断评价，表面真值与动力学需另建测试；长路线距离匹配与同路径评估提供不同条件。修复提高外观时可能降低旧视保持，小步增加全景及优化调用，需同时比较覆盖、质量和总预算。遮挡/深度误差影响自由空间剪枝；固定PSNR阈值也依赖旧表示质量。复杂光照的跨位置阴影仍会不一致，外部生成器/检查器版本和人评聚类应固定，预印本结论按具体v1协议解释。

**版本：** arXiv2612.04915v1，2026-12-03，26页含合并附录。

## [2026-12 · 首次预印本] TopoRefine / Vertex Correction

TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation

**元数据作者：** Dongfang Sun；Xianze Fang；Jingnan Gao；Qiyuan Feng；Jiayin Zhu；Yunuo Chen；Jiangjing Lyu；Yichao Yan

**所读版署名：** Dongfang Sun；Xianze Fang；Jingnan Gao；Qiyuan Feng；Jiayin Zhu；Yunuo Chen；Jiangjing Lyu；Yichao Yan

[Paper](https://arxiv.org/abs/2612.05606v1) · [PDF](https://arxiv.org/pdf/2612.05606v1)

**方法：** TopoRefine针对生成mesh的顶点偏移和局部数量错误，以全局latent同时支持计数与坐标恢复。输入占据的粗网格定义候选单元；slot logits的前缀和在0到K间选数量，再以单元中心、固定rank编码及count构造坐标query。先用GT-count teacher forcing学习重建映射，再冻结两个decoder，以参考teacher latent和重建损失只适配坏顶点encoder。修正顶点后，latent flow预测对称边分数，三边过阈值成三角，并按预测法线定向。

**实验协议与预算：** 细/粗网格512³/64³，单元上限128顶点，encoder为1024个960维latent。计数decoder为4块/1024通道/16头，坐标为9块/960通道/15头。合成适配每GPU64例、300步warmup，BF16；干净输入概率0.15，局部增删20%–50%。坐标训练及适配均用GT-count query，推理用预测数量；超容量配对整例删除。先合成破坏，再与TaoFlowForge误差等比例混合；MeshFlow不参与适配。完整GPU数量、全阶段步数与时延未在所读设置明确。 附录的适配采用合成与TaoFlowForge样本等量混合并冻结两个decoder；细网格512³、粗网格64³及每单元128容量分别限定坐标与计数。腐败输入保留原粗单元占据，评价完整缺失单元时需配置扩展候选支持的机制。

**数据与任务：** 重建训练接近900000筛选mesh，来自内部集合、Objaverse和TexVerse；其中私有比例与完整许可未列。适配另含近400000 TaoFlowForge生成—参考配对，以及参考顶点合成破坏。测试TaoFlowForge/MeshFlow各300生成mesh，共用参考资产集，测试资产排除训练；两生成器结果按配对参考比较，不把600结果当600独立参考资产。额外LATO.2测试用于大结构缺失/失真的失效分析。数据访问、生成器版本、参考frame与配对许可分别记录，作者项目为资源入口。

**指标：** 逐资产计算并在生成器内macro平均：CD-L1/ECD/Euler表值乘100，HD/NC乘10。Euler误差为绝对Euler特征差除参考面数；与表面几何、边连接和非流形分开。T-F1按0.005D/0.01D阈值匹配端点与参考边，D为参考bbox对角线；NME为超过2面关联的唯一无向边百分比。eV/eF为顶点/面数比的绝对自然对数。顶点F1、几何误差、T-F1、数量误差与NME共同评价，避免单一封闭性指标掩盖删面。 候选单元内完整前缀的分数等于所选slot logits之和；Bernoulli前缀log似然中的其余项在候选长度之间共享。按同一候选单元集合比较allocation、坐标和connectivity，再以表面距离、参照拓扑及NME三个端点评价。

**结果与消融：** TaoFlowForge原始→TopoRefine：CD3.368→3.138、HD2.481→2.018、Euler7.035→4.974；MeshFix Euler0.860但CD31.590。拓扑独改CD3.368、固定数量坐标修正3.287、完整3.138。混合数据冻结decoder的顶点F1为91.6/29.4，对更新decoder91.7/28.9。TaoFlowForge T-F1@0.01为18.949→19.185；MeshFlow为5.622→5.700，但NME11.220→12.070。几何恢复、参考连接和非流形改善各自解释。

**适用条件：** 候选粗单元来自输入占据，模型不主动提出新单元，因此整块缺失部件与大幅形状失真需要额外机制。GT-count训练与预测count推理的差异、单元容量过滤和生成器域偏移需分别校准。三边clique和法线定向没有显式流形/无自交约束；低Euler差与参考连接恢复是独立端点。LATO.2严重失真时Euler下降仍伴随低T-F1与大几何误差。私有预训数据、完整训练预算及输入顶点/面数分布限制跨系统公平比较。

**版本：** arXiv2612.05606v1，18页，2026-12-03。

## [2026-12 · 首次预印本] SARe++

SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

**元数据作者：** Jia, Hanze；Wang, Chunshi；Liu, Ziao；Qu, Feiyuan；Tang, Tan；Deng, Dazhen；Luo, Yawei

**所读版署名：** Jia, Hanze；Wang, Chunshi；Liu, Ziao；Qu, Feiyuan；Tang, Tan；Deng, Dazhen；Luo, Yawei

[Paper](https://arxiv.org/abs/2612.05199v1) · [PDF](https://arxiv.org/pdf/2612.05199v1)

**方法：** SARe++从给定碎片集合生成装配后的query位置，再对各碎片刚体配准，恢复原物体的SE(3)位姿。几何与纹理encoder在同一表面query抽取token，分别LN后融合，加入坐标/法线与碎片身份条件。合成纹理在训练GT装配上生成并烘焙，保留原几何、位姿和接触标签。RRF用EMA旧生成器采完整候选，组内奖励映射到[0,1]，通过隐式正/负velocity分支的clean重建误差与冻结reference正则作forward-process后训练。 纹理融合投影初始化以保留geometry token，再通过训练把外观作为residual cue注入。RRF先固定已采候选，再在forward-noised状态上用正/负velocity的clean prediction与frozen-reference约束更新生成器，按同物体候选组归一化奖励。

**实验协议与预算：** 每物体5120 query按面积分给碎片，ShapeVAE几何encoder冻结，TriPoSG提供纹理token；Fig2将纹理分支标为可训练；监督训练100 epochs、4 RTX4090、AdamW学习率10⁻⁴。RRF在至少15片对象上再训20 epochs，每物体采8完整候选；奖励含pose/shape/contact/verify四项，主文未给全部定义/权重。推理50步Euler、最多50碎片，每片至少20 query；硬例扩预算比较用大于15片。训练奖励使用GT质量监督，推理不调用GT奖励；计量采样、刚体配准与可选第二次结构精化。

**数据与任务：** Breaking Bad Everyday/Artifact采用non-volume-constrained破碎设置并合成纹理；OmniObject3D将源mesh原纹理传播到碎片，RePAIR使用原生扫描纹理。几何输入、GT位姿、接触图和破裂区标签均为训练监督，合成纹理与原生RGB分别评价。主文报告四组数据，完整训练/验证/测试资产数和固定划分未列；Fantastic Breaks/FRACTURA的独立补充结果不混入主表。需按完整物体ID去重分组，再记录每物体碎片、query和候选单位，原数据许可与纹理生成工具访问条件分别遵守。

**指标：** PA为碎片放置CD低于0.01的比例，表值为百分比；整物体CD乘10³显示，旋转RMSE为度、平移RMSE乘100显示。PA计碎片，物体CD计装配，不能按query数当独立样本。区分SARe-Gen基线、同纹理分支置零控制、随机纹理、对齐纹理及完整RRF；分别检验输入证据与后训练目标。50步采样和query预算时延按相同硬件/碎片难度比较，接触质量、缺件鲁棒性及真实粘合强度各需独立测量。 分开主表geometry-only baseline与同架构zero/random/aligned texture控制，再比较RRF后训。query预算表固定训练5120，1280/2560推理预算的PA为66.65/83.25、CD5.35/2.19、时延0.35/0.46s；按物体聚类检验fragment PA和assembly CD。

**结果与消融：** Omni表1 SARe-Gen→SARe-Tex的PA95.22→97.72、CD0.40→0.23；表3同分支无/随机/对齐纹理PA95.14/95.02/97.72、CD0.40/0.41/0.23。RePAIR几何基线24.68/22.36，对纹理66.89/6.85；同分支无纹理为26.70/22.85，协议分列。Omni完整Tex+RRF为98.82/0.21，对Gen+RRF97.30/0.26。硬例5120/10240 query的PA88.72/89.53、CD1.60/1.56、时间0.90/2.34秒，精度与预算配对。

**适用条件：** 方法依赖已给碎片的几何和表面关系，评价目标是既有物体装配恢复；新资产形状分布、缺失几何生成与物理粘合另设任务。纹理合成/烘焙的不一致、侵蚀、缺片和额外碎片会削弱局部对应。奖励细节与完整划分需要配套记录，才能逐项重建后训练设置；奖励加权与forward-process目标不直接给出物理可行保证。完整训练成本、推理硬件和真实装配操作需与query预算表分开，生成式位姿采样的收益按固定输入碎片和原生/合成纹理条件解释。

**版本：** arXiv2612.05199v1，11页，2026-12-03。

## [2026-12 · 首次预印本] DuetCrafter / Hybrid Agentic Modeling

DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

**元数据作者：** Jiarui Liu；Weiyu Li；Xiao Chen；Zihao Wang；Jiazheng Liu；Ping Tan

**所读版署名：** Jiarui Liu；Weiyu Li；Xiao Chen；Zihao Wang；Jiazheng Liu；Ping Tan

[Paper](https://arxiv.org/abs/2612.06105v2) · [PDF](https://arxiv.org/pdf/2612.06105v2)

**方法：** DuetCrafter用整物体四视图作为共享空间计划，生成同相机的部件视图，再由Step1X-3D生成复杂自由曲面；规则部件以程序构造。VLM在渲染像素上标记接触区，反投影到mesh后以最小二乘估计刚体对齐；局部穿插则由控制柄、固定锚点和ARAP传播形变。slot/fit/hang关系组成装配树与邻接边，自顶向下装配并用渲染反馈修订，重复部件可共享mesh。

**实验协议与预算：** 多视图生成训练约650000资产、32GPU、27000步、每GPU batch4；SMD蒸馏32GPU、6000步、batch8，学生以4Euler步且每步仅条件前向生成单部件。全局与部件图像均用GPT Image 2接口。代理比较共用GPT6-Astra(high)，另列GPT6.1-Sol(high)及同Sol消融。16例统一居中/最长边归一化并渲染4正交clay视图；时延几何/纹理用单H100，需同时记图像API、推理、装配与重试成本。 Fig8阶段时间为planning2分27秒、decomposition8分25秒、generation19分04秒和assembly37分07秒；四项相加4023秒，Fig7完整流程4015秒。保留原始两组时间及8秒差异，额外核对聚合口径。固定同一已生成part meshes的直接装配对照另列，评价装配harness的作用。

**数据与任务：** 评测为16个代表案例，涵盖角色、动物、家具、建筑等，多部件复杂度不同；案例是资产单位，4视图为同资产观测，不能作为独立样本倍增。约650000生成器训练资产的来源组成、许可和与16例的重叠清单未在所读设置完整列出；固定训练/验证/测试ID及基准访问条款需配套记录。按完整资产ID控制泄漏，部件数量和布局提示分别记录；项目页提供方法入口，资产、基础模型与外部图像服务的访问和使用条件分别核查。

**指标：** CLIP-T/I对4视图平均并采用100×2.5显示尺度；CLIP-T文字为参考图生成的固定描述，CLIP-I用原图。SigLIP2 So400m/16、384×384按归一化图像embedding计算。VLM Geo/Aes/Sem各轴原始1–10分以clip((s−1)/9,0,1)归一化，衡量可见几何/美感/语义。PartCrafter额外部件数、OmniPart掩码、FullPart的3D框及FlexPart的2D提示均列输入条件；4步仅指原生部件学生，端到端分钟数和接触/穿插需独立量化。 contact区域以pixel-to-face映射回到真实mesh顶点，再解SE(3)最小二乘；ARAP在control targets及fixed anchors下优化局部旋转和顶点。分别评价接触区域对应、刚性配准、局部形变与完整assembly的几何端点。

**结果与消融：** 同Astra比较，CLIP-I190.35、Geo0.822，对Procedura184.64/0.770。Sol消融完整/无接触/无ARAP的Geo为0.785/0.674/0.770；无ARAP Sem0.867对完整0.859，保持轮廓与接触修正存在权衡。平均全流程Astra为1小时06分55秒，Procedura2小时49分31秒；Astra装配37分07秒、生成19分04秒，阶段时间与完整流程时间按两组原始统计列示。小样本渲染评分与代理/提示配置共同限定比较范围，保留几何工具的收益及总成本。

**适用条件：** 整物体与部件图像的随机性会传播到接触标记、比例和形变，ARAP的局部刚性正则需与可见轮廓、薄部件和装配约束共同检查。Geo由渲染判断，物理稳定性、穿插体积和真实可制造性各需独立端点。16例缺少重复种子和统计不确定度，外部图像/推理接口版本影响可移植性。原生4步成本仅覆盖单个学生采样，装配仍占主要时延；复用部件、并行分支与总API调用预算应在相同案例下比较。

**版本：** arXiv2612.06105v2，17页，2026-12-07；方法与结果分析保留来源版本。

## [2026-12 · 首次预印本] ContiStyle3D / Bilinear Latent Surface

ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control

**元数据作者：** Kangneng Zhou；Tao Wu；Linxuan Li；Yang Cheng；Haixin Liu；Weikun Liu；Jie Zhang；Kai Wang；Yaxing Wang

**所读版署名：** Kangneng Zhou；Tao Wu；Linxuan Li；Yang Cheng；Haixin Liu；Weikun Liu；Jie Zhang；Kai Wang；Yaxing Wang

[Paper](https://arxiv.org/abs/2612.05511v1) · [PDF](https://arxiv.org/pdf/2612.05511v1)

**方法：** ContiStyle3D在同稀疏支撑上建立F00/F10/F01/F11四端点：高通亮度/色残差参考与分组attention生成纹理载体F10，再分别相对原载体和纹理载体拟合调色板，得到F01/F11。分组描述符用于路由，attention的key/value仍来自原始token。K=(F11−F10)−(F01−F00)记录载体相关颜色方向差，双线性面F00+αΔT+βΔCs+αβK恢复四角，缓存端点后直接解码中间状态。

**实验协议与预算：** 冻结TRELLIS.1 image-large，种子20260626，稀疏结构/辅助SLAT/纹理采样8/8/80步；两个颜色端点各Adam30步，学习率0.015、梯度clip1.0。记录设备RTX6000 Ada48GB，解码损失体素16³。调色目标和保持锚点在分支拟合前固定，共享初始化经纹理方向投影和RMS重标定。归一化、平滑邻域、调色板空间分配和部分损失子项未完整定义；冻结模型仍有逐实例生成/优化成本，未报告完整时延。 regional routing的appearance groups用归一化patch descriptor、luminance、detail和图像坐标构造，attention keys/values沿原encoder tokens。两支color fitting固定各自carrier-relative target和preservation anchor，冻结weights的设置仍含每实例采样、30次Adam与decoder-loss成本。

**数据与任务：** 10内容图×12纹理图配对，15调色板循环指派，共120三元组、480端点GLB；参考来自MorphAny3D、StyleSculptor与DiDE。Table7将参考一致性/几何/部件消融限定为10三元组、1个内容物体，不能把生成覆盖当量化覆盖。连续交互消融仅fireplace的两张7×7网格，bull另有定性网格。完整split/原图去重/许可和访问条款未列全，按内容ID划分再记录三元组、端点和视图单位；训练基础模型来源另记，外部比较行的评测集合/实现匹配单独核查。

**指标：** F11的256×256标准视图用CLIP-I、5尺度RGB MS-SWD、每通道8bins HSV Bhattacharyya C-Hist和灰度参考LPIPS/SSIM；SSIM表值乘1000。主文命名InternVL2.5-8B为VLM评估器，附录称身份/提示/量表/聚合未明确，保留这一报告差异和未校准条件。几何为各mesh独立居中/单位球后100000点CD/HD，表值乘100，剔除绝对位姿/尺度偏差。网格RGB MAE在0–255前景并集计算，每方向42邻接对；25严格内部点与联合角点分别报告。 bilinear曲面的latent导数为∂F/∂β=ΔCs+αK、∂F/∂α=ΔT+βK，mixed derivative为K。将source-adjacent边界、joint corner的代数恢复与25个严格interior点的decoded目标达成分端点评价，按相同palette attainment比较几何与跨轴变化。

**结果与消融：** Table1原样记录CLIP-I0.778、MS-SWD17.50、LPIPS0.64；SSIM81.84即0.08184，对DiDE0.12519。附录将外部集合/实现未匹配的比较列为上下文，精确排序须同集合重评。自身几何联合CD×100为1.44，自比较1.03反映独立采样。单fireplace完整/去K的纹理步MAE8.52/8.77、颜色步8.67/8.99，联合角偏差0.00/36.40；25内部点变体差13.07±7.35是输出变化。角点零误差来自代数恢复，内部变化量需另配参考目标才能解释质量。

**适用条件：** 共享稀疏支撑固定坐标索引，解码几何仍受latent影响；软保持损失和投影仅约束所观测方向。四角双线性插值的混合导数K描述latent有限差，感知单调性、跨轴漂移和多视图深度/轮廓保持需实测。10三元组仅1内容，120生成三元组与另一bull定性网格不能扩大该量化样本。载体相关拟合需与共享残差、直接颜色赋值、固定几何Gaussian颜色优化在相同调色达成度下比较；PBR材质分解和物理光照变化另设任务，完整实现定义及重复种子/运行预算仍需补充。

**版本：** arXiv2612.05511v1，15页，2026-12-03。

## [2026-12] BLIP-3D / Unified Conditioning

BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

**元数据作者：** Weikai Huang；An Yan；Luyu Yang；Jieyu Zhang；Ziqi Ma；Sijun Li；Jared Darlington；Hongqiao Chen；Bohao Chen；Chenhao Zheng；Letian Zhang；Silvio Savarese；Georgia Gkioxari；Zhongzheng Ren；Ranjay Krishna；Zeyuan Chen；Ran Xu

**所读版署名：** Weikai Huang；An Yan；Luyu Yang；Jieyu Zhang；Ziqi Ma；Sijun Li；Jared Darlington；Hongqiao Chen；Bohao Chen；Chenhao Zheng；Letian Zhang；Silvio Savarese；Georgia Gkioxari；Zhongzheng Ren；Ranjay Krishna；Zeyuan Chen；Ran Xu

[Paper](https://arxiv.org/abs/2612.04855v1) · [PDF](https://arxiv.org/pdf/2612.04855v1) · [Code](https://github.com/SalesforceAIResearch/BLIP-3D)

**方法：** 冻结Qwen3-VL-2B与DINOv3-ViT-L/16，connector和同图共享view code把文本/单图/多图接入共同条件。TRELLIS2 O-Voxel/VAE冻结，结构→几何→材质三DiT顺序生成，joint变体用于分析。图像训练DINO/Qwen各以30%/10%概率drop；真实/合成数据按来源做caption和render-material审查，合成仅文本条件。

**实验协议与预算：** Table2实数合计1915823资产：1433828真实+481995合成，PBR1516829；新增BLIP3D-Real646328，另有TexVerse494287与TRELLIS293213。三流各300K步/batch256，文本真实60%/合成10%、单图15%/多图15%。test200来自169artist，val200独立；从训练池剔除hash/精确几何重合及structure-latent cosine≥0.95的近邻。512评测、seed0；geometry n200，reference-geometry材质n199；人评5人/50例。

**数据与任务：** 资产数与PBR子集、200对象/169作者、199材质样本、40交换色对/80prompt、5评者/50例分别计。test/val从所有池移除为作者协议，跨baseline私有训练不可独立穷尽验证。源许可、派生合成和各encoder/VAE依赖条款分别保留。

**指标：** 几何CD/F@0.01/0.05/NC/HD95；固定reference几何材质LPIPS/PSNR/SSIM/FID/CLIP-FID/CMMD。文本H-CLIP/KD/FD与prompt相似分开，稀有概念无GT。四view含对侧，三view排对侧分别测DINO相似；交换色对由blind VLM judge评分并与第二judge核一致。 40组换色pair的80个提示分别统计both-colors和pair指标；Table4的90%/88%采用不同成功事件。稀有概念按最多5个真实训练资产定义，100个概念使用prompt对齐；常见概念采用val200参照保真，保留这两组评价单位。

**结果与消融：** Image CD0.0248对TRELLIS2的0.0284，材质LPIPS0.165对0.191；NC0.746低于Hunyuan0.752。40色对/80prompt两色正确90%对58%。joint几何F0.663对cascade0.654，材质LPIPS0.170对0.165；四view对侧相似0.858对单图0.804，排对侧的三view0.842。主文人评image60.0%、text66.8%，5人/50例。 编码器推理消融在val200的同一模型进行：单视图双编码器/Qwen-only的F@.01为0.658/0.481，双编码器/DINO-only的LPIPS为0.171/0.182。数据配比消融用joint变体训练12K步；该组结果与主cascade每stream300K步分别解释。

**适用条件：** 共同输入接口与三阶段生成分别描述；固定GT几何材质隔离形状误差，不能当完整生成mesh的端到端PBR分数。四view含对侧与未见对侧实验条件不同；盲VLM色绑定评分与人评人口分开。joint选定源码/配置与主结果cascade版本需核具体checkpoint和参数，论文规模与单份配置不可互换。

**版本：** arXiv 2612.04855v1 · 2026-12-03，34页

**资源与许可:** 作者joint三塔模型、损失、trainer及推断代码使用CC BY-NC4.0。s3配置32K步、从106000-step checkpoint初始化，论文主cascade各300K步另列；资产、依赖和TRELLIS2子模块分别配置。

## [2026-03] ArtLLM

ArtLLM: Generating Articulated Assets via 3D LLM

**元数据作者：** Penghao Wang；Siyuan Xie；Hongyu Yan；Xianghui Yang；Jingwei Huang；Chunchao Guo；Jiayuan Gu

**所读正式版署名：** Penghao Wang；Siyuan Xie；Hongyu Yan；Xianghui Yang；Jingwei Huang；Chunchao Guo；Jiayuan Gu

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.pdf) · [Code](https://github.com/AuthorityWang/ArtLLM)

**方法：** 从完整mesh采样32768个带法线表面点，经Point Transformer v3、两层MLP和Qwen3-0.6B，先生成全部AABB、再生成关节定义。框/原点使用128量化级，转角48级、平移64级，轴方向用128项码本。先以部件布局任务训练，再联合布局、给定GT布局的关节和端到端任务。预测框扩张覆盖未包含的输入点，随后条件XPart合成几何；沿离散关节位置检测碰撞体积变化并分层搜索接触范围。 P3SAM预训练点编码器先做部件layout任务，再以该encoder/projector初始化联合SFT。几何/运动学共同归一到[-0.9,0.9]，box量化定义域另为[-1,1]；转动limit用[-2π,2π]、平移用[-2,2]。轴codebook先采XY/YZ/XZ单位圆，再于Fibonacci球做FPS。

**实验协议与预算：** 主评测沿SINGAPO划分，PartNet-Mobility中7类别77对象从训练留出。输入图先由Hunyuan3D 3.0生成mesh；各方法预测和GT做尺度/偏移、轴向转换，再按部件中心Hungarian匹配。分数先按类别计算、再宏平均；URDFormer仅5类别。固定关节合并，ArtAny检索库去掉GT部件。Table3另以PartNet-Mobility训练30 epochs并报告144个测试对象，成员表与主77对象分开。

**数据与任务：** 过滤后的20673个铰接对象：PartNet-Mobility2168、PhysX3D7672、Infinite-Mobility10833，合并覆盖43类别。初始程序生成约12K与最终10833分列；去除超过20关节及微小部件，固定关节合并、几何/关节共同归一化。主测试77对象/7类别；消融144对象另计。完整验证集、跨来源重复控制及逐资产许可未知。

**指标：** 部件mIoU/CD；关节类型准确率、轴角度误差、轴最小距离/支点误差、范围IoU和运动图准确率。按类别宏平均，不将77对象视作百分比的共同整数分母。19秒计时的硬件与前置mesh/XPart/修整阶段分解未知；真实轨迹在仿真中回放3任务为应用展示。

**结果与消融：** 主表mIoU0.6884、CD0.028、类型0.9084、轴误差0.1271、支点0.0801、范围IoU0.7398、图准确率0.7741；重训Singapo为0.4705/0.048/0.9065，ArtAny范围IoU0.8653更高。独立消融full部件IoU0.473、连续预测0.352；去多任务轴误差0.289劣于0.141，支点0.131略优于0.135。范围修整与三任务回放主要为定性展示。

**适用条件：** 上游完整mesh、框覆盖和条件部件生成共同决定结果。逐关节相对其他静态部件的离散搜索覆盖特定运动路径；同时多关节运动、质量/摩擦和接触动力学需各自验收。论文明确未联合预测物理属性。主77对象与消融144对象、给定GT布局辅助训练与端到端推理分别比较；不从19秒推算完整图像到可仿真资产加速比。

**版本：** CVPR 2026会议开放版，11页

**资源与许可:** 作者项目链接的仓库含artllm、XPart、inference、preprocess与train.py入口；页面标示MIT，XPart依赖和来源数据条件分别记录。

## [2025-12] Lafite

Lafite: A Generative Latent Field for 3D Native Texturing

**元数据作者：** Chia-Hao Chen；Yuan-Chen Guo；Zi-Xin Zou；Ze Yuan；Guan Luo；Xiaojuan Qi；Ding Liang；Yan-Pei Cao；Song-Hai Zhang

**所读正式版署名：** Chia-Hao Chen；Yuan-Chen Guo；Zi-Xin Zou；Ze Yuan；Guan Luo；Xiaojuan Qi；Ding Liang；Yan-Pei Cao；Song-Hai Zhang

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.pdf)

**方法：** 体素内point self-attention与point-to-voxel cross-attention聚合位置、法线和原色，再经稀疏VAE。局部网格decoder接受3D查询点输出RGB，以点颜色L1与KL训练；颜色加Gaussian扰动，Eq5的输入与目标均使用扰动颜色。相同encoder以白色点云提供几何条件，latent与噪声状态拼接输入flow。先几何→albedo，再以albedo latent条件生成roughness/metallic，第三通道零填充；最后在UV采样三维场并超采样烘焙。 纯几何条件把点颜色固定为(1,1,1)，用同一encoder生成与目标texture空间对齐的latent；局部编辑把选中表面区域映射到latent体素并重采样，UV烘焙对每像素足迹作随机多点平均。

**实验协议与预算：** 约1M带纹理资产来自Objaverse、Objaverse-XL和TexVerse。VAE600K步、16 A100、batch16；albedo flow500K步、32 A100，64³后128³，PBR阶段再微调；AdamW1e-4。VAE约2M表面点、缓存latent约5M点为训练描述；Table3另列20480–4096000点消融。生成测试约800个商业模型mesh，来源为200张prompt图，按3规范视图评测。 比较PBR与默认材质时固定roughness、metallic、光照和view；独立报告RGB/albedo与RM的指标。按200参考图分组约800几何，记录商业几何生成器与appearance参考的关系。

**数据与任务：** 训练单位是约1M个3D资产，聚合源的逐项数、训练/验证/测试成员表及跨源去重规则未知。约800个mesh与200张参考图不是800个独立参考条件；同图生成的形状按条件分组。训练发光材质做色彩合成，剔除outline shell；这些归一化后的颜色定义需保留。人评20用户、每人30例、总600次选择，独立不同测试例数量未知。

**指标：** VAE：多视渲染PSNR/SSIM/LPIPS，衡量已知纹理重建。生成：unshaded/shaded FID与CLIP/DINO特征FD/KD。下述生成数值采用unshaded设置；PBR材质与默认材质比较需固定roughness和照明。人评为三个候选中的选择比例；Table4为独立VAE设计消融。

**结果与消融：** Table2 VAE128 PSNR34.62、SSIM0.967、LPIPS0.039；TRELLIS-RF128*为23.07/0.880/0.127，其中*为64分辨率模型直接升到128。Table3在128分辨率以20480→4096000点，PSNR26.07→34.45，不能直接拼接Table2的34.62。生成unshaded FID107.46，低于MaterialMVP113.20、略高于UniTEX106.45；FD-DINO67.16，低于67.67/69.74。Table4完整PSNR32.69、去point attention30.83、去颜色扰动31.62。人评58.5%/24.7%/16.8%，对应Lafite/MaterialMVP/UniTEX。

**适用条件：** 超过10 dB来自已知纹理VAE重建比较；新纹理生成另用分布指标和人评。百万点采样、latent缓存和UV烘焙计入系统成本。完整商用资产训练来源与参考图近邻关系未知，生成几何新颖性不自动排除外观条件泄漏。连续场支持查询和局部编辑，特定文字图案仍受二维语义先验限制；RGB/albedo和PBR通道分别验收。

**版本：** CVPR 2026会议开放版，12页

## [2025-11] Diff4Splat

Diff4Splat: Repurposing Video Diffusion Models for Dynamic Scene Generation

**元数据作者：** Panwang Pan；Chenguo Lin；Chenxin Li；Jingjing Zhao；Yuchen Lin；Haopeng Li；Yunlong Lin；Kairun Wen；Yixuan Yuan；Yadong MU

**所读正式版署名：** Panwang Pan；Chenguo Lin；Chenxin Li；Jingjing Zhao；Yuchen Lin；Haopeng Li；Yunlong Lin；Kairun Wen；Yixuan Yuan；Yadong MU

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.00503v2)

**方法：** CogVideoX的条件视频latent与相机Plucker token输入16层LDRM，输出Gaussian属性及10维形变；旋转用四元数乘法，低于0.005 opacity的Gaussian剪除。视频模型用flow matching，LDRM/head由渲染外观、Pearson深度相关/TV及运动位移监督训练。位移L2外另有预测位移L1惩罚；先静态几何、再高分辨率、后动态联合适配。

**实验协议与预算：** 训练40K步256²静态、40K步512²静态、20K步动态，合计100K步，32 A100约7天；推理30去噪步，之后LDRM前馈重建，无逐scene优化。评测32个不同文本场景各配5条相机轨迹，形成160条件样本；轨迹不是独立scene。主表30秒与AC3D+Mosca45分钟按各自系统边界记录，硬件/精确帧长未知。 所读正文AdamW初始LR1e-5、weight decay1e-4、cosine/BF16；总loss中photo/geo/motion权重1.0/0.5/2.0，photo内部LPIPS权重0.5、motion拟合权重2。前两阶段冻结8层DPT形变head，动态阶段解冻联合训练。

**数据与任务：** 约130000筛选训练scene/video；7合成源TartanAir、MatrixCity、PointOdyssey、DynamicReplica、Spring、VKITTI2、MultiCamVideo及2真实源RealEstate10K/Stereo4D。源池scene/frame数量不当最终筛后数量。真实源度量尺度借助SfM及已知相机高度/物体尺寸人工缩放的稀疏锚点，再拟合深度scale/shift；不是仅靠相对深度恢复绝对尺度。各源保留成员、划分、跨源去重与权利条款未完整列明。

**指标：** FVD/KVD、CLIP语义/审美、QA；MASt3R匹配数和前景/背景一致性为视觉代理；相机RPE不是GT场景几何或真实运动误差。相机路径由显式场渲染执行，控制保真与隐藏形状真实性分别评价。引用主表的一致性百分尺度与内附表C的0–1值分开。

**结果与消融：** 主FVD210.153优于AC3D+Mosca235.961，KVD2.316高于2.012；QA2.813低于2.842。匹配数5114.22对4500.68、前景88.32对86.23，背景89.89低于90.43。RPE平移0.012/旋转0.008，对AC3D3.001/0.810。去motion loss时FVD351.382、匹配4821.56；内附两阶段4DGT基线FVD245.3与joint210.2按独立舍入表记录。

**适用条件：** 前馈指无需每scene梯度优化；整体仍包含30步视频去噪。度量尺度依赖已知尺度锚点，范围和覆盖需核成员。匹配数、循环PSNR和渲染相机一致性不直接认证真实隐藏几何、物理材质或长时运动。160条件按32个scene分组；不把主表45分钟与另一处半小时共用一个加速倍数。 式6使用N=30、gamma_max参数7.5，且显式有1的偏移；按打印连续端点t=0与t=30代入得到8.5与1。比较CFG时应保存实际离散t网格，公式端点计算与已实现采样轨迹分开。

**版本：** arXiv 2511.00503v2 · 2026-04-07，16页

## [2025-11] WorldGen

WorldGen: From Text to Traversable and Interactive 3D Worlds

**元数据作者：** Dilin Wang；Hyunyoung Jung；Tom Monnier；Kihyuk Sohn；Chuhang Zou；Xiaoyu Xiang；Yu-Ying Yeh；Di Liu；Zixuan Huang；Thu Nguyen-Phuoc；Yuchen Fan；Sergiu Oprea；Ziyan Wang；Roman Shapovalov；Nikolaos Sarafianos；Thibault Groueix；Antoine Toisoul；Prithviraj Dhar；Xiao Chu；Minghao Chen；Geon Yeong Park；Rakesh Ranjan；Andrea Vedaldi

**所读版署名：** Dilin Wang；Hyunyoung Jung；Tom Monnier；Kihyuk Sohn；Chuhang Zou；Xiaoyu Xiang；Yu-Ying Yeh；Di Liu；Zixuan Huang；Thu Nguyen-Phuoc；Yuchen Fan；Sergiu Oprea；Ziyan Wang；Roman Shapovalov；Nikolaos Sarafianos；Thibault Groueix；Antoine Toisoul；Prithviraj Dhar；Xiao Chu；Minghao Chen；Geon Yeong Park；Mahima Gupta；Yassir Azziz；Rakesh Ranjan；Andrea Vedaldi

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.16825v1)

**方法：** 程序布局提取navmesh，45°俯视depth条件图像生成确定场景外观；AssetGen2的VecSet denoiser增加navmesh点token cross-attention，联合适配生成完整mesh。先生成4个高连接度枢纽，再生成1个余部，用连通分量拆解余部。目标物体高亮俯视图、全局参考及粗render驱动图像增强，以前景IoU接受/反馈迭代；粗shape latent和噪声latent拼接约束逐物体重生成。 navmesh稀疏点query与稠密点cross-attention不输入法线，也不加额外Transformer层；稀疏点的位置embedding再加到输出。对象增强中，coarse latent经位置编码与零初始化projection后沿序列维拼接噪声latent，去噪结束丢弃coarse条件token。

**实验协议与预算：** navmesh主量化为50个程序scene，每scene10–30物体、中等垂直变化；几何归一到[-1,1]³，重提navmesh后ICP对齐再算CD。分解另用合成scene，将对象/地形联合watertight得到whole及GTpart。逐GTpart找最近预测部件，非一对一匹配。图像验证IoU阈值、重试次数及完整系统硬件/训练预算未列全；约1分钟是分解阶段。 训练时navmesh使用对应GT scene mesh的缩放并共同平移；推理时改用procedural blockout的尺度。比较navmesh干预时保留blockout/参考图/生成mesh及重提取navmesh，以检查归一化、图像条件与几何控制的影响。

**数据与任务：** AssetGen2及scene训练来自内部artist资产库，规模/划分/许可与访问条件未公开列明。scene part数据经VLM筛scene、顶点焊接/连通拆分、保留ground、合并小part及质量过滤。mesh增强训练以2×2/3×3物体网格构造低容量重建退化，再按已知网格位置提取粗part；加入floater/缺面等扰动。50个navmesh测试scene与分解测试总体分开，后者精确scene/part数未知。

**指标：** 归一化且ICP对齐的navmesh CD量测形状对齐，不能同时作为绝对布局、全路径可走率或游戏任务成功。分解为GT→nearest-predicted部件CD/F-score@0.01/0.02/0.03/0.05，额外预测部件惩罚和唯一对应未定义。逐物体增强/全场风格主要是定性展示。

**结果与消融：** navmesh CD0.022优于AssetGen2的0.042、同scene数据适配Baseline*的0.038及匿名Model A的0.038。分解CD0.061、F@0.01为0.322、F@0.05为0.853；AutoPartGen为0.144/0.281/0.683，分解10分钟对1分钟。增强验证会拒绝改变朝向、缺/增几何的图像并迭代，接受率与全流程耗时未量化。

**适用条件：** navmesh是显式给定的结构条件，ICP分数会消去部分位姿偏差；最终物体增强后的导航连通性及碰撞需重测。最近邻部件评分可多对一，不能推完整实例分割精度。1分钟不包含布局、图像、全scene生成、逐物体增强和纹理；最终10视图生成/投影与UV补洞也应计入预算。上述结果采用2025-11的arxivv1技术报告设置，会议身份和版本作者分别列示。

**版本：** arXiv 2511.16825v1 · 2025-11-20，57页

## [2025-12] Track4DGen

Tracking-Guided 4D Generation: Foundation-Tracker Motion Priors for 3D Model Animation

**元数据作者：** Sun, Su；Zhao, Cheng；Mittal, Himangi；Mittal, Gaurav；Kukkala, Rohith；Chen, Yingjie Victor；Chen, Mei

**所读版署名：** Su Sun；Cheng Zhao；Himangi Mittal；Gaurav Mittal；Rohith Kukkala；Yingjie Victor Chen；Mei Chen

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2512.06158v1)

**方法：** 输入静态mesh的多视render与动作文本。每view从15×15前景网格中采8点，CoTracker3轨迹监督U-Net第二upsample block的相邻帧cosine特征一致性及soft-argmax位置Huber误差。第二阶段把可见投影位置的diffusion特征与Hex-plane特征拼接，预测Gaussian位置/旋转/尺度偏移；SH系数以时间cosine基展开，再用重建、4D-SDS和ARAP优化。 每view的15×15网格经foreground筛选后随机取8个query point；4个views对应32条按view组织的轨迹。第一帧采用随t退火的附加噪声，后续帧采用标准forward noising。冻结multi-view 3D attention，仅训练MV2V Adapter与spatiotemporal attention。Stage 2通过camera投影和ray-casting visibility筛选聚合diffusion feature，时间cosine SH与位置/旋转/尺度head分别建模颜色及形变。

**实验协议与预算：** Stage1每动画16帧/4视，20 epochs、16 H100约12–14小时，25采样步；论文batch1024=16动画组×4视×16帧，不当1024独立对象。Stage2先750重建迭代再250次SDS/ARAP，单A100每对象约40分钟。视频测试过滤训练重叠后Diffusion4D305对象；4D评测Sketchfab28和Animate3D20资产分列。 按固定asset/prompt/camera/time/seed配对，分别开关tracking losses、diffusion feature与4D SH，并记录实际可见投影数。Stage 1的16 H100×12–14小时折合192–224 GPU小时；每asset约40 A100分钟属于Stage 2。训练、tracker轨迹预处理、静态asset照明烘焙、25步video采样与逐asset优化分别计时。

**数据与任务：** 训练MV-Video来自Animate3D，当前论文未重复给完整规模和成员。Diffusion4D移除与Animate3D训练重叠后305对象；另有Animate3D视频测试。Sketchfab28将四点灯光/直接间接反射烘焙到顶点色后转Gaussian，不能当无光照albedo；另20个Animate3D资产。每资产源许可、数据开放版本、训练近邻控制与用户分配表未知。 为305对象、28资产和20资产分别保存source asset ID、训练交集剔除依据、动作prompt、view/frame索引。Sketchfab28的四灯direct/indirect lighting烘焙改变输入vertex color，比较时锁定同一烘焙资产与camera；按原始asset聚合多view、多frame和重复评价，报告每组有效样本与失败。

**指标：** 视频I2V基于DINO、运动平滑/时间保真、flow动态强度与LAION审美；4D为CLIP object/frame对图像/文本及复合CLIP-C，权重未完整列出。人评20人、1–5分，四个分项在Fig11实际UI分别列reference image、text、visual、motion；题数/每人对象分配未知。语义/视觉分数与几何对应、物理运动各自评价。

**结果与消融：** Diffusion4D I2V0.933对Animate3D0.919，动态1.356对1.348；Animate3D集I2V0.945对0.927，动态0.778低于0.787。Sketchfab28 CLIP-C0.9819对0.9801；另20资产CLIP-F(img)0.9447持平。去对应损失I2V0.844、动态1.505；full0.933/1.356，改善一致性伴随较低运动强度。人评文本/3D/运动/外观3.57/3.87/3.73/3.44，对Animate3D3.50/3.78/3.63/3.41。 Table4左侧移除position loss时I2V为.921、dynamic score为1.435，full为.933/1.356；右侧移除diffusion feature为.932/1.292，移除4D SH为.937/1.290，full为.940/1.286。右表使用重建render的视频指标，按各表的输入总体单列；在提高一致性和appearance的同时检查动作幅度与成功率。

**适用条件：** 轨迹对应监督针对每视图的时间点，不直接提供跨视角三维真值对应。输入静态资产和4D逐对象优化构成主要条件与成本，时间SH可改变外观而不改变几何；图像一致性不替代几何/物理评测。保留动态强度、外观与语义的取舍，遮挡可见性过滤和原资产保真需单测。灯光烘焙数据与可重光照材质区别对待。 visibility来自投影/遮挡测试，tracker给出单view时间轨迹；用held-out camera、遮挡再出现、静态asset保持与3D轨迹/接触检查评价后续动态资产。时间颜色可吸收外观变化，联合报告geometry轨迹与关闭时间颜色后的render，区分颜色适配和形变贡献。

**版本：** arXiv2512.06158v1 · 2025-12-05，15页；实读上述固定arXiv版，正式会议身份单独核对，正式正文与此版未作逐页等价匹配。

## [2026-06 · 会议月] Realiz3D

Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning

**元数据作者：** Sobol, Ido；Sohn, Kihyuk；Blum, Yoav；Zakharov, Egor；Bluvstein, Max；Vedaldi, Andrea；Litany, Or

**所读版署名：** Ido Sobol；Kihyuk Sohn；Yoav Blum；Egor Zakharov；Max Bluvstein；Andrea Vedaldi；Or Litany

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.13852v1)

**方法：** Domain Shifter为X加Wleft·Wright·e_domain，rank8域bias向每个token广播；它由域标签决定，不依赖当前token内容。Stage1冻结DiT、在无控制的两域图上学bias，Stage2冻结Shifter并微调backbone：有normal/position控制的合成图学几何，无控制的拟真图按层随机冻结早部block，并以概率0.1将早层置synthetic域。τB为40%层数；推断将前30%层或t≥950的全部层置synthetic，其他位置用real域。四视图2×2布局支持mesh纹理投影，以及通过LGM将文字多视图提升到3D。 真实域训练的冻结cutoff从早期0–40% block范围随机取值；domain reassignment另取早期cutoff，两个索引的对应关系需逐配置保留。并非每个真实样本都固定冻结前40%层。

**实验协议与预算：** 内部120K合成3D资产，每个4个512²正交视图及normal/position；拟真训练池由同一base T2I按相同文本生成每prompt4图，训练时单图attention且不使用视向描述。评测40个Sketchfab对象，另20 held-out对象选一次域切换参数。ImageNet参照由LLM选42类别、CLIP各取4验证图并分割，共168参照图，按类别与对象保留分组。64 H100、batch8、lr5e-5训练10 epochs，独立adapter训3 epochs；batch全局/每卡口径未列。DDIM50步；调参少于1小时，不是逐样本调参或端到端推断时长。 同一所读PDF附录C/B：先按0–40%、10%间隔选层cutoff，再在800–1000、50间隔选time cutoff；在20 held-out对象上一次性调参。SDEdit对照在500注入同一grid共享噪声、随后每图独立去噪；该对照与50步多视图DDIM生成协议分开。

**数据与任务：** 120K为训练资产数，4视图/资产与2×2图格为相关渲染；拟真池也是base模型生成图，和被拍摄照片分开。40为纹理/多视图评测对象，20为调参held-out对象，42×4=168为ImageNet类别筛选参照图。内部资产、base模型与完整训练split/访问许可未在所读版本给出；上游训练是否含参照对象/类别没有独立泄漏审计。mesh纹理由normal/position与文本生成RGB后投影，LGM是文字多视图分支的上游3D提升器；不把多视图或参照图数当独立资产数。

**指标：** 纹理分支将生成图回投mesh再渲染同视角，用PSNR/SSIM/LPIPS衡量自投影一致性；文字多视图分支先经LGM再测重投影。FIDB/KIDB对同prompt的base生成拟真图，FIDI/KIDI对筛选ImageNet图，分别测先验保持与有限真实图参照下的分布距离。CLIP测文字对齐；这些指标不等真实几何GT或PBR参数误差。40对象/168筛选参照下没有报告置信区间，分别保存参照池和对象单位。

**结果与消融：** 纹理表1：PSNR24.78/SSIM0.9153/LPIPS0.0865，对SynOnly25.76/0.9269/0.0831；FIDB141.90对168.21，FIDI200.24对218.29。文字多视图表3：PSNR19.02对19.66，FIDB122.01对168.60，FIDI196.01对215.57。表2仅两阶段DS的PSNR23.97/FIDI198.44，完整为24.78/200.24，控制一致性改善伴该真实参照指标变差。r8、40%随机冻结范围、0.1重分配概率、前30%层或t≥950的推断域切换构成实际设置；不把真实感与几何代理的取舍归为所有指标同增。

**适用条件：** 模型主要生成RGB多视图纹理和可提升到3D的视图；四个正交视角只能覆盖部分mesh表面，完整遮挡补全与UV烘焙成本另计。拟真训练图来自同一base模型，ImageNet参照又经类别/CLIP筛选，需分别检验照片泛化、筛选偏差和未见资产。照明先验可使纹理出现视向相关明暗，几何控制、albedo和完整PBR解耦需各自端点。公开比较依赖内部base与资产设置；64 H100训练预算与50步采样不是完整系统时延，3D结果还依赖给定mesh或LGM。

**版本：** arXiv 2605.13852v1 · 25 Mar 2026，21页

## [2026-06 · 会议月] REVIVE 3D

REVIVE 3D: Refinement via Encoded Voluminous Inflated prior for Volume Enhancement

**元数据作者：** Lee, Hankyeol；Baek, Wooyeol；Kim, Seongdo；Kim, Jongyoo

**所读版署名：** Hankyeol Lee；Wooyeol Baek；Seongdo Kim；Jongyoo Kim

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.27504v1)

**方法：** 从前景轮廓建立2D三角网格，用带零边界的cotangent Poisson方程和带符号平方根高度场生成Base 3D；SAM2部件mask经边界、重叠、面积、细长度过滤后逐个膨胀并叠加到前侧高度。该Inflated Prior先给出体积与局部线索，再编码到Hunyuan3D-2.1或Direct3D的3D latent，以z(t0)=a(t0)z0+b(t0)ε加噪，按输入图条件去噪并解码/MC提取mesh。t0增大可释放凸起先验以生成凹部和背面细节，同时降低原体积保持；在0.7–0.8间比较形状与语义。 内部空洞先从global inflation域排除；局部mask按大到小保留、不重叠叠加。mask filtering采用6-pixel外边界margin、3-pixel erosion、16-pixel内部空区margin，论文以pixels报告size阈值16与10000；细长比1:5、erosion损失95%与60–95%及5-pixel dilation共同控制局部prior。比较时保存输入分辨率、mask面积和实现中的阈值单位。

**实验协议与预算：** 训练自由插件，默认global/local inflation c=1.5、t0=0.8、guidance7.0、50步。作者在RTX6000 Ada上报告约3分钟/图，Stage1约2分钟、Stage2约1分钟；分割、backbone和上游预训练资源分别计量。新收集2,232张平面图构成困难测试集，Art3D约100图用于额外分析。用户研究51参与者，对10随机困难图的6方法旋转展示按Quality/Volume/Details作5级评分；附录报告918 individual ratings，参与者到图像的分配未完整列出，保留原计数。完整参数选择集、重复种子及置信区间未报告。 将global/local c、初始noise、backbone、mask与seed作为联合profile保存。对同一input和mask比较prior、refined mesh及量测修复后的mesh，登记Stage 1/Stage 2各自时长和网格状态。51人、10张image、6方法、3问题和918个reported ratings沿用各自计数单位，participant×image×method×question分配表另行核对。

**数据与任务：** 2,232为测试输入图像数，涵盖人、动物和角色，筛选了少阴影/遮挡等易平面化案例；无对应3D真值。ModelNet40用于类别级指标直觉核验；Art3D约100图与Edit3DBench编辑示例分别列出，后者仅展示定性编辑。所读版本没有新图集逐图来源/许可、去重族划分和完整访问条件，上游backbone接触过的角色/图像亦无独立审计。生成输出是显式mesh；多视图渲染、参与者、图像和评分数为不同单位。

**指标：** Compactness C=36πV²/S³，NA=1−H(p)/log128，p为面积加权面法向128球面bin概率；高C与低NA分别表征紧实体积与分散法向。先合并mesh、移到质心、以定向包围盒最长边归一为1；watertight且V/S有效时直接测，其他mesh用pitch0.02体素、填洞/闭运算、保留最大6连通分量后算体积/表面积并clip C到[0,1]。这些处理可抹去细孔、碎片，球状膨胀也可提高体积代理；用Uni3D/ULIP图像–点云cosine和输入语义共同判断。固定方向bin下另查旋转敏感性；无3D GT时不把这些数值当Chamfer准确度。 analytic V/S与voxel fallback分别报告有效数和失败数；fallback的fill/closing、largest-component与marching-cubes失败后的boundary-face area会改变量测对象。ModelNet40统计排除了加载或metric失败的mesh，按类别保留原始分母和排除分母。NA固定128方向bin，额外对同一mesh作rigid rotations并报告score范围，检查方向离散敏感性。

**结果与消融：** 主表Hunyuan backbone：Uni3D0.3043/ULIP0.1265/C0.2179/NA0.0767，对原backbone0.2759/0.1193/0.1408/0.1347；Direct3D分支0.3097/0.1375/0.2178/0.0908，对原0.2796/0.1315/0.2012/0.1019。Art3D消融c1.5下t0=0.6的C0.4296/NA0.0511/Uni3D0.3043/ULIP0.0979，t0=0.8则0.2691/0.0610/0.3382/0.1153：默认设置牺牲体积代理换语义对齐。局部部件和图像特定先验的定性消融优于仅轮廓或球先验，未给相同总体的完整显著性区间。 在c=1.5的Art3D表中，t0从.6到.8时C下降.1605，NA增加.0099，Uni3D增加.0339，ULIP增加.0174，均为原score的绝对差。volume、normal分布和semantic alignment沿不同方向变化，应按用途保留多个endpoint并按input成对汇总。

**适用条件：** 轮廓、部件mask与backbone共同决定结果，背面/凹部属于先验驱动的合理生成；2,232图没有3D真值，难例筛选限制总体外推。体素补洞和最大分量处理改变测量对象，需报告原mesh与修补mesh的孔、组件、薄结构存活率；低NA并不保证局部结构正确。平面卡通可能被预训练模型拉向写实风格；3分钟与50步是所述硬件/流程下成本，backbone、mask和数据许可需分别核验。编辑分支定性结果与100样本编辑基准的定量结果分开比较。 几何构建阶段排除内部空洞，量测fallback阶段执行hole filling；分别保存prior/原始输出/修复量测几何的空洞、连通域与薄结构。按backbone和输入角色家族分层，锁定mask filtering、render和point sampling协议，评价先验可控性与完整mesh可用性。

**版本：** arXiv 2604.27504v1 · 30 Apr 2026，20页；实读上述固定arXiv版，正式会议身份单独核对，正式正文与此版未作逐页等价匹配。

## [2026-06 · 会议月] AnchorFlow

AnchorFlow: Training-Free 3D Editing via Latent Anchor-Aligned Flows

**元数据作者：** Zhou, Zhenglin；Ma, Fan；Gui, Chengzhuo；Xia, Xiaobo；Fan, Hehe；Yang, Yi；Chua, Tat-Seng

**所读版署名：** Zhenglin Zhou；Fan Ma；Chengzhuo Gui；Xiaobo Xia；Hehe Fan；Yi Yang；Tat-Seng Chua

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.22357v1) · [Code](https://github.com/ZhenglinZhou/AnchorFlow)

**方法：** 将源mesh编码到Hunyuan3D-2.1 ShapeVAE；8个源视角经Gemini-2.5-Flash选图，图像编辑器按指令生成目标条件。源/目标共享加噪参照，Ft(X)=X+(1−t)vθ近似噪声端锚，算法1用(2−t)(Ftarget−Fsource)更新编辑latent。全局锚的精确约化目标含逐时配对差和跨时中点方差；实际损失只保留前者的下界，因此比较时另外记录跨时中点漂移。用两个条件共享的3D flow模型和latent解码实现动作、增删、替换与风格编辑，无额外训练/显式3D mask。 对两个时间点的条件算例，令source/target anchor都依次为−1和1，则每时刻pair差为0，relaxed loss为0；共同midpoint均值为0，精确reduced objective的temporal项为4。这个公式例说明pair对齐与跨时间共同anchor是独立端点。

**实验协议与预算：** T50、source guidance3.5、target7.5、nmin1/nmax41为默认；另比较(nmax,target)=(35,5.0)/(37,6.0)/(41,7.5)。100个Eval3DEdit样本按5类别各20均衡；源Objaverse-XL模型经aesthetic≥7.0筛选，Gemini2.5Pro生成类别/指令，8视角选图并由Nano Banana生成目标，最终优先正面源条件。H100(96GB)上报告单次3D编辑26.71秒；文本/视觉API条件构建、采样随机性和资源许可另计。方法无需新训练，未提供完整独立参数选择split、family泄漏或多种子区间。 v1 Eq10的gradient含(2−t)，直接代入Eq11另一个(2−t)会得到平方因子；Algorithm1只用一次。t=.5且给定同一δ时系数分别2.25/1.5，不能通过未说明的步长约定自动等同。作者release的anchor启用分支中，还把velocity difference与anchor regularizer相加，需明确signed dt、scheduler sigma、模型t归一化与anchor开关后逐步比较。

**数据与任务：** 100为编辑样本/任务数，每项含指令、源3D、源图和目标图；各20动作变化、增物、删物、替换、风格变化。源几何来自Objaverse-XL，最终正面视角/编辑可行性筛选引入条件选择偏差，100个样本不保证100个独立设计族。目标为图像编辑模型生成图，没有逐顶点编辑3D真值。图像构建模型的暴露和源资产族交叠未独立核查；完整样本版本、权重/API/资产使用权需要各自访问条款，论文方法描述不等数据授权。

**指标：** EVA02-E-14-plus CLIP：每个编辑mesh渲染6个512×512视图、仰角15°、半径2.4，平均与目标生成图的CLIPimg及与源caption+指令所生成目标caption的CLIPtxt。论文将前者作identity代理，实际直接测目标图一致性；应另测未编辑区与源mesh的几何保持、背面正确性和编辑成功。100任务×6视图为相关重复观测，按任务和5类别分组；六视角相似度与mesh面/顶点对应误差的单位分开。

**结果与消融：** 表1整体CLIPimg0.7173/CLIPtxt0.4866，对FlowEdit式inversion-free0.7106/0.4705，差0.0067/0.0161；editing-by-inversion0.7119/0.4737。删除类别本法0.7167/0.4735，对inversion-free0.7293/0.4884，保留类别退步。表2时长26.71秒，对inversion-free25.77、inversion34.86、direct21.01；同表与完整系统条件构建成本分开。增大nmax/target通常增强语义修改，删除/风格偏好较小参数，动作偏强；平均多个噪声方向可进一步稳定但增加调用。 相对inversion-free，removal的CLIPimg下降.0126、CLIPtxt下降.0149；整体两项仍改善.0067/.0161。26.71对25.77秒增加.94秒，按25.77秒约3.65%，这些是3D编辑阶段的给定运行设置。

**适用条件：** 单步噪声端估计与Jacobian标量近似是实际机制，逐时对齐下界没有约束跨时中点方差，需同时观察锚漂移、语义与几何保持。VAE重建已会损失高频脸部/衣服细节；用重建基线区分编码损失与编辑损失。正面视角、目标编辑图和CLIP评价共享语义偏好，6视角分数未验证未编辑区对应或真实新几何。正文更新表达与算法1的时间因子需固定具体采样约定后逐项比较；保留参数敏感性、删除类退步和26.71/25.77秒成本差，不外推为全部类别同增。

**版本：** arXiv 2511.22357v1 · 27 Nov 2025，20页

**资源与许可:** 作者src/anchorflow.py提供source/target条件的潜空间编辑；当前默认分支在启用anchor项时，将速度差加上(2−sigma)缩放的anchor项，再作signed dt更新。仓库根Apache2.0软件条款与Hunyuan模型、评估模型和数据条款分别适用。

## [2026-07 · 会议月] LATO

LATO: 3D Mesh Flow Matching with Structured TOpology Preserving LAtents

**元数据作者：** Zhao, Tianhao；Zhang, Youjia；Long, Hang；Zhang, Jinshen；Li, Wenbing；Yang, Yang；Zhang, Gongbo；Hladký, Jozef；Nießner, Matthias；Yang, Wei

**所读版署名：** Tianhao Zhao；Youjia Zhang；Hang Long；Jinshen Zhang；Wenbing Li；Yang Yang；Gongbo Zhang；Jozef Hladký；Matthias Nießner；Wei Yang

[Paper](https://proceedings.mlr.press/v306/zhao26bw.html) · [PDF](https://tianhaozhao668.github.io/LATO/static/paper/2603.06357v1.pdf) · [Code](https://github.com/TianhaoZhao668/LATO)

**方法：** VDF为每个表面点记录到其三角形3顶点的相对位移，加normal和坐标，经PointNet均值汇聚及sparse transformer压成128³、16通道T-Voxel。decoder逐层subdivide/prune定位顶点，对两方向拼接的vertex features作对称MLP连接预测；推理遍历全部顶点对。两阶段flow先采structure，再生成以log(vertex count)为条件的topology latent。作者release把预测边的3-clique作为triangle，并做可选补洞/长边过滤和normal修整；边信息与完整face集合分开验收。

**实验协议与预算：** 约400K训练资产取TRELLIS-500K/Objaverse/Toys4K/ABO，保留开放mesh。artist测试200来自G-Objaverse/Toys4K/ShapeNet；dense测试200由TRELLIS生成。VAE每mesh819200表面点，8H100训练4天、batch8/GPU；两flow合计7天、effective batch128。几何条件主表用与基线point cloud同源的GT结构voxel，图生结构flow另作定性。H100单batch计时跨200mesh，按实际输出face数列点，不能当固定面数一一配对。所读author v1为16页；PMLR正式17页版本身份另核。 把连接头的方向对称化与概率阈值一起固定。固定release使用σ(l_ij+l_ji)；正文的“两输出平均”需注明平均发生在logit还是probability域。当两个方向logit均为1时，和后sigmoid为.8808，平均logit后为.7311，在.8阈值下会有不同边选择；这是条件算例。阈值.5时两种logit缩放保持相同符号判定。

**数据与任务：** 约400K混合训练资产及200 artist/200 generated-dense测试分别计量；生成dense参考与真实扫描真值分开。作者称artist hold-out，但跨源资产去重、逐库份额和validation细分未完整列出。城市扩展示例来自网站收集数据，未给可直接沿用的数据规模/统一许可。首次arXiv2603.06357为2026-03-06，author PDF排版页脚为2026-03-09；ICML2026 PMLR306:162865–162881为独立正式记录。author code根MIT，第三方/数据/权重分别授权。

**指标：** VAE表报告dense/artistic的CD-L2、CD-L1、HD和绝对NC；生成表在几何条件下报告CD-L2/HD/绝对NC，保持两列总体与AE端点分开。计时同时给实际face数和单H100条件；全部顶点对的连接推理有二次规模成本，parallel flow与复杂度独立分别理解。连通边、三角face、流形、开放边界和法向一致性分别评测；边图相同的开放/闭合face集合需要额外face判别。

**结果与消融：** 几何条件生成dense/artistic CD-L2为.043/.044、HD.084/.081、绝对NC.832/.835，对DeepMesh.051/.046、.092/.089、.828/.827。AE CD-L2 .042/.040，与MeshGPT dense .042持平、artist .050比较，不能概括每项严格领先。VDF full消融CD.039/HD.075，对去位移.043/.092。H100列点包括5.031s/2702faces与9.873s/14809faces；FastMesh5.289s/4001faces等行有不同输出规模，不推全程统一加速倍数。

**适用条件：** 适用于以显式vertex/edge结构为目标的条件生成。固定author release以输入mesh的128³占据为条件、采用512输出配置，图像→structure链的预算单列。比较三个端点：顶点位置与边集合、三角face集合、训练目标。开放四面体的3个面与闭合四面体的4个面共享同一K4图的6条边，all-3-clique恢复得到4个triangle；要求保留开口的任务应逐face评价，并记录补洞、isolated-vertex rescue、长边过滤和normal修整。所读2026-03-06 v1中，ASL正类项在γ+=0时为log(p)，对p的导数为1/p；最小化该字面项偏向降低p。训练损失符号、目标优化方向与正式版本的对应关系单独核对；现有推理片段的适用范围是上述条件生成与装配流程。

**版本：** 作者hosted arXivv1 PDF16页；stamp2026-03-06、typeset2026-03-09，PMLR正式版本另记

**资源与许可:** 固定commit选取8个MIT source/config文件，含geometry-conditioned flow、VDF输入、vertex decoder及显式边/3-clique装配。未包含完整训练ASL实现、image-to-structure链、checkpoint或环境。

## [2026-03 · 所读版本月] Mesh Silksong

Topology-Preserved Auto-regressive Mesh Generation in the Manner of Weaving Silk

**元数据作者：** Song, Gaochao；Zhao, Zibo；Weng, Haohan；Zeng, Jingbo；Jia, Rongfei；Gao, Shenghua

**所读版署名：** Gaochao Song；Zibo Zhao；Haohan Weng；Jingbo Zeng；Rongfei Jia；Shenghua Gao

[Paper](https://arxiv.org/html/2507.02477v3) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b739d7ae14c0dd4c7619476f3f80ec98-Paper-Conference.pdf) · [Code](https://github.com/gaochao-s/Mesh-Silksong)

**方法：** 先按坐标选起始半边，在每连通分量内BFS分层并用前层半边顺序排列顶点；层内对称矩阵以W=8窗口/COO补充编码，层间矩阵以run-length和stars-and-bars组合编码。每顶点通常4tokens：block/offset坐标及两类拓扑，C/U/E标分量、换层和结束。Michelangelo point encoder与cross/self-attention AR模型联合训练。源码逐层生成faces并去重复；manifix开关另调用非流形face剔除与边界补洞，区分语法输出和修复后mesh。

**实验协议与预算：** 约100K训练mesh混合gObjaverse/ShapeNetV2/3D-FUTURE/Toys4K；过滤>10000tokens及每层>200vertices。保留1000 gObjaverse+200其他来源作评测，主表在留出gObjaverse随机500mesh上比较；非流形微调消融为新50K/仅manifold13K与1000测试，另列。模型24layers/hidden1024约500M，16H800约15天；4096表面点条件，7bit量化。先约100epochs instance-balanced，再200epochs过渡class-balanced。图/文字先用TRELLIS/LumaGenie生成dense mesh，再采4096点，不当直接单图/文本AR条件。 将7-bit量化、训练前non-manifold处理、采样token合法性、layer face解码和manifix后处理分别设为检查点。固定release在layer matrix尺寸不符时抛异常，部分解码异常会提前退出；保留完整输出、截断输出与无效样本的各自数量。manifix还需记录修复开关、实际删/加face数量和异常回退，测试调用者的默认选项单独核对。

**数据与任务：** gObjaverse母库约280K并不等于最终100K混合训练量；test reserve1200与主表500样本不是两套新增训练数据。非流形预处理在量化/增强后进行，连接分量与语义零件/可动物理part分开。论文主表完整mesh、训练token上限与长尾重采样条件需要保留；跨库重复、类别划分和逐资产许可未完整说明。正式ICLR2026题名/6作者与author MeshSilksong项目、arXiv2507.02477v3前置信息对应；首次2025-07-03、所读v3为2026-03-02，正式出版具体月/日留空。论文CC BY4.0、代码MIT，上游Michelangelo和权重/数据各自授权。 Table5的Manifold、Non-manifold与Manifold-to-Non-manifold按量化前后状态分组；第三列的全样本比例与“原流形样本发生转换”的条件概率分母不同。约100K主训练集、280K父集、约250K窗口统计集及50K/13K微调集各自保留ID与数量。预处理发生在rotation/scaling及量化之后时，按同一源asset归组核对拆分。

**指标：** CD/HD评几何，NC与绝对NC分别测有向/无向normal一致性。CompressionRatio=token_length/(9×faces)，bits-per-face=token-per-face×log2(vocab)，在同7bit量化下同时比较词表与序列长度。通常约4tokens/vertex和2tokens/face，对应约.22压缩比；近似面顶点关系受边界/Euler特征影响。词表10267、token上限10000、每层vertex上限200分别是不同预算，连接分量数量与独立资产数量也分开。 对三角2-manifold，设B为边界edge数、χ为Euler特征，面/边计数给F=2V−2χ−B；闭合球面取χ=2、B=0。约4 tokens/vertex导出约2/9压缩比依赖F相对拓扑与边界项足够大。实际统计需含C/U/E、COO和多token row，分别报告components、layers、V/E/F、边界edge和有效序列数；图连通分量不等语义部件。

**结果与消融：** 主表CD.025/HD.087/NC.792/绝对NC.924，对BPT.027/.094/.770/.909；bits-per-face26.652对28.478，压缩比.22对.26，而TreeMeshGPT同为.22。重采样使CD.032→.025、HD.103→.087、NC.700→.792。新数据微调中manifold+nonmanifold为CD.022/HD.080，对仅manifold.027/.090，属于不同训练量消融。m=200覆盖约99.3%层宽数据；7bit和10Ktoken仍限制细节/复杂对象，完整mesh时延未在该主表量化。 相对BPT，Bits-per-face减少1.826，即按28.478计算约6.41%；TreeMeshGPT的.22压缩比与本方法相同，但其42.000 bits-per-face采用不同词表。重采样的CD .032→.025减少.007，HD .103→.087减少.016，NC .700→.792增加.092。50K与13K微调比较同时改变数据规模，单独报告其几何改善与训练数据条件。

**适用条件：** 适用于点条件低多边形mesh生成和几何重拓扑。合法分层编码、量化后的几何保真、token预测有效性与修复后拓扑分别测；BFS相邻层边约束本身不替代完整manifold验证。源码manifix=true会返回原始/修复faces两份，修复含face删除和补洞，异常时回退原faces，评测需固定开关与失败处理。release README的100K lite checkpoint与原始训练/上游模型条件分开。连通分量token有助小结构表达，语义part可编辑性和真实关节/装配接口需独立验证。 固定release按layer矩阵构造三角形，层内使用cycle_basis中长度为3的环，再去重；这个具体face构造器与任意3-clique枚举分别对应不同输出规则。所读selected注释将此解码器标为旧版并提示某些拓扑的朝向误差，实际normal一致性须按raw/fixed分别测量。manifix删除非保留face并补长度至6的边界环；修复异常回退raw face。将这些release条件与正文的构造性质及正式版本分别对应。

**版本：** arXivv3原生HTML，2026-03-02；正式ICLR2026身份另核，实际阅读为HTML

**资源与许可:** 固定commit的MIT README及3个Python解码/修复文件，展示层矩阵解码、raw/fixed faces和条件化manifold修复。完整AR训练/模型、Michelangelo、checkpoint、数据和依赖未包含在5selected文件中。

## [2025-10 · 首次预印本] FullPart

FullPart: Generating each 3D Part at Full Resolution

**元数据作者：** Ding, Lihe；Dong, Shaocong；Li, Yaokun；Gao, Chenjian；Chen, Xiao；Han, Rui；Kuang, Yihao；Zhang, Hong；Huang, Bo；Huang, Zhanpeng；Wang, Zibin；Xu, Dan；Xue, Tianfan

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.26140v1)

**方法：** 三阶段均用conditional flow matching：TripoSG vecset先把box写成8顶点/12三角面的mesh latent；TRELLIS式显式voxel生成各部件结构，再细化纹理mesh。各part归一到[-1,1]³并独享64³ grid；global branch与part ID维持整体语义，块间交替intra/inter-part attention。将voxel中心和8角点映到2048³全局地址，合计9个位置编码与part ID相加，表达各局部voxel的真实空间跨度。该2048是位置寻址尺度，局部几何grid仍为64³。

**实验协议与预算：** PartVerse-XL报告40K对象/320K部件、超过200类别；主表100人工选取的未训练对象测试。8A100依次训练layout96h/batch64、结构144h/batch8、纹理144h/batch8。训练按box大小取最大30部件；每对象24渲染view随机选1，条件drop.1，CFG3.5。推理NMS IoU.7、过滤非box形状，超过30部件以固定前轮global tokens的序贯采样扩展。Part-CD在相同layout boxes下测，布局生成误差与局部几何分别评估；完整推理时延/显存主表未给。

**数据与任务：** PartVerse-XL来自Objaverse-XL：mesh连通/UV/material线索结合SAM-2/Samesh预分割，再以Blender人工合并/分拆/剔除，保留纹理；Qwen2.5-VL用整物与孤立part的对应视图生成caption。40K对象、320K parts及100测试对象单位分开，身份/资产家族级splitID、validation比例和各原始资产许可未完整列出。作者[项目](https://fullpart3d.github.io/)为资源入口，数据/模型/原资产各自授权。首次及所读arXivv1为2025-10-30；ICLR2026正式身份单列，正式月/日未知。

**指标：** 全对象F-score阈值.1、CD和ULIP语义分数，与固定相同box条件的Part-CD分别解释。正文未细列所有距离归一化/平方约定，跨库绝对值比较需统一尺度。每部件64³局部分辨率、2048³位置地址和最大30 parts是不同预算；inter-part全token注意力成本随部件/token总数增加。语义部件、mesh界面对应、关节可动性与碰撞/装配有效性分别测，图示编辑保持与量化稳定性也各有端点。

**结果与消融：** 100对象主表FullPart F-score.81/CD.11/Part-CD.36/ULIP.24，对OmniPart.77/.15/.42/.22；TRELLIS全对象.71/.16/ULIP.21，Part-CD不适用。center-only编码、原始metadata分部和共享global grid消融为同预算定性比较，未附对应数值表。增删/伸缩box编辑固定未编辑part的clean/noised latent，图示局部细节保持；没有从少量图示推总体零漂移或物理部件成功率。

**适用边界：** 适合图像/文本条件的原生可分部件3D资产生成。每part固定grid改善小部件表达，但训练只保留最大30 boxes，部件覆盖和细节精度需同时报告；多轮扩展还需检查重复部件/布局稳定。100人工选测样本和共享boxes的Part-CD限制总体泛化结论。未编辑latent固定与最终世界坐标mesh/接口不变分别验证，纹理mesh与真实关节/物理可用性独立。上述方法与实验数值对应15页arXiv2510.26140v1（2025-10-30）；ICLR2026论文集记录为45856–45876页，共21页，会议身份按该正式记录标注。两个版本的内容对应按各自正文逐项核对。

**版本：** arXivv1，2025-10-30，15页；ICLR2026正式身份与所读预印本分列


## [2026-04 · 会议月] Seek-CAD

Seek-CAD: A Self-refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek

**元数据作者：** Xueyang Li；Jiahao Li；Yu Song；Yunzhong Lou；Xiangdong Zhou

**所读版署名：** Xueyang Li；Jiahao Li；Yu Song；Yunzhong Lou；Xiangdong Zhou

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf)

**方法：** Seek-CAD用本地DeepSeek-R1生成SSR参数化CAD，Gemini对逐步渲染与生成推理的对齐给反馈，再修订code。SSR把sketch、extrude/revolve及可选fillet/chamfer/shell组合，CapType按START/SWEPT/END追踪被引用实体。混合向量/全文RAG提供检索示例，schema/功能/示例构成system约束。逐步图突出当前操作并弱化前序实体，最终图保留整体，便于区分构建步骤；外部VLM反馈和本地语言模型分工，不称整个pipeline完全离线。

**实验协议与预算：** 10000模型检索库，bge-m3与全文分数权重0.3/0.7、top3；DeepSeek-R1 32B Q4在1张RTX3090，context15000、temperature0.7/top-p0.8，Gemini2.0判断反馈。正文实现和Table2采用1轮修订，并比较0/1/2轮；方法段另写上限2，图中也有k2标注，需按实验具体轮数/调用预算比较。2000点几何采样，500例主测、200例消融，外部DeepCAD4000检索/300测试；版本/成本、检索与渲染耗时分别计量。 Table2的0/1/2轮在500个输入上分别给Pass@2 .77/.72/.55，几何指标只在编译成功的输出上算。比较轮次时同时报告初始/最终成功集合、全部尝试和失败，另在相同成功ID交集上做配对几何比较。Pass@2涉及两次生成，不能作为单次输出质量的直接权重；反馈、语法修复、render和检索调用数分别计。

**数据与任务：** SSR数据从ABC经Onshape Developer API/FeatureScript解析，保留支持的sketch/extrude/revolve/fillet/chamfer/shell。unsupported命令占比超过0.2才过滤模型，其余未支持命令忽略；CapType不可引用的交集边/面也会从refinement删除，因此目标几何可能是处理后版本。10000库与500测试声明不重叠，外部4000/300独立设置；仍需固定源CAD/家族ID、文本注释和处理映射，核训练泄漏与原ABC/Onshape许可/API条件，本文不提供这些资源统一许可。 [作者资源仓库](https://github.com/Sunny-Hack/Seek-CAD)另列约40000个JSON CAD模型及23313个Text–SSR pairs；四份pair数量为5199/6825/6275/5014。它们与论文10000检索库、500主测试、200消融以及DeepCAD4000/300设置分别登记，实际asset ID、文本派生、过滤和交集需对应。仓库根软件MIT条款与ABC/Onshape及各数据来源的访问许可分别核对。

**指标：** CD/HD/IoGT及Gemini1–5 G-Score仅在编译成功例计算，必须配Pass@k成功覆盖，不能把conditional质量当全样本成功率。Novel用ResNet50渲染相似度阈值0.8和比例0.8定义，衡量对检索库的图像距离而非版权或真实设计创新。Pass@k计k次生成至少一次编译，修订后新增错误可降低该值。逐步反馈人工“有帮助”分类与独立盲测/几何真值分开，报告初始、最终、失败分母和完整API/渲染预算。 Table4中67个Yes确认图像与CoT对齐，374个No指出二者不对齐，59个Unsure归入无效反馈；(67+374)/500=88.2%是该人工核对的分类比例。独立评价还需逐项检查原始用户约束、参数、CapType引用及修改后工程可编译性；保留VLM反馈前后的实际结果。

**结果与消融：** 500测试Seek CD0.1979/HD0.5566/IoGT0.7226/G3.5185，对同框架CADCodeVerify0.2164/0.5917/0.6562/3.3927；Novel64.04%低于CAD-Llama77.64%。修订0/1/2轮CD0.2275/0.1979/0.1966改善，但Pass@2为0.77/0.72/0.55，几何改善配编译退步。200消融full Pass@1/2为0.68/0.81，去CoT G3.6120对3.8409。500反馈67Yes/374No/59Unsure，88.2%被归helpful是该人工复核口径，不是普适正确率。 Table2从1轮到2轮，CD降低.0013、IoGT增加.0121，同时Pass@2下降.17，即17个百分点；这组条件几何改善应与编译覆盖变化一起展示。

**适用条件：** 几何与G-Score按编译成功子集评估，更多修订会改变被测子集，需同时报告失败覆盖。CapType无法引用部分布尔交集实体，数据处理会删这些引用/忽略unsupported操作；复杂度和真实工程公差外推受限。LLM本地部署仍依赖Gemini API视觉反馈，schema/RAG语料准备和检索泄漏影响效果。方法文字与图示的轮数不一致，采用明确实现/Table2的一轮设置并保留变体；VLM与CoT一致不保证原需求完整满足。

**版本：** ICLR 2026正式论文，21页；会议2026-04，所读文件发布日期未标。

**资源与许可:** 作者发布SSR数据及可视化、格式转换资源入口；当前软件MIT条款与上游几何内核、数据和外部VLM使用条件分别适用。

## [2026-04 · 会议月] CAD-Tokenizer

CAD-Tokenizer: Towards Text-Based CAD Prototyping via Modality-Specific Tokenization

**元数据作者：** Ruiyu Wang；Shizhao Sun；Weijian Ma；Jiang Bian

**所读版署名：** Ruiyu Wang；Shizhao Sun；Weijian Ma；Jiang Bian

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf)

**方法：** CAD-Tokenizer把sketch-extrusion序列编码成primitive级VQ token，mask pooling保留局部原语和全序列上下文，双向adapter对齐冻结LLM的embedding/logit空间。随后同一LLaMA学习文本生成和带原CAD的编辑，FSA在解码时限制curve/数值/结束标记及extrusion状态。VQ预训、adapter对齐和LLM LoRA分阶段训练；语法约束减少无效序列，几何拓扑、编辑意图和原对象保留需独立验证。

**实验协议与预算：** VQ encoder/decoder各5层、codebook2048/dim512，lr3e-4、最多250epoch/early-stop25；对齐只训练2adapter。LLaMA3-8B context1024/dim4096、LoRA r/alpha32、20epoch/lr1e-4。VQ在1张A10080GB、LLM在4张A600048GB；训练约100000pairs，测试1000，编辑/生成采样5:1。primitive上限12=9loop+3extrusion，约900/90000序列被过滤。Algorithm1写mask乘logits后argmax，二元乘法对负logit不能实现硬屏蔽，复现需明确invalid置负无穷等语义。 分别核对FSA的候选token集合和VQ primitive的masked max pooling。B.1文字描述零掩码相乘后max，Figure8标注对选中token作max；若允许feature为负数并在完整张量上直接max，零填充可能胜过选中值。应明确选中索引、padding值和编码器值域，再对相同primitive比较pooling结果。

**数据与任务：** 数据来自SkexGen格式转换的CADFusion与CAD-Editor，VQ只用一半训练数据，LLM还见未被VQ encoder训练过的样本。作者称两任务内容不同而合并时未进一步去重；CAD-Editor沿原SkexGen划分，CADFusion全部源自其train，并额外标200pairs作test。应固定源CAD和家族级交叉去重/派生映射、任务分母及测试来源，样本pair数不等独立物体数。

**指标：** F1-skt/ext计序列匹配，CD计配对几何，COV/JSD/MMD计分布，IR计无效比例；分布量和CD均乘100。VLM按0–10评分，HE为越低越好的平均rank；5人对50例(40编辑/10生成)盲去模型名排序，GPT4o不参加HE，不能当1000测试全量人工率。编辑任务复制原始CAD也可能有高分布分，因此需配指令满足、预期修改及未编辑结构保留。FSA语法有效与solid有效、尺寸和编辑正确分层报告。

**结果与消融：** 编辑CD13.5/IR8.38对CAD-Editor40.7/1.50，几何更近但无效比例更高；text-to-CAD CD26.7/IR1.50对CADFusion38.5/22.5，VLM3.82低于5.41、HE1.62优1.91。FSA/同backbone top-p/beam IR4.94/17.2/45.2，CD20.1/66.4/49.8；语法解码收益配设置解释。curve/loop/single重建F1为94.1/91.5/76.5，压缩与重建取舍。正文curve与附录loop措辞存在粒度描述差异，按具体变体/表项区分，不将名称当完整可复现配置。 编辑任务的HE为1.72，CAD-Editor为1.63，按lower-is-better前者排序更高数值；VLM5.09与4.28方向相反。编辑IR8.38相对1.50增加6.88个百分点；text-to-CAD的IR1.50相对22.5减少21.0个百分点，分别保留任务和人评样本条件。

**适用条件：** FSA提供有限语法与0–63离散值等候选范围；闭合几何、公差、编辑意图和未编辑结构保留各有评价端点。分别固定Algorithm1的候选token选择、数值mask语义和primitive pooling的索引/轴。条件算例：值[-2,-1]与二元mask[1,0]相乘得到[-2,0]；作logit argmax时选择被排除的第二项，限定候选集合则选择第一项；作完整feature max时结果为0，选中token的max为−2。索引筛选、padding排除与编码器值域决定这些算子的实际行为，应与作者实现逐项对应。两个同源派生任务按内容差异直接合并，家族/测试关系按源ID核对。分布指标可能偏好保留原物体，VLM与50例人工rank按各自人群和任务解释；单一sketch-extrude数据的复杂CAD迁移、curve/loop变体及其具体设置分别评价。

**版本：** ICLR 2026正式论文，21页；会议2026-04，所读文件发布日期未标。

## [2026-04 · 首次预印本] Seed3D 2.0

Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation

**元数据作者：** Gu, Diandian；Lin, Jing；Liu, Gaohong；Liu, Jiahang；Ma, Su；Shi, Guang；Wang, Jun；Wang, Qinlong；Wu, Qianyi；Xu, Zhongcong；Yi, Xuanyu；Yu, Zihao；Zhang, Jianfeng；Zheng, Zhuolin；Zhu, Yifan；Chen, Rui；Guo, Hengkai；Guo, Xiaoyang；Han, Mingcong；Han, Xu；Li, Xiu；Liang, Yixun；Lou, Weiqiang；Lu, Junzhe；Luo, Guan；Qin, Minghan；Wang, Shuguang；Wang, Yuang

**所读版署名：** ByteDance Seed

[Paper](https://arxiv.org/abs/2605.13862v1) · [PDF](https://arxiv.org/pdf/2605.13862v1)

**方法：** Seed3D2.0以locality-aware VecSet VAE压缩几何并稀疏路由SDF query，image条件rectified-flow DiT先生成粗结构，再用部分加噪coarse latent和voxel位置先验细化。统一PBR模型以双stream MMDiT联合生成albedo与metallic/roughness，MoE扩容量、VLM语义在SFT阶段加入。PartSeg分部再由PartDiT补全part几何，场景layout和训练外articulation另组成suite；后者结合几何轴候选、VLM选择、生成视频运动先验和可微render拟合范围。 PartSeg先在采样surface points上接受稀疏point prompts，经NMS后将mask投射至faces并传播；PartDiT用global shape latents、partial point cloud和输入图像联合补全部件，inter/intra-part attention连接局部完整性与整体布局。

**实验协议与预算：** v1为18页。几何Stage1从256 latent/256图分辨率逐步到4096/512，再高质量SFT；Stage2由Stage1初始化，加入coarse/voxel先验。推理粗mesh在512³稀疏grid提取，高精度query剪枝支持至1536³，再QEM简化/UV。CFG蒸馏先合并正负预测，再逐步把teacher2step蒸成student1step；不据此声称全pipeline单步。感知研究招募60名有3D经验raters，每比较随机15人、超过200图prompt，允许better/same/inferior；硬件、完整训练预算和采样步数未完整列出。 粗mesh重编码后的latent与GPU voxelization/morphological dilation形成互补的Stage2条件；1536³指层级裁剪后的SDF提取支持，1024³/15s指单独remeshing模块。偏好统计按prompt、rater和opponent分层，保留same类别与实际投票数。

**数据与任务：** 数据经历格式/几何/UV清理、类别自适应多视视觉去重、VLM六维评分与caption、预训练/SFT分流及后者人工核验、保锐watertight remesh、条件渲染。报告给流程而未披露训练资产总数、来源比例、train/val/test ID和重叠审计，不能用模型能力替代规模/泄漏证明。感知测试超过200 prompts与60/15 raters是不同计数单位，不相乘推独立对象或总投票量。官方入口为模型服务及技术报告，服务访问/价格/资产使用权沿作者当期条款，本文未发布统一开放数据/权重许可。

**指标：** shape-only与end-to-end textured两设置作盲配对偏好，reported win rate配保留same选项；精确prompt/投票分母、raters跨比较复用和不确定区间未完整报告。图中5个近期外部模型另加Seed1.0自家基线，区分外部范围与全部比较范围。感知偏好评估视觉几何/材质效果，不直接度量真实物理参数、碰撞或操纵成功率。suite的URDF、VLM质量/摩擦估计和IsaacSim示例需配实测参数/任务协议另验；保锐remesh的1024³/15秒仅对应该处理模块。 将稀疏query路由、Stage2 refinement、MoE材质生成和CFG/step蒸馏各自的预算与质量端点配对；全链同时记录mesh解码、UV、材质补全、部件、video prior与joint-range fitting成本。仿真评价按joint type/axis/range误差、碰撞、任务成功和参数实测分别组织。

**结果与消融：** shape-only对Hunyuan3D3.1/2.5 win55.2/65.1%，对Tripo3.0/RodinGen2v1.9/HiTemv2.0为92.8/89.6/79.2%，对Seed1.0为98.3%。textured对同5外部模型为69.0/81.2/81.1/89.9/84.7%，对Seed1.0为87.3%；69.0–89.9是外部textured比较范围，不能混成shape最低值。论文给定性场景、part补全与受力交互示例，未给同规模定量suite物理成功表；蒸馏质量“可比”的判断也缺逐预算量化展开。

**适用条件：** VLM材质描述、mass/friction与生成视频运动是先验/估计，不是实测材料和动力学真值；URDF导出或单例仿真不能外推广域sim-to-real安全。缺开放训练规模/划分、模型参数/预算和充分量化消融，独立复现与机制归因有边界。首面署名ByteDance Seed，28个人在贡献页分core/其他贡献者，保留与arXiv元数据不同的署名层次。首稿/所读日期以实际v1首面和arXiv历史2026-04-22为准，ID2605前缀不改写成五月；服务release日与论文日期分开。 附录署名分为15位core contributors、13位contributors与20位acknowledgments；前两组对应28位metadata individuals，封面ByteDance Seed团队署名单列。正式论文集年月留空，版本日期依据封面与归档submission history。

**版本：** arXiv 2605.13862v1，18页，2026-04-22。

## [2026-04 · 会议月] Interp3D

Interp3D: Correspondence-aware Interpolation for Generative Textured 3D Morphing

**元数据作者：** Xiaolu Liu；Yicong Li；Qiyuan He；Jiayin Zhu；Wei Ji；Angela Yao；Jianke Zhu

**所读版署名：** Xiaolu Liu；Yicong Li；Qiyuan He；Jiayin Zhu；Wei Ji；Angela Yao；Jianke Zhu

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2601.14103v1) · [Code](https://github.com/xiaolul2/Interp3D)

**方法：** Interp3D从source/target图像生成带纹理的中间三维状态。以预训练TRELLIS为先验，DINOv2条件patch先做语义对应；再将端点SLAT特征投到结构阶段KV网格，按去噪进度从粗patch缩小，重排target KV，与中间状态自己的KV做双端outer-attention融合。纹理阶段对每个中间token分别检索最相似的source/target token，加入自身特征后按原范数归一化，K/V同样更新，容纳不同active voxel数。输出解码为3D Gaussians，适合概念造型和连续外观变换。

**实验协议与预算：** 所读v1共22页，主实验使用TRELLIS，structure和SLAT两阶段各25 denoising steps，grid N=64、SLAT C=8；最大patch边长4并逐步缩小，非64边长。Beta(5,5)给7状态非均匀插值系数，单NVIDIA RTX A5000；training-free指冻结已有生成先验，整段推理仍含端点生成与中间状态两阶段采样。对照MorphFlow、经二维变形再lift的DiffMorpher/FreeMorph、接入三维先验的AID-I/AID-O，比较依赖这些适配。未报告逐case全链时间、峰值显存或重复seed预算；LN3Diff/3DTopia-XL迁移仅给定性例子。 对应关系需保存一对一索引、相似度阈值和未匹配位置的处理。若保留匹配1→2，却把未匹配的2直接回退到2，两个source会占用同一target；这个条件算例说明“原位回退”还需满足整体双射约束，实际实现应逐步核对。

**数据与任务：** Interp3DData共57个source–target pair，easy/medium/hard各19，来自Objaverse-XL、TRELLIS仓库与Sketchfab，按几何/拓扑差异、纹理丰富度分级，涵盖人、物体、建筑和卡通。每pair生成7状态，pair数、状态数和渲染视图分计；不同pair是否复用同一端点未给对象ID审计。作为冻结先验的评估集合，无新训练划分；先验训练数据重叠、train/val/test资产清单及分级标注一致性未完整给出。作者称研究使用符合各资产许可，不能推成整个集合统一开放许可；官方项目页及论文是入口，下载/再分发应逐资产核权利。

**指标：** FID参照source/target render分布，对2个随机中间状态每状态render1000图；正文说PPL/LPIPS平均64视图，附录另写64 intermediate frames与沿路累计，复现需明确相机×状态的嵌套和采样seed。PPL以source–target感知距离归一化，LPIPS看邻帧，低变化可能同时压低指标，应配端点保持与形状/纹理质量。附录P-KID用PointNet形状分布，CLIP-Dis/Sim看邻帧语义。人评30人、每人15 cases；表列54.12% overall，但450次未加权单选的整数分母无法直接还原该两位小数比例，需原始选择数及聚合/缺失规则，比例保留为论文reported值。

**结果与消融：** Table1平均FID/PPL/LPIPS为78.97/2.47/0.086，对AID-O为81.03/2.92/0.102；hard FID82.54高于AID-O81.81，整体优势不覆盖每项。逐步消融的平均FID85.55→83.51→81.62→78.97，LPIPS0.113→0.105→0.098→0.086，对应初始条件、语义、结构、纹理累计加入；该顺序路径不等独立因果贡献。Table4 P-KID0.3961、CLIP-Dis0.0529、CLIP-Sim0.9471；人评fidelity/smoothness/plausibility/overall为54.12/50.20/58.04/54.12%，各自分母/不确定区间需另核。展示可视连续性，未测动画rig、材质PBR或物理可执行性。 平均FID相对AID-O改善2.06，hard FID增加.73；按相同endpoint pair、难度与view/state采样比较两个端点。

**适用条件：** 语义/结构差距较大时，过渡可能塌向端点；平面卡通等OOD输入的几何受TRELLIS先验影响。所读2026-01-20 v1的Eq2/4使用所有j,k或p,q的双重求和，完整target置换保持全对总和。条件算例：2×2单位相似矩阵的两种置换均给出双和2，逐配对目标则为2或0。比较时固定实际pairwise assignment目标、阈值、未匹配patch规则和一对一约束，并将该印刷表达与作者实现分别归属。ICLR2026正式身份依据官方论文集；上述方法与数值的阅读范围为2026-01-20 v1，正式正文的公式与结果对应关系另核，正式出版具体日留空。

**版本：** arXiv 2601.14103v1，22页，2026-01-20；ICLR 2026身份另由正式论文集核验。

**资源与许可:** 作者推理入口调用TRELLIS的run_interpolation_morphing，输出Gaussian渲染与GLB；示例渲染64个view，GLB导出设置simplify=.95、texture_size=1024。仓库根MIT许可与TRELLIS、模型和数据条款分别适用。

## [2026-07 · 首次预印本] LATO.2

LATO.2: Factorized 3D Mesh Generation with Vertex and Topology Flow

**元数据作者：** Hang Long；Tianhao Zhao；Junkai Lin；Youjia Zhang；Huipeng Guo；Rendong Liang；Jiale Xu；Jozef Hladký；Matthias Nießner；Yuanming Hu；Wei Yang

**所读版署名：** Hang Long；Tianhao Zhao；Junkai Lin；Youjia Zhang；Huipeng Guo；Rendong Liang；Jiale Xu；Jozef Hladký；Matthias Nießner；Yuanming Hu；Wei Yang

[Paper](https://arxiv.org/abs/2607.10623v2) · [PDF](https://arxiv.org/pdf/2607.10623v2)

**方法：** LATO.2将顶点与连接拆成V-VAE/V-Flow和T-VAE/T-Flow，两支共享粗voxel scaffold。VDF的position/normal/到面顶点位移先高分辨率聚合，稀疏细分/剪枝后用sub-voxel offset恢复连续顶点。T-VAE在训练encoder以GT adjacency mask注入边关系，decoder从per-vertex latent对双向顶点对打分；推理T-Flow只按已实现顶点及粗结构采样拓扑latent，再loop detection恢复面。控制顶点预算、先变形顶点再重采样连接，以及各part归一化占满latent容量后拼回统一坐标，提供造型、局部加密和拓扑适配接口。

**实验协议与预算：** 所读18页v2。每mesh采819200 surface points，1024³聚合后压到64³/32-channel vertex latent，hidden512/8 heads；V-Flow12 blocks，T-VAE vertex bins1024、width768、latent16。可训练参数V-VAE/V-Flow/T-VAE/T-Flow约320M/160M/180M/240M，VAE含encoder和decoder、冻结条件encoder排除。AdamW学习率10^-4，8张H100；两VAE分别4/1天、两flow7/2天，V-Flow有效batch256，T-Flow按vertex token动态batch。论文未给统一采样步数/全链实测时间表；partwise要逐part生成后一次或多次T-Flow，成本随part数变。 顶点数量条件以log2N经MLP与time embedding注入adaLN。T-Flow训练随机drop coarse context，编辑时可在给定顶点集合上重采样连接；双向vertex-pair logits求和再sigmoid体现边对称性。

**数据与任务：** 自然资产约450K，合并TRELLIS500K、Objaverse/Objaverse-XL、3D-FUTURE、Toys4K和ABO；另100K程序mesh用cube/cylinder/cone/sphere及细分、变形、扭转、组合构建。两类数据单位分别是资产与合成mesh，来源之间是否去重、各来源占比、完整train/validation/test ID、held-out测试数和类别划分未披露，不能把450K+100K直接当独立唯一对象。GT顶点输入的T-VAE重建与V-Flow新顶点生成的测试前提分开。作者项目/论文提供方法入口，原数据各自的许可和访问条件需逐源核；未发布整个合并集统一再分发许可或训练重叠审计。

**指标：** CD(L2)、CD(L1)、HD和|NC|测surface误差及法线一致性，表中0.0000是显示精度，不能推严格零误差或无洞/无自交。顶点occupancy另以ACC/F1/Recall/IoU评价；offset可改善连续坐标而不变voxel分类。训练pair候选含正边、近邻hard negatives和随机easy negatives，默认推理对全部顶点对打分为O(N²)，loop恢复面需另核流形/边界与定向约束。Table2对照采用可用checkpoint或发布结果、默认分辨率且无额外后处理；完整split、点采样数/seed和配准归一化需配齐。Table2与Table3 full V-Flow/T-Flow行的HD/|NC|不同，按各表保留，跨表排序需同测试协议。 GT adjacency仅经encoder attention mask进入T-VAE，测试重建与生成按GT-Verts、V-VAE和V-Flow三类vertex来源分别对照。Table2与Table3的full pipeline各自保留CD(L2)/CD(L1)/HD/|NC|，配齐split、采样点、预算与归一化后再建立跨表桥接。

**结果与消融：** Table2几何条件生成CD(L2)/CD(L1)/HD/|NC|为0.0407/0.0596/0.0657/0.8341，对LATO0.0421/0.0617/0.0738/0.8262；Table3 full V-Flow/T-Flow为0.0407/0.0570/0.1029/0.8051，GT-Verts/T-VAE为0.0351/0.0478/0.0859/0.8615，测试桥接未展开。V-VAE去offset后CD(L1)0.0003→0.0011、HD0.0069→0.0082，F1仍0.9735；去VDF下采样路径CD(L1)到0.0034、F1到0.9025。移除T-Flow粗结构条件后HD0.0657→0.0694、|NC|0.8341→0.8238。分part示例含9 parts/15690 faces和34/24003，属示例规模，未给每个part预算匹配的普遍加速或成功率。

**适用条件：** T-Flow按已有顶点建连接，无法纠正V-Flow几何位置错误；多part提高容量同时增加独立生成和全局连接成本。图中顶点预算0.2K→4K，实际输出例如231/4235，计数条件是可调预算、并非严格精确输出数保证。拓扑一致性需独立edge/face/流形与自交测量，UV、纹理、材质和rig不在本方法生成目标内。v1元数据10作者，v2首面和元数据11作者，在Matthias Nießner之后、Wei Yang之前新增Yuanming Hu；其余相对顺序保留，分别记录作者增加与版本日期，未推断改名。首稿2026-07-12、所读v2为2026-07-20；参考表引用LATO是另一规范ID的前期方法。

**版本：** arXiv 2607.10623v2，18页，2026-07-20；首稿2026-07-12。

## [2026-10 · 首次预印本] Hi3D 3.0 (Twinkle3D)

HI3D 3.0 (Twinkle3D): Object-specific 3D Asset Generation with High Resolution

**元数据作者：** Ziying Li；Shengchu Zhao；Huiang He；Yiyang Chen；Jianwen Huang；Bailin Li；Changhao Li；Jianhui Li；Jie Li；Ruiyang Liu；Yibo Luo；Tengjiao Sun；Pei Tang；Shiwen Wang；Jiaqi Wu；Kang Wu；Kaiqiao Yang；Zherui Yang；Hu Zhang；Xuezhi Zhao；Zihan Zhao；Xinhe Zheng；Yukun Li；Heliang Zheng；Rongfei Jia

**所读版署名：** Hi3D Team

[Paper](https://arxiv.org/abs/2610.11685v2) · [PDF](https://arxiv.org/pdf/2610.11685v2)

**方法：** Twinkle3D是Hi3D3.0的几何模型，目标是单图对象的铭文、标记、重复薄结构等object-specific fidelity。报告沿O-Voxel/FaithC的每cell多surface-sheet表示改进AE与watertight提取，保留2048³级细节；重设DiT及分布训练以处理至300K几何token，并强化初始生成和细粒度image–3D对应。具体网络/损失和watertight构造未充分展开，按技术报告的机制描述理解。单stage属于生成阶段数，不能推单个denoising step或原生artist topology。

**实验协议与预算：** 18页v2以33个production请求单图比较Hi3D3.0/2.1、Meshy7、Tripo3.1和RodinGen2.5，均取当期最高几何分辨率。训练步时间由约10分钟到10秒、约60×是千GPU规模同报告声明；未给完整硬件/批量/总预算，不等单卡推理加速。AE隔离比较2对象，单stage对双stage512³ refinement比较3输入，均属定性示例，缺预算匹配的因果消融。 报告2048³表面表示、最高300K geometry tokens、千卡量级训练step时间和single-stage生成分别属于表示、容量、训练吞吐与pipeline分解四个端点。单独记录模型采样步数、推理硬件和AE/生成器消融的输入与预算。

**数据与任务：** 33输入、526个铭文GT字符及328个Q-Judger渲染图分单位；训练资产来源/规模/划分和测试重叠未披露。每系统前后2视图×5系统×33输入名义330，报告328图的缺失/筛选对应未说明。normal指标只取高置信pose子集，需各系统纳入ID和阈值；不可假定所有指标同一分母。原论文是技术报告入口，商品服务与数据/代码/权重许可分别核，未据产品宣传宣称研究数据开放。

**指标：** silhouette IoU在35°垂直FOV下逐系统拟合pose；normal多尺度bandpass以单目法线估计为参照，richness惩罚过量/不足细节、envelope容忍微小错位，测估计器一致性而非真实3D误差。back-view VLM completeness在0–1间，Qwen-Image-Bench rubric为0/60/100且依赖外观，不能将四指标都称与材质光照无关。PaddleOCR读取clay render；人评报same-or-better，包含平局，人数、票数和置信区间未给。 OCR字数按526 GT减87 miss减7 wrong得到432 correct，precision按432/(432+7+1)的440个识别字符计算；hallucination按1/(526+1)计算。对33输入的normal高置信pose子集、328张Q-Judger图和人评tie总体分别保存ID/分母，再比较指标与严格偏好。

**结果与消融：** Hi3D3.0四指标为0.9184/0.3782/0.757/50.91；Meshy7为0.9013/0.3694/0.638/50.00，normal差0.0088不据33样本推稳定组内排序。OCR missed/wrong/extra为87/7/1，526−87−7=432正确，recall82.1%、precision98.2%、F1 89.4%；Meshy7 recall21.7%。结构same-or-better对4系统78.0–89.8%、细节88.1–95.5%，不是纯胜率；人评原始分母待配。0.757 completeness与16.5%字符miss仍呈现实际失败条件。

**适用条件：** 高分辨率、闭合提取和对象细节是不同端点；闭合mesh不自动具备可编辑拓扑/正确UV/物理参数。稀疏公开架构细节、缺训练预算和测试筛选ID限制复现与归因；法线参照/pose过滤/VLM rubric各带条件。首面Hi3D Team，末页25人分4 core、18 contributors、3 leaders，与元数据个人署名分层保留；首稿2026-10-08、所读v2为2026-10-24。

**版本：** arXiv 2610.11685v2，18页，2026-10-24

## [2026-09 · 首次预印本] SAM3D-Part

SAM3D-Part: Interactive Part Selection and Generation from 3D Objects

**元数据作者：** Jiahao Chang；Dong Du；Wanhu Sun；Yujian Zheng；Chuanyu Pan；Bowen Zhao；Chongjie Ye；Yuanming Hu；Xiaoguang Han

**所读版署名：** Jiahao Chang；Dong Du；Wanhu Sun；Yujian Zheng；Chuanyu Pan；Bowen Zhao；Chongjie Ye；Yuanming Hu；Xiaoguang Han

[Paper](https://arxiv.org/abs/2609.15639v1) · [PDF](https://arxiv.org/pdf/2609.15639v1)

**方法：** SAM3D-Part按输入mesh和点击生成的2D part mask，直接生成完整选中part几何。RGB/mask的DINOv2特征与point-map按同patch channel融合，再与Hunyuan ShapeVAE mesh anchors串接，减少重复2D token。两阶段先生成occupancy及source-frame dense XYZ，再细化几何；对应voxel的局部/全局坐标闭式拟合等比scale和translation，训练只center/scale而不旋转canonicalize，方向一致由学习承担。已提取part的二值voxel cache附到anchor以约束后续查询，适合交互拆分/部件复用。 2D端每个信号同时编码full view与part crop，同一view/patch位置的RGB、mask、point-map features按channel融合，再沿token维与4096 mesh anchors拼接。二者分别承担token压缩和源mesh几何条件。

**实验协议与预算：** 12页v1，mesh采81920 points=40960 uniform+40960 curvature，4096 anchors。Stage1为24-block DiT，16³ occupancy/XYZ latent解码至64³；Stage2 SLat细化。8张H100训练Stage1 60k、Stage2 40k iterations，全局batch128、AdamW峰值5×10^-5；XYZ VAE另70k、学习率1×10^-4、TV0.01/KL10^-3、EMA0.9999。推理单H100 fp16，Stage1/2各25/12步；profile batch1、2次warmup后10次均值。 Stage1 profile固定H100/fp16、batch1、25步和CFG，2次warm-up后取10次mean；full mesh encoder、Stage2的12步及交互cache更新另计。保留9位署名与作者v1中的SIGGRAPH Asia2026引用/DOI对应关系。

**数据与任务：** Objaverse/Objaverse-XL/ABO/3D-FUTURE/HSSD构成原始约446k资产，保留2–32 parts，按连通分裂/近碰撞合并，再人工剔除不合理part至187k资产；资产数不等part/查询数。主测试500资产与训练分开，另PartObjaverse-Tiny及无GT的商业生成in-the-wild集合，后者仅定性。未给完整划分ID、跨源家族去重和全部part数。各原始数据许可/访问各自核，paper的CC BY4.0不外推到数据/源码/权重。

**指标：** 同2D mask给各方法；P3-SAM分解结果用最大GT-part BBox IoU作oracle选件，读者应保留其有利条件。CD/F1-0.05/F1-0.1按GT bbox到[−0.5,0.5]³的坐标约定报告，另BBox IoU看对齐。训练保留SAM2 mask IoU>0.6；鲁棒性100 cases各6视角/6点击，视角实验用GT mask，点击实验用SAM2，±是该变动设置的离散性，不作总体置信区间。Table5只对应Stage1采样profile，含encoder/Stage2/交互的全链成本另计。 对对应voxel的中心化坐标，Eq6最小二乘在local坐标平方和为正时给出s=Σ⟨local,global⟩/Σ‖local‖²，o=mean(global)−s·mean(local)。记录拟合残差、scale符号、局部坐标spread与轴向一致性，再评价source-frame放置。

**结果与消融：** 主测试BBox/CD/F1-0.05/F1-0.1为0.641/0.053/0.716/0.849，OmniPart为0.552/0.192/0.666/0.756；Tiny为0.688/0.054/0.694/0.851。累计加mesh/fusion/XYZ/cache/Stage2mesh后BBox0.275→0.426→0.518→0.611→0.625→0.641，不当独立效应。token从未融合12314到6836，SAM3D为8218；FLOPs5.99T→3.51T、延迟13416.1→10450.7ms、VRAM23.73→21.53GB。相对SAM3D的−7%延迟仅该profile协议。

**适用条件：** 薄于64³voxel的藤蔓/灯架、ShapeVAE瓶颈及重叠深度层会导致平滑、误层或断裂；单视角mask与学习到的轴一致性限制闭式scale/translation对齐，cache也不保证接触/互不穿插。所读arXiv v1首稿2026-09-14，含SIGGRAPH Asia2026、2026-12-01至2026-12-04和DOI10.1145/3829340.3842187的作者版会议引用。

**版本：** arXiv 2609.15639v1，12页，2026-09-14


## DreamFusion: Text-to-3D using 2D Diffusion

Ben Poole; Ajay Jain; Jonathan T. Barron; Ben Mildenhall

arXiv 2209.14988v1；所读HTML版本日期2022-09-29，会议身份单列。 · ICLR 2023

[Paper](https://arxiv.org/abs/2209.14988) · [PDF](https://arxiv.org/pdf/2209.14988v1)

**方法：** SDS将冻结Imagen的噪声残差经renderer反传至NeRF；density/albedo、随机光照与textureless视图共同约束形状。

**实验协议：** 64x64 Imagen；15000iterations，4 TPUv4 chips，约1.5h。CFG采用(1+omega)conditional−omega unconditional，omega100。

**数据与划分单位：** 153条object-centric COCO validation prompts；prompt、seed、view与图像计数分别保留。预训练暴露和prompt去重另作审计，资产/基座访问条件随原来源。

**指标：** CLIP R-Precision为干扰caption中的检索正确率；Color与textureless Geo分别计。固定prompt、相机与seed，配表面和跨view检查。

**结果与消融：** L/14 Color79.7/Geo58.5；view、lighting与textureless为累积消融。albedo评分与立体形状可出现不同趋势。

**适用条件：** 逐prompt优化；reverse-KL集中模式、饱和/平滑与多面伪影需分别检查。渲染检索分数和隐藏几何各设端点；基座调用与NeRF计算均计入成本。

## Magic3D: High-Resolution Text-to-3D Content Creation

Chen-Hsuan Lin; Jun Gao; Luming Tang; Towaki Takikawa; Xiaohui Zeng; Xun Huang; Karsten Kreis; Sanja Fidler; Ming-Yu Liu; Tsung-Yi Lin

arXiv 2211.10440v2；所读HTML版本日期2023-03-25，会议身份单列。 · CVPR 2023

[Paper](https://arxiv.org/abs/2211.10440) · [PDF](https://arxiv.org/pdf/2211.10440v2)

**方法：** 低分辨率eDiff-I监督hash-grid coarse field，再以LDM细化可变形tetrahedral SDF提取的mesh；latent encoder梯度进入高分辨率renderer。

**实验协议：** coarse5000/fine3000iterations，batch32，8A100；15+25=40min。64x64→512x512是线性图像尺寸变化，先验latent仍64x64。

**数据与划分单位：** 397条DreamFusion gallery prompts，每prompt3个评价者给出1191次pairwise比较；独立参与者总数另计。保留prompt/helper-caption、版本与上游模型条款。

**指标：** 视频偏好比较realism/detail；按prompt聚类并固定相机、seed与baseline来源，再比较几何和全链预算。

**结果与消融：** 综合偏好61.7%，realism58.3%/detail66.0%；fine相对coarse87.7%。DreamFusion约1.5h与40min使用不同硬件条件，速度比另作同硬件对照。

**适用条件：** coarse初始化、局部camera close-up和mesh提取共同影响细节；分别检查拓扑、接缝、隐藏表面与可编辑区域保持。


## Easy3E: Feed-Forward 3D Asset Editing via Rectified Voxel Flow

Shimin Hu; Yuanyi Wei; Fei Zha; Yudong Guo; Juyong Zhang

arXiv 2602.21499v2;所读版本日期2026-03-22 · CVPR 2026 · 作者项目注明CVPR2026录用

[Paper](https://arxiv.org/abs/2602.21499) · [PDF](https://arxiv.org/pdf/2602.21499v2) · [Code](https://github.com/linchanyi/Easy3E)

**方法：** Voxel FlowEdit在TRELLIS稀疏体素中以目标减源速度编辑结构；轮廓梯度与轨迹残差共同校正，SLAT repainting保留源区域，法线引导的多视图模块细化纹理。

**实验协议：** 输入为源3D资产、3D编辑mask与单张编辑目标图。按1→0积分25步，目标CFG为5–15、源CFG为5，噪声平均2或4次；轮廓梯度范数匹配编辑速度，权重0.2，轨迹权重0.1。冻结ControlNet/ERA3D，仅训练Ctrl-Adapter。

**数据与划分单位：** 评测100项资产，来自Sketchfab、NPHM、THuman2.1和Objaverse；训练使用Objaverse子集，每项资产渲染6张512×512图像及法线。100是资产数；46名参与者比较10组编辑结果，参与者、案例组与评分分别计数。逐源规模、训练子集规模及划分隔离以作者数据协议为准；访问和许可遵循各原始数据源。

**指标：** CLIP-T↑/DINO-I↑/LPIPS↓/FID↓评价语义、图像特征和分布。固定资产、mask与相机，另测编辑区域达成、保留表面位移、接缝和隐藏几何。文本引导基线接收统一文本，Easy3E接收编辑图像与3D mask，比较时保留输入差别。

**结果与消融：** Table1为0.326/0.952/0.138/25.8；VoxHammer为0.295/0.938/0.193/31.7。Table2提示保持88.98%、身份保持94.63%、编辑质量94.92%、三维一致性97.51%、综合97.00%，均为问题内“最佳”评分比例。Fig5联合切换轮廓和轨迹两项；Fig6比较纹理模块。

**适用条件：** 适合在已有资产和粗3D mask上进行局部几何及外观编辑。羽化mask的过渡带、极端形变与512×512辅助视图的高频细节需分别评价；联合消融提供两项校正的组合效果。作者实现入口覆盖几何编辑。

## SceneTok: A Compressed, Diffusable Token Space for 3D Scenes

Mohammad Asim; Christopher Wewer; Jan Eric Lenssen

arXiv 2602.18882v2;所读版本日期2026-02-26 · CVPR 2026 · 作者项目注明CVPR2026录用

[Paper](https://arxiv.org/abs/2602.18882) · [PDF](https://arxiv.org/pdf/2602.18882v2) · [Code](https://github.com/mohammadasim98/scenetok)

**方法：** SceneTok把多视图压缩为共享场景token，再由带射线条件的rectified-flow渲染器解码；SceneGen冻结该编码/解码器，以图像和anchor位姿生成新的场景token。

**实验协议：** SceneTok用4张A100 40GB、batch128、760K步；SceneGen用4张A100 80GB、batch96、1M步。作者分别标记约250与238 GPU+CPU小时。单图生成评测200场景，每场景192目标视图及12个anchor位姿；H100 80GB上分别记录token生成与192视图渲染。

**数据与划分单位：** RealEstate10K窄视角270场景、5 context/64 target，宽视角136场景、12/128；DL3DV为140场景、16/64，ACID采用宽视角零样本迁移协议。轨迹交换将DL3DV的140场景配为70对；场景是聚类单位。训练集、验证集和跨视频相似场景按原始划分追踪，数据访问和许可沿官方来源。

**指标：** 表示容量按float32数值计；PSNR/LPIPS/SSIM、重建rFID/rFVD、生成gFID/gFVD与MEt3R各自报告。TPS评价新轨迹的姿态精度；UniDepthV2伪深度解码与真实几何误差分开。

**结果与消融：** RE10K宽视角用32.76K float32，PSNR23.99、LPIPS0.159、rFVD79.80、rFID11.12。SceneGen的gFVD157.89/gFID18.90/MEt3R0.0156，SEVA为133.00/17.69/0.0164。H100表列总时26s，分项为11s生成及16s渲染；RTX4090单列5+5=10s。

**适用条件：** 适合可采样的紧凑场景状态和跨轨迹视图生成。固定图像、anchor、数据和硬件后比较压缩、生成、解码和一致性；高频细节、跨采样方差及显式表面/物理任务各设端点。H100表的总时和取整分项分别保留。作者仓库提供训练入口。


## Towards Scalable and Consistent 3D Editing

Ruihao Xia; Yang Tang; Pan Zhou

ICML 2026正式论文集PDF；另读2510.02994v1 HTML，日期2025-10-03

[Paper](https://proceedings.mlr.press/v306/xia26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xia26h/xia26h.pdf) · [Code](https://github.com/LVLab-SMU/3DEditFormer) · [Dataset](https://huggingface.co/datasets/XiaRho/3DEditVerse/tree/main)

**方法:** 冻结TRELLIS，在各层加入两个source cross-attention分支：t≈0的空图像条件提取结构特征，t≈1的目标图像条件提取语义转移特征，由时间MLP门控融合后生成编辑资产。

**实验协议:** 源资产与目标编辑图像构成推理条件；数据生成使用70视图投票mask及SLAT repainting。论文报告训练252M新增参数、40K步、batch16、AdamW；作者发布命令分别为两阶段各40K步、4进程×每进程batch4，阶段预算逐项比较。

**数据与划分单位:** 3DEditVerse正式目录为116309训练编辑对、1500测试对。108角色×500姿态得到54000中间pose资产，4998为候选姿态数；这些单位与最终编辑对分开。外观数据经DeepSeek-R1/Flux/Qwen-VL、SAM2和TRELLIS生成并筛选。按源资产/角色及prompt家族检查跨划分相似性；官方入口为作者发布的3DEditVerse条目，访问与复用遵循作者及上游资产条款。

**指标:** 正式Table2的Full为1500测试对，w/o Char-Anim为满足mask输入的另一子集。每mesh采样100000点、渲染10固定视图，F1阈值0.01。作者指标函数用两向欧氏最近距离的均值×1000给CD，F1以百分数表示，NC平均绝对法线点积；比较时固定导出坐标与归一化。

**结果与消融:** Full的CD/NC/F1为13.84/0.830/64.30，PSNR24.40、SSIM0.918、LPIPS0.068、DINO-I0.963。w/o Char-Anim中本方法为7.04/0.904/86.05，VoxHammer为9.84/0.885/77.22；SSIM为0.938对0.942。累计加入结构、语义及门控使CD16.230→14.586→14.084→13.843。

**适用条件:** 适合由目标图像指定局部编辑的原生3D流程。比较时固定Full或mask可用子集，并将编辑达成、保留表面、细节损失与高分辨率导出分开；70视图定位是训练数据管线成本，新增分支训练与推理预处理另计。作者Code含表面指标实现。

## DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision

Xiandong Zou; Ruihao Xia; Hongsong Wang; Pan Zhou

ICLR 2026正式论文集PDF；另读2506.09814v3 HTML，日期2026-03-20

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a951f595184aec1bb885ce165b47209a-Paper-Conference.pdf)

**方法:** RewardCS将mesh与文本融合，以标量分数回归加负CS散度分离优/劣分布；DreamCS用DMTet和mesh适配接入几何reward，并以SDS−α(t)reward优化已有三维生成器。

**实验协议:** 主评测110个GPTEval3D prompts、每项12视图；优化20000步，部分细化基线再加10000步。前5000步64×64、之后256×256，α从10线性升至20。RewardCS用8张L40-S、100 epochs、约90 GPU小时，批量m+n=256；mesh接口为256patch×64faces。

**数据与划分单位:** 3D-MeshPref包含30000+ prompt/mesh/score样本：ABO初选8000、Objaverse初选15000，经mesh化与筛选得20000+，再加入10000+早期SDS mesh。Llama-Mesh独立评分3次取均值，分数大于2的样本进入人工复核；优/劣阈值为≥4.0/≤3.5。原资产、同prompt及SDS轨迹应作为划分去重组；GA另训约10000份Cap3D/Objaverse-XL样本，数据访问与许可沿各原始来源。

**指标:** CLIP/VR评价渲染图；GA由另一配置的RewardCS训练，属于同族评估器。MiniCPM-o、人工评分和Janus比例分别报告。正式正文及Table2(b)写60个人工评测prompts，而Table2总说明及Appendix E.3写30；评分参与者30人、Janus判断者60人各有独立单位。

**结果与消融:** DreamFusion的CP/VR/GA为0.22/−3.21/2.53，加RewardCS为0.25/−2.11/2.96；双奖励为0.25/−2.77/3.22。15prompt、单L40S、20000步的成本表列MVDream8.5h/21872MiB，加RewardCS11.0h/23784MiB；isosurface64/128/256对应0.59/0.50/0.38it/s。

**适用条件:** 适合在三维生成中加入可学习的几何与文本偏好信号。将回归、分布分离、mesh化、reward频率与完整预算分别消融；CS核均值渐近命题和同prompt排序作为不同比较目标。AMF的表面偏差测试与拓扑选择的梯度路由分别核验；人工prompt口径按对应表注保留。


## Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models

Ruisi Zhao; Haoren Zheng; Zongxin Yang; Hehe Fan; Yi Yang

ICLR2026正式论文集PDF；补读arXiv2602.09713v2 HTML，日期2026-02-16。正式PDF精确版本日留空。

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3a4e2c6a07ede771fbe53201d31df1e9-Paper-Conference.pdf) · [Code](https://github.com/Whalesong-zrs/Stroke3D)

**方法:** 将画布点击的二维关节点、连边E与文本转成三维骨架，再以骨架条件的多视图生成与mesh重建得到带纹理资产，最后调用外部Blender自动蒙皮。Sk-VAE用GCN/TransformerConv编码关节图并重建XYZ；Sk-DiT在邻接图上去噪，拼接二维坐标条件并对CLIP文本做cross-attention。输入E同时给定目标骨架的连接关系。

**实验协议:** 骨架训练取MagicArticulate中0–30节点的子集，Sk-VAE/Sk-DiT各500K步、AdamW学习率1e-4、batch64/128、KL权重1e-8，硬件A10040GB。mesh侧以约24000份SKDream样本加论文约6800份TextuRig，SFT9000步、学习率1e-5；2000个骨架-caption输入各生成2个候选，按SKA选偏好，再DPO1000步、学习率5e-6。完整训练时长与最终过滤偏好对数分别留待具体发布清单确定。

**数据与划分单位:** TextuRig从Objaverse-XL的UniRig有骨架资产重处理纹理/顶点色，并用VLM生成类别和姿态caption。论文训练概述约6800份，作者仓库当前描述6633-sample发布格式，按版本分别记录。骨架数值测试使用GT骨架的二维投影及扰动；mesh测试为SKDream的108个样本，每样本4个随机种子、每候选4视图。精确骨架训练/测试划分和最终偏好对数量以作者清单核对，去重按原资产、骨架与caption分组；访问和复用遵循作者发布与上游Objaverse-XL资产条款。

**指标:** 骨架报告CD-J2J、CD-J2B、CD-B2B；mesh报告MeanInst/MeanClass SKA，SKA也用于偏好对筛选。完整mesh输入的rigging基线与二维投影输入分组比较，种子和视图作为同一实例的重复测量。独立几何误差、蒙皮形变、关节运动范围和碰撞另设端点。

**结果与消融:** Table1总体CD为0.048/0.039/0.034，MagicArticulate为0.052/0.041/0.034；Character J2J为0.039对0.032，类别结果单列。Table2的SKA MeanInst/MeanClass从SKDream80.43/74.38，经TextuRig82.37/76.84、SKA-DPO85.57/81.12，组合为87.83/84.36。Table3偏好分差0.10对应87.83/84.36，0.15对应87.84/84.21，实例与类别端点各有取舍。

**适用条件:** 适合拓扑由用户指定的草图引导角色/动物/植物资产生成。分别固定关节图、二维投影噪声、caption和随机种子，比较深度补全、mesh生成及外部自动蒙皮。偏好分差0.10与DPO权重β分开调参；少量关节点丢失实验和1/5样本过拟合收敛实验按各自任务解释。论文的动画展示用于定性检查，几何和物理端点可配合独立评估器测量。


## 3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience

Hongcan Xiao; Xinyue Xiao; Yilin Wang; Yue Zhang; Yonggang Qi

arXiv2604.08042v1，2026-04-09；作者项目确认CVPR2026录用。所读PDF为arXiv版本。

[Paper](https://arxiv.org/abs/2604.08042) · [PDF](https://arxiv.org/pdf/2604.08042v1) · [Code](https://github.com/Qi-CVLab/3DrawAgent)

**方法:** 冻结LLM以文本或参考图生成三次Bézier曲线，每条含4个三维控制点。多视图CLIP为候选排序，LLM把好/差配对转成几何和格式经验，以Add/Delete/Modify/Keep编辑外部经验库，再将经验放入生成上下文。方法使用少量正确格式示例，CKE的GT=False表示比较反馈阶段使用生成结果与CLIP。

**实验协议:** DeepSeek-V3.2-Exp或Gemini-2.5Pro；CKE每query生成K=5个候选、temperature0.7，推理temperature0.3、首个输出Pass@1，最大32768输出tokens。渲染为16固定视角、512×512、单RTX3090。论文成本表单例DeepSeek约2分钟/0.09USD；100prompts、3epochs、K=5的经验提取约11USD，经验制作与单例推理预算分别记录。

**数据与划分单位:** 类别prompt取ModelNet40和QuickDraw代表主题，精确类别评测N未列；Diff3DS-Text为28个细粒度prompts，Diff3DS-Image为37张参考图。100个CKE成本prompts、200个单任务rollouts及其中100个展示样本分别计量。经验库与测试prompt按主题/同义改写检查重叠，固定版本的实际划分清单和API模型版本决定泛化比较。访问使用作者项目与原始数据入口，各来源许可分别适用。

**指标:** 论文CLIP-S_T/I为16视图cosine均值；AES为CLIPViT-L/14与MLP、768维特征的视图均值。作者当前core.py的reward为(cosine+1)/2，数值表复核先统一尺度、文本模板、视角和无效输出计分。独立测控制点深度分布、曲线退化/重复和格式有效率，区分渲染偏好与三维结构。

**结果与消融:** Gemini的类别CLIP/AES为0.649/4.161，Dream3DVG为0.660/4.150；细粒度为0.669/4.175对0.670/4.174。图生CLIP/AES为0.873/4.255，3Doodle为0.869/4.264。K=5的CKE从0.5735→0.6461→0.6643→0.6428→0.6416；K=10的epoch2为0.5612，GT=True的epoch1为0.6648，各比较保留epoch与输入组。

**适用条件:** 适合生成可编辑的三维概念曲线。固定LLM、示例和完整经验提取预算，对比空经验、随机配对及CLIP排序的相同测试prompt；按epoch选库时另设验证集。作者Code提供解析、投影、渲染与reward示例；branch实现的像素风格、投影近似和尺度与论文表的版本桥接分别核对。独立人评汇总、精确相机FOV关系和全代码复现另设证据边界。


## ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation

Hanlei Guo; Jiahao Shao; Xinya Chen; Xiyang Tan; Sheng Miao; Yujun Shen; Yiyi Liao

CVF正式OA PDF，CVPR2026 pp.40291–40302；补读arXiv2601.15221v1（2026-01-21）。正式PDF精确版本日未知。

[Paper](https://arxiv.org/abs/2601.15221) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.pdf) · [Project](https://xdimlab.github.io/ScenDi_website/) · [Dataset](https://www.cvlibs.net/datasets/kitti-360/)

**方法:** 先用metric单目深度、相机位姿和跨视图过滤构建RGB体素，再以occupancy/feature双分支VQ-VAE输出每占据体素的3D Gaussian。三维latent diffusion从噪声生成场景，可输入3D框、道路语义volume或文本。渲染的粗RGB作为视频扩散条件，补充高频外观和体积范围外的远景；粗3D资产与细化视频是两个输出层。

**实验协议:** 32×128×192体素，重建图128×256、视频640×960，每场景4张重建监督图。8A100上VQ-VAE300K步/batch8/约2天，3D diffusion100K步/batch32/约3天、学习率1e-4。SVD空间12K步、时序25K步/最长5帧；WAN2.1-1.3B为25K步/最长17帧，两者再加15K步diffusion forcing，2D阶段另报约5天、AdamW3e-5。

**数据与划分单位:** Waymo约20000、KITTI-360约35000份空间重叠的场景子体积，来自有位姿图像和单目深度伪3D，过滤大转弯、慢速ego运动及显著动态物体。体积高[-3,9.8]m、宽[-25.6,25.6]m、前向[-20,56.8]m；子体积数与独立原场景/轨迹数分开。FID/KID用5000样本，FVD用1000clips。按原轨迹和重叠空间块审查train/val/test隔离；精确划分数量未在所读主文列出。官方KITTI-360为CCBY-NC-SA3.0，需注册并声明用途；Waymo使用官方Open Dataset入口及其访问条款。

**指标:** 图像FID/KID、视频FVD、Met3R与DUSt3R估计相机的TransErr/RotErr分开报告。保持3D框/roadmap、BEV语义、语义voxel及参考图输入组；I2V的观测图像支持与从噪声生成的3D场景支持不同。原生Gaussian几何、细化像素和相机估计器成功率各设端点，训练预算固定后再比较SVD/WAN或RGB/depth条件。

**结果与消融:** KITTI-360的SVD版FID/FVD/Met3R为36.9/400.3/0.2141，WAN版为22.9/262.6/0.1247；TransErr0.23→0.06，RotErr0.13→0.23。相同步数SVD条件消融，depth/RGB的FID在KITTI-360为78.6/36.9、Waymo为77.4/41.3。Waymo VQ-VAE的G=1/G=6均加BCE时PSNR21.56/21.53、LPIPS0.321/0.317，表面图像质量与表示预算分开。

**适用条件:** 适合显式道路场景状态与可控相机视频的级联流程。固定生成volume、输入layout、预训练backbone和总训练预算，分别检查coarse3D表面、循环访问外观、远景与姿态代理。2D细化的像素改善和远景合成按视频端点评价；核心3D质量来自前级Gaussian。论文的GaussianCity/UrbanArchitect只有定性比较；可把估计器失败和生成失败联合报告。


## Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing

Junliang Ye; Kenkun Liu; Guocun Wang; Yang Li; Yansong Qu; Chunshi Wang; Jingwei Xu; Yunhan Yang; Zibo Zhao; Jiachen Xu; Jiaao Yu; Lifu Wang; Zhihao Liang; Xin Huang; Zhuo Chen; Chunchao Guo

arXiv2608.02711v3，2026-08-13；首面团队署名Tencent Hunyuan，section7第25页列16名作者。

[Paper](https://arxiv.org/abs/2608.02711) · [PDF](https://arxiv.org/pdf/2608.02711v3)

**方法:** Hunyuan3D-VLM把几何XYZ/normal与RGB语义经VecSet、Q-Former压成512个3D token；MLP connector把VLM hidden states送入由Hunyuan3D-2.1初始化的DiT。文本生成采用flow matching；编辑及语义part提取再把源对象表示与noisy latent拼接到self-attention。三维理解、原生几何生成和source-conditioned编辑共享接口，最终继续预训练分成三个任务分支。

**实验协议:** 四阶段依次训练3D-VLM、约5000万text–asset记录、omni混训和任务分支。VLM先冻结语言backbone对齐再全量instruction-tuning，后续生成阶段冻结VLM。omni中text-to-3D∶编辑及part为1∶1，后者重复4倍；编辑/part分支保留一半text-to-3D数据。133个特殊token含128个离散坐标符号，box坐标范围[0,127]。精确GPU/steps/batch/推理预算在所读方法和主实验中未给出。

**数据与划分单位:** 约8700万训练记录＝2500万理解＋5000万text–asset pairs＋1200万编辑相关记录。理解部分含700万纯文本、300万图文、1500万点云文本；编辑相关包含700万人类形象、300万物体编辑和200万part记录。每资产有6种caption层级，记录数与唯一资产数分开。Nano3D-v2用anchor image、预测3D box、TRELLIS voxel merge、LATTICE细化和多视图过滤构造编辑对；part数据把几何碎片合为语义macro part并共享对象归一化。

**指标:** UniPart-Bench按box IoU与SBERT/SimCSE/BLEU-1/ROUGE-L/METEOR分别评估。文本生成用同100条prompt、四模型匿名随机并排选择，允许tie；三数据规模消融用三选一。Edit3D-Bench按Add/Remove的CD/F1报告，CD归一化、F1阈值和完整测试样本数需随官方协议核对；训练/评测资产泄漏控制和各基线预算匹配需另核。

**结果与消融:** 四选一文本对齐/几何/总体偏好为55.2%/57.1%/56.6%，随机选择基准25%；三选一的300万/1500万/5000万数据规模总体偏好为8.4%/28.6%/57.5%，随机基准33.3%。CLIP→3D-VLM条件的平均CD为0.0158→0.0091、F1为0.6336→0.6515，但Add F1为0.5657→0.5610。1000条chicken文本生成增量改善编辑的例子是定性Fig.10，part生成亦为定性展示。

**适用条件:** 适合比较理解特征、源对象条件和生成数据规模对几何编辑的贡献。固定源资产、编辑区域、caption层级和总训练预算，分别测试Add/Remove、box外与box内保留区、编辑边界和纹理。共享omni训练与最终任务分支分别记录checkpoint；Nano3D-v2数据生产中的box外硬替换、texture inpainting和最终模型的端到端几何编辑各有输出契约。参与者人数/投票总数、精确split与预算在所读范围留空，后续可按同一协议补齐。


## LumiTex: Towards High-Fidelity PBR Texture Generation with Illumination Context

Jingzhi Bao; Hongze Chen; Lingting Zhu; Chenyu Liu; Keyang Luo; Runze Zhang; Zeyu Hu; Yingda Yin; Weikai Chen; Xin Wang; Zehong Lin; Jun Zhang; Xiaoguang Han

ICLR2026正式论文集PDF共23页；首面Published标头和13作者已核。正式PDF精确版本日未知；arXiv2511.19437v1的2025-11-24仅核元数据。

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/9067f9e64c6868279e9af14c796aef25-Paper-Conference.pdf) · [Code](https://github.com/LumiTexPBR/LumiTex) · [Dataset](https://objaverse.allenai.org/)

**方法:** 输入mesh和参考图，以VAE/DINOv2图像特征、normal/XYZ几何token和material embedding融合条件；multi-view DiT连接各视图latent。先训练shaded illumination分支，再冻结它，以共享shaded keys/values分别引导albedo与metallic–roughness分支。geometry-guided LVSM从稀疏材质视图合成补充视图，反投影、角度加权和UV烘焙输出带PBR材质资产。

**实验协议:** FLUX.1-dev初始化，6视图、19个double-stream和38个single-stream块，C3072，512×512时L1024。illumination/material分别20000步，batch32、warmup2000、Prodigy；768×768再10000步，报告总约106 GPU-days。LVSM为24层、patch8、d768，6输入/8训练目标视图，8GPU上10000步/batch16/AdamW4e-5；推理从48候选选18视图，包含test-time training。512/768单视图分辨率分别约1.5/3分钟、28/40GB，所读段未给推理GPU型号。

**数据与划分单位:** Objaverse/XL筛选92000训练objects，每object30视图＝6固定材质视图＋24随机LVSM视图、3环境图；先渲染1024×1024，再下采样训练。评估133个排除于训练的objects，relighting每object32个Fibonacci sphere视图及随机环境图，渲染数与独立object数分开。23名3D modeler按1–5分评质量、完整性、diffuse、metallic与roughness。精确验证划分、重复资产排查、总评分次数与数据发布许可未在所读段给出。 官方源数据入口为Objaverse/XL；Objaverse-XL集合许可为ODC-By v1.0，逐个object遵循各自许可。源数据入口与本论文92000-object筛选集的精确资产清单和划分分别核对。

**指标:** 区分固定mesh的材质生成、原参考光照下纹理评价和新光照渲染。报告FID、CLIP-FID、CMMD分布距离、CLIP-I与LPIPS；CMMD与逐对象材质真值误差各有含义。图像prompt含GPT-4o生成样例，mesh来自Hunyuan3D-2.5和Objaverse；商业/私有训练数据方法按各自信息条件单列。1-stage对2-stage、multi-branch对multi-channel及去illumination分支为Fig.9定性消融。

**结果与消融:** 纹理FID/CLIP-I/LPIPS为160.8/0.9417/0.1903；Hunyuan3D-2.1为196.6/0.9268/0.2413。relighting FID/LPIPS为99.6/0.0831，对照为103.7/0.0808，保留分布与配对感知误差的取舍。五项人评质量/完整性/diffuse/metallic/roughness为4.48/4.61/4.34/4.14/4.07。输出UV为2048×2048，单视图768×768与UV图尺寸分别计量。

**适用条件:** 适合固定几何下比较光照上下文、材质分支和视图补全。固定同一mesh、参考图、光照、UV和视图预算，分别检查反照率漏光、MR误差、接缝及遮挡区覆盖，并把LVSM/test-time training、逆渲染和GLB导出计入成本。当前材质表示覆盖albedo/metallic/roughness，透明/透射需额外通道；小文字与高频细节受单视图分辨率约束。复用实现时保持相同checkpoint、材质通道与依赖版本，并按同一配置测量实际输出与成本。


## Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image

Ming Qian; Zimin Xia; Changkun Liu; Shuailei Ma; Wen Wang; Zeran Ke; Bin Tan; Hang Zhang; Gui-Song Xia

ICLR2026正式论文集PDF23页，Published标头与9作者首面已核；精确正式版本日/论文集月日未知。arXiv2605.14984v1首次2026-05-14仅核元数据；2026-04是会议月。

[Paper](https://arxiv.org/abs/2605.14984) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7edc4f114647cea088db4e27ff330d03-Paper-Conference.pdf) · [Code](https://github.com/qianmingduowan/Sat3DGen/tree/70763aff4d9fc5508e67685c906f84d3cebb34fe) · [Dataset](https://github.com/Jeff-Zilence/VIGOR)

**方法:** 单张卫星图经冻结DINO-v3与decoder生成tri-plane NeRF，密度/颜色MLP支持街景渲染、Marching Cubes网格与DSM导出，天空另用球面特征。16×16×1024网格四边零填充2格后成为20×20×1024，再上采样16倍为320×320×32×3 tri-plane。相对深度的逐图scale/shift对齐、带epsilon松弛的向上密度正则及全景/透视联合训练约束三维场。

**实验协议:** 输入256×256，训练全景512×128、透视裁剪256×256；8张NVIDIA H20、batch32、600000次迭代。Depth Anything v2提供相对深度伪标签；重建、LPIPS、对抗及天空损失联合优化。Table1本方法和Sat2Density/Sat2Density++均从训练集随机选全局illumination feature；ControlNet/ControlS2S按原论文的城内划分结果另列。固定数据划分、光照条件与分辨率再比较。

**数据与划分单位:** VIGOR的Chicago/New York/San Francisco提供78188卫星–全景图像对训练，Seattle提供11875对定量图像评估；图像对与独立三维场景分别计量。zoom20与GPS相对位置配准，采用全景竖直、局部平地和卫星正射假设。DSM来自King County West 2021 QL1 LiDAR的6个GeoTIFF tile，经WGS84/zoom估算footprint、双线性重投影、选择最大有效覆盖单tile、feet转meter、NaN≤5%筛选。筛选后DSM图像/像素有效总数、独立验证划分、地点近重复与原图许可需按源数据条件核验；11875图像对不直接充当DSM有效样本数。

**指标:** 图像报告FID、DINO相似度、SSIM、PSNR和LPIPS；DSM以meter报告MAE/RMSE及2.5m、7.5m阈值内比例。逐图尺度平移对齐属于相对深度训练，DSM米制误差属于独立评估端点。图像按城市分组，DSM按有效tile/像素分组，并检查影像与2021 LiDAR的时间偏移、遮挡和数据来源差异。

**结果与消融:** Table1完整模型FID19.2、DINO0.525、SSIM0.37、PSNR12.83、LPIPS Alex/Squeeze为0.38/0.30；同条件Sat2Density++为40.8/0.465/0.34/12.51/0.44/0.34。Table3完整模型DSM MAE/RMSE为3.47/5.20m，2.5m与7.5m内比例62.69%/88.68%，Sat2Density++为4.72/6.76m、49.69%/83.65%。同DINO-v3 canonical的FID/RMSE35.6/6.21m，启几何约束但去透视训练的base为21.6/5.23m，再加透视训练为19.2/5.20m。

**适用条件:** 适合把卫星到可渲染三维场的几何约束与视图监督分开比较。以去透视训练的base作消融基线：去深度FID/RMSE为23.7/5.75m，去padding为24.8/5.64m，去向上密度正则为25.9/5.21m；其7.5m内比例88.94%也保留，呈现图像分布与局部高度误差的取舍。正则是光学密度先验，物理支撑、网格闭合与时间一致性分别设测试；稀疏静态全景约束其适用范围。作者源码采用MIT许可，VIGOR影像与LiDAR遵循各自数据条件；运行比较记录backbone、checkpoint和依赖版本。


## FlashWorld: High-quality 3D Scene Generation within Seconds

Xinyang Li; Tengfei Wang; Zixiao Gu; Shengchuan Zhang; Chunchao Guo; Liujuan Cao

会议身份依据ICLR2026正式论文集题名/6作者记录；本文分析与表值采用arXiv2510.13678v1（2025-10-15，19页）。正式PDF精确版本日及与v1的对应关系未知，2026-04为会议月。

[Paper](https://arxiv.org/abs/2510.13678) · [PDF](https://arxiv.org/pdf/2510.13678v1) · [Code](https://github.com/imlixinyang/FlashWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)

**方法:** 以WAN2.2-5B-IT2V初始化双模式DiT：MV模式预测多视latent，3D模式从1024通道辅助特征解码depth/quaternion/scale/opacity/SH，再以camera ray生成pixel-aligned Gaussians。3D去噪循环中渲染并重新编码当前Gaussian状态。DMD2以冻结MV real-score教师和动态fake-score网络蒸馏四步3D学生，另用权重0.1的cross-mode consistency连接共享DiT的MV学生，抑制漂浮/重复的局部失稳。

**实验协议:** 所读v1使用24关键视图、空间压缩16倍、480P。预训练20000步、约3天，post-training10000步、约2天；两阶段64张NVIDIA H20、batch64、bf16/FSDP/activation checkpointing。Adam betas0.9/0.95；预训练lr2e-6，post生成器1e-6/判别器5e-7；四步时间1000/900/750/500，fake-score每生成器更新4次。MV/3D输入视图/3D新视图任务概率1:3:1，多视/OOD数据2:1，OOD co-training移除GAN项。

**数据与划分单位:** 多视训练源MVImgNet、RealEstate10K、DL3DV10K，后两分辨率704×480，MVImgNet480×704；各源实际训练序列/场景数和独立验证划分未列出。OOD包含私有video源图文配RealEstate10K/WorldScore轨迹，以及Echo4O图像配WildRGBD轨迹。文本评估从T3Bench、DL3DV、WorldScore各取200提示，共600提示；WorldScore静态源池2000测试例，每例含图像、文本和轨迹，实际有效完成数另核。训练与测试的场景、提示及轨迹ID交集和私有子集访问条件分别记录。

**指标:** 文本任务用Q-Align IQA/IAA、CLIP IQA+、CLIP Aesthetic与CLIP Score。WorldScore六项分别测3D/photometric consistency、object control、content alignment、style consistency和subjective quality；作者将anchor-only改成区间内随机帧重评，移除camera-control项，六项算术均值与原官方协议分开。IQA与VLM分数是感知/代理端点，几何真值、遮挡面、物理可行性另设测试。

**结果与消融:** v1 Table1的T3Bench/DL3DV/WorldScore三个200提示组，Q-Align IQA为4.12/3.96/3.76，CLIP Score27.68/27.63/29.13；T3Bench Director3D CLIP Score27.84与本方法CLIP Aesthetic4.49对4.70保留取舍。Table2 WorldScore六项为85.87/86.72/49.61/53.96/81.52/54.63，平均68.72；LucidDreamer为90.37/90.20/43.48/59.41/66.41/48.02，平均66.32。本方法9秒用1张H20，Table2基线用1张H100；Table1文本时间组按单H20报告。

**适用条件:** 适合检验高质量MV教师如何经render/re-encode约束传给少步Gaussian学生。Table3去CMC与完整模型的DL3DV Q-Align IQA为4.02/3.96、CLIP Score27.90/27.63，保留感知分数与定性漂浮/重复观察的取舍；以同输入、轨迹、分辨率和随机种子测漂浮比例、遮挡面及局部几何。图生对照使用作者项目视频并以ViPE估相机，只作该协议下的定性比较。共享Gaussian状态保证同一表示的渲染联系，深度/支撑/镜面/关节正确性仍需独立测量。公开源码采用Apache-2.0，训练源码经作者表单访问，源码、依赖、数据和权重的许可条件分别适用。


## PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space

Sensen Gao; Zhaoqing Wang; Qihang Cao; Dongdong Yu; Changhu Wang; Jia-Wang Bian

arXiv2607.05373v1，2026-07-06，22页；实际首面6作者已核。论文从零训练配置与当前作者5B转换release分别记录。

[Paper](https://arxiv.org/abs/2607.05373) · [PDF](https://arxiv.org/pdf/2607.05373v1) · [Code](https://github.com/SensenGao/PixWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)

**方法:** 将给定位姿的视图分为clean/noisy两组，以pixel-space flow matching监督Gaussian渲染图。两流各自拥有QKV/MLP/adaLN投影，在合并token上计算joint attention，共享文本cross-attention与时间embedding。预测深度后反投影pixel-aligned Gaussian中心，并预测其余属性。至少1个clean view作条件；全部clean时退化为重建。冻结π³的多视特征余弦匹配为geometry perception loss，参考分支stop-gradient，渲染分支反传。

**实验协议:** 所读v1模型1.044B，24层、宽1024、16头、patch16×16；336×448对应每视图588 token。从零训练约200000步，32张A800-SXM4-80G；AdamW lr1e-4→1e-5、EMA0.9995、gradient clip1.0、text drop0.2。每GPU交替32单图batch与最多32图像的multi-view batch，视图4–8；另采4–8 novel views监督。depth/LPIPS/geometry权重1.0/0.1/0.1，后两在t>0.3启用，DA3伪深度以log-Huber训练。

**数据与划分单位:** 训练RealEstate10K＋DL3DV-10K约67000 posed scenes，另混BLIP-3o的10000000单图作为外观先验；scene、image、view分开计量。每数据集评估200个宽位姿范围test scenes；1-view分100 First-Frame与100 Bidirectional，2-view分100 Interpolation与100 Extrapolation。4/8-view全clean重建单列，WorldScore按官方static split的2000例及7指标。验证集/完整scene ID和跨源重复清单未在所读设置给出；geometry消融另取10000序列、同设置训练30000步。

**指标:** NVS用PSNR/SSIM/LPIPS，VBench组测I2V subject/background与image/aesthetic quality，相机误差用π³恢复pose后算AUC@30/15/5度；训练critic与pose评估器共享π³，应另加独立估计器和几何真值端点。WorldScore的7项官方均值与FlashWorld作者v1随机帧6指标均值使用各自协议。输入GT poses与可选文本固定比较，LVSM为无文本条件组；插值、外推、首帧和双向各自报告。

**结果与消融:** Table2单图生成RealEstate10K的PSNR/SSIM/LPIPS为18.88/0.702/0.325、AUC@5为0.614，DL3DV为16.50/0.527/0.449、0.485。Table1的4-view重建PSNR为26.21/23.18，区别生成设置。受控geometry消融完整/移除项PSNR19.12/17.99、LPIPS0.310/0.332、AUC@5为0.642/0.562，I2V subject0.972/0.973保留取舍。WorldScore七项均值71.04，FlashWorld官方同协议70.85；各项优势分别呈现。

**适用条件:** 适合分开比较渲染域目标、深度伪标签和3D特征监督。v1 Table9未蒸馏模型在1张A100-SXM4-80G用8关键帧、100 NFE、15秒；FlashWorld为24帧、4 NFE、10秒，分辨率与视图预算各记。当前作者release为5B Wan转换模型，公开launcher的geometry loss默认关闭，论文为1.044B从零训练；初始化、loss开关、训练数据和分辨率需按实际配置对齐。像素误差与共享3D表示仍需配合遮挡面、碰撞、反射/关节和外推几何测试；源码、数据和权重的许可分别适用。


## Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation

Sherwin Bahmani; Tianchang Shen; Jiawei Ren; Jiahui Huang; Yifeng Jiang; Haithem Turki; Andrea Tagliasacchi; David B. Lindell; Zan Gojcic; Sanja Fidler; Huan Ling; Jun Gao; Xuanchi Ren

ICLR 2026正式成员；实际作者arXiv2509.19296v1 HTML，2025-09-23，13作者；正式PDF对应未知。

[Paper](https://arxiv.org/abs/2509.19296)

**方法:** 冻结GEN3C视频生成器与RGB decoder，只训练3DGS decoder，把生成多视图的RGB作为渲染监督；latent与Plücker ray embedding分别patchify后相加。两个重建block各含1层Transformer＋7层Mamba2，隐宽512，预测位置、尺度、四元数、opacity与RGB共14通道。ViPE伪深度提供尺度不变几何约束，opacity正则与剪枝保留最高20%的Gaussian。原始正文：[作者v1 HTML](https://arxiv.org/html/2509.19296v1)。

**实验协议:** 每输入生成6条相机轨迹，每条121帧、704×1280；VAE通道16，时空压缩8，121帧对应16个latent time。RGB/LPIPS/depth/opacity损失权重1/0.5/0.05/0.1。静态课程6阶段步数10000/2500/2500/2500/57500/7000，随后动态10000步；decoder训练6天、8张A100 80GB。跨轨迹联合融合利用完整6×121视图，源视频反向生成再反转提供动态同时间覆盖。视频生成器预训练、轨迹采样成本另列。

**数据与划分单位:** 训练源59031张静态图像、7378段动态视频；各扩6×121视图，静态基础相机路径视频354186条、动态基础44268条，属于同一来源的生成观察，区别独立scene数。动态反转增强另列。decoder只用合成监督的结论限于该阶段。真实评估为RealEstate10K、DL3DV、Tanks and Temples；Lyra OOD合成teacher RGB用于decoder消融。动态100段OOD源视频，512×512 crop。所读正文未列各真实测试集的完整scene ID与验证划分；基础模型训练来源隔离需单独核验。

**指标:** 静态与动态视图用PSNR/SSIM/LPIPS；合成teacher一致性与实拍目标保真分组。真实数据Table1多项基线引用原论文报告，BTimer比较同GEN3C生成序列但只采12帧，视图预算单列。6×121×704×1280输入下decoder forward与render-only各自计时，区别含GEN3C的完整生成链。Gaussian数量按原逐像素654213120→8×8空间压缩10222080→20%剪枝2044416逐级记。

**结果与消融:** RealEstate10K的PSNR/SSIM/LPIPS为21.79/0.752/0.219，DL3DV为20.09/0.583/0.313，Tanks and Temples为19.24/0.570/0.336。Lyra OOD完整24.77/0.837/0.224，去joint-view融合17.73/0.632/0.446，去depth为24.31/0.811/0.247。完整decoder3213 ms、Transformer-only20922 ms；剪枝render18 ms、未剪枝30 ms。动态100视频为23.07/0.779/0.231，BTimer为20.29/0.687/0.315。

**适用条件:** 适合比较视频先验如何进入可显式渲染三维状态、跨视图融合和几何伪标签。self-distill＋real消融24.74/0.823/0.236，比较范围为该合成teacher分布。BTimer的12帧和本文726帧分别记；18 ms为渲染阶段。机器人示例经3DGUT转USDZ并进入Isaac Sim 5，碰撞/接触与任务成功率需独立测量。正式ICLR 2026成员身份与所读2025-09-23作者v1 HTML分开；正式PDF版本等同性未核，正式年月日留空。作者仓库当前同时含Lyra-1/2，代码固定版本、许可、模型条件继续分项核验。


## LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation

Oliver Hahn; Rodrigo Marcuzzi; Sangeetha Grama Srinivasan; Alessandro Burzio; Sherwin Bahmani; Jiahui Huang; Stefan Roth; Shengyu Huang; Qunjie Zhou; Laura Leal-Taixé

arXiv2610.40495v1，首次/版本2026-10-29，37页，首面10作者；文档dateline为2026-10-30。

[Paper](https://arxiv.org/abs/2610.40495) · [PDF](https://arxiv.org/pdf/2610.40495v1)

**方法:** 冻结视频模型生成多视latent，以RGB、RADSeg语义与SAM/SAM2实例共同蒸馏Gaussian decoder。输入图C-RADIOv3特征注入共享trunk；重建与理解分支各用7层Mamba2＋1层Transformer。每Gaussian含128维语义、12维对象、4维部件特征；共享首帧mask沿轨迹传播，跨帧track pooling形成语义质心。直接Gaussian语义损失与渲染特征损失配合，HDBSCAN在预测语义类内聚类。

**实验协议:** 初始化trunk/重建分支自Lyra，理解分支随机初始化，训练整个decoder。704×1280，5阶段10000/20000/20000/10000/10000步；8 GPU、每GPU 1场景，全局batch8；trunk lr1e-5，其余1e-4，warmup100步。RGB/LPIPS/depth权重1/0.5/0.05，语义首阶段0.5、随后4，对象/部件contrastive各0.05、temperature0.05，最多4096 tracked pixels。保留最高20% opacity。语义/实例teacher预处理1580 A100 80GB GPU-days；1152→128维投影训练2天×8 A100，decoder10天×8 A100，成本分项。

**数据与划分单位:** 扩展Lyra-SDG的59031静态源场景、7378动态源场景，为约53000000生成帧构建teacher标签。静态6×121、动态原/反向两组各6×121，track ID在两组内各自初始化。三个评测集各25场景：SDG静态与动态均声明排除训练集，ADE20K取25张validation图像为条件再生成轨迹。SAM ensemble传播后由人工审阅、修订并赋ADE20K标签。生成扩展视图是评测对象，区别实拍三维GT；完整source-ID与基础模型跨源去重清单未给。

**指标:** 静态6轨迹每条取帧0/20/40/60/80/100/120，动态6轨迹取0/40/80/120。PSNR/LPIPS测RGB；mIoU/mAcc限各参考场景出现的ADE20K类别，实例预测和GT裁到标注thing区域。tube IoU按各观察交并求和；阈值0.25到0.75、间隔0.05，Hungarian最大化达阈值的一对一匹配数，跨场景汇总TP/FP/FN。TrackPR为precision×recall，mTrackPR取11阈值均值，零分母记0；该指标区别排序AP和IDF1。

**结果与消融:** 静态SDG base的PSNR/LPIPS为25.02/0.186、mIoU64.1、mAcc79.2、mTrackPR21.5、TrackPR25为29.3；LucidLyra+维持RGB，语义67.9/81.7、实例22.0/31.1。ADE20K条件生成base为24.72/0.199、49.8/65.6、18.5/29.7，+为53.7/71.6、18.5/28.5，保留TrackPR25下降。动态base21.88/0.252、53.2/69.3、11.7/19.7，+语义62.6/79.3、实例12.3/20.4；Lyra RGB22.16/0.248。去C-RADIO的mIoU56.9、mTrack14.9。单张A100 80GB从video latents到最终RGB/语义/实例为2.1分钟，+为2.3分钟。

**适用条件:** 适合将生成几何、语义和对象分组统一评估。LucidLyra+用输入图RADSeg+语义锚定，只改变语义readout及派生聚类，几何/外观保持。128维投影的ImageNet top-1为76.61，原1152维83.50；256维训练在所测80GB预算OOM。共同首帧mask决定实例监督覆盖，晚显露对象另作覆盖测试。动态按query time独立解码GS，再以cosine阈值0.2 prototype匹配身份；固定拓扑和遮挡后identity需独立评估。2.1分钟含后处理且排除上游视频生成，基线由已有Lyra GS起步，起点各列。仿真碰撞代理、OmniPaint编辑补全、Pixal3D/ PARTICULATE资产链为外部模块，另核物理/拓扑契约。资源比较分别固定decoder、教师预处理与下游仿真、编辑和资产转换模块的版本。


## AutoRegressive Generation with B-rep Holistic Token Sequence Representation

Jiahao Li; Yunpeng Bai; Yongkang Dai; Hao Guo; Hongping Gan; Yilei Shi

CVPR2026 CVF开放正式会议正文，10页、页码24363–24372；实际首面6作者已核。首次arxiv2026-01-23，最新元数据v2为2026-03-30；正式精确日期空，arxiv/IEEE版本字节等同性未核。

[Paper](https://arxiv.org/abs/2601.16771) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_AutoRegressive_Generation_with_B-rep_Holistic_Token_Sequence_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/123qiang06/BrepARG)

**方法:** 以统一VQ-VAE把face的32×32 UV采样点和edge的32点广播网格编码为各4个geometry token；bbox六坐标独立均匀量化为6个position token，face index token表达edge两侧face邻接。face block为6＋4＋1 token，edge block为2＋6＋4 token。先列全部face再列edge，以START/SEP/END分隔；最高度face起始、优先低度邻居的DFS与MAX-IDX-A edge排序收紧拓扑关联。随机face index循环偏移增加重编号变化。

**实验协议:** bbox用2048量化级；VQ codebook在DeepCAD/ABC为4096/8192，32×32×3输入压到2×2×64。AR为8层、8头、宽256、FFN1024。VQ-VAE AdamW lr1e-4、weight decay1e-6，batch2048/8192；DeepCAD上4张H20约12小时。AR AdamW lr1e-3、weight decay1e-2、batch128、500 epochs，同4张H20约17小时。序列生成后用edge端点候选、局部loop与全局union-find聚类恢复vertex，再经OpenCascade sew拼接实体；训练两阶段与生成/几何后处理成本分别记。

**数据与划分单位:** DeepCAD与Furniture筛除超过50 faces或任一face超过30 edges的模型，留下80509/1065个B-rep；ABC再筛除少于10 faces的简单模型，留下105798。均为CAD模型数，区别face/edge/采样点数。DeepCAD做生成、消融与效率，Furniture类别前缀条件生成，ABC做生成。评估每次3000个生成B-rep与1000参考模型，每模型均匀采2000点，报10次独立运行均值。正文未列train/validation/test精确ID、完整split比例与跨源设计家族去重；Furniture类别示例为定性。

**指标:** COV为以Chamfer最近邻匹配的参考覆盖率，MMD为每个参考到最近生成点集的平均距离，JSD为点云直方图分布差；表中MMD/JSD乘100展示，COV/Novel/Unique/Valid为百分数。Novel按训练集hash表判新颖，Unique在生成集合内去重，Valid由CAD kernel检验watertight/拓扑一致/非退化。Hash去重与设计家族泛化分别检查；CAD实体有效、几何保真、尺寸和工业约束各自设端点。

**结果与消融:** DeepCAD在top-p0.9时COV75.45、MMD0.89、JSD1.02、Novel99.82、Unique99.80、Valid87.60；DTGBrepGen Valid79.80。ABC在top-p0.8时COV70.10、MMD1.405、JSD1.337、Valid67.54。固定edge顺序的face排序消融，RAND/DFS的Valid67.92/87.60、MMD0.9473/0.8869；固定face顺序的edge RAND/MAX-IDX-A为Valid85.43/87.60。top-p0.95→0.6时COV76.10→63.50、Valid82.85→90.25，保留覆盖与有效率取舍。DeepCAD总训练约1.2天×4H20，生成1.5秒/1张RTX4090，Table2的BrepGen为7.5天/8.4秒。

**适用条件:** 适合比较geometry/位置/邻接token如何支持原生CAD生成，以及排序、量化与kernel恢复各自的贡献。通过seam拆分使每条edge关联两个面，vertex由端点聚类恢复；生成token、CAD重建成功和最终STEP/STL写出分别报告。作者当前generate_brep.py批量循环到成功保存数量，并记录total_attempts；写出失败/超时另列，这个导出工具与论文3000个生成实体的Validity分母按各自定义比较。model.py默认FFN512，生成器显式1024并可由checkpoint覆盖，实际实验配置以生成器和checkpoint参数为准。比较时一并保存模型、生成器、checkpoint配置与CAD kernel版本，以及全部尝试和成功写出的记录。


## HiFi-BRep: High-Fidelity Latent Representation for Robust B-Rep Generation

Junhao Hou; Chenqi Luo; Pufan Wang; Jiaying Lu; Yusheng Liu; Feiwei Qin; Meie Fang; Kun Zhou

作者版本arxiv2608.16485v2，2026-08-18；CVF官方索引确认CVPR2026成员身份。科学字段对应此作者版本，正式发表精确日期留空。

[Paper](https://arxiv.org/abs/2608.16485) · [PDF](https://arxiv.org/pdf/2608.16485v2) · [Code](https://github.com/1nnoh/HiFi-BRep)

**方法:** 以Bezier face/edge参数与edge-face邻接矩阵共同表示B-rep。face/edge双流在Topo-Mask下仅对邻接元素做cross-attention，再由48个learnable queries池化固定长度latent。decoder先预测face/edge数量形成hard padding mask，再并行预测几何与邻接；row-wise softmax对两个关联face分配等质量target，推理每edge选top-2。先训练VAE，再在latent上训练DiT，最后单次VAE解码；“单阶段”指几何/拓扑decoder。

**实验协议:** 论文width768、6 encoder＋6 decoder blocks，VAE/DiT为304.7M/193.4M，DiT18层；2张RTX4090分别训练3000/1000 epochs。Appendix A默认12 heads，BF16训练、float32推理；AdamW lr1e-4、wd1e-2、betas0.9/0.99，前10%warmup，base比例0.01→1→0.01。DDPM1000步、beta1e-4→2e-2、squaredcos_cap_v2；Appendix写prediction_type=sample、DDIM400步，主文epsilon记号与实际参数化按版本核对。KL/length/geom/adj权重5e-5/1/25/5。

**数据与划分单位:** DeepCAD/ABC去重、按face/edge预算筛选后训练集为83611/186148 shapes；精确ID、各split比例、主表生成/参照样本数与点采样量未在选读设置列全。Appendix独立novelty retrieval取500生成B-rep，对全训练库按CD/LFD找最近2个，不当主表生成样本数。条件生成Furniture/CADNet40训练集1440/7394；类10种，point encoder输入2048点，局部partial约丢30%；VAE与DiT各微调/训练300 epochs，条件示例为定性，区别主表生成与VAE重建。

**指标:** COV/MMD-CD/JSD测分布，主表MMD-CD/JSD乘100；Novel/Unique与STEP Compilability、严格kernel Valid分开。Compilability为可导出STEP，Valid另需watertight与manifold一致；差值用百分点报告，非条件通过率。邻接top-2仅编码每edge两个face，loop、endpoint consolidation、曲面修剪和kernel stitching仍单列。Table2是重建的数量/邻接准确率与Valid；Table1是生成。

**结果与消融:** DeepCAD生成COV70.40/MMD-CD1.05/JSD1.72、Compilability90.38、Valid72.20；DTGBrepGen为73.50/1.06/0.98、92.48/43.20。ABC为57.93/1.45/1.81、35.61/32.66；DTG为70.63/1.30/1.55、50.55/24.88，保留分布与有效率取舍。重建full/去Topo-Mask/去two-peak/geom→adj串联的Valid95.2/89.5/87.2/69.3。1000次非并行生成计时总3.83秒、post0.53秒；BRepGen8.09/0.32，硬件与完整评测实现仍需逐配置对齐。

**适用条件:** 适合把邻接学习、STEP可写出与严格实体有效性分别评估。训练用GT数量mask，推理用预测数量，需记录count误差及全样本kernel通过率；闭合实体、固定预算与开放边界/大型assembly分组。精确曲面求交/修剪仍交给CAD kernel，Table2的95.2%重建Valid与生成72.20%分别使用。当前作者demo配置latent48×32、decoder8 heads与use_softplus=false，采样sample/400步；论文的默认12 heads与bbox softplus描述按版本单列。比较作者demo与论文配置时，分别核decoder heads、latent维度与bbox参数化。


## BrickNet: Graph-Backed Generative Brick Assembly

Peter Kulits; Cordelia Schmid

作者版本arxiv2604.22984v1，2026-04-24；CVF官方索引确认CVPR2026成员身份。科学字段对应此作者版本，正式发表精确日期留空。

[Paper](https://arxiv.org/abs/2604.22984) · [PDF](https://arxiv.org/pdf/2604.22984v1) · [Code](https://github.com/kulits/BrickNet) · [Dataset](https://kulits.github.io/BrickNet/)

**方法:** 将LDraw部件标注为stud、hinge、axle、ball、fixed五类connector，边以连接位置、flip、旋转/slide参数确定局部SE(3)。图采spanning tree，每步增加part并连接到已有结构，执行build program恢复全局6DoF pose。旋转量化到1度，slide到1 LDU；1 LDU约0.4 mm。图连接参数减少直接累积绝对pose时的数值压力，碰撞约束另检。

**实验协议:** 以next-token cross-entropy微调Qwen3 instruct的0.6B/1.7B/4B/8B/14B模型，context4096 tokens，训练path最多100 parts，按原结构part数平方根采样，path采样时排除碰撞。优化器、batch、steps、GPU与总训练时长未在所读正文列全。非条件评估每模型2^16＝65536条100-part序列，temperature1并抑制EOS；AS与NS分组，NS用top-k20/top-p0.95。SFT再以caption条件微调，512测试prompt，无法parse的样本会重采，需单列重采预算。

**数据与划分单位:** 互联网人工设计LDraw结构320808 samples、9743 part variants、40549969 placed instances。BrickNet-PT包含SFT训练样本，两个集合重叠；SFT为67185 samples、6457 part types、1774387 instances，每个4–100 parts且全结构零碰撞，8视图用Gemini2.5生成caption。另留512 evaluation samples，源文件限定单对象；来源/设计家族级跨split重复清单未列。sample、source file、part type与placed instance分别计数；数据通过作者申请表访问，源码、LDraw部件及数据许可分开。

**指标:** Connectivity与collision按有效placement prefix的平均步数及survival curve报告，区别100步完整成功率。文本条件Pinv为无效placement比例；VQAScore(Qwen2.5-VL7B)、PE、SigLIP2在render上测图文相似。SFT相似性以parse后/重采后样本评估，重采率与原始成功率另列。Perplexity在固定representation内部比较，图与pose参数化的PPL分开。

**结果与消融:** 8B在NS下graph/pose平均connectivity为97.0/44.9步，collision为18.7/20.1步；14B为96.9/49.9与19.1/22.4，连接提升与碰撞端点取舍同时保留。512 caption评测8B Pinv0.233/VQAScore0.608/PE0.284/SigLIP2为0.647；14B为0.231/0.602/0.283/0.625，BrickGPT为0.063/0.050/0.157/0.052，部件词表与任务复杂度各记。14B PPL在PT/PT+SFT/仅SFT为1.300/1.266/1.298；更低PPL与各感知端点分开解释。

**适用条件:** 适合研究连接先验、语言序列与碰撞之间的差距。论文将mesh inset0.25 LDU(0.1 mm)后做triangle collision；作者2026-10-01 release改为convex decomposition＋Bullet penetration、允许1 LDU overlap，并指向v0.1.0复核原数值。两种几何算子和版本分别记录，当前API不等于paper checker。作者提供生成脚本与数据申请入口；评估512 prompt的重采策略、parse通过率及真实生成成本需同时报告。自由part库生成、有限库存、真实受力与闭环装配各设实验。


## Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers

Minghao Yin; Wenbo Hu; Jiale Xu; Ying Shan; Kai Han

作者arxiv2604.21592v1 HTML，2026-04-23；标题与作者对应正文front matter，会议身份按作者项目记录，精确正式发表日期单独留空。

[Paper](https://arxiv.org/html/2604.21592v1) · [Code](https://github.com/TencentARC/Sculpt4D)

**方法:** 从Hunyuan3D 2.1的vector-set VAE与3D DiT扩展到视频条件4D mesh。训练点采样先保存rest mesh的face索引/barycentric坐标，再传播到共享拓扑的原始动态mesh并投影到逐帧watertight表面；首帧FPS query索引跨帧复用。VAE重参数化共享epsilon，使latent变化来自各帧mu/sigma。每个4D block依次做空间self-attention、图像cross-attention与temporal attention；首帧是全局anchor，其余frame pair按时间距离使用stride schedule[1,1,2,4,8,16]，仅允许u mod s＝v mod s的block连接，保持v＝u对应。稀疏化对象是连接，token序列完整保留。

**实验协议:** 论文21层4D DiT，hidden2048、16 heads、每帧4096个64-channel latent tokens，block128 tokens；最后6层MoE各8 experts/top-2。DINOv2输入518×518；24K iterations、batch32、每序列16 frames、loss用4096 FPS query points，训练约3天/8张96GB GPU。原静态模型预训练成本与此适配训练分别计算；所读正文未完整列优化器、lr与全部采样步数。当前作者inference源码默认50步、CFG5.0、bf16、共享初噪声alpha1.0；README的8-frame/20000-step默认与论文16-frame/24K设置按版本区分。

**数据与划分单位:** 从Objaverse筛13k个4D animated objects训练，holdout为50个4D models。每个时间frame渲染24个512×512 views；rest pose采124928个uniform与124928个sharp points，再传播/投影。全序列bbox统一中心和尺度，论文归一到[-1,1]^3。object、animation、frame、view与point分别计数；精确asset IDs、动画家族跨split去重和划分比例未列全。DAVIS是真实视频定性泛化；独立的texture流程先global registration/局部ARAP再传播首帧纹理。Objaverse及来源资产许可按资产核对。

**指标:** 几何CD、F-Score及voxel IoU先按ShapeGen4D协议做pose registration，再统计。L4GM/GVFD的Gaussian输出缺IoU结果，采用各方法共同可比端点；F-Score阈值、采样点数与逐资产汇总需对齐。Table1主比较与Table2消融数列分别保存。PFLOPs为计算量，attention层与全网络分开；视频LPIPS/CLIP/FVD及序列时间为独立端点。纹理ARAP后处理与geometry-only生成分别计预算。

**结果与消融:** 主表CD/IoU/F-Score为0.1052/0.3381/0.3137，Hunyuan3D为0.1220/0.3125/0.2820，V2M4为0.1268/0.3071/0.2909。独立消融full-attention为0.0958/0.3466/0.3402、425.7 PFLOPs，sparse为0.0972/0.3451/0.3383、186.3 PFLOPs，保留质量/计算量取舍。去consistent sampling和去shared noise的CD分别0.1128/0.1051。16帧全网sparse/full为43.8%，temporal attention为35.2%；8/32帧全网为68.6%/26.8%。附表LPIPS/CLIP/FVD/time：sparse0.098/0.916/483.1/7分钟，full0.094/0.919/477.8/16分钟；该表推理硬件与完整计时范围需独立对齐。

**适用条件:** 适用于视频条件几何重建生成、latent一致性与稀疏attention比较。输入视频已包含运动观测；将可见动态匹配与受力后的新轨迹生成分别评价。训练rest映射依赖原始序列共享拓扑，生成的逐帧SDF mesh及纹理对齐各有拓扑条件。16帧训练外推到64帧时，附表CD0.102→0.114、F-Score0.315→0.310，保留长度带来的变化。论文56%计算节省对应16帧全网FLOPs比例；端到端wall time、显存、VAE编码/解码和texture后处理各自报告。作者提供实际推理实现；Minghao Yin为独立完整姓名。


## NeuROK: Generative 4D Neural Object Kinematics

Chen Geng; Guangzhao He; Yue Gao; Yunzhi Zhang; Shangzhe Wu; Jiajun Wu

作者arxiv2605.30347v1 HTML，2026-05-28；标题与作者对应正文front matter，会议身份按作者项目记录，精确正式发表日期单独留空。

[Paper](https://arxiv.org/html/2605.30347v1)

**方法:** 给定静态mesh与作用力/初速度等条件，学习对象实例特定的kinematic state space，再在latent空间解Euler–Lagrange动力学。conditional VAE联合训练prior encoder、deformation posterior encoder和decoder，以deformation L2 reconstruction＋KL学习可行形变分布，lambda0.01。prior均值由K个token预测，covariance为单位阵；decoder以query点与latent attention预测形变，再用近邻形变驱动mesh。Active Subspace按输出形变范数的敏感方向降维。动力学使用decoder Jacobian形成G＝JᵀJ的pullback metric，并保留Christoffel速度项与势能梯度。

**实验协议:** 训练从同一对象序列随机取两个共享拓扑mesh，把前者作为条件、两帧之间的deformation作为监督；实际形变参数化采用dual quaternion。位置/速度边界条件先优化初始latent与latent velocity，再数值积分。论文lambda0.01明确，所读main HTML未列全token数量、hidden维度、latent/reduced维度、optimizer、batch、steps、GPU与总时长；这些字段保留未知。生成评估为8 objects、105 users；用户偏好、单轨迹视觉质量与逆运动学重建分别设总体。

**数据与划分单位:** 训练集由既有4D对象资源、PartNet-Mobility相关实例及物理simulation筛建；所读主文把完整规模/来源构成和split细节指向另附材料，当前规模、划分ID与物体/动画/帧计数留空。逆运动学使用PartNet-Mobility test dataset，输入对象及同对象目标姿态；生成比较为8个对象，用户研究105人。另有仅用PartNet-Mobility类别训练、在新类别上展示的泛化变体，与联合训练模型分开。真实扫描示例需对象分割/后处理，示例scene数与独立测试object数分别统计；数据许可与访问条件按原资源核对。

**指标:** 逆运动学Table1采用Chamfer(L1)、Chamfer(L2)与IoU；给定目标姿态优化latent后的重建精度，与开放条件轨迹生成分开。Table2用户action alignment/realism为五方法选择份额；VBench的AQ/DD/IQ及WorldScore的CLIP/MM评视觉与运动。MM增大反映运动幅度，物理误差与能量残差另测。Fig8为所示轨迹近似能量守恒分析；稳定时长、数值步长、接触/碰撞和外力做功条件需随轨迹记录。

**结果与消融:** 逆运动学L1/L2/IoU为0.028/0.028/0.764，KPD为0.067/0.067/0.570。移除model reduction、data augmentation、dual quaternion后的IoU分别0.711/0.724/0.728。8对象/105用户生成研究中alignment81.43%、realism83.33%；AQ0.483、DD0.750、IQ51.100、CLIP0.761、MM2.343。AnimateAnyMesh对应用户5.83%/6.67%，AQ0.450/DD0.625/IQ48.370/CLIP0.730/MM0.889。偏好百分比保留各自总体，逆运动学消融与生成视觉结果分别解释。

**适用条件:** 适合比较learned形变先验、降维坐标与条件动力学接口。目标是与一种可行物理配置相容的合理轨迹；单静态形状对应的材料/关节/阻尼和精确真实轨迹仍有歧义。训练几何来自动态序列与simulation，省去物理/action标签的输入条件与数据来源分开。拓扑F在mesh序列中固定；对象接触、碰撞、材料参数辨识与真实任务成功各设独立端点。能量守恒针对所选势能/数值求解条件；采用带外力或耗散的实验时同时核功与损耗。作者项目提供论文与交互说明，网站模板源码和研究模型实现分开。


## 3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image

Ze-Xin Yin; Liu Liu; Xinjie Wang; Wei Sui; Zhizhong Su; Jian Yang; Jin Xie

作者arxiv2604.04406v2，2026-11-26，17页；实际首面作者按此正文列出。另核CVF接受版11页与12753–12763页码；该版与作者修订版的指标分版本使用。

[Paper](https://arxiv.org/abs/2604.04406) · [PDF](https://arxiv.org/pdf/2604.04406v2) · [Code](https://github.com/HorizonRobotics/3D-Fixer)

**方法:** 以单图几何估计和instance mask提取场景坐标中的fragmented point clouds，分别在原位置补全对象。TRELLIS的生成先验接dual-branch conditioning：trainable场景分支融合部分几何、depth-ratio embedding及MoGe全局特征；GAFP把图像特征投到voxel以约束外观。Coarse阶段以可见AABB最大边4倍的立方体估计完整边界，Fine阶段在预测边界内生成细几何，第三个texturer补纹理。ORFA用同noise level/同noised latent的clean-view frozen teacher，对occluded-input student各层特征施加similarity alignment。

**实验协议:** 三个模块各12层；可见几何64³ voxel经VAE压至16³、每grid 8维，SLAT在64³稀疏坐标存8维特征。训练混合MoGe v2/VGGT/DepthAnything v2/Depth Pro估计depth与GT，alpha均匀[0,1]，推理alpha1。作者v2同正文的实现部分报告32张RTX5090、batch128；旋转对象prior适配第一/第二stage150K/450K steps，mesh与GS decoder适配80K steps、lr1e-5；Coarse/Fine各object pretrain100K后scene80K，texturer scene90K、AdamW lr5e-5，AL weights0.1/0.5/0.5。该段重复出现同一训练句，按一次阶段记录。推理CFG5、25采样steps；各阶段wall time与原TRELLIS预训练另计。

**数据与划分单位:** ARSG-110K从Objaverse、3D-FUTURE、HSSD、ABO资产建立场景，180K+ asset库、1K+ HDR、5K+ materials，110K+ scenes每个5–20 assets、30 camera views，总3M+ images；每view含相机内外参、instance mask、mesh和scene-space pose。scene、placed instance、unique asset及rendered image分别计。新testset用Toys4K资产构造100 scenes；另评MIDI、Gen3DSR及ScanNet的15 scenes/视图子集，以MetaScenes作为近似GT。训练/测试asset IDs、资产家族去重和来源许可逐项核对；3D-FUTURE复用与scene-level划分分别审查。

**指标:** 分Scene和Object两组CD/FS，bbox IoU单列，FS阈值0.1。当前作者MIDI evaluator先在原坐标算bbox IoU，再对pred/GT各自逐轴min-max归一到[-0.95,0.95]计算object CD/FS；CD是两个方向最近距离平方均值之和。scene指标在原scene坐标聚合；shape归一协议和layout误差各有端点。代码每object采20480点；缺输出/小mask/失败文件会影响实际分母，object池化与scene均值分开报告。计时脚本只收5–100秒区间，完整耗时和失败率另列。

**结果与消融:** 所读v2的MIDI CD-S/FS-S/CD-O/FS-O/bbox IoU为0.042/78.67/0.060/67.46/0.492，MIDI基线0.080/50.19/0.103/53.58/0.518，保留几何质量与bbox IoU取舍；本模型30秒为RTX5090网络计时。实际CVF版对应0.069/78.67/0.032/94.39/0.492，作者十一月公告说明object归一更正，scene CD也逐版本保留差异。100-scene testset上本模型CD-S0.159/FS-S68.82、CD-O0.197/FS-O57.85/IoU0.519，MIDI CD-O0.179更低。12层、无AL消融中C2F使scene CD0.276→0.266，但object CD0.271→0.329、FS52.28→50.28；AL在C2F上改善object CD到0.283，分端点解释。

**适用条件:** 适合研究可见几何锚定、遮挡边界补全与shape/layout解耦。原位置补全依赖上游depth、mask及scale；可见边界的4倍loose box是生成范围设置，需记录隐藏结构超界与裁剪误差。新testset数值比较只取每scene可见比例最高的5 instances，定性图则用全部instance masks，两种总体分别评价。原坐标bbox IoU与独立逐轴归一object CD/FS分别回答布局和局部形状问题，aspect ratio、位置、绝对尺度及碰撞/支撑另测。CVF接受版与Nov26作者修订版按各自数值比较。


## Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass

Liyi Chen; Pengfei Wang; Guowen Zhang; Zhiyuan Ma; Lei Zhang

作者arxiv2603.17841v1，2026-03-18，18页；实际首面作者按此正文列出。

[Paper](https://arxiv.org/abs/2603.17841) · [PDF](https://arxiv.org/pdf/2603.17841v1) · [Code](https://github.com/mt-cly/Omni3DEdit)

**方法:** 面向source multi-view images与编辑instruction，先用VGGT估相对camera poses、Qwen-Image编辑一个reference view，再由SEVA改造的OmniNet生成edited views。source、reference、noisy target latents沿sequence拼接，角色indicator分别-1/1/0，camera转Plücker embedding。geometry LoRA编码source几何上下文，guidance LoRA编码reference的编辑信号，在shared multi-view attention交换信息；只对target latents计算重建目标。AnySplat可把edited views转成3DGS，multi-view生成与下游3D重建分别评价。

**实验协议:** 论文将同scene相机归一到[-2,2]，N10 source views、LoRA rank8、576×576图像；4000 iterations、batch32、16张NVIDIA H20，50 multi-view denoising steps。AdamW恒定lr1e-4、Eps-weighted MSE、SNR shift2.4；同原arxiv正文的设置表另给wd0.01、eps1e-8、betas0.9/0.999、UCG0.2、CFG1.2。当前remove.yaml是独立发布配置：base_lr1e-5、max_steps100000、CFG3.0、50steps、json指demo，需按checkpoint/任务版本对齐。单次pass指一次编辑pipeline，采样含多个denoising调用；2D reference编辑、相机估计、AnySplat及可选后优化分别计时。

**数据与划分单位:** CO3Dv2/DL3DV/WildRGB-D采各scene 20 views构造paired edited images。Addition表为15K/7K/6K，Removal15K/6K/6K，Appearance13K/5K/5K，按表合约78K paired images；scene组数、独立资产数、去重及各split IDs另计。Addition训练反转removal对，避免把双向任务当独立来源。Removal/appearance先逐view编辑，再加20%轻噪声经SEVA一致性细化、VLM质量筛选；保留source-target家族跨任务去重。360-USID removal评7 scenes，其中3 indoor/4 outdoor；addition为CO3Dv2 val每object采1 scene，复杂任务是单独手工cases。

**指标:** Removal的PSNR/LPIPS在object mask内计算，模型输入条件、评测mask及center crop分开；addition评reference-conditioned novel-view synthesis。CLIP text-image/directional与Gemini评分用于复杂编辑，Gemini1–5分综合instruction、view consistency、visual quality。质量筛选与Gemini评测存在共享模型家族，独立几何/人工端点另设；外观editing所读正文只给定性展示。视图质量、未编辑区域变化、重建3DGS几何和布局/碰撞各自测量。

**结果与消融:** Removal平均PSNR17.722/LPIPS0.395，对Aurafusion360的17.661/0.388，PSNR略高而LPIPS保留取舍。Addition PSNR20.67/LPIPS0.278/CLIP-T0.277，对MVInpainter19.20/0.344/0.271。复杂任务CLIP-T/I0.286、CLIP-Dir0.170、Gemini4.0、约2分钟，Nano-banana为0.281/0.165/3.8；此结果与对手多轮3D优化预算分开。消融SSIM/PSNR/LPIPS：full0.925/17.72/0.395，去indicator0.917/15.20/0.545，去pose0.903/14.54/0.565；role与camera信息对同任务的贡献分别比较。

**适用条件:** 适合研究跨视图编辑角色解耦、reference信号传播与3D编辑pipeline。核心网络输出edited images，AnySplat承担显式3D资产重建；几何保持、topology变化与物理可行性需在重建后逐项验证。训练addition由removal反转，测试reference已呈现目标对象时，NVS得分与从文本自由创造新物体分组。公开当前实现区分add/remove/appearance checkpoint，统一checkpoint性能与单任务版分开；相机估计误差、ref editor质量、crop和真实部署预算共同报告。


## TouchDream: 3D Object Completion through Imagined Touch

Yuanbo Wang; Xining Wang; Zhaoxuan Zhang; Changlong Wang; Qianchen Xia; Xiaopeng Wei; Xin Yang

CVPR2026 CVF正式正文，10页，页码8901–8910；首面作者按此正文列出。

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)

**方法:** TouchDream从局部点云出发，先用SymmCompletion的预训练LSTNet生成粗完整形状；沿该形状周围的球面采样50个候选方向，以射线与凸包交点形成有效触摸位姿。训练时把GT网格渲染的触觉图像编码为一维latent，解码为含25个顶点、固定三角连接的局部chart，并学习旋转/平移对齐。推理时条件扩散以粗点云和位姿预测clean触觉latent，将生成chart合并并采样256个触点，再用点云特征、cross/self-attention与point-shuffle上采样细化几何。想象触摸提供形状先验，GT触觉图像用于训练监督。

**实验协议:** 每物体最多7组触觉图像/点云训练对；触觉latent训练500 epochs、Adam lr1e-5，latent diffusion训练500 epochs、Adam lr2e-4，refinement训练420 epochs、AdamW lr2e-4。训练使用1张RTX4090、batch16。触觉采集前按3.1缩小物体、随后恢复尺度。推理从粗形状生成触觉及chart；有效位姿数随几何变化，50个候选方向与实际有效触摸数分开记录。所读正文给出1200个PCN形状总评测6.7小时；该聚合成本包含其评测流程。单物体实测延迟、扩散步数、各阶段耗时在本阅读范围内缺少明示。

**数据与划分单位:** PCN全基准30,974个模型、8类；ShapeNet55约55,000个模型、55类，ShapeNet34协议区分34个seen类与21个unseen类。KITTI测试使用ShapeNetCar训练模型检验真实稀疏LiDAR迁移。模型数、类别数、每物体触觉训练对、候选位姿、有效chart和采样点各自计量。触觉训练图像来自GT网格渲染；推理以生成触觉为条件。比较应固定LSTNet粗补全、输入稀疏度、类别划分和初始形状。具体split ID、资产族跨划分去重、许可证与KITTI样本数需按各数据源确认。

**指标:** PCN报告L1 Chamfer Distance×10³及F1@1%；ShapeNet报告L2 Chamfer Distance×10³，距离定义分别保留。KITTI同时报告FD和MMD，FD衡量输入忠实度，MMD补充完成形状端点。GT skeleton、GT touch作为额外几何信息条件列出；generated touch使用粗形状先验，三者按监督和推理信息分别比较。位姿扰动消融同时给出旋转/平移幅度、是否做增广与CD，防止把鲁棒性收益扩展到所有干净输入。

**结果与消融:** PCN平均CD/F1为6.05/0.87，SymmCompletion为6.28/0.85、PointSea为6.35/0.86；boat的5.53与SymmCompletion5.49、car的7.16与PCDreamer6.89保留类别取舍。ShapeNet55/34seen/21unseen CD为0.65/0.59/0.66，对应SymmCompletion0.69/0.60/0.97。KITTI FD/MMD为1.43/0.71，SymmCompletion2.54/1.72，PoinTr为0.0/8.21，体现输入忠实度与补全质量的端点差异。Table4 generated touch/GT skeleton/GT touch的PCN CD为6.05/6.04/5.93；Table5 symmetry/touch/combined为6.28/6.05/6.02。最大旋转/平移扰动0.02/0.01时，训练增广使CD6.183→6.087；干净条件为6.053→6.060。

**适用条件:** 适合比较局部表面生成先验、全局对称先验及二者组合。粗补全决定候选触摸位置和条件分布，应联合评估初始错误、局部凹陷、有效触摸数、表面精度和成本。GT skeleton/GT touch的参考条件与generated touch分别呈现。PCN 6.7小时/1200形状可换算约20.1秒/形状的聚合均摊量，单次forward延迟另测；正文评测设备写法与训练段的RTX4090写法分别留存。正式CVF正文10页，页码8901–8910；目录日期以2026会议年呈现，首次稿件与正式出版月/日字段留空。


## ShapeGen4D: Towards High Quality 4D Shape Generation from Videos

Jiraphon Yenphraphai; Ashkan Mirzaei; Jianqi Chen; Jiaxu Zou; Sergey Tulyakov; Raymond A. Yeh; Peter Wonka; Chaoyang Wang

作者arxiv2510.06208v1，2025-10-07，17页；科学字段按此版本。

[Paper](https://arxiv.org/abs/2510.06208) · [PDF](https://arxiv.org/pdf/2510.06208v1)

**方法:** ShapeGen4D以Step1X-3D/3DShape2VecSet的3D latent VAE与预训练3D DiT为基础。首帧FPS query沿原始动画网格变形追踪到后续帧，使每个latent对应连续物理表面区域；表面点及normal用于编码，TSDF解码后逐帧marching cubes提取mesh。冻结原有单帧DiT块，在全部shape/image hidden states间加入零初始化spatiotemporal attention与帧索引1D RoPE，只训练新增层。训练和推理在各帧共享同一高斯扩散噪声，并调整denoising时间分配。纹理输出另经全局姿态配准、逐帧网格配准与首帧纹理传播。

**实验协议:** 使用14k个Objaverse动画资产，移除root刚体运动；首帧query在原始动画网格上采样并随变形追踪，watertight网格用于几何编码监督。序列整体unit bbox归一、固定视角随机azimuth渲染及RGBA前景缩放。训练16帧、每帧1024个latent，约32k个表面点/帧；batch64分布到16张A100，lr5e-5、25k iterations约2天。该增量训练预算与基础3D模型预训练、mesh提取及配准/纹理后处理分开。主表为16帧；结构消融使用8帧。

**数据与划分单位:** 训练单位为14k动画资产、帧、表面点和latent query；几何测试使用53个held-out Objaverse动画样本，渲染测试使用20个Consistent4D视频，分别覆盖合成与真实视频条件。具体训练/验证ID、来源资产族去重、许可证及两测试总体间的重合关系需按原始数据核验。VAE编码用watertight表面，跨帧query跟踪用原始动画网格，两类表示分别承担几何监督与对应关系。比较可固定16帧、相机、输入视频、基础模型、配准和纹理流程。

**指标:** 几何表报告CD、IoU及F-score。首帧通过azimuth/scale/translation搜索、truncated CD和ICP求全局similarity，再应用到各帧，并允许额外逐帧平移；这些是GT配准后的几何端点，原始pose误差另测。IoU使用128³ occupancy grid；高斯方法转surface points后报告CD/F，IoU留空。渲染表报告LPIPS、CLIP、FVD和DreamSim，输入视角与目标视角的对齐条件影响比较。16帧主表和8帧消融分别解读。

**结果与消融:** 16帧几何CD/IoU/F为0.1220/0.3276/0.2934，独立Step1X为0.1356/0.3033/0.2617，共享噪声Step1X为0.1368/0.3149/0.2817，V2M4为0.1233/0.3023/0.2814；L4GM的CD/F为0.1576/0.1932。20视频渲染LPIPS/CLIP/FVD/DreamSim为0.1359/0.9009/796/0.0966，L4GM为0.0988/0.9397/302/0.0487，保留几何与渲染表现的取舍。8帧full为0.1096/0.3346/0.3190，去aligned queries为0.1348/0.3230/0.3002，去shared noise为0.1186/0.3137/0.2962，1D temporal attention为0.2118/0.1503/0.1462，去image states为0.1196/0.3332/0.3084，去time shift为0.1374/0.3087/0.2861。

**适用条件:** 适合视频条件4D mesh、表面对应关系和时间attention设计比较。将运动幅度、全局旋转、遮挡、拓扑变化和局部jitter分层评估；几何序列生成与为纹理传播构建的配准拓扑分别验收。固定基础模型与训练数据后，跨帧对齐query、共享噪声及全token attention的消融更能识别贡献。所读版本为2025-10-07 arxiv v1，作者项目确认ICLR2026身份；正式会议年和首次预印本年月分开呈现，正文科学数值保留作者版本归属。


## Helix4D: Complex 4D Mesh Generation

Jiraphon Yenphraphai; Jianqi Chen; Jian Wang; Gordon Qian; Sergey Tulyakov; Rameen Abdal; Raymond A. Yeh; Peter Wonka; Chaoyang Wang

arxiv2605.26109v1 HTML，2026-05-25；作者按HTML正文署名列出。

[Paper](https://arxiv.org/abs/2605.26109) · [HTML](https://arxiv.org/html/2605.26109v1)

**方法:** Helix4D把Trellis2的O-Voxel、Sparse Compression VAE及稀疏结构/几何/材质三阶段flow模型扩展为视频条件mesh序列。O-Voxel保存局部几何、连接及材质，支持开放表面、薄结构与内部表面。每帧token通过局部时间window和全局首帧anchor交换信息；训练用GT首帧latent、仅对后续帧算flow loss，采样用冻结Trellis2生成clean首帧条件。4D RoPE把空间低频bands分配给时间，保持attention维度与参数量，空间保留比例0.75、时间0.25；该设计与在空间RoPE上叠加时间相位分别比较。

**实验协议:** 从TexVerse-1K动画子集整理约55k对象，每个动画取16帧，逐帧转1024³ O-Voxel，按全序列bbox并集归一到[-0.5,0.5]。每动画渲染16个随机相机view，分辨率1024×1024。三个stage各联合生成16帧，各只微调self-attention；每stage batch32、32张A100、20K iterations，AdamW lr2e-5。正文报告window size5加首帧anchor，具体window边界按实现定义核对。基础Trellis2训练和首帧生成分别计入全链预算；正文阅读范围内采样NFE、各stage运行秒数和训练wall time缺少明示。

**数据与划分单位:** Helix4DBench为52个视频：由公开Trellis2示例still image经Wan2.2生成16帧并rembg去背景，覆盖形变、新生物体、碎裂、透明与体积现象。该总体提供视频参考；GT几何另由ActionBench和32个held-out TexVerse对象提供。训练对象、渲染相机、生成视频、帧和几何测试资产分开计量。TexVerse测试资产路径在原版本附录列出；跨训练/测试资产族去重、生成器家族相关性与各源许可仍需按具体版本核验。

**指标:** Helix4DBench报告CLIP、normal-render CLIP-N、ULIP-2、Uni3D、DreamSim、FVD和两两人类偏好；这些衡量图像/语义匹配及视频分布，几何误差另在有GT总体评估。ULIP-2/Uni3D按mesh采10K点；render相机azimuth为0/90/180/270度。CD-3D逐帧ICP后计算，CD-4D将首帧ICP变换固定应用到后续帧。Mesh4D比较从16帧统一抽6帧；缺少texture的基线按相应端点分组。

**结果与消融:** Helix4DBench CLIP/CLIP-N/ULIP-2/Uni3D/DreamSim/FVD为0.8723/0.7569/0.4600/0.4063/0.2593/950；对ShapeGen4D两两偏好胜率67.9%。ActionBench CD-3D/CD-4D为0.051/0.093，ActionMesh为0.053/0.081，保留逐帧形状与固定变换序列一致性的取舍；TexVerse为0.045/0.097，ActionMesh0.056/0.111。第二stage组件消融full/去首帧/去4D rotary/去所提attention的CD-3D为0.0464/0.0488/0.0478/0.0467。独立attention-pattern表的full-attention/本法CD-4D为0.1009/0.0970，归一wall time2.3/1.0；spatial attention用时0.4而CD-4D0.1011。

**适用条件:** 适合评估mesh序列的拓扑变化、开放/内部表面及材质动态。与固定mesh变形方法比较时，同时说明首帧资产来源、逐帧mesh连接、顶点对应关系及texture生成合同。输出可能有孔洞、透明材质色移及高频细节时间抖动，应分别测闭合性、材质端点与时间对应。作者主页确认NeurIPS2026录用，科学字段按2026-05-25 arxiv v1的HTML正文；正式论文集月/日和正式正文等价关系单独核验。


## Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation

Tianhang Cheng; Shenlong Wang

arxiv2612.01125v1 HTML，2026-12-01；作者按HTML正文署名列出。

[Paper](https://arxiv.org/abs/2612.01125) · [HTML](https://arxiv.org/html/2612.01125v1) · [Code](https://github.com/Tianhang-Cheng/Anchor4D/blob/e1667e249da7a30fae88633e8bf9bf4b2d92da87/pipeline.py)

**方法:** Anchor4D把mesh边长最短路距离加入attention logits，以component-aware FPS选surface anchors；同一连通分量使用可学习bandwidth的负测地距离，跨分量使用欧氏距离加可学习penalty。Motion VAE的encoder/decoder共同接收参考mesh，512个anchor×32channels编码运动，decoder混合anchor局部仿射运动生成逐顶点轨迹。Video-conditioned flow transformer读取冻结Wan2.2特征、camera投影与AllTracker相关反馈，4步Euler采样；第一步用video，后续步用当前轨迹投影的tracker反馈。输出保持输入mesh拓扑及顶点对应关系。

**实验协议:** VAE用preceding reference加16个target frames训练，8层encoder、8层decoder且后4层带geodesic bias；140K steps、4张GPU、AdamW wd0.01，lr5e-5后2e-5。Generator用16帧window（reference+15 targets），512tokens、24层、142M参数，106K steps/batch512/lr1e-4，末4K tracker stage/batch128；4步Euler、每clip一个sample。长序列把末次预测mesh作为下一window参考并重算anchors。计时用1张RTX PRO 6000 Blackwell96GB，含mesh预处理、全部window和video特征，排除model loading；上游video completion/首帧重建预算另列。

**数据与划分单位:** VAE训练204,228 clips，generator训练1,166,478个16-frame windows，分别统计。按asset ID hash划分，并排除评测资产及跨来源copies、Articraft同family、DeformingThings4D同character、Anchor4D-Syn同family或共享object；这是作者声明的去重协议，独立审计另计。Reconstruction用464clips；video-to-4D用500clips，论文列8个来源；92clips用于昂贵优化方法子集比较。4DCodeBench与ARCTIC为训练外来源。默认输入GT预处理frame-0 mesh，64帧clip、ARCTIC48帧；ARCTIC还提供VACE补全视频、GT amodal mask和分件template。

**指标:** VAE报告EPE、Last、EPE-Max、Normal、Edge、CD-L1与novel-view IoU；generation另有EPE-2D和Accel。位置类误差按GT frame-0 bbox最长边的10^-2计，Normal为度，EPE-2D为pixel、IoU为百分比，clip等权聚合。固定frame-0 mesh协议、每16帧重新提供GT的oracle协议、image-to-3D初始mesh协议分别分组。Gaussian方法缺少顶点对应，相关EPE端点留空。作者当前发布仓库的结果、reproduced checkpoint和论文HTML表按版本归属保留。

**结果与消融:** 论文HTML主表500clips的EPE/CD/IoU/time为5.00/2.19/76.4/4.4秒，fine-tuned R-DMesh为8.39/3.92/70.0/9.1秒。VAE平均EPE0.405对0.452、CD-L1 0.285对0.342；Last0.659对0.594，Deform类别EPE0.519对AAM0.472，保留端点取舍。Geodesic/Euclidean/no-bias的VAE EPE为0.405/0.803/0.860、generation EPE5.00/5.61/5.59。Component-aware sampling使464clips中缺anchor覆盖的clip数174→16，VAE EPE0.439→0.405。去tracker使EPE5.00→5.45、EPE-2D9.3→10.7，但Edge4.58→4.30。公开仓库released主行EPE/CD/IoU为5.01/2.20/76.3，VAE Last/CD为0.661/0.286，与论文行分开。

**适用条件:** 适合固定拓扑mesh的运动生成、局部串扰、对应关系和模型压缩比较。表面上相邻、空间上接近以及跨component的点对分别测CTE；同时报告平均与最坏顶点误差、edge变化和长序列漂移。固定拓扑使已有资产的连接与UV可沿轨迹保留；新生/分裂拓扑作为另一任务评估。首帧重建粘连、video completion和相机误差会传入下游。当前仓库的复训配置flow110K+corr5K与论文106K/末4K分别记录；作者复训结果与本整理的静态阅读分开。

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
