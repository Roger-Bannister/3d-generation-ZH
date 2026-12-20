# 可编辑控制与完整评测人群

## 基元状态、拟合与有效性

[DoSs](https://proceedings.mlr.press/v306/liu26eo.html)暴露可解释基元参数。128×15个float32为7680B/7.5KiB，不含临时张量和网络权重。解码更多点改变采样分辨率，不扩展基元表达族。前置拟合、去噪、重叠过滤和采样分别计时；0.6秒对应去噪。

## CAD完整分母

[IterCAD](https://aclanthology.org/2026.emnlp-main.1466/)同时评价执行与几何。Mean/MedianCD只含有效样本，CD-TR以全部记录为分母。AUC-TR在x=-log10τ∈[1,5]的401个阈值上梯形积分，再除4。缺失、非有限和负final_cd保留为失败。表格CD的10^3显示倍率与曲线使用的原始CD分开。

## 分母算例

设两个评测任务中一例有效且CD=0.001，另一例失败。容差至少0.001时完整人群召回为0.5，更严格时为0。按401点梯形积分，AUC-TR为0.250625；删除失败后为0.50125。这是构造算例，不是论文结果复算，说明选择性有效样本如何改变统计量。

## 细节与体积占据

[HIVE-3D](https://proceedings.mlr.press/v306/zang26c.html)细化局部组件再配准回粗场景。对TRELLIS，CD从0.0038到0.0035、F-score从81.29到84.34，IoU从0.8603到0.7449、耗时从6.3到36.5秒。将体积占据、碰撞支撑、部件位置与渲染细节分别验证。深度1到3时PSNR提高，LPIPS仍从0.38到0.41。

## 控制与任务语义

DoSs参数约束的效力依赖投影与解码有效；IterCAD可执行和低CD之外还需机械意图和代码维护性；HIVE-3D组件细化需要尺度与位姿对齐。按实际用途分别评价控制成功率、几何误差、无效输出和整链预算。

## 首挂、会期与出版日期

DoSs和HIVE-3D的归档PMLR页面在BibTeX列2026-07-06至07-11会期，在citation元数据列2026-09-29出版。两个字段同时保留。IterCAD论文集月份为2026-10，PDF的10-24至10-29为会议区间；这些日期均不填补未知首挂日。

## 语义布局与下游资产的分层验证

[PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)

地面5类高度/占据图与11类cuboid/ellipsoid分支形成联合LVAE。物体以3维中心和6维Cholesky extent参数编码，加类别/存在标志经Transformer，再按中心scatter-mean到2D grid；地面CNN latent与其拼接，DETR查询和Hungarian匹配重建对象。冻结LVAE训练DiT，植被密度条件经adaLN-Zero注入；RePaint可固定地面通道/空间区域，50%重叠滑窗外扩。照片级视图另用语义图条件ControlNet。

DiT-B P/R.712/.491、FID73.952/.58s，对XCube2级.482/.230、94.822/3.50s。DiT-L FID71.028/1.78s，XL71.735/2.11s，XL recall.616高于L.545，FID方向相反。原生2.52MB含2.50地面/.02原语；体素mIoU70.27低于XCube79.47和SemCity-1M93.81。分latent使AP62.12对53.78、MSE.0075对.0355；独立训练地面MSE.0059更低，而joint对象AP62.12高于60.28。

适合粗粒度3D语义布局与原语参数编辑，照片级外观另计生成器。正文编码写h=H/2^d，设置又称downsampling factor d=8；H=256下两种尺度解释对应1或32，精确latent grid/压缩预算需固定实现约定，保留这个局部记号限制。训练参照、条件配平和单一语义BEV评价不直接给未见城市泛化、道路连通或驾驶安全结论；原语参数可改与完整物理场景可用有不同端点。

[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)

类别文本先由LLM扩写几何、SD3.5-medium生成图并人工过滤；DepthFM估深度，SD3.5深度ControlNet用同父模板扩10种纹理，Hunyuan3D-v2.0转mesh。BlenderProc实现完整合成与真实背景/阴影混合渲染，导出RGBD、mask、NOCS与6D标注。SAPIEN以V-HACD碰撞分解、类别尺度/密度和pile/packed布局生成抓取监督；资产生成、渲染域和策略训练分别计作用。

深度条件NOCS朝向97%对文本57%，Omni153类96%。约100K图mixed+shadow Avg34.75对全合成33.10、无shadow30.83；完整训练+refinement58.49属于另一协议。native仿真grasp.8679/IoU.475对CenterGrasp.7896/.314；random训练/测试grasp.8784，而native训→random测.8264略低于CenterGrasp.8271。实机laptop三模型抓取均0，即使两个定制模型检测100%；bottle NOCS抓取46%低于baseline50%，保留类别取舍。

适合类条件对齐资产和任务数据生成；预训练模型、人工筛图与真实背景均属于输入条件。1000输出共享100深度父模板，数量不等独立形状样本。本文全数据、100K消融、仿真纹理交叉和实机百分比不混用；87.8%属于仿真。朝向标准、父模板划分和真实grasp分母约定限制泛化比较。


## 条件、容量和完整预算的匹配比较

[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)

两路DiT共享UniLat3D的16³ latent，每层通过零初始化线性桥交换特征，逐步平均两路velocity。图像条件提供局部外观，文本补充不可见区域的语义；独立0.5条件drop形成各25%的无条件、文本、图像、图文训练状态。先各自预训练，再联合微调全部参数。简单融合也依赖同一latent与采样时间约定，双路信息与网络容量需单独控制。

Toys4K的3DGS图文FD为61.59，对无bridge的SimFusion66.78；仅joint fine-tuning为66.04。自适应权重60.90略优默认平均61.59，attention融合62.00，比较需给出额外参数和波动。单图3DGS FD84.62，对UniLat3D85.30；mesh图文80.77，对单图UniLat3D109.68。UniLat1K图文3DGS为130.08，对SimFusion136.97。低信息视角诊断Table1的SimFusion82.40与Table2三视角汇总66.78分列；正文145.06与Table1文本154.88不一致，采用表中实际列值。

适合低信息参考图像辅以语义描述的原生3D生成。固定同图文输入的消融有助分离桥接与额外信息，两路预训练和推断成本另计。清楚图像与文本冲突时，展示样例倾向图像；这项行为和稳定强制文本控制需不同端点。参考视角汇总细节、训练资产族隔离、实际调用模型版本与预算需要随比较公开，mesh与3DGS输出不跨表示混排。

[O-Voxel / SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)

Flexible Dual Grid用mesh—格边交点和Hermite法线激活dual四边面，以平面/边界/正则QEF定位顶点并按权重切三角。每active voxel存顶点、3方向相交flag与split weight；6通道材质为RGB、metallic、roughness、alpha。稀疏残差空间—通道捷径、ConvNeXt式block和early-pruning组成SC-VAE，以16倍空间下采样编码。先监督位置/连接/材质/占据，再加mask/depth/normal/PBR渲染；独立shape/material VAE与结构→几何→材质三段flow分别计成本。

Toys4K1024重建MD0.0042/F1 0.971，decoder 0.301秒；512 Sketchfab全表面F1 0.613低于SparseFlex1024的0.684，分辨率分列。生成CLIP 0.894对TRELLIS 0.876、ULIP2 0.477对Hunyuan 0.474，偏好66.5%。256³消融中16倍/503 token的MD1.032，去残差1.747；32倍/118 token为1.405，去残差7.394。材质重建PSNR/LPIPS为38.89/0.033，shaded为38.69/0.026，缺匹配外部材质baseline。固定commit的1536 cascade可在49152 token预算触发后以128步长降低分辨率，比较时记录实际输出。 最低1024档会停止降级，即使token数仍超目标，实际token也需随输出保存。 最低1024档会停止降级，即使token数仍超目标，实际token也需随输出保存。

适合原生mesh及PBR属性的紧凑建模与图像条件生成。边相交与有限格分辨率控制可表达细节，开放/非流形支持不自动保证任意亚体素薄层保真。early-pruning误差可丢弃后续结构；训练渲染切面提供内部监督，推断仍需独立内部/外部测试。三个生成模型、递归上采样和预算退分辨率决定完整成本；合成条件及总体偏好不替代资产族隔离或透明材质的物理测量。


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


## 3DEditFormer / 3DEditVerse

[Towards Scalable and Consistent 3D Editing](https://proceedings.mlr.press/v306/xia26h.html)

冻结TRELLIS，在各层加入两个source cross-attention分支：t≈0的空图像条件提取结构特征，t≈1的目标图像条件提取语义转移特征，由时间MLP门控融合后生成编辑资产。

正式Table2的Full为1500测试对，w/o Char-Anim为满足mask输入的另一子集。每mesh采样100000点、渲染10固定视图，F1阈值0.01。作者指标函数用两向欧氏最近距离的均值×1000给CD，F1以百分数表示，NC平均绝对法线点积；比较时固定导出坐标与归一化。

Full的CD/NC/F1为13.84/0.830/64.30，PSNR24.40、SSIM0.918、LPIPS0.068、DINO-I0.963。w/o Char-Anim中本方法为7.04/0.904/86.05，VoxHammer为9.84/0.885/77.22；SSIM为0.938对0.942。累计加入结构、语义及门控使CD16.230→14.586→14.084→13.843。

适合由目标图像指定局部编辑的原生3D流程。比较时固定Full或mask可用子集，并将编辑达成、保留表面、细节损失与高分辨率导出分开；70视图定位是训练数据管线成本，新增分支训练与推理预处理另计。作者Code含表面指标实现。

## Hunyuan3D-Buffalo 1.0

[Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing](https://arxiv.org/abs/2608.02711)

Hunyuan3D-VLM把几何XYZ/normal与RGB语义经VecSet、Q-Former压成512个3D token；MLP connector把VLM hidden states送入由Hunyuan3D-2.1初始化的DiT。文本生成采用flow matching；编辑及语义part提取再把源对象表示与noisy latent拼接到self-attention。三维理解、原生几何生成和source-conditioned编辑共享接口，最终继续预训练分成三个任务分支。

UniPart-Bench按box IoU与SBERT/SimCSE/BLEU-1/ROUGE-L/METEOR分别评估。文本生成用同100条prompt、四模型匿名随机并排选择，允许tie；三数据规模消融用三选一。Edit3D-Bench按Add/Remove的CD/F1报告，CD归一化、F1阈值和完整测试样本数需随官方协议核对；训练/评测资产泄漏控制和各基线预算匹配需另核。

四选一文本对齐/几何/总体偏好为55.2%/57.1%/56.6%，随机选择基准25%；三选一的300万/1500万/5000万数据规模总体偏好为8.4%/28.6%/57.5%，随机基准33.3%。CLIP→3D-VLM条件的平均CD为0.0158→0.0091、F1为0.6336→0.6515，但Add F1为0.5657→0.5610。1000条chicken文本生成增量改善编辑的例子是定性Fig.10，part生成亦为定性展示。

适合比较理解特征、源对象条件和生成数据规模对几何编辑的贡献。固定源资产、编辑区域、caption层级和总训练预算，分别测试Add/Remove、box外与box内保留区、编辑边界和纹理。共享omni训练与最终任务分支分别记录checkpoint；Nano3D-v2数据生产中的box外硬替换、texture inpainting和最终模型的端到端几何编辑各有输出契约。参与者人数/投票总数、精确split与预算在所读范围留空，后续可按同一协议补齐。

## 3D-Fixer

[3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image](https://arxiv.org/abs/2604.04406)

以单图几何估计和instance mask提取场景坐标中的fragmented point clouds，分别在原位置补全对象。TRELLIS的生成先验接dual-branch conditioning：trainable场景分支融合部分几何、depth-ratio embedding及MoGe全局特征；GAFP把图像特征投到voxel以约束外观。Coarse阶段以可见AABB最大边4倍的立方体估计完整边界，Fine阶段在预测边界内生成细几何，第三个texturer补纹理。ORFA用同noise level/同noised latent的clean-view frozen teacher，对occluded-input student各层特征施加similarity alignment。

分Scene和Object两组CD/FS，bbox IoU单列，FS阈值0.1。当前作者MIDI evaluator先在原坐标算bbox IoU，再对pred/GT各自逐轴min-max归一到[-0.95,0.95]计算object CD/FS；CD是两个方向最近距离平方均值之和。scene指标在原scene坐标聚合；shape归一协议和layout误差各有端点。代码每object采20480点；缺输出/小mask/失败文件会影响实际分母，object池化与scene均值分开报告。计时脚本只收5–100秒区间，完整耗时和失败率另列。

所读v2的MIDI CD-S/FS-S/CD-O/FS-O/bbox IoU为0.042/78.67/0.060/67.46/0.492，MIDI基线0.080/50.19/0.103/53.58/0.518，保留几何质量与bbox IoU取舍；本模型30秒为RTX5090网络计时。实际CVF版对应0.069/78.67/0.032/94.39/0.492，作者十一月公告说明object归一更正，scene CD也逐版本保留差异。100-scene testset上本模型CD-S0.159/FS-S68.82、CD-O0.197/FS-O57.85/IoU0.519，MIDI CD-O0.179更低。12层、无AL消融中C2F使scene CD0.276→0.266，但object CD0.271→0.329、FS52.28→50.28；AL在C2F上改善object CD到0.283，分端点解释。

适合研究可见几何锚定、遮挡边界补全与shape/layout解耦。原位置补全依赖上游depth、mask及scale；可见边界的4倍loose box是生成范围设置，需记录隐藏结构超界与裁剪误差。新testset数值比较只取每scene可见比例最高的5 instances，定性图则用全部instance masks，两种总体分别评价。原坐标bbox IoU与独立逐轴归一object CD/FS分别回答布局和局部形状问题，aspect ratio、位置、绝对尺度及碰撞/支撑另测。CVF接受版与Nov26作者修订版按各自数值比较。

## Omni-3DEdit

[Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass](https://arxiv.org/abs/2603.17841)

面向source multi-view images与编辑instruction，先用VGGT估相对camera poses、Qwen-Image编辑一个reference view，再由SEVA改造的OmniNet生成edited views。source、reference、noisy target latents沿sequence拼接，角色indicator分别-1/1/0，camera转Plücker embedding。geometry LoRA编码source几何上下文，guidance LoRA编码reference的编辑信号，在shared multi-view attention交换信息；只对target latents计算重建目标。AnySplat可把edited views转成3DGS，multi-view生成与下游3D重建分别评价。

Removal的PSNR/LPIPS在object mask内计算，模型输入条件、评测mask及center crop分开；addition评reference-conditioned novel-view synthesis。CLIP text-image/directional与Gemini评分用于复杂编辑，Gemini1–5分综合instruction、view consistency、visual quality。质量筛选与Gemini评测存在共享模型家族，独立几何/人工端点另设；外观editing所读正文只给定性展示。视图质量、未编辑区域变化、重建3DGS几何和布局/碰撞各自测量。

Removal平均PSNR17.722/LPIPS0.395，对Aurafusion360的17.661/0.388，PSNR略高而LPIPS保留取舍。Addition PSNR20.67/LPIPS0.278/CLIP-T0.277，对MVInpainter19.20/0.344/0.271。复杂任务CLIP-T/I0.286、CLIP-Dir0.170、Gemini4.0、约2分钟，Nano-banana为0.281/0.165/3.8；此结果与对手多轮3D优化预算分开。消融SSIM/PSNR/LPIPS：full0.925/17.72/0.395，去indicator0.917/15.20/0.545，去pose0.903/14.54/0.565；role与camera信息对同任务的贡献分别比较。

适合研究跨视图编辑角色解耦、reference信号传播与3D编辑pipeline。核心网络输出edited images，AnySplat承担显式3D资产重建；几何保持、topology变化与物理可行性需在重建后逐项验证。训练addition由removal反转，测试reference已呈现目标对象时，NVS得分与从文本自由创造新物体分组。公开当前实现区分add/remove/appearance checkpoint，统一checkpoint性能与单任务版分开；相机估计误差、ref editor质量、crop和真实部署预算共同报告。

## TouchDream

[TouchDream: 3D Object Completion through Imagined Touch](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)

TouchDream从局部点云出发，先用SymmCompletion的预训练LSTNet生成粗完整形状；沿该形状周围的球面采样50个候选方向，以射线与凸包交点形成有效触摸位姿。训练时把GT网格渲染的触觉图像编码为一维latent，解码为含25个顶点、固定三角连接的局部chart，并学习旋转/平移对齐。推理时条件扩散以粗点云和位姿预测clean触觉latent，将生成chart合并并采样256个触点，再用点云特征、cross/self-attention与point-shuffle上采样细化几何。想象触摸提供形状先验，GT触觉图像用于训练监督。

PCN报告L1 Chamfer Distance×10³及F1@1%；ShapeNet报告L2 Chamfer Distance×10³，距离定义分别保留。KITTI同时报告FD和MMD，FD衡量输入忠实度，MMD补充完成形状端点。GT skeleton、GT touch作为额外几何信息条件列出；generated touch使用粗形状先验，三者按监督和推理信息分别比较。位姿扰动消融同时给出旋转/平移幅度、是否做增广与CD，防止把鲁棒性收益扩展到所有干净输入。

PCN平均CD/F1为6.05/0.87，SymmCompletion为6.28/0.85、PointSea为6.35/0.86；boat的5.53与SymmCompletion5.49、car的7.16与PCDreamer6.89保留类别取舍。ShapeNet55/34seen/21unseen CD为0.65/0.59/0.66，对应SymmCompletion0.69/0.60/0.97。KITTI FD/MMD为1.43/0.71，SymmCompletion2.54/1.72，PoinTr为0.0/8.21，体现输入忠实度与补全质量的端点差异。Table4 generated touch/GT skeleton/GT touch的PCN CD为6.05/6.04/5.93；Table5 symmetry/touch/combined为6.28/6.05/6.02。最大旋转/平移扰动0.02/0.01时，训练增广使CD6.183→6.087；干净条件为6.053→6.060。

适合比较局部表面生成先验、全局对称先验及二者组合。粗补全决定候选触摸位置和条件分布，应联合评估初始错误、局部凹陷、有效触摸数、表面精度和成本。GT skeleton/GT touch的参考条件与generated touch分别呈现。PCN 6.7小时/1200形状可换算约20.1秒/形状的聚合均摊量，单次forward延迟另测；正文评测设备写法与训练段的RTX4090写法分别留存。正式CVF正文10页，页码8901–8910；目录日期以2026会议年呈现，首次稿件与正式出版月/日字段留空。

## ShapeGen4D

[ShapeGen4D: Towards High Quality 4D Shape Generation from Videos](https://arxiv.org/abs/2510.06208)

ShapeGen4D以Step1X-3D/3DShape2VecSet的3D latent VAE与预训练3D DiT为基础。首帧FPS query沿原始动画网格变形追踪到后续帧，使每个latent对应连续物理表面区域；表面点及normal用于编码，TSDF解码后逐帧marching cubes提取mesh。冻结原有单帧DiT块，在全部shape/image hidden states间加入零初始化spatiotemporal attention与帧索引1D RoPE，只训练新增层。训练和推理在各帧共享同一高斯扩散噪声，并调整denoising时间分配。纹理输出另经全局姿态配准、逐帧网格配准与首帧纹理传播。

几何表报告CD、IoU及F-score。首帧通过azimuth/scale/translation搜索、truncated CD和ICP求全局similarity，再应用到各帧，并允许额外逐帧平移；这些是GT配准后的几何端点，原始pose误差另测。IoU使用128³ occupancy grid；高斯方法转surface points后报告CD/F，IoU留空。渲染表报告LPIPS、CLIP、FVD和DreamSim，输入视角与目标视角的对齐条件影响比较。16帧主表和8帧消融分别解读。

16帧几何CD/IoU/F为0.1220/0.3276/0.2934，独立Step1X为0.1356/0.3033/0.2617，共享噪声Step1X为0.1368/0.3149/0.2817，V2M4为0.1233/0.3023/0.2814；L4GM的CD/F为0.1576/0.1932。20视频渲染LPIPS/CLIP/FVD/DreamSim为0.1359/0.9009/796/0.0966，L4GM为0.0988/0.9397/302/0.0487，保留几何与渲染表现的取舍。8帧full为0.1096/0.3346/0.3190，去aligned queries为0.1348/0.3230/0.3002，去shared noise为0.1186/0.3137/0.2962，1D temporal attention为0.2118/0.1503/0.1462，去image states为0.1196/0.3332/0.3084，去time shift为0.1374/0.3087/0.2861。

适合视频条件4D mesh、表面对应关系和时间attention设计比较。将运动幅度、全局旋转、遮挡、拓扑变化和局部jitter分层评估；几何序列生成与为纹理传播构建的配准拓扑分别验收。固定基础模型与训练数据后，跨帧对齐query、共享噪声及全token attention的消融更能识别贡献。所读版本为2025-10-07 arxiv v1，作者项目确认ICLR2026身份；正式会议年和首次预印本年月分开呈现，正文科学数值保留作者版本归属。

## Helix4D

[Helix4D: Complex 4D Mesh Generation](https://arxiv.org/abs/2605.26109)

Helix4D把Trellis2的O-Voxel、Sparse Compression VAE及稀疏结构/几何/材质三阶段flow模型扩展为视频条件mesh序列。O-Voxel保存局部几何、连接及材质，支持开放表面、薄结构与内部表面。每帧token通过局部时间window和全局首帧anchor交换信息；训练用GT首帧latent、仅对后续帧算flow loss，采样用冻结Trellis2生成clean首帧条件。4D RoPE把空间低频bands分配给时间，保持attention维度与参数量，空间保留比例0.75、时间0.25；该设计与在空间RoPE上叠加时间相位分别比较。

Helix4DBench报告CLIP、normal-render CLIP-N、ULIP-2、Uni3D、DreamSim、FVD和两两人类偏好；这些衡量图像/语义匹配及视频分布，几何误差另在有GT总体评估。ULIP-2/Uni3D按mesh采10K点；render相机azimuth为0/90/180/270度。CD-3D逐帧ICP后计算，CD-4D将首帧ICP变换固定应用到后续帧。Mesh4D比较从16帧统一抽6帧；缺少texture的基线按相应端点分组。

Helix4DBench CLIP/CLIP-N/ULIP-2/Uni3D/DreamSim/FVD为0.8723/0.7569/0.4600/0.4063/0.2593/950；对ShapeGen4D两两偏好胜率67.9%。ActionBench CD-3D/CD-4D为0.051/0.093，ActionMesh为0.053/0.081，保留逐帧形状与固定变换序列一致性的取舍；TexVerse为0.045/0.097，ActionMesh0.056/0.111。第二stage组件消融full/去首帧/去4D rotary/去所提attention的CD-3D为0.0464/0.0488/0.0478/0.0467。独立attention-pattern表的full-attention/本法CD-4D为0.1009/0.0970，归一wall time2.3/1.0；spatial attention用时0.4而CD-4D0.1011。

适合评估mesh序列的拓扑变化、开放/内部表面及材质动态。与固定mesh变形方法比较时，同时说明首帧资产来源、逐帧mesh连接、顶点对应关系及texture生成合同。输出可能有孔洞、透明材质色移及高频细节时间抖动，应分别测闭合性、材质端点与时间对应。作者主页确认NeurIPS2026录用，科学字段按2026-05-25 arxiv v1的HTML正文；正式论文集月/日和正式正文等价关系单独核验。

## Anchor4D

[Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation](https://arxiv.org/abs/2612.01125)

Anchor4D把mesh边长最短路距离加入attention logits，以component-aware FPS选surface anchors；同一连通分量使用可学习bandwidth的负测地距离，跨分量使用欧氏距离加可学习penalty。Motion VAE的encoder/decoder共同接收参考mesh，512个anchor×32channels编码运动，decoder混合anchor局部仿射运动生成逐顶点轨迹。Video-conditioned flow transformer读取冻结Wan2.2特征、camera投影与AllTracker相关反馈，4步Euler采样；第一步用video，后续步用当前轨迹投影的tracker反馈。输出保持输入mesh拓扑及顶点对应关系。

VAE报告EPE、Last、EPE-Max、Normal、Edge、CD-L1与novel-view IoU；generation另有EPE-2D和Accel。位置类误差按GT frame-0 bbox最长边的10^-2计，Normal为度，EPE-2D为pixel、IoU为百分比，clip等权聚合。固定frame-0 mesh协议、每16帧重新提供GT的oracle协议、image-to-3D初始mesh协议分别分组。Gaussian方法缺少顶点对应，相关EPE端点留空。作者当前发布仓库的结果、reproduced checkpoint和论文HTML表按版本归属保留。

论文HTML主表500clips的EPE/CD/IoU/time为5.00/2.19/76.4/4.4秒，fine-tuned R-DMesh为8.39/3.92/70.0/9.1秒。VAE平均EPE0.405对0.452、CD-L1 0.285对0.342；Last0.659对0.594，Deform类别EPE0.519对AAM0.472，保留端点取舍。Geodesic/Euclidean/no-bias的VAE EPE为0.405/0.803/0.860、generation EPE5.00/5.61/5.59。Component-aware sampling使464clips中缺anchor覆盖的clip数174→16，VAE EPE0.439→0.405。去tracker使EPE5.00→5.45、EPE-2D9.3→10.7，但Edge4.58→4.30。公开仓库released主行EPE/CD/IoU为5.01/2.20/76.3，VAE Last/CD为0.661/0.286，与论文行分开。

适合固定拓扑mesh的运动生成、局部串扰、对应关系和模型压缩比较。表面上相邻、空间上接近以及跨component的点对分别测CTE；同时报告平均与最坏顶点误差、edge变化和长序列漂移。固定拓扑使已有资产的连接与UV可沿轨迹保留；新生/分裂拓扑作为另一任务评估。首帧重建粘连、video completion和相机误差会传入下游。当前仓库的复训配置flow110K+corr5K与论文106K/末4K分别记录；作者复训结果与本整理的静态阅读分开。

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
