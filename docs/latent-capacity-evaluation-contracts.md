# Latent容量、拓扑监督与评测总体

## Contents

- [容量的空间接口](#容量的空间接口)
- [监督具体约束什么](#监督具体约束什么)
- [数据与评测条件](#数据与评测条件)
- [效率单位逐项解读](#效率单位逐项解读)
- [可执行的受控比较](#可执行的受控比较)
- [发展脉络与资源入口](#发展脉络与资源入口)

## 容量的空间接口

[Split-and-scale](https://neurips.cc/virtual/2026/poster/153852)在归一化子区域复用连续坐标tokenizer。每个有效块平移缩放回训练坐标范围，固定query预算就能表达更细局部结构。全场损失仍需所有有效块前向，仅部分块存激活反传。生成时先预测占据支撑，再由conditional flow每轮填八块，并读已生成上下文。局部表示容量和后续全局修正各有端点：后生块不能修先前几何，重复细节与不对称应单独测。

[SILSA](https://neurips.cc/virtual/2026/poster/149726)给token截面空间含义，三轴各128个重叠窗口组成384token，再经三维网格解码。共享VAL在flow Transformer内部跨轴交换证据。其记忆每次velocity evaluation重新初始化，在该次计算的Transformer块之间保持；与跨采样步缓存比较时，要保留这个时间范围。

[BLIP-3D](https://arxiv.org/abs/2612.04855v1)将文本、单图、多图接入共享条件接口。DINOv3密集token提供局部视觉信息，Qwen3-VL同时服务文本；同图两类token共享view code。主模型仍按结构、几何、材质顺序生成。共同输入接口可配合cascade，也可配合另行分析的joint变体。

## 监督具体约束什么

SILSA持久同调项将预测slice feature匹配至GT或对角线，正文明确该项非对称，未匹配GT没有直接持久图惩罚。render约束缺失几何，相邻Betti转变项约束沿深度的连通分量/洞变化。比较时保留三种作用；平均Betti误差、精确拓扑、漏feature召回和细支撑连通性分别作为对象级端点。

消融体现具体取舍：去拓扑损失Betti4.43，完整1.58；VAL对direct-attention的CD0.74→0.72，同时IoU89.13→89.11。每轴slice256→1024时Betti1.53→1.77，token增加未带来该指标单调改善。距离、体积与拓扑列一起解释。

BLIP-3D几何使用生成形状，材质让所有方法在同一reference geometry上工作；材质199例、几何200例。CD0.0248对TRELLIS2的0.0284、材质LPIPS0.165对0.191各自描述这些总体。joint的几何F0.663对cascade0.654，而材质LPIPS0.170对0.165；架构取舍按指标保留。

## 数据与评测条件

| 协议 | 单位与划分 | 泄漏/条件控制 | 端点与访问 |
| --- | --- | --- | --- |
| Split-and-scale |80/10/10对象划分；美学筛选200重建/2000生成对象 | 作者明确测试集属于TRELLIS/TRELLIS2训练集；input/horizon/random相机分开 | LPIPS、mesh/flow CD、分相机FID/KID；源资产许可另列 |
| SILSA | Trellis500K训练、200 Toys4K资产和50真实图 | 作者声明无训练重合；精确成员和逐指标总体对应主文未列 | 几何/Betti需GT shape，真实图示例与有GT测试分开 |
| BLIP-3D |200测试对象/169作者、独立val200、199材质例 | 移除hash/精确几何及latentcos>=0.95近邻；四view含被测对侧 | reference几何/材质、文本和视图端点，逐资产与派生数据许可另列 |

BLIP-3D Table2真实1433828、合成481995，共1915823资产；其中1516829有PBR。新增Real646328与完整真实池不同。来源过滤、render-material修正、去除评测资产都属于训练记录。源集合、处理后子集、PBR子集、caption和渲染view分别计量。链接论文/作者代码提供规格与发现入口；数据访问和每个资产的许可仍需逐项核对。

BLIP-3D四view包含被测对侧，相似0.804→0.858；排对侧三view为0.842，后者直接考察未见侧条件。颜色绑定40交换对/80prompt由blind VLM judge评，人评则5人/50例；人数、对象数与prompt数各自保留。

## 效率单位逐项解读

Split-and-scale的73.51GB/1.32秒是一次训练forward+backward，对大LiTo145.58GB/3.54秒。32768推断token重建LPIPS0.091，大版0.084，体现该配置的显存/质量取舍。更多细分还增加Gaussian输出和渲染成本。

SILSA Table3为batch4/单A100的VAE显存17.4GB，0.34秒标注端到端每shape。新计时比较应列采样步、提面、预处理、同步边界，同时保留原表标签。短latent后仍有16³→256³网格解码。

BLIP-3D主cascade各stream300K步/batch256；固定commit选定joint配置是32K步、从106000-step checkpoint初始化，描述特定变体。复核主结果前先对应checkpoint和配置沿革。

## 可执行的受控比较

1. 固定来源对象ID、留出来源家族、条件图像、坐标和相机分布，逐baseline标明训练暴露。
2. 重建容量与图像条件生成分测；逐对象保存拓扑/漏feature失败，并列表面与外观指标。
3. 匹配显存或总时间后扫描局部块容量、slice数/重叠、生成轮数，记录解码输出规模及支撑/提面成本。
4. 条件信息保持一致：含对侧/排对侧、GT几何/生成几何、纯文本/图像辅助分别测。
5. 不确定性按对象或交换对聚合；200对象、199材质例、169作者、80prompt、5评者保持各自单位。

## 发展脉络与资源入口

归一化局部tokenization扩展表示容量，slice监督添加显式结构信号，共享条件与清晰评测揭示语义、几何和材质如何相互影响。这三条轴可在相同对象总体和完整解码预算下组合比较。具体版本见所链论文，[BLIP-3D作者仓库](https://github.com/SalesforceAIResearch/BLIP-3D)用于对应模型/配置沿革；选定源码采用CC BY-NC4.0，依赖与资产分别保留条件。

## token通道、几何支撑与测量单位

- [LATTICE](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html)的8192×64为524288 latent标量，[SILSA](https://neurips.cc/virtual/2026/poster/149726)的384×512为196608；前者带粗结构支撑，后者用多轴slice和体积decoder。[LoG3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html)按激活UBlocks改变序列长度。比较表示效率时同时固定输入证据、latent通道、表面提取分辨率与采样步；报告token数、latent标量、峰值内存、拓扑/几何误差及完整输出时间，避免用序列缩短直接替代全链预算。

### SILSA：设置与条件

Trellis500K训练；200随机Toys4K资产和50真实图像，作者声明与训练无重合，具体成员/检查方式主文未列。VAE训练显存以batch4/单A100测，Table3推断标为端到端每shape秒，完整计时边界/采样设置需随实现核对。所读v2为2026-11-25；NeurIPS poster2026-12-12，正式论文集日期未知。 同一已归档v2正文附录B补充：每mesh200K oriented points，latent C=512；VAE以AdamW1e-4、batch16、8 A100训5 epochs，损失权重depth1.0/normal0.5/mask1.0/KL1e-4/topology0.1。每轴拓扑采128截面、occupancy温度0.02。Flow含24层、hidden1024、16 heads、VAL16³，AdamW2e-4/cosine、batch256、8 A100训300K步；推理50 Euler步后冻结VAE解码。表3 memory的batch4是测量设置，不替换训练batch16。

正文明确PH不直接罚未匹配GT feature；缺失由render及发生转变时的Betti项补约束。切片转变不能唯一确定完整3D拓扑，STE提供近似梯度。VAL记忆只跨当前velocity内的块，非跨整个ODE轨迹持久缓存。固定少token仍需体解码；更多切片或更细anchor在不同指标间取舍。

### SwiftTailor：设置与条件

GCD-MM官方train/val/test；每模型4A100约3天，λreg1/stitch1000/normal0.01、边带宽10/α100。主表直接评GarmentSewer输出，未再物理仿真。Table2全管线与Table4纸样条件构造消融总体分开；主文未列测试数量/计时设备。固定源码README另列500样本benchmark及H100结果，非自动等同论文样本。

0.02秒覆盖构造网络，全链包含纸样与后处理；对同PatternMaker的总时间比约3.35倍，为49.56/14.78计算。构造模块比较的重试均2.98，不能将这项差异归给它。缝连接和可模拟接口与无体碰撞/真实布料响应分开。固定实现可在缝合异常时输出未缝合mesh，评测应记录输出连接状态及失败总体。 固定remeshing.py在sewing异常时仅记录warning并继续输出未缝合mesh；geometry-only边界方向fallback与该异常分支分开。统一返回文件路径不能作为所有seam成功、闭合性或动力学稳定的判据；逐例记录分支、未配对边界与身体碰撞，再统计成功率和运行时间。

### LATTICE / VoxSet：设置与条件

0.6–4.5B系列，主生成对照1.9B；DINOv2-G/1022图像条件，对照常用518，记录条件分辨率差。query消融DiT均200K步：1024token100K+3072token100K。重建归一化[-1,1]、点到面距离、F阈值0.001；Table3固定4096token比较query分辨率。 Query jitter的每轴扰动范围为[-1/(2R),1/(2R)]，R为要支持的最低分辨率；生成输入使用裁剪保长宽比且去class token的DINOv2-G特征。训练6144 tokens后12288/24576的test-time扩展同时增加推理工作量。

粗几何和体素中心是实际条件接口，低成本生成模型训练数值需附带VAE/外部粗生成与图像条件成本。几何VoxSet不涵盖完整材质；更大query预算与固定模型参数分别记录。重建指标与生成相似度、人评分别解读，商业模型比较为示例/偏好且完整人数协议未列。 query数与channel数共同决定latent标量预算；8192×64为524288个标量，仍需结构条件、decoder与表面提取。按相同query支持域比较局部细节和CD/F1，额外图像分辨率也应匹配。

### LoG3D / LoG-VAE：设置与条件

约500K ABO/HSSD/Objaverse-XL过滤资产，8H20/5天/batch1，先1024³再微调2048³。Toys4K细节子集和私有iHome类别OOD，精确测试数/成员未列。主量化为VAE重建，图生3D为§4.4/Fig5定性；baseline存在256³和1024³分辨率差。 AdamW初始学习率5e-5；8 H20/5天的模型训练预算与2048³表面提取时间分列。padding2把8³输入块扩到12³，重叠区域的UDF数值取平均，latent token个数随激活块数而变。

正等值面MC形成有限偏移/厚度，精确原始开放/非流形拓扑另测。2048³提面开销高，完整图生3D时间未列；主重建量化与生成定性分开。私有测试集访问、数量和划分细节有限，分辨率/预算不同随baseline列出；几何不含纹理。


## 连续轨迹、参考对应与布局条件

- [BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)用固定mesh的样条控制轨迹提供连续时间采样，[ActionMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html)先生成独立shape，再预测参考mesh顶点变形。比较动画生成时固定初始mesh、可见部件、文本/视频条件和输出时刻；同时报告逐帧ICP的表面CD、首帧固定ICP的序列CD、跟踪对应距离、碰撞及完整时间。表面误差相近时，对应关系仍可能变化；位移场距离的平滑性与实际接触/边长变化分别测量。

### LaviGen / Dual-Guidance Self-Rollout：设置与条件

约500K ObjXL/ABO/3D-FUTURE/HSSD资产作base20epoch，约15K3D-FRONT/InternScenes scene作teacher20K步、distill5K步；顺序可由语义编码或用户指定。LayoutVLM同benchmark的8–10对象布局，CF/IB/Pos/Rot/PSA均0–100；43评者各10题，共430回答。主文未列完整测试scene数、硬件及ICP计时边界。

累积占据和给定mesh配准分别评，不把布局当全新纹理资产生成。训练额外教师/critic、采样与ICP纳入预算。论文Eq10为近似score更新，训练版本、启用分支和checkpoint对应关系决定实现所代表的配置；误差累积/物理可行性用实测端点评价。 比较双教师消融时同时指定启用的scene/object损失、score参数化、student输出梯度路径和对应checkpoint；末态布局指标与训练梯度检查分开。

### BiMotion：设置与条件

BIMO38944序列/3682790帧，原长5–200，留400设计验证；每步采4096点→512token、k=Tprime16。论文报告VAE/velocity均用8L40七天，未从该句推总计十四天。主生成20个无GT motion静态mesh，16帧固定视图VBench；两video baseline额外用Kling视频。20评者各10例、1–5分；效率单A100。 VAE采用Adam1e-4、weight decay0.01；velocity采用Adam1e-5，前1000 iterations从0线性warm-up。FP16与FlashAttention；CLIP ViT-L/14最长77 tokens，条件dropout0.1。8层cross-attention/8层self-attention与12层DiT分别计。

任意T是同一控制轨迹的采样密度/长度接口，新增语义动作和长程规划需另证。固定拓扑不支持裂解/新增，高频需更多控制。VBench动态程度/人评不是接触或力学真值；打印位移距离项不等实际边长保持。不同baseline额外视频模型成本与核心动画时间分别计。

### ActionMesh / Temporal 3D：设置与条件

ActionBench128 Objaverse动画场景，32场景消融；Consistent4D/DAVIS为定性，DAVIS先分前景。主表所有时间单H100，约2分钟为视频到动画核心；文本入口另接图像/视频模型。训练总样本/GPU/步数主文未列。逐帧ICP、首帧全序列ICP与首帧对应跟踪分别评。

StageII主要提供固定拓扑和运动对应接口，表中保留的表面距离不测这些收益。固定连接不支持拓扑变化；reference缺部件、遮挡仍会失败。文本/图像/video先验与完整耗时分开；长视频分块传递前块末mesh是条件递推，连续性/漂移和新语义长度另测。

### Nestwork：设置与条件

3D-FRONT6813房屋过滤成HG-FRONT3111图、70/15/15划分；AE400epoch、DDPM2000epoch/200步，单A10040GB。HouseDiffusion重训250K步接DiffuScene，在RoomGraph条件比较，均报3seed均值±标准差。每布局8个256²类色view；边界修整/加门窗只用于可视化，不入指标。 AdamW的初始学习率1e-4、weight decay1e-4，ReduceLROnPlateau factor0.5/patience100/min LR1e-6。BERT为冻结的768维文本条件；它与house几何embedding经独立MLP及可学习系数组合。

图节点/连接是输入，拓扑条件与新建节点规划分别评。局部box坐标应配合实际包含率，功能可用性/碰撞/连通自由区各有端点；高walk可伴随家具堆叠。SLN-Box64维与TripletGCN/HetGAT128维消融保留容量差。展示后处理和未经修整的指标各自呈现，文本解析需独立验证。


## 部分观测、完整形状与条件信息量

- [Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html)从部分点云占据支撑开始，后续全局refinement同时作用于已见和未见区域；[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)与[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)则以完整mesh支撑关节蓝图和纹理条件。比较条件生成时固定可见范围、点云误差和完整度，并分列观测区域误差、隐藏区域生成质量、关节/部件对应和材质通道；同时统计结构采样、部件合成和UV烘焙的完整预算。输入几何提供的信息量会直接改变任务难度。

### Points-to-3D：设置与条件

3D-FUTURE/HSSD/ABO训练，每对象24 view、采50000表面点，由渲染深度和容差抽可见点。4A100/20K步/batch8，结构50采样步；Toys4K对象与3D-FRONT场景各分真partial点和单图VGGT估计点两条件。Pix3D只展示真实图定性；主文未列精确train/test对象数、几何F阈值及全链耗时。 使用同一部分点云体素定义VoxHammer的Unedited Region；相同50步预算内，结构inpainting和全局refinement的分配分别比较。4 A100、20K iterations、batch8是结构网络微调预算，SLAT生成与资产decoder另计。

GT partial、估计partial和纯图像接口分别比较，点数不等信息质量；可见区高F仍是阈值统计。压缩/下采样及全局细化都可能移动已观测几何，严格逐点保真需独立误差端点。真实传感器噪声/外点与未观测自由空间约束须实际测试；50结构步与完整SLAT/解码预算分列。

### ArtLLM：设置与条件

主评测沿SINGAPO划分，PartNet-Mobility中7类别77对象从训练留出。输入图先由Hunyuan3D 3.0生成mesh；各方法预测和GT做尺度/偏移、轴向转换，再按部件中心Hungarian匹配。分数先按类别计算、再宏平均；URDFormer仅5类别。固定关节合并，ArtAny检索库去掉GT部件。Table3另以PartNet-Mobility训练30 epochs并报告144个测试对象，成员表与主77对象分开。

上游完整mesh、框覆盖和条件部件生成共同决定结果。逐关节相对其他静态部件的离散搜索覆盖特定运动路径；同时多关节运动、质量/摩擦和接触动力学需各自验收。论文明确未联合预测物理属性。主77对象与消融144对象、给定GT布局辅助训练与端到端推理分别比较；不从19秒推算完整图像到可仿真资产加速比。

### Lafite：设置与条件

约1M带纹理资产来自Objaverse、Objaverse-XL和TexVerse。VAE600K步、16 A100、batch16；albedo flow500K步、32 A100，64³后128³，PBR阶段再微调；AdamW1e-4。VAE约2M表面点、缓存latent约5M点为训练描述；Table3另列20480–4096000点消融。生成测试约800个商业模型mesh，来源为200张prompt图，按3规范视图评测。 比较PBR与默认材质时固定roughness、metallic、光照和view；独立报告RGB/albedo与RM的指标。按200参考图分组约800几何，记录商业几何生成器与appearance参考的关系。

超过10 dB来自已知纹理VAE重建比较；新纹理生成另用分布指标和人评。百万点采样、latent缓存和UV烘焙计入系统成本。完整商用资产训练来源与参考图近邻关系未知，生成几何新颖性不自动排除外观条件泄漏。连续场支持查询和局部编辑，特定文字图案仍受二维语义先验限制；RGB/albedo和PBR通道分别验收。

### Diff4Splat：设置与条件

训练40K步256²静态、40K步512²静态、20K步动态，合计100K步，32 A100约7天；推理30去噪步，之后LDRM前馈重建，无逐scene优化。评测32个不同文本场景各配5条相机轨迹，形成160条件样本；轨迹不是独立scene。主表30秒与AC3D+Mosca45分钟按各自系统边界记录，硬件/精确帧长未知。 所读正文AdamW初始LR1e-5、weight decay1e-4、cosine/BF16；总loss中photo/geo/motion权重1.0/0.5/2.0，photo内部LPIPS权重0.5、motion拟合权重2。前两阶段冻结8层DPT形变head，动态阶段解冻联合训练。

前馈指无需每scene梯度优化；整体仍包含30步视频去噪。度量尺度依赖已知尺度锚点，范围和覆盖需核成员。匹配数、循环PSNR和渲染相机一致性不直接认证真实隐藏几何、物理材质或长时运动。160条件按32个scene分组；不把主表45分钟与另一处半小时共用一个加速倍数。 式6使用N=30、gamma_max参数7.5，且显式有1的偏移；按打印连续端点t=0与t=30代入得到8.5与1。比较CFG时应保存实际离散t网格，公式端点计算与已实现采样轨迹分开。


## 条件序列、通道与完整输出预算

- [WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)对象增强把coarse条件与噪声沿序列维拼接；[NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html)把几何/初始颜色沿通道拼接，[DirectUV](https://neurips.cc/virtual/2026/poster/153147)把noisy/coarse UV拼成128输入通道、输出64通道。比较条件注入的效率时同时记录序列长度、通道、attention预算和projection开销；固定序列长度仍会增加通道计算。再把navmesh/多视图生成、对象增强、颜色查询和烘焙纳入完整耗时，区分结构条件与最终纹理/可通行端点。

### DirectUV：设置与条件

TexVerse/PartNext/Objaverse合并筛约100K textured meshes，1024×1024纹理/CCM，过滤过多面、低质UV及严重碎片。四个方位0/90/180/270度、仰角5度；每步随机0/1/2/4投影视图并混合shaded/albedo扰动。8 A800、batch16/GPU、170K步。测试200个GSO对象，论文声明与训练不重叠，同mesh/单张正面参考；全方向albedo渲染含上下视角。另有418个held-out TexVerse对象按UV岛数分组。推断Kiss3dGen多视图→粗UV→28 Euler步；单A100-80GB、batch1的1024²去噪36.40秒/18.04 GiB，512²为13.38秒/15.20 GiB，计时只覆盖去噪。 8-bit AdamW的LR1e-5、weight decay1e-4、betas(0.9,0.999)、gradient clip1.0，使用bf16与gradient checkpointing。冻结FLUX VAE作8倍空间下采样、64 latent通道；noisy/coarse UV沿通道拼成128输入、64输出。DINOv2 ViT-L/14带registers，CLIP为ViT-B/32。

xyz相对相位提供ambient三维坐标先验；沿表面测地连通、相近薄层和跨部件边界仍需独立测试，内容相关Q/K也参与attention。高岛数分组和细长sliver/低效packing是不同退化轴，后者可导致模糊与串色；各岛数组对象组成不同，FID/KID受小N影响。36.40秒仅为28步去噪，上游视图生成、投影和mesh处理另计。输出为RGB/albedo纹理，粗投影视图为可改写条件；完整PBR通道、严格几何恢复和端到端预算需分别评价。

### NI-Tex：设置与条件

100K以上Objaverse、90K TexVerse、150K以上BEDLAM帧mesh和约50K编辑图；8 H200约10天，512²，论文batch2的设备分配未细分。BEDLAM roughness合成U[0,1]、metallic0，跨帧共享albedo。视图选择每次增选高预测误差视角并重新生成/烘焙，到最大view数或阈值停止。主量化10对象/10图prompt、多视图与42个随机seed设置，视角/seed不当独立实物。

PBR输出与BEDLAM人工MR标注的物理真实性分别验收；单图纹理迁移不自动反演真实材质。UQ强调可预测视觉误差，概率校准、视图阈值和完整推理预算需独立测定。Fig6的目标几何条件与参考帧外观条件分开，训练数据的帧/编辑配对相关性需要对象级划分。 固定selected配置含num_view10、view_size512、noise_in_channels12、inference batch1；这些入口配置与论文迭代选view阈值/总预算分别记录。所选inference调用外部view_processor进行选择和baking，精确IQA聚合/停止条件要在相应版本配置中核对。

### NaTex：设置与条件

NaTex-2B训练最多6144个64维token，重建推断比较6144/12288/24576。生成量化沿MaterialMVP同测试集及albedo协议，商业模型图示使用其自身几何，非相同mesh对照。PBR需训练同架构的独立材质生成器；5步refine和1/5/10步生成仅有定性图。训练源规模、精确测试对象数、硬件/采样全链时间未完整列明。 6144/12288/24576×64是VAE重建容量设置；同一对象的6个正交渲染view用于带星号的指标。channel拼几何/初始颜色条件保持序列长度，但增加输入通道及projection工作，需连同decoder查询/UV烘焙测预算。

可查询颜色场和逐点几何条件支持纹理对齐，隐藏区域仍依赖生成先验。VAE兼容多通道与一个已训练生成器覆盖全部任务分开；材质生成需独立模型，分割和一步能力依具体图示设置解释。重建token扩容与生成质量/延迟分别测量；商业模型自带几何的比较包含形状影响。

### WorldGen：设置与条件

navmesh主量化为50个程序scene，每scene10–30物体、中等垂直变化；几何归一到[-1,1]³，重提navmesh后ICP对齐再算CD。分解另用合成scene，将对象/地形联合watertight得到whole及GTpart。逐GTpart找最近预测部件，非一对一匹配。图像验证IoU阈值、重试次数及完整系统硬件/训练预算未列全；约1分钟是分解阶段。 训练时navmesh使用对应GT scene mesh的缩放并共同平移；推理时改用procedural blockout的尺度。比较navmesh干预时保留blockout/参考图/生成mesh及重提取navmesh，以检查归一化、图像条件与几何控制的影响。

navmesh是显式给定的结构条件，ICP分数会消去部分位姿偏差；最终物体增强后的导航连通性及碰撞需重测。最近邻部件评分可多对一，不能推完整实例分割精度。1分钟不包含布局、图像、全scene生成、逐物体增强和纹理；最终10视图生成/投影与UV补洞也应计入预算。上述结果采用2025-11的arxivv1技术报告设置，会议身份和版本作者分别列示。


## 共享准备成本与单资产预算

- 比较生成耗时可以拆成共享准备成本/N与每个资产的生成成本。[UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)的drop-training秒/步描述训练开销；[几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)需要区分每个style的LoRA与每个mesh的优化；[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)在相同pose条件下可复用初始化；[Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)在20个held-out对象上一次性选择cutoff。给定复用资产数N、pose/style兼容条件和硬件，再把投影、导出与rigging分别列入预算，可比较单资产延迟和批量总成本。

### Image-Guided Geometric Stylization：设置与条件

源mesh通常2K–20K顶点；4–12风格图训练rank16 LoRA，近似encoder拟合500图-latent对，逐资产进行粗/细两阶段优化。比较Paparazzi、Neural 3D Renderer、MeshUp、Text2Mesh、TextDeformer共5基线/6方法：后两者用同组图像CLIP替换文字embedding，MeshUp先Textual Inversion再DeepFloyd-IF。32参与者各对8样本、3标准排序后转高分优先得分；样本是形状/风格任务，不把受试者或视图当独立mesh。主文未列完整GPU、LoRA/粗细迭代预算、总耗时、源mesh/风格图访问与划分清单。

固定三角连接允许大幅几何编辑；自交、翻面和非选区严格不动需要独立几何端点。选区Jacobian的梯度经过全局Poisson求解，可影响外部顶点，局部梯度mask与硬边界约束应分别解释。仿射颜色近似的像素/latent空间对齐、4×4拟合误差、8角cage坐标具体求解和PCA阈值在主文未完整定义；对称项按式10使连线沿法向，适用于目标保留反射对称的场景。跨骨干和基线适配会影响人评差距，LoRA提取风格及逐资产优化均需计入成本。

### HandDreamer：设置与条件

正文使用A6000 48GB，2000步初始化约15分钟，8000步SDS约45分钟/30GB；同姿态初始化可跨prompt复用，换姿态需重审。定量45个prompt对应45模型，等间隔视角5400渲染，每模型120视图；FID参考由预训练扩散模型生成。人评50人、年龄21–35、30prompt、8方法，盲测随机顺序视频，1最差至8最佳。固定源码配置总24000步、warmup2000，README另称10000步约45分钟；成本与正文2000+8000协议分别列。mesh导出约300K顶点后还需独立rig。

MANO与骨架使任务条件更强，文字可生成的手形受初始姿态和人体先验约束；多模态score动机用于解释初始化，未提供一般SDS全局收敛或所有视角无Janus的充分条件。FID参考是扩散生成图，反映与该参考分布的接近程度；真实扫描几何、遮挡指骨及可动画关节需另测。固定源码24000步/RGB warmup与正文10000步/轮廓初始化分别构成版本协议，CHS MSE单次加权可从源码核对，最终渲染收益仍取决于完整依赖与训练设置。mesh导出和rig均在NeRF优化之外。 式5在L_chs定义内含lambda，式7再次乘lambda；对照源码时需明确weighted-loss记号、L2范数与MSE的对应及reduction，才能把打印公式映射到实验配置。

### UniTEX / LTM：设置与条件

艺术家mesh按Meta 3D TextureGen评测设置；生成mesh由Craftsman和Hunyuan3D 2.0产生，分别测视觉/语义和人偏好。补全比较固定同一stage1生成图、比较Paint3D-UVpaint/TexGEN/LTM；全有效UV与不可见UV分开。TF消融直接查询全模型，取消partial texture blending，与补全表2口径不同；部分消融使用较少训练迭代。Drop训练耗时/显存在A800、batch4测，同迭代预算，38.76→21.50秒/步、69.2→53.6GB；训练总对象数、训练/验证/测试精确划分、整系统推断时间和主文人评样本/人数未列。 drop-training表3以相同iterations比较，训练步成本和推理总耗时分别计。TF表4直接query全物体、关闭partial texture blending；表2保留投影纹理并评估不可见UV，输入mask与blend协议逐表对应。

颜色场学习依赖既定mesh、二维先验、去光照、投影和最终融合，几何细节和照明解耦需各自评价。0.025是归一化空间阈值，换尺度或相近表面时最近点颜色支持域需要重检；Eq2以表面Ω写期望，而正文另述off-surface薄壳监督，精确采样分布需实现协议。drop训练秒/步不代表端到端推断加速；65.91%偏好在未知人数/题数下只保留描述性比较。RGB/diffuse输出与完整PBR材质参数分开；纹理函数消融与保留投影颜色的完整流程有独立评测口径。

### Realiz3D：设置与条件

内部120K合成3D资产，每个4个512²正交视图及normal/position；拟真训练池由同一base T2I按相同文本生成每prompt4图，训练时单图attention且不使用视向描述。评测40个Sketchfab对象，另20 held-out对象选一次域切换参数。ImageNet参照由LLM选42类别、CLIP各取4验证图并分割，共168参照图，按类别与对象保留分组。64 H100、batch8、lr5e-5训练10 epochs，独立adapter训3 epochs；batch全局/每卡口径未列。DDIM50步；调参少于1小时，不是逐样本调参或端到端推断时长。 同一所读PDF附录C/B：先按0–40%、10%间隔选层cutoff，再在800–1000、50间隔选time cutoff；在20 held-out对象上一次性调参。SDEdit对照在500注入同一grid共享噪声、随后每图独立去噪；该对照与50步多视图DDIM生成协议分开。

模型主要生成RGB多视图纹理和可提升到3D的视图；四个正交视角只能覆盖部分mesh表面，完整遮挡补全与UV烘焙成本另计。拟真训练图来自同一base模型，ImageNet参照又经类别/CLIP筛选，需分别检验照片泛化、筛选偏差和未见资产。照明先验可使纹理出现视向相关明暗，几何控制、albedo和完整PBR解耦需各自端点。公开比较依赖内部base与资产设置；64 H100训练预算与50步采样不是完整系统时延，3D结果还依赖给定mesh或LGM。


## flow时间方向、速度符号与条件接口

- 移植flow sampler时，可先把[StructParts](https://neurips.cc/virtual/2026/poster/153133)的Zt=tZ0+(1−t)noise、速度Z0−noise，与[MoCA](https://neurips.cc/virtual/2026/poster/153055)的Zt=(1−t)Z0+t noise、速度noise−Z0统一到同一时间坐标。两者通过t→1−t和速度取负对应；同时核初末状态、scheduler步长符号和CFG组合。再固定scaffold/part mask与噪声种子，比较局部细节、整形布局和未编辑区域位移，能区分采样约定错误与条件接口的影响。

### Split-and-scale：设置与条件

Objaverse-XL/TRELLIS子集80/10/10。重建从美学最高1000个测试对象中随机取200，1036²、150视图回投影取16M点、100监督视图。生成用美学最高2000测试对象，另分input/horizon/random camera；CFG3，450K步/batch256。作者明确这些测试对象在TRELLIS及TRELLIS2训练集中。 occupancy模型训练100K步、0.5阈值取active voxel；生成DiT hidden1152、16 heads。LiTo生成基线240K步与AR450K步处理的完整对象数据量不同，需同时保留预算与每步target范围。

适配80GB为单设备显存门槛，实际多设备总训练预算另计；所有有效块仍需前向。表面主导的有效块O(n²)依赖数据假设；细分增加输出Gaussian数及渲染成本，独立块可能有高光接缝。后生块不能修改先前块，重复/不对称属生成失败端点；重建扩容和全局生成一致性分别测。

### StructParts：设置与条件

PartVerse-XL约36K对象/240K部件，经cuBVH水密重建，每对象24条件视图；8张H200训练4天、40K步，分配预算768 H200-hours。PartObjaverse-Tiny的200对象UID从训练排除。GT-layout协议按GT部件bbox分别归一化[-1,1]，预测scaffold协议按整形状归一化[-1,1]；两种协议分别报表。同预算X-Part使用相同Hunyuan初始化、数据、每part 512 token和768 H200-hours；另列作者发布X-Part的约2M训练对象/128 GPU设置。 DiT hidden2048/16 heads，global RoPE base40000；AdamW学习率1e-4/decay0.01、bf16/gradient clip1.0。相同768 H200-hours下保留STRUCTPARTS40K与X-Part28K步，另列20K checkpoint。

输出依赖上游mesh与分割质量；局部噪声和边界标签扰动覆盖特定错误分布，自然缺部件/拓扑错配需另测。固定未选latent的编辑协议应配合未编辑表面位移、接缝和碰撞测量，才能判断资产层保持程度。GT-layout部件、GT-layout组装与预测scaffold整形状分别评价。分配训练预算不含上游先验预训练，实际系统时延需累计粗生成、分割、采样与解码。

### Mesh BDF：设置与条件

筛选TexVerse约180K训练资产；8张H200、batch 8，BDF VAE训练16小时、flow训练24小时，学习率1e-4、weight decay 0.01，CFG条件丢弃0.1。上游先验预训练另计。Toys4K分200对象0–10K face和100对象0–40K face两组；每mesh采30K表面点。先从输入图像生成TRELLIS.2 dense mesh，AR基线接收该mesh表面点，BDF还接收其shape latent；几何参照为同一生成dense mesh。另取100输出、约8K–12K face，与QEM配平输出face数。 同版表5按512/1024 cascade报告：sparse4/4.1秒、shape2.7/16.2、material1.9/8、BDF2.7/13.5、decode1.1/1.7、flood1.7/8.7；合计14.1/52.2秒、peak7086/9841MB，排除I/O。表内未明确计时GPU，训练H200与该推理配置分开。

主几何参照为TRELLIS.2生成dense表面，数值量化其几何保持；原始物体准确率需要独立参照。AR表面点与BDF额外shape latent的信息接口应分别控制。没有网格边相交的小face可丢失，自交可破坏flood传播，有限分辨率影响连接恢复。总成本包含冻结形状/材质模块及新BDF模型；公开实现入口为codec，生成VAE/flow训练与完整推理分别有其资源需求。解码manifold检查开关需与输出拓扑统计共同报告。

### MoCA：设置与条件

近2M公开/专业混合水密part标注mesh，最多32组件；32 H20训练512 token/40K步，再1024 token/10K步，附录按每GPU32 parts描述总batch1024，对象minibatch单位未另明确。场景在8 H20额外10K步微调，图像与实例mask组成7通道条件、图像编码器LoRA随DiT更新。CFG丢条件概率0.1、AdamW/BFloat16。PartObjaverse-Tiny 200对象、ABO随机100对象；PartCrafter用front view，其余对象基线随机view。场景按MIDI处理3D-FRONT测试集；超过16实例主要定性。单H20、每part 1024 token计一次forward。 两阶段对象学习率1e-4/4e-5，场景微调4e-5；随机ID codebook大小50。所有阶段的token数、part数与对象数分别记录。

融合几何与部件交叠分别评价；语义对应、关节和物理交互需额外标注及端点。场景额外实例mask、对象front/random视角及专业训练素材影响可比性。sigmoid乘key会改变有符号logit；负内积下缩小key可增大softmax概率，注意分配按实际分数和上下文测量。冻结VAE可能限制小组件细节，超过16实例的定性展示与定量测试分开。全流程时延需累计多次forward、路由、解码和条件处理。


## mask的作用域、固定量与验收端点

- 给mask比较列出作用域、固定量、更新量和验收端点：[IterCAD](https://aclanthology.org/2026.emnlp-main.1466/)的GVPM作用于训练轨迹token，截断后缀梯度并对被截断轨迹保留prefix作单侧advantage处理；[SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html)的空间mask固定已知Dr区域和交界位移，仅为补洞区域添加点。前者比较IR、全分母AUC-TR、turn及候选预算，后者测已知深度改变量、transition score、窄带GT误差及图内形变。这样能把学习过程的梯度选择与输出空间的几何保留逐项检验。

### IterCAD (Hu et al.)：设置与条件

使用20K专家与8K on-policy SFT轨迹，再以2K困难drawing任务做RL；8张A100，SFT3 epochs，RL轨迹组8、最多5交互turn、GVPM window2。评测1000 drawing、200 editing、8046 Text2CAD parts和200 CADPrompt instructions；各模型配平agentic prompt、sandbox、feedback与turn上限，CD在居中/单位bbox对角线几何上算。SFT/RL学习率1e-5/1e-6，format/progress权重0.5/0.2；几何reward在delta_min与delta_max间分段线性。附录D称全部IterCAD-Draw为pass@2，重复候选的选择/聚合需与实现对应。

平均turn近3不能推出多数首turn成功。选择性prefix和单侧advantage钳制是有偏训练启发，尚无无偏信用分配保证。可执行单part几何与制造意图、装配功能及可维护feature tree分别验收。附录D称全部IterCAD-Draw结果pass@2；比较采样预算需明确候选选择/聚合与评测实现。

### SphericalDreamer / Panorama Fusion：设置与条件

主评N3全景，场景尺度对齐后每场景20旋转/20平移/20组合相机，以透视相机量化；户外自然场景为主。A100的Table10报告总39m19s，包含视频渲染2m36s，调和融合14m41s。

Coverage表示投影非背景像素，不测地面可走性、碰撞或真实几何。背景使用逐行最大深度，平面建筑/室内易曲面失真；调和位移能对齐边界但不保证全局刚性或无自交。Table10总预算含渲染，不能当纯生成或纯渲染速度。


## VLM规划、规格澄清与可微critic接口

- 比较VLM在三维生成中的作用时，明确输出和监督接口：[PhysForge](https://proceedings.mlr.press/v306/yang26cf.html)先规划joint type并以embedding条件化连续轴/原点生成；[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)把不完整文本变成可编码规格；[VLM3D](https://proceedings.mlr.press/v306/bai26d.html)把联合语义/几何query变成可反传标量。固定图像、mask和reference条件，再分别消融type embedding、clarifier和critic query；同时报告joint误差、有效执行/几何误差、独立几何与视图指标，并计入规划、提问及每步decode/render成本，可定位改善来自新增信息还是生成过程。

### PhysForge / KineVoxel Injection：设置与条件

PhysDB150K Objaverse对象的人机注释不含精确全量轴；连续关节训练另用PartNet/Infinite-Mobility。评PartObjTiny200、PhysXNet1000、PhysDB1000、关节340；mask与GT部件数条件分列。

150K为物性/关节型注释对象数，精确连续轴另由Mobility数据监督。VLM物性及功能文本CLIP不量测实物动力学。Material/Affordance MAE依赖属性编码；几何归一化分数与绝对尺度误差分别解释。mask、GT部件数及预生成voxel改变输入条件。下游图例展示仿真导入，未给系统任务成功率或碰撞率。

### CRAG / Joint Flow：设置与条件

PartNeXt2–20部件，训练15563/组装评3903；生成任务另4626形状，不能混同。100K+150K步，32H200约3天。完整/缺件与有无参考图分别比较，补全基线获得GT预对齐额外条件。 CFG image-drop由0.1增至0.5，warm-up均匀采t。固定selected stage2 YAML为max_steps100000、batch4，并继承未含在selected的stage1配置；正文joint阶段150000步与该快照分别记录，完整override/global-batch/checkpoint映射另核。 正文两阶段global batch分别256/128，与selected batch字段分开。

组装评3903与生成评4626形状分开；图像、已知碎片与GT预对齐提供不同信息。PA/CD可能遗漏对称等价和语义错配，薄壳/TSDF细件/开放面有失效。合理补全不等真实缺失几何或无碰撞。解码失败率与几何均值分母分别报告；固定代码配置与论文训练步数分别留版本记录。

### ProCAD / Clarify Before You Draw：设置与条件

10K清洁语料；coder训练1600/测试1000，2H200两epoch。clarifier6063/2469约半明确半模糊，GPT5mini模拟及Haiku外测；人测setup抽100case，标注者有原精确规范和参考图，IR有效分母/重复平均未列。 coder正文batch16、LR1e-5、200steps；clarifier另报367steps/同组hyperparameters。所读固定clarifier YAML是1.0epoch、device batch2/accum4，调用GPU数/override与论文训练映射未审，不推同一checkpoint。

用户可对清楚问题给出正确尺寸，默认至多一次批量询问。扰动须对既定coder造成至少10倍CD损害，故是筛选后的模糊分布；人测标注者持精确规范。IR12.2%的有效分母/重复平均未披露，不能反推100人或失败数。 pipeline分别对成功的original、misleading、clarified结果汇总CD，三个分支的成功集合各自记录。按相同UID、k和配置匹配比较，并同时报告总数、跳过数和执行成功数，可区分条件几何误差与覆盖率。

### VLM3D / Differentiable Critic：设置与条件

优化分支用110 GPTEval3D prompts、GPT4o-mini pairwise Elo，单A100每资产2.2h。native分支50步约60s，另24个展示案例prompt；优化与native设置、骨干版本和样本选择分别记录。 同版附录native TTG从文本先用MVDream生成reference image，再每步decode/render512×512并反传；50步引导权重10线性降至0。该native路径与所读MVDream selected配置10000步/4views及64→256分辨率分开。 native实现说明为Hunyuan3D2.0，对照文字/图为2.1，版本映射分开核。

VLM分数与像素梯度量测感知语义，不等几何/物理真值；长复杂prompt仍丢细节。native设置正文Hunyuan2.0、比较行/图Hunyuan2.1的版本桥接未明确，24例来自展示案例。不同版本/案例分布与评审模型偏差需保留，不能归为同骨干无偏全量优势。 梯度链检查还需对齐token选择、输入缩放/归一化和所加载processor版本；源码静态路径与实际数值梯度测试分别记录。


## 约束位置、操作成功与几何验证预算

- 约束施加的位置决定比较协议：[XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html)在候选token接受时筛选，[FutureCAD](https://proceedings.mlr.press/v306/li26jd.html)在当前B-Rep上选择可执行操作数，[TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html)用Poisson积分与局部/全局正则约束变形，[TIMI](https://proceedings.mlr.press/v306/cai26n.html)在采样时平滑attention loss梯度。固定输入与骨干，分别记录候选接受率、完整操作成功、Jacobian残差/碰撞和实例数量/位置/形状，再计入验证、求解及反传总时长，可区分“更容易通过筛选”与目标几何质量的改善。

### XSpecMesh / Multi-head SD：设置与条件

约10K Objaverse shape，两A800约8小时：head-only30 epochs后joint10 epochs，D=4、delta=0.5。200个测试参考mesh由Hunyuan3D2.0/TRELLIS仓库示例图和上游模型生成，每个参考/输出采1024表面点算CD/HD；RTX3090测完整mesh序列。人评70名参与者，每问卷20 cases，共1400 responses。AdamW betas0.9/0.99、梯度范数clip1.0；head阶段cosine LR5e-4→5e-5，joint阶段1e-4→1e-5。上游prior预训练预算单列。

阈值接受与骨干适配改变采样行为；原分布严格相等需独立证明，质量接近按实测理解。低表面误差与封闭流形拓扑分别评价；合成参考保真和真实资产精度分开。更多head增加验证开销，完整序列时长不含上游图生mesh、点采样和纹理。

### FutureCAD / BRepGround：设置与条件

约140K CAD entries，train/validation/test为90/5/5，约28K含高级操作；评测输入detailed description。SFT3 epochs，每prompt RL8 rollouts，grounder40 epochs；Fusion360 OOD仅标准操作。每shape采2048表面点，center后按最大radius归一化；主表高级操作容许部分primitive执行失败。Qwen2.5-7B-Instruct的SFT/RL LR为1e-5/1e-6；BRepGround宽1024、8 fusion layers/8 heads/FFN4096、AdamW1e-4及decay5e-5。selected YAML与40 epochs及fusion/optimizer设置对应，device1/batch32是快照默认，尚未对应完整论文launch。

低invalidity需分别核全部所需primitive执行、设计意图与制造有效性。valid/positive-F1聚合使用不同人群。高级baseline经扩展重训，其他方法仅标准交集。程序与grounding错误可能级联，合成detailed description与自由用户请求的条件不同。

### TextMesh4D / JDF：设置与条件

每prompt静态与动态合计约1.5小时，一RTX A5000约24GB，Adam LR0.01。CLIP采多个camera views和times；人评31名参与者、48 prompts、1–5评分及five dimensions。官方rerun、作者reimplementation、project demo分列，zero-shot/data-driven与text/image/video/3D输入分组。静态3D/2D prior权重0.7/0.3→0.5/0.5；动态global/local/smoothness/dof为0.1/0.0001/0.1/0.1。附录含camera-conditioned LoRA VSD、相邻frame的L1 Jacobian/translation/rotation平滑；单prompt优化成本包含该适配。

固定face connectivity/UV限制真实拓扑变化，Poisson恢复最小二乘可积vertex配置，任意目标Jacobian可有残差，碰撞自由需另测。CLIP/视觉偏好与物理运动准确性分别验证；GPU requirement混合训练与单实例预算，128 GPU对one GPU不能直接推加速比。附录ARAP用平方L2范数，cotangent权重及拟合local rotation有几何条件；排序时保留source variant、rater与比较人群。

### TIMI / ISG+SGU：设置与条件

Hunyuan3D2.0默认pipeline、Grounded-SAM mask；early layer l<=4、denoising step t<=15，alpha0.1、Gaussian sigma1.5、epsilon1e-6。主集合为30个3D-FRONT相邻多实例scene、20 real images、20 FLUX.1-Kontext stylized images；另500 cases给marginal95% CI，并用TRELLIS transfer测backbone依赖。

Training-free推理仍含mask、attention反传和额外计算；SSR数量一致需另配instance identity、geometry与placement。平滑需要latent-index到3D-grid的mapping，所读设置未给backbone-specific实现。保留几何退化和不确定性条件。


## 集合排列、解码采样与匹配预算

- 集合表示需要明确排列规则：[DoSs](https://proceedings.mlr.press/v306/liu26eo.html)把primitive按体积规范排序，[CG-MLLM](https://proceedings.mlr.press/v306/huang26be.html)给block内geometry token共享position index，[3D MeanFlow](https://proceedings.mlr.press/v306/zhong26b.html)用invariant shape prior和equivariant pointwise velocity。比较时固定输入、noise和decoder，对primitive/point/token分别置换，检查输出几何及条件信息是否相应保持或同步置换；先做集合匹配再比较token参数误差，可把表示顺序敏感性、拟合非唯一性和真实几何退化分开。

### DoSs / Superquadric Diffusion：设置与条件

ShapeNet Chair/Airplane/Car先Marching-Primitives拟合。category-specific模型4000 epochs、batch64、一RTX4090，每类约2小时/2GB；采样100步、batch1，解码2048表面点。表中计时来源混合，baseline多为RTX3090而训练/setup为RTX4090。Adam LR1e-4，existence threshold0.5；另class-conditioned joint模型约8000 objects、一RTX4090训练6小时，每类评1000个生成objects，category index经3-layer MLP。

有界光滑primitive词汇限制thin structure、sharp edges和复杂topology，参数非唯一与拟合误差影响监督。0.6秒未含primitive fitting及任意分辨率采样/FPS；硬件混合时分列计时，不能作受控全链排序。Gram-Schmidt需非零且非共线向量，过度clamping可退化assembly。

### HIVE-3D / Hierarchical Voxel SR：设置与条件

10000 Objaverse-XL训练assets，每asset24 views，4 RTX4090；image condition518x518，sparse VAE编码coarse voxels。3D-FRONT及real photographs测single-image scene，recursion depth与voxel condition分别消融。主设置未给精确评测数/训练步，正文内附录补训练schedule：100000 iterations、total batch24、4 RTX4090约3 days，AdamW LR1e-4/decay1e-2、CFG dropout10%、EMA0.9999。RANSAC voxel0.0156、normal radius0.0312、FPFH radius0.0780、200 neighbors、correspondence threshold0.0234、edge similarity0.9、3-point sample、100000 iterations/confidence0.999。

检测、分割、crop增强、completion、registration带来误差和成本；局部细节需另验occupied volume与物理placement。初始coarse layout可保留全局错误，scale/registration是实际流程，recursion depth同时改变detail和预算。作者release的public demo说明flat-root component configuration；论文recursive hierarchy需独立对应release/experiment。主表与含initialization的附录runtime按各自scope理解。

### CG-MLLM / TokenAR+BlockAR：设置与条件

LLaVA-OneVision图文任务与Trellis500K/高aesthetic Objaverse++/MIX geometry训练，Toys4K holdout；16 H20，geometry512→4096 tokens、condition dropout0.9→0.1、LR1e-4→5e-5。采样50 steps/CFG7.5；100 questionnaires约2400 evaluation points，不推100独立参与者。主训练max sequence budget36864→51200；独立8-GPU cost table固定每GPU20480 tokens，geometry512→4096时total samples300→100、3D samples118→32，memory75→43GB带batch条件。

material由外部generator提供；image captioning与latent-geometry captioning的输入信息不同，训练caption多为短合成文本。固定每GPU token预算时geometry tokens增加会减batch，memory趋势按匹配batch解释；AdaLN/importance-point负结果限所测配置。

### 3D MeanFlow / PointPlug：设置与条件

ShapeNet Airplane/Chair/Car各训练独立模型；每test shape20 partial views、每view200 visible points、输出2048 points并对partials平均。自有batch-1/A800逐shape forward时间与主表继承baseline时间分开；nuScenes/KITTI car-only completion测完整pipeline逐frame延迟。Adam LR1e-4、beta1=0.5、decay0、LR factor0.998、clip1、batch64/2500 epochs、decoder EMA0.9995。附录匹配A800/batch1/2048-point rerun中PointFlow/PVD/DPF-Net/PSF为0.184/20.37/0.227/0.061s，3DMF为0.005/0.013s。PointPlug逐detector训练ACG，附录inference同时列pre-completion BEV-IoU和独立predicted-IoU feature；前者runtime reference/estimator及train/test feature mapping需明确，才能验证无oracle部署条件。

one-step质量随category/metric变化；学习average-velocity是近似，训练恒等式需另验实际轨迹精度。point sets不含mesh connectivity/texture，跨论文时间硬件各异。PointPlug需已有proposal、保持scene point cloud，50m外改善与nuScenes官方0-50m aggregate分开。completion文字称velocity supervision仅missing points，pseudocode却将unmasked v target传给抽象metric，需实际loss mask；主文与附录time-pair sampling需同一明确sampler。inference feature vector保留pre-completion BEV-IoU，需runtime可观测估计或reference，报告的detection收益本身不能证明该访问条件。


## 几何反馈的可用时点与可执行契约

- 几何反馈的可用时点决定比较方式：[GIFT](https://proceedings.mlr.press/v306/giannone26a.html)用训练STEP筛选替代程序并把near miss重渲染为去噪监督，[HiCAD](https://proceedings.mlr.press/v306/zhang26de.html)在训练时用GT面邻接与体积计算序列reward，[SPADA](https://proceedings.mlr.press/v306/zheng26q.html)在推理时把spec中的尺寸/装配约束编译为可执行测试。固定base model、source designs与预算后，分别测single-shot geometry、无GT可观察的约束通过率和总kernel调用；明确agent自测、固定benchmark suite及oracle选样各自使用的信息，可检验反馈收益是否能转移到真实交互设计。

### SAMT / Face-Specialized Mesh+Texture：设置与条件

从Ava-256、FaceScape、NPHM整理35K watertight heads，覆盖1300+ identities与每身份20+ expressions。joint adaptation backbone LR5e-6、LoRA2e-4。50例测无GT point/image/text similarity；RenderMe-360样本测CD和F1、threshold0.01。texture比较固定无纹理mesh与input image；冻结backbone的LoRA与joint optimization分列。 AdamW采用cosine schedule。正文给脸域35K mesh，通用Objaverse-XL预训练与脸域适配分别计；所读设置未给epochs、batch、GPU和端到端时延。

所选训练同时更新backbone与LoRA；单图接口后包含multi-view generator、alignment、texture diffusion、super-resolution与UV baking。structured geometry与固定animation rig/对应topology需分别核验。directional illumination会烘焙进texture，occlusion/extreme profile影响未观测surface；relightable PBR与完整identity-disjoint evaluation另设要求。 Powell的silhouette目标检验projection alignment；单独保留identity distance和无纹理geometry，便于判断相似度变化来自pose/scale配准、域适配还是texture。

### GIFT / Geometric Feedback Tuning：设置与条件

GenCAD-Code/DeepCAD用163K训练image/program pairs、8K test，另400 realistic OOD images；训练集扩约370K。最多10 epochs，连续两次epoch无提升early stop，通常3–4收敛。执行程序，按inertia-tensor trace居中/缩放、align principal axes，再取axis permutations最大IoU。single-sample generation与GT-oracle best-of-k分列。 Table12训练配置为AdamW LR2e-5、cosine、每GPU batch4、BF16、8 A100 80GB；其中IN test精确列7355，正文概述8K，保留两层来源。Appendix F从80000训练images出发，在29组temperature/top-p配置下生成约1000000 raw programs，再分FULL/FAIL/SRS与balancing。

离线候选生成与CPU CAD验证有一次性成本。近错渲染配原GT是去噪目标，输入几何与GT不要求完全相同。IoU-best居中、惯性尺度归一化及主轴排列取最大，绝对方向/尺寸另评。best-of-k需GT oracle，不代表无GT部署选择能力；各表单次结果不一致处保留，程序意图/可维护性需独立指标。 从训练STEP取得的几何反馈有明确监督来源。复现输入增强时应保留near-miss shape与原GT design的配对ID；可先比较相同base model、训练token与kernel调用预算，再比较single-shot输出和oracle曲线。

### HiCAD / CMTA+SARL：设置与条件

Qwen3-VL-4B起点，四A100-80GB上两SFT epochs，LR从1e-5降至RL的1e-6。DINOv3 similarity>0.99去重，保留DeepCAD train/val/test82075/4536/4015。100 human sketches由选中test-object rendering手绘；specialist同数据适配，general VLM用two-shot。 每device SFT batch8，warmup10%、BF16、DeepSpeed ZeRO3；visual encoder冻结，projector及LLM更新。SARL每task选20000样本，GSPO其余参数沿默认。general VLM仅评500随机test样本，2-shot从独立500条training knowledge base按DINOv3或CodeBERT检索。CAD-Coder从头训，Cadrille沿已RL训练weights继续适配，baseline初始化分记。

删句模拟incompleteness，真实design intent分布需单独评估；complete descriptions用GT code和geometry。graph adjacency与volume overlap测结构/几何，mechanical function和equivalent feature history另设要求。主表/消融单模态值按来源分开；human sketches是known rendered targets的重画。 general VLM的test子集、specialist数据规模及初始化影响跨模型排序；匹配test IDs后比较。人类sketch是已知target的图像重画，开放设计意图需另设用户任务及约束可接受性评测。

### SPADA / Test-Driven CAD Assembly：设置与条件

OpenSCAD、CadQuery、Build123d的10000 part/1700 assembly任务，default Gemini-3-flash-preview。500-assembly反馈消融与100-part/100-assembly self-refinement subsets分别于full tests计量；200任务审计verifier tests，2000 surface points经ICP rigid alignment后测CD/HDD。 API配置temperature0、max output8192 tokens、每task wall-clock300秒，平均4.1轮；编译timeout默认60秒单列。正文的default backbone与同PDF200-task Qwen3-VL-30B-A3B/16-bit LoRA SFT/RFT/DPO适配实验分列。

agent自测与benchmark固定golden模板来源/用途分开，测试覆盖内通过不等完整制造认证。源程序LSH去重、描述改写和难度筛选不证明pretraining源码无重叠。ICP后的表面精度与绝对定位/装配关系分别评估，迭代/API预算另计。 spec会给未指定参数选可行默认值，需区分用户约束和模型补全默认。测试生成失败的minimal fallback仍需在固定benchmark suite下验收。temperature0的API设置应连同backend版本与wall-clock保存，不能据此推出跨服务逐字节确定性。


## 场景有效性、对象保留与任务端点

- 场景有效性应保存“生成→编辑→物理检查→对象保留→任务执行”的分母：[SceneSmith](https://proceedings.mlr.press/v306/pfaff26a.html)对对象做投影、重力settling与fallen-object removal，[MANSION](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)按reachability剪枝并用跨层skills执行任务，[SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)对编辑和augmentation做simulation checks后筛选planner demonstrations，[ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html)以voxel奖励和占据网格评layout。固定请求inventory、asset families和仿真配置，联合报告保留覆盖率、连续几何误差、约束通过率及held-out task success，再加入失败/重试/solver成本，可检验高stability或reachability来自几何改进还是输出筛选。

### SceneSmith / Designer-Critic-Orchestrator：设置与条件

210prompt=179房间/31多房；205完整参与者、3051有效比较。Drake COL为对象穿透>1mm比率；STB在5秒/1ms步长下测<1cm位移及<0.1rad旋转，墙顶固定、地毯排除；baseline补V-HACD/统一密度物性。 独立机器人测试100scenes、300state judgments。 物性估计看6视图、19 material types，per-link masses受总质量约束、惯性按uniform density计算。V-HACD hull上限furniture128、wall/manipuland64、ceiling16；baseline统一density1000kg/m3。SNOPT只优化translations，separation tolerance1e-5m；gravity settling后移除fallen objects，记录保留数量。

流程内含碰撞投影/Drake settling，关节物从ArtVIP检索。物性为估计，baseline统一密度与支持分类也影响仿真；稳定阈值和墙顶固定条件应随分数报告。NoCritic未显著不等统计等价；成本为论文研究设置，吞吐并发时长不当优化后的单scene延迟。生成新mesh未建立生成器/策略训练集完全去泄漏。 agent-feedback筛选、post-processing solver和最终benchmark evaluator按不同调用范围保存；fallen-object removal可能改变requested coverage。生成资产保留共享教师先验，检验训练重叠需asset/policy provenance。

### ZoneMaestro / Zone-Graph+Z-GRPO：设置与条件

Zone-Scene10K=8500/500/1000，InternScenes来源不交叠；8A100 Qwen3-8B，两轮各SFT2epoch/GRPO40步。SCALE由22050图像/指令筛至824，生成时只文字。人评排序10人，独立指令研究30评者/20case。 RL从训练集取5120例、每cycle2560。 同PDFTable11：SFT global batch8/gradient accumulation8，GRPO batch32/group8，AdamW SFT1e-5/GRPO5e-6、KL0.04，boundary/zone/collision weights1.0/0.5/2.0。two alternating cycles与self-distillation rounds3分别列出，需schedule对应后核总预算。

边界由zone布局推导，与给定精确固定建筑壳的任务条件分开。调用次数不含资产检索/渲染/训练总成本。逆推monologue是GT派生监督，非观测真实推理；生成图像和VLM筛选不验证物理可行性。体积罚、占据网格和机器人任务成功使用不同单位/端点。 architecture derivation与固定building shell条件不同；reverse-engineered narrative是GT布局监督。CLIP/text embedding阶段、raw/中间/最终ID与distillation schedule保持明确配置条件，防止把不同采样群体作共同分母。

### MANSION / Verified Multi-Floor Layout：设置与条件

T2D/RPLAN统一polygon→raster标签图比较micro/macroIoU；MA明确提供GT房间centroid seed与GT面积，端到端使用Moonshot-v1-8k或Gemini-2.5-Pro分别比较。ResPlan抽1K平面图并映射CHD类别，CHD保持zero-shot未重训，近50%样本超过8房。物件放置4房型×每法10 run，另52参与者偏好；跨楼检索/配送任务按1/2/4层设置各10 trial。完整LLM/API成本、随机seed、几何分辨率及训练/测试重复族控制未给全。 所选fixed core validator的max_rounds2、core_size2.0、enable_snap默认True；修复无结果或轮次上限可返回normalized cores，正常分支另有snap/quantize。实际experiment launch、core输出及最终reject检查需一一对应。

垂直核心对齐与拓扑过滤约束的是生成几何/高层图，可达物件剪枝可能牺牲需求覆盖。MA与文字端到端、CHD重训/零样本条件应单列；RPLAN派生与ResPlan的域差异、房间数和近重复影响泛化解释。AI2-THOR跨层skill是scene过渡接口，未覆盖连续楼梯运动或完整现实建筑规范。控制楼体、任务、资产/API与模拟器版本后比较结构、对象覆盖和最终任务；完整墙钟/API与场景编辑成本需另计。 固定source有core repair与fallback，hard geometric保障需把最终boundary/core overlap/connectivity验证连到实际产物。保留fallback并不说明本次报告场景发生错误；同一building生成的任务variants应按building分组。

### SAGE / Simulation-in-the-Loop Scene Agent：设置与条件

代理/工具LLM为gpt-oss-120b，视觉为Qwen3-VL-30B-A3B-Instruct。主scene比较3房型各10 scene；critic消融3房型各5 scene，两个总体分开。Isaac稳定判据为120 simulation steps后对象位移>0.2m或转角>8°即不稳，碰撞另用trimesh。policy rollout在IsaacLab/L40S模拟，3个held-out scene各90随机初始状态；Pick-and-Place单policy，Mobile为4阶段。完整生成/仿真/模型/API训练预算、物性标定和全部种子/拆分未给全。 Pick-and-Place为mug→bowl，Mobile为导航到coke can、拾取、导航到另一desk、放置；Franka Panda与Omron LD-60硬件配置在simulation中分别设定。三held-out scenes各90初态，分scene汇总后再报mean。

物性由VLM估计、稳定判据只覆盖指定短时刚体设置；应对长期动作、接触扰动与真实物性误差分别验证。轨迹过滤选择了规划/执行成功样本，数据数量与有效覆盖不同；3个held-out scene和90初态是分层单位，增强共享生成器先验。policy组件替代baseline和官方scene比较需分开，保持demonstration/scene预算。关节、可变形、户外及真实机器人闭环属于其他实验端点；全部critic/资产生成/仿真和动作规划成本都要纳入扩展性比较。


## 停止残差、尺寸保真与版本接口

- 把停止残差与最终要求逐项对齐：[HOG-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)按净force/torque停止，但opposing constraints可相互抵消；[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)的输入camera LPIPS改善同时可能降低GT geometry；[Pano3DComposer](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)用estimated-depth CD决定fixed-scale C2F是否继续。固定object IDs、coordinate conventions与原始尺寸，同时记录每项约束violation、visible/occluded geometry、held-out views和各阶段最终pose/scale，可判定优化减少的是可观察残差还是任务误差；所有projection、depth estimation、生成与refinement调用合并计预算。

### HOG-Layout / Hierarchical Force Optimization：设置与条件

SceneEval-100为100文本scene/10房型/3难度，统一GPT-4o和3D-FUTURE/Objaverse资产；LayoutVLM用本方法同一对象列表与text，检索条件共享。GPT-5评SP 0–100，LONG-CLIP-L评图文。编辑基于10scene/30指令，5简单scene对象<5、5复杂scene对象>7，每scene增删移。15人评价每方法10scene，7分量表，均值±离散度按原表报告；受试者与场景为不同重复单位。完整硬件/API/token、种子及端到端计时边界未给全。 rule/asset检索、VLM分组生成与Euler solver分阶段计时。SceneEval common GPT-4o用于generation，GPT-5是evaluator；human7-point量表保留其独立端点。Table4 fixed object-list retrieval experiment与Table1全generation分别列出。

净力平衡与单项约束满足分开，碰撞场景16%保留为实际残余；父子支撑和AABB投影简化了形状接触/稳定性。垂直死锁缩Z可改变对象尺寸意图，应同时评几何保真/约束完成。固定对象列表给LayoutVLM影响检索与布局归因，ATR与导航/越界存在指标取舍。编辑仅10scene、15人主观评价需报告场景/人重复与误差含义；70.44s生成和23.93s复杂add不能换成帧率保证。需拆API、检索、渲染和优化成本，跨资产/房型/新规则测试泛化。

### Extend3D：设置与条件

主设置a=b=2、division d=4；100宽场景输入图用估计camera渲染回输入view评RGB，UrbanScene3D45 image/GT mesh对评几何；10人对14 image/scene按几何、忠实、外观、完整性偏好。SynCity文本输入，对照先ChatGPT把keywords变image再给Extend3D；该图像生成阶段属于条件链。d=2/4/8消融与逐步加初始化/SS/SLAT区分；under-noise表用n_iter=1且无优化，0.6/0.8与等噪0.6/0.6、0.8/0.8及over-noise0.8/0.6分开。主正文未给完整硬件/迭代/时间预算，不能据training-free推断低成本。 d增大时stride减小并改变重叠重复计算；a=b=2的均匀滑窗每轴有(2-1)d+1个位置，d2/4/8对应9/25/81个patch pairs，未包括另行dilated branch或数据依赖empty-patch处理。这是按正文采样规则推导的逻辑patch数，实际吞吐另测。

先验结构损失只保观测正占据，负空间/厚度依赖生成器；单图深度尺度和投影对齐会影响patch对应。输入视图渲染约束可改善纹理并降低GT几何分数，分别报告可见/遮挡区域和未见视角。under-noising的补全是经验策略，遮挡仍可能不完整；街景vanishing point引起x/y尺度不平衡。SLAT优化显存高，预训练冻结仍需SDEdit/每步Adam和可能的ChatGPT图像生成；应按场景面积、patch/overlap与求解步数报告全链预算。 实际物理覆盖仍依赖monocular depth/camera scale；36×表示扩展与主设置a=b=2分开。由patch数不能直接推wall-clock或显存，需分SS/SLAT、稀疏占据和per-step Adam iteration。

### Pano3DComposer / Alignment-VGGT：设置与条件

3D-FRONT与Structured3D约30K room、1,200留出；前者mesh监督，后者GT depth+mask监督，真实全景泛化以定性为主。冻结DINOv2与VGGT frame-attention，batch1、lr1e-4 cosine，CD/PGD/mask权重0.1/1.0/0.1；单4090对齐2天，C2F总4 GPU-day。SceneGen用8×4090×7天适配panorama。C2F最多5步，估计panorama depth反投影点云的CD改善<0.001停止，单步无梯度优化但有反复渲染/网络推断。文本任务另经Diffusion360生成全景，前置成本单列。 固定selected release默认amodal3r、pose_fusion first、upright/refine True、maxsteps5/minimprovement1e-3、physics False、seed42；target depth最多随机取10000点。先local rendered views、后world crops输入depth-conditioned OmniVGGT；c2w/normalized K/ray length转z-depth接口与正文w2c公式分记。

伪几何训练依赖GT mesh/depth与离线拟合，需把监督/生成资产及预训练重叠隔离；单向partial-CD对未见背面约束弱。C2F使用估计depth监控，改善该残差与真实pose/尺寸正确性分别测。20s随物体数量、生成器与背景支路变化；真实全景/文本任务主要图示，缺完整碰撞、动力学或机器人任务协议。发布版多全景、默认Amodal3R/OmniVGGT/DepthAnything3、upright等接口与论文单全景默认TRELLIS/Alignment-VGGT/Depth-Anywhere应按版本分别对比。 paper single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere与selected release的depth-conditioned OmniVGGT/DA3、upright、multi-panorama和optional contacts分别对应checkpoint/config/split再比较。监督拟合、可观测depth残差与真实geometry/placement分别验收。


## 原生几何、监督目标与最终资产

- 把原生表示的细节保真追踪到最终资产：[O-Voxel/SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)直接监督几何与材质并以稀疏残差压缩，[TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)用DMC目标建立mesh-level对应。固定原始资产和体素尺度，分别量化转换目标误差、预测拓扑误差、内部/外部表面、锐边和透明材质导出；同时记录实际token、退档分辨率及预处理/生成/导出耗时。这样可区分监督对齐、容量压缩与最终可用性带来的收益。

### O-Voxel / SC-VAE：设置与条件

VAE从TRELLIS-500K筛PBR资产，16 H100/batch128；生成集扩至约800K，按资产渲染16图，DiT各约1.3B参数、32 H100/batch256。512³→1024³渐进，latent32³→64³。重建在Toys4K和90个复杂PBR Sketchfab留出资产评估；生成用100 AI条件图，约40人偏好。实验设置段把runtime标为A100：Table1仅decoder，Fig8完整1024³为20秒/增加计算为20＋3秒；固定commit README的1024³约17秒标H100，硬件和端点分列。 正式正文引言及当前作者project同时把512³/1024³/1536³的完整shape+material时间3/17/60秒标H100；实验设置段和Table1的A100标记保留。按段落、硬件、递归设置与计时边界匹配运行记录，Fig8的20和20+3秒单列。

适合原生mesh及PBR属性的紧凑建模与图像条件生成。边相交与有限格分辨率控制可表达细节，开放/非流形支持不自动保证任意亚体素薄层保真。early-pruning误差可丢弃后续结构；训练渲染切面提供内部监督，推断仍需独立内部/外部测试。三个生成模型、递归上采样和预算退分辨率决定完整成本；合成条件及总体偏好不替代资产族隔离或透明材质的物理测量。 固定release的shape-conditioned texturing路径把alpha写入baseColorTexture，但postprocess_mesh导出PBRMaterial时指定alphaMode=OPAQUE。透明属性的编码、输出文件的alpha字段及viewer的透明渲染分别测试；该结论限定此导出路径与固定版本。

### TopoMesh / Topo-VAE：设置与条件

320K Sketchfab训练，64 A800、lr0.0001；VAE batch64在32³/64³/128³各160K/160K/380K步，共700K；DiT batch512各200K/300K/300K步，共800K。重网格测试Objaverse/Thingi10K各500；AE用Dora L3-L4约1400及TopoBench1000。Table2除TRELLIS256³外均1024³。Table3 mesh-loss/render-loss前两行是单形状过拟合，后三行是Dora分辨率对照；生成另在Toys4K评估。 GT occupancy只在teacher-forced几何训练时提供；GT narrow-band pruning也属于训练设置，推断用预测结构。quad训练拆4三角、推断拆2三角，normal supervision按对应GT三角复制到成对预测三角。

适合把mesh-level监督用于锐边保留和原生3D latent生成。统一DMC是对重网格目标的对应，并需单独测原始资产转换误差；有限体素难以保留亚体素薄结构。GT拓扑和pruning训练、训练4三角/推断2三角的quad拆分与预测拓扑推断有条件差异。锐边提升、全表面误差、孔洞/连接性及生成质量分别报告；高分辨稀疏体素数量和两生成阶段影响完整成本。


## 联合条件与oracle评测接口

- 把输入补全收益与预测能力分开测：[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)在固定joint inputs下比较bridge与fine-tuning，低信息视图和冲突text另设组；[PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)以depth/mask/layout的GT替换揭示上游瓶颈。固定对象与视图、明确每一输入的来源，分别报告普通输入、单项GT替换和全GT结果；再固定指标的距离平方、归一化和对齐自由度。这个矩阵能定位信息增量、架构改进及评测配准各自的贡献，并把双分支调用和逐对象AR成本计入预算。

### TIGON：设置与条件

TRELLIS-500K训练；图像分支采用UniLat3D权重，文本分支改CLIP编码器，1M步/batch256/lr1e-4，再50K步/lr1e-5，以64 A800、BF16、ZeRO-2训练。Toys4K与UniLat1K按front/top/bottom参考视角设置评估；主文未列每视图输出分母与聚合权重，单图与多图接口需分别记录。Table2按mesh/3DGS和条件组合分层；Table3固定图文输入比较bridge、joint fine-tuning和融合规则。完整训练耗时、NFE与双路推断延迟未列明。 固定release的joint pipeline用CLIP text与可配置DINO image条件；README准备DINOv3，pipeline还包含DINOv2分支、77-token CLIP截断，以及592图像编码路径。sampler的alternate状态每次调用切换，CFG interval内正负条件共用此次状态，跨run的起始状态需保存。将checkpoint选定的flow、bridge和sampler配置与正文双分支比较对齐。

适合低信息参考图像辅以语义描述的原生3D生成。固定同图文输入的消融有助分离桥接与额外信息，两路预训练和推断成本另计。清楚图像与文本冲突时，展示样例倾向图像；这项行为和稳定强制文本控制需不同端点。参考视角汇总细节、训练资产族隔离、实际调用模型版本与预算需要随比较公开，mesh与3DGS输出不跨表示混排。 release包含多种conditioning/trainer路径；单个mixin存在并不确定其参与了论文运行。按实际模型配置核bridge实现、条件dropout、共享latent与sampler调用次数，跨run固定或显式重置alternate状态。

### PixARMesh：设置与条件

3D-FRONT训练22,673场景图，资产来自3D-FUTURE且经planar decimation；对象评测100场景、scene评测156。8 H100、AdamW lr1e-4/500 warm-up/cosine；BPT约18h，EdgeRunner约2天。对象点BPT4096/EdgeRunner8192，全场景16,384；训练竖轴旋转[−45°,45°]、scale[0.75,1]、shift[0,0.2]及depth jitter0.02。real Pix3D/Matterport3D/ScanNet用PerspectiveFields估相机，仅定性结果。完整上游感知/逐实例AR/评测配准耗时与训练族划分需独立计量。 固定README训练先layout-only、再从该checkpoint训练完整AR序列；正文总训练18h/2days需与两阶段及各自预算对应。README object评估示例使用GT layout+GT mask+pred depth，scene示例为pred layout+pred mask+pred depth；区分这两个入口和各表行。

目标是观察场景条件下的mesh-native生成/补全与pose组装，和无条件新场景设计采用不同任务/泛化端点。上游mask漏检会直接漏对象，hidden形状依赖生成先验；前景实例几何没有证明完整房间或跨物体碰撞正确。绝对尺度需未配准相机/尺寸评估；主表、GTmask消融及全GT上界单列。源码yaw/scale角点分解约束与一般仿射不同，保持坐标/重力轴/角点顺序后比较。压缩率、训练小时和模型推断需包括感知及逐实例生成成本，不能当整场景单步完成。 corner恢复先在XZ拟合再平均两个yaw并取非负scale，退化box/corner顺序变化需单独测残差。evaluation.py中的object alignment helper允许rotation/scale/translation，主文scene只写global scale+translation；以实际caller核使用范围，保留对齐前误差与所用GT输入。


## 层级draft与有效输出预算

- 用有效新增token解释mesh speculative decoding的速度：[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)的face/point/coordinate草稿通过不同层级与KV交互，共享顶点修正后再验证。比较draft长度时固定backbone容量、坐标量化、reference条件和目标mesh大小，记录proposal、局部verified yield、连续接受前缀与最终new tokens/pass；把修正、验证与cache成本纳入耗时。这样能定位长草稿的浪费和小模型的geometry代价，并按各表原始TPS重算同分母速度比。

### FlashMesh：设置与条件

约100K ShapeNetV2/Toys4K及获许可私有资产，过滤面数>10000；测试为训练外ShapeNet500和gObjaverse500。16 H20训练，0.5B/1B/Mesh-RFT/2B变体为3/5/5/10天，lr8e-5。H20测TPS，默认面/点草稿18/15；Mesh-RFT基线只复现hourglass骨干，不含M-DPO。主表、消融表与大小模型保持各自参数和分母，完整每对象响应时延、分辨率及采样策略另计。 Fig5在D=2的例子中按连续匹配段接受，验证后的新main/后续draft随下一次pass推进；正文latest-match表述与first-mismatch、随机sampling及fallback规则需在同一实现下对应。固定reference point cloud、输出坐标量化、temperature/seed和生成token数，再记录每次draft/修正/验证与cache更新成本。

适合兼容hourglass token层次的原生网格生成加速。参数增大和共同训练与草稿机制共同作用；小骨干质量回退及过长草稿降速提示应按容量调参。几何修正与causal验证有实际价值，精确保持原始骨干采样分布还需给出完整接受/拒绝与采样规则。bbox/CD/HD不能直接保证连通性、无翻面或语义可编辑性，固定输出规模后再测端到端成本。 选择draft长度时同时约束model容量、坐标量化与完整mesh大小；局部shared-vertex修正后还需测重复面、退化三角形、连接性与orientation。对joint-trained backbone、固定backbone的sampling分布、最终geometry提升分别设比较端点。


## 观测、功能与相机接口

- 将观测增加与生成先验分开定位：[Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)把RGBD融入voxel后生成遮挡面并预测功能，active camera再获得新观测；[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)生成canonical对象与UV对应，再按恢复相机注入图像特征。固定起始view、输入mask/depth/camera来源及对象/query IDs，分别测可见面误差、隐藏面completion、functional localization和新view后的收益。以相同camera/heatmap比较mesh与voxel visibility，保存crop/de-crop及solver退化状态，并把每次观察编码、重建、grounding、候选view评分和场景配准计入预算。

### Affostruction：设置与条件

重建训练用3D-FUTURE/HSSD/ABO和Affogato train，以Affogato train替换有来源重叠的Objaverse-XL；affordance仅用Affogato train。训练1M步、8A100、batch8/GPU、AdamW lr1e-4、10%无条件dropout，每轮随机1–8view。Toys4K评1250对象，Affogato partial只用首RGBD；complete输入GT形状。主动view用Furnitures test子集，初始view按GT热图可见性最低选择，再比较预测热图、随机和固定轨迹。RTX A6000时延分重建/affordance；论文重建5采样步对TRELLIS25步。 论文active-view的初始相机按GT heatmap最小visibility选出，随后用predicted heatmap选view；它定义困难起点的评测组。release默认voxel raycast，mesh backend另选；Blender c2w翻转索引1/2的列后求逆为OpenCV w2c，intrinsics按FoV归一化。 release README的affordance默认50 steps、CFG1.0、noise scale0.1和zero negative condition；论文Table4的5 steps属于reconstruction，对TRELLIS25。分阶段记录seed、noise和采样器参数再比较耗时。

适用于已知相机和RGBD的对象中心补全及功能区域预测；多对象演示依赖SAM3D拆分，并未联合验证多视主动捕获。固定voxel域约束条件token上界，逐view DINO编码和投影仍随观测增加。论文用mesh渲染热图选view，release默认voxel raycast、mesh为opt-in；有限采样射线与mesh表面差异需固定后比较。release README另报重建36.27和partial11.56，与论文32.67/9.26分列。遮挡几何误差会传播到功能热图，错误初始热图也会把后续观察导偏；机器人抓取成功需独立评测。

### CUPID：设置与条件

主评测Toys4K约3K合成对象、GSO约1K真实对象；按深度/相机反投影GT点，完整3D方法只渲染可见深度形成点集，再用MoGe scale–shift对齐。VGGT额外用GTmask，条件单列。输入一致性按方法的估计相机重渲；OpenLRM/LaRa用GTintrinsics。完整3D量化在Toys4K绕竖轴均匀4view计算CLIP，pose-conditioned消融区分GT粗几何/pose与第一阶段采样。主文未列精确train/val拆分、训练GPU/步数或同硬件端到端时延。场景/多view扩展主要为定性，后续GenSfM结果另列。 固定release在camera decode前把voxel中心映射为(coord+0.5)/resolution−0.5；默认DLT、可选EPnP。UV support默认复用structure occupancy，若不足10 activated voxels就按0.05步长放宽logit threshold；这保证数量下限，solver的几何rank与异常对应处理另测。crop后相机在最终返回前de_crop还原，像素归一化、crop参数与K/R/t一起保存。

适用于具对象mask的单图完整形状生成与相机联合估计，mask边界、偏中心synthetic训练及外观烘焙光照影响真实输入。场景组合仍依赖MoGe全局pointmap和逐对象相似配准；主文occlusion-aware训练与固定release README仅支持non-occluded assets的接口限制分别保留。release默认pose_solver=dlt，可选epnp；对solver分支、RQ符号、异常对应及退化情况固定评测约定。4view CLIP和可见点对齐给出语义/可见面证据，隐藏面真值与材质解耦需独立协议。


## 骨架组合、失败总体与最终mesh

- 将结构控制放到最终mesh上验证：[Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)先用骨架和skinning定位可组合区域，在compact latent连接后再按编辑图像重新生成detail。固定source资产、骨架和未编辑区域，分别比较support坐标、latent变化、world-coordinate mesh误差、接缝及多view外观。按同一case保存每个stage的成功/失败flag与调用成本，可同时识别几何漂移、上游失败传播及remote编辑带来的预算变化；module边际失败率通过交叉表合成pipeline率。

### Muses / Skeleton-to-SLAT Composition：设置与条件

TRELLIS CFG5.0/25采样步，Puppeteer block depth1，Qwen-Plus与FLUX.1 Kontext；单RTX A6000声称单例低于1分钟，缺逐阶段/远程服务计时拆分。自动指标随机30样本；60名志愿者对10例选择视觉/文字偏好。稳健性每复杂度100骨架，关节数<25/[25,40]/>40和degree≥3节点数<3/[3,5)/≥5分层；分类和LLM失败分别统计，缺共同失败交叉表。 分别固定source assets、skeleton初始化与part labels，再比较LLM布局、skinning、16³/64³插值、image editing和最终SLAT refinement。记录每阶段成功条件、重试次数、生成/人工装配输入和remote调用耗时，保留A6000 under1minute声明的原计时范围。

适合已有可用源资产和骨架的创造性组合；抽象无骨架对象、源模型失败和骨架初始化失败限制覆盖。固定SLAT坐标后重生特征仍经过decoder，需独立检查顶点/接缝保持与真实可动性。人评10例和自动30例支持有限比较，OmniPart人工装配与其他基线的输入/人工成本需分别计入；训练免适配与预训练模型调用、源资产生成和远程编辑预算分开。 Eq8在已有coarse voxel位置重新生成detail features，随后仍要decode。固定support、渲染图像结构保持、mesh vertex/normal/边界对应是不同层面的约束；通过同一组edited/unedited regions的world-coordinate误差、接缝和多view渲染检查最终编辑保真。


## 数据扩容、独立总体与任务收益

- 让数据扩容落实到独立实验单位：[M3DLayout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)增加small-object布局密度时，固定source、house/room、object-count和retrieval/rendering，并给CLIP与FID/KID各自的有效样本数；[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)从同一depth parent扩展纹理时，将兄弟样本整组划分，再分别改变mesh、shadow和texture域。这样可以比较新增几何/布局多样性、视觉域变化与任务收益，实机再按category分列detection和grasp的分母。

### M3DLayout / Text-to-Layout：设置与条件

正式CVPR版21367布局/433842对象；三个来源分别计算FID/KID，同1500提示用于各法，检索与渲染策略也影响分布。人评42参与者/15场景/3类房间，6项1–5评分。正文把精确train/val划分、完整预算和数据消融转至另文，当前主表不补造细节。固定commit配置给120扩散槽、AR长度121、1000训练时间步和v参数化、loss_iou=true；这些配置与正式epsilon目标的实际运行关系分开，未测碰撞率。 训练入口把同一dataset配置分别与train_data和val_data合并；验证sampler的shuffle=false只控制顺序，随机description rewriting和small-object filtering仍由dataset开关决定。固定评估样本及文本，分别关掉或记录augmentation，再比较布局密度与文本匹配。

适合结构文本条件的室内OBB布局与小物体分布建模；渲染FID改善、IoU损失开关与真实物理可行性分别验收。原始划分ID、跨来源重复和测试统计未完整公开于主表，完整预算未知。release全局增强设置传入train/val loader，含随机小物过滤和描述抽样；固定评测开关、seed及有效pair数，再比较密度和CLIP。论文规模与仓库scene/room/house清单不互换，源码MIT不扩展成全部数据/权重许可。 正式epsilon目标与release的v配置、不同normalization stats、augmentation开关及渲染retrieval版本需要对应到同一实验配置。先按source、room/house和object-count分层固定test IDs，再报告FID/KID与碰撞/support指标，可定位密度分布改变和结构质量各自的贡献。

### GenNOCS/GenOmni：设置与条件

每类100深度模板×10纹理形成1000输出；GenNOCS6类6000mesh/600K图，GenOmni153类153Kmesh/1.2M图。主表100K图的5个数据消融用DualPoseNet测REAL275；完整数据+refinement的58.49另列。抓取只选每类100、共600mesh训练，比较native/randomized纹理的交叉条件。实机36unique对象/108pose估计，检测与grasp分别给百分比，真实抓取试次分母未知。筛图<10min/类与完整NOCS约2h人工分别保留；image→mesh<1min与全流程约3min/资产是不同计时范围。 Table5的约100K-image对照先固定DualPoseNet与REAL275 test，再分别改变mesh来源和shadow。texture训练/测试跨域实验保留native→native、random→native、native→random、random→random四格；真实抓取按category另列attempt/success和detection条件，避免把108 pose estimates作为所有grasp分母。

适合类条件对齐资产和任务数据生成；预训练模型、人工筛图与真实背景均属于输入条件。1000输出共享100深度父模板，数量不等独立形状样本。本文全数据、100K消融、仿真纹理交叉和实机百分比不混用；87.8%属于仿真。朝向标准、父模板划分和真实grasp分母约定限制泛化比较。 real laptop在两个custom模型detection100%而grasp0%，可将定位成功与可执行抓取分开诊断；每类样本数、几何质量、碰撞proxy和gripper约束共同决定此结论的适用范围。对齐率需要明确rotation tolerance、对称处理及独立parent分母，才能与下游pose/grasp成功率比较。


## Frontier约束、版本配置与资源转折

- 把拓扑约束、历史访问和推理成本逐层对照：[MeshRipple](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html)用BFS frontier决定root，再以反向共享边限制新face，NSCA通过compressed、selected和local三路历史提供context。固定量化、root sampling、干预开关和cache路径，分别测edge attachment、非零面积、边界/自交以及完整生成耗时；对相同context/window比较显存与kernel时间，可识别稀疏注意力的长度转折点和局部几何约束各自的收益。

### MeshRipple / Frontier AR：设置与条件

约300K多源、500–20000面/组件和相交筛选，256bin、100类root头、[4,4,9]hourglass；40960点选16384条件点，1000面窗/20000生成上限，16A800/16天。artist300GObj+50Toys+50ShapeNet，dense500TRELLIS；距离1024点，消融128个5000面mesh，Table4资源表平均128迭代且窗长随规模变。 固定代码的root head先屏蔽超过当前可移动范围的offset，以temperature1/top-k1/top-p1取值；face坐标的提供配置为temperature0.7/top-k50/top-p0.95。wr_fix函数默认true，而该full-attention配置给false；开启时近期不合约束argmax比例>0.01会触发root移动干预，1000-token错误窗口和实际调用参数需随checkpoint保留。

FIFO frontier可能超过固定局部窗，NSCA历史检索提供额外上下文，任意拓扑完整性仍需独立检验。短上下文稀疏kernel省显存但更慢；100000资源测试与20000训练生成分别解释。图生含上游TRELLIS，场景示例分壳与家具；1024距离点可能漏局部缺陷。 16 A800×16 days给出256 GPU-days；与DeepMesh的128 A100×4 days=512 pretraining GPU-days及另列DPO比较时，硬件/利用率/训练阶段需一起保留。作者提供full-context10K与NSA20K两个profile，并说明NSA推理cache路径的速度条件；固定模型宽度、quantization、root干预和cache实现后，才能把resource table与实际推理延迟连接起来。


## 外观监督、Visibility Prior与版本协议

- 让二维监督和几何可观测性各有对应检验：[Photo3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)从增强multi-view图像学习外观，固定同一geometry再比较texture、input/novel views和relighting，并分别标注patch matching目标；[ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)用GT-visible查询组织training tokens，生成时采用统计分组。将visible/hidden误差、camera对齐、原始components与模型感知分数并列，训练效率再按token阶段、batch和实际step time核算，可比较外观先验、可见对应和未见几何各自的收益。

### Photo3D / Photo3D-MV：设置与条件

8 H20、AdamW。TRELLIS1.1B训100K步、batch1/lr1e-4；TexGaussian的Objaverse预训练文本模型训10K步、batch5/lr4e-4；Step1X纹理模型10K步、batch1/lr1e-4。输入输出512×512，DINO matching升到1024。测试从GSO/OmniObject3D/DTC审美筛400资产，另ImageNet审美筛1,000图，经Gemini-2.5-Flash抽取完整前景、BLIP-2生成描述。20人按1–5真实感评分，表注明每方法20对象；具体试次分配、训练batch全局/每卡、GPU小时及新图API成本未列全。 比较TexGaussian与其增强版时固定Step1X-3D生成的同一geometry，再改变texture训练；TRELLIS则同时更新flow与3D decoder，Step1X texturing保持2D decoder冻结。release示例还区分decoder checkpoint和可选DINO注入，记录此输入条件与正式训练配置的对应。

四视图合成增强提供有限可见监督，背面/遮挡、完整纹理和PBR真实参数需独立证据。DINO最大匹配可容忍结构漂移或多对一对应，CLIP crop也依赖teacher语义；用固定几何、源输入和可见mask比较收益。ImageNet审美筛选及Gemini前景补全、增强teacher偏好影响泛化，需单列原始照片/未见类别。保留不同训练范式、batch口径和decoder更新范围，KID按显示精度不变的结果不写成所有指标同增；训练、图API和纹理烘焙成本分别计量。 正式单向patch目标与release greedy配对分别解释；release可按近白色foreground规则筛patch，训练ID切分、loss权重和对应checkpoint决定实际优化总体。对外观realism的收益，分别检验输入/novel views、未见geometry和relighting；完整surface/PBR正确性需要相应真值或受控测量。

### ViLearn / Visibility Learning：设置与条件

AdamW lr0.0001、32 A800、BF16。0.39B消融用270K样本约8天，1.1B规模用1.1M样本约17天，同规模baseline保持训练条件。消融token进度为256(0–20K步)→1024(20K–40K)→2048(40K–110K)；大模型80K–110K再到4096。评测1,100输入图=Hi3DEval510+AI590；可见分组在数据准备中预先计算，训练与预处理/大模型上游成本分计。全局batch、完整数据划分/种子与总活跃GPU小时未列全；比较到达特定指标的训练步数。 25K时处于1024-token阶段，110K时为2048-token阶段；在scaling末段进一步用4096。110/25=4.4是不同progressive阶段到同一指标阈值的step比。报告每段实际batch、平均step time、VG预处理和已消费samples/tokens后，可再求wall-clock或训练FLOPs成本比。

训练visibility由GT几何和相机提供，而推断固定比例不保证每个token对应真实可见表面；对遮挡重、截断、多物体与不同视角单列性能。RoPE同类dot product保持，跨类Q/K可增可减，经验attention减弱不当逐项数学保证。IS-AS在512视点取优可掩盖输入姿态误差，MoGe法线和learned GP/GD judge也各有偏好；另用固定相机与真实隐藏几何核验。对齐预处理、token进度、batch、单位步耗时后比较训练效率；公开表中的步数优势与相同墙钟训练预算分别保留。 固定first-third分组是generation的visibility prior；用不同遮挡比例、前后面和token数的条件采样，检查visible/hidden重建误差及比例偏移。其适用性由training cameras与形状分布共同约束，不能由总体IS-AS最大值单独确定。


## 城市扩展、空间状态与运行条件

- 将城市内容生成拆到可核对的空间状态与执行条件：[Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)在有限grid候选上组合signed distance与neighbor语义，再合成新tile；[MajutsuCity](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)把layout/height转成instance资产和material layers。固定grid尺度、footprint/height、geometry backend和review开关，分别测新增指令、道路连通、边界/碰撞和render偏好；沿同一city保存原有资产变化与每步调用预算。这样能比较规划、形状条件、视觉反馈和扩展各自带来的收益，AQS、TrueSkill与CV各自保留其分母和量纲。

### Yo’City：设置与条件

100城市文本prompt，30%人工/70%GPT-4o；GPT-4o规划、GPT-Image-1编辑、Hunyuan3D API转3D。比较TRELLIS/Hunyuan3D/CityCraft/SynCity，同prompt测VQAScore；GPT-5及10人对5视觉维度成对评胜率，每比较重复2次。分层规划消融与单阶段共用同one-shot示例。扩展量化为5城各4次任务，沿global city prompt评每步VQA，较长扩展例仅定性。完整API费用、生成/重试次数、端到端时长、场景/裁判抽样及误差条未给全。 Figure5为5条city序列，各含step0与4次扩展，即20个新增步骤、25个city-state分数位置；保留city内相关性，按city汇总。produce/refine/evaluate每轮调用数、失败终止规则和并行度与后续串行扩展分开记录，给出完整source-to-city时长与费用。

有限BFS候选集使有符号距离目标可求argmin，候选边界/格距/关系权重和λ会改变选择；语义相似度只提供上下文代理，不能保证功能邻接/污染隔离等约束。VLM反馈是渲染检查，生成资产还需独立几何/碰撞/通行验证。100prompt/5城4步规模、API版本与重复裁判的相关性限定泛化；持续扩展需要逐步累计漂移、局部失败率/资源增长和全链预算。并行grid生成与后续串行扩展、图像编辑/转3D调用应分别计时。 初始多grid并行生成和交互式逐步扩展采用不同依赖结构；长序列按新增grid数、原有资产变化、道路连通和重试增长分别验收。基于render的self-critic先提供可见质量反馈，隐藏结构与真实导航可用几何检查或任务执行单列。

### MajutsuCity / Layout-Asset-Material：设置与条件

layout/height为512×512，AdamW lr1e-5、4 A100/100 epoch/global batch128；两阶段均DDIM50step/CFG9.0，生成在单A800。案例所有3D资产用Hunyuan3D，其他生成器用于数据资产库，条件分开。布局对InfiniteGAN/CityDreamer/CityCraft比FID/KID/IS；场景对CityDreamer/GaussianCity/UrbanWorld/CityCraft，以GPT-5和20人评SVC/SRC/MTF/LA。AQS为1–10绝对分；RDR每图至少10成对比较，再用TrueSkill汇总。完整测试数量/拆分、各阶段调用/延迟/内存与评审不确定性未列全。 固定release配置为Omni shape backend、50个surface points、seed42和最多3次VLM尝试；CLI的VLM review需显式启用。提供的wrapper把enable flag及attempt数传给下游，cache/skip-existing与overwrite改变实际运行stage。保存每个building的输入、启用开关、重用状态和重试/失败分母后比较总成本。

语义layout/height与形状条件约束生成范围，VLM校准阈值/循环需与真实几何偏差区分；资产相似变换与平面路面不能直接保证复杂地形/交通拓扑。生成器、材质和API串联的总成本、长编辑序列稳定性与约束成功率仍需按条件测试。AQS/RDR主要反映渲染评价，排名反转保留，图像级重复与区域/资产泄漏控制需明确。公开作者源码的LongCLIP/ControlNet与pipeline包装范围、上游生成器和独立编辑代理接口应分别记录。 论文的case-study Hunyuan3D和optional point-cloud策略，与release Omni+2.1 Paint/50-point profile分别记录；image-only兼容路径和可选review同样影响观测与计算预算。LongCLIP wrapper保留768→1024 projection为可训练参数而冻结encoder；该实现接口仍需对应实际训练checkpoint和数据split。


## 可见特征、体积先验与量测状态

- 对照输入prior、生成状态和量测状态，才能定位三维约束的作用位置。[Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)以单view轨迹监督diffusion feature，再将可见投影与Hex-plane结合；时间颜色和几何head提供独立的外观与运动自由度。[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)通过image-specific inflation与noise level控制体积先验保留程度，量测时的fill/closing又会改变空洞和连通域。比较时保存同一asset/input、camera/mask、原始几何与量测几何，联合报告动作幅度、局部结构、语义和失败率，按完整stage预算解释收益。

### Track4DGen：设置与条件

Stage1每动画16帧/4视，20 epochs、16 H100约12–14小时，25采样步；论文batch1024=16动画组×4视×16帧，不当1024独立对象。Stage2先750重建迭代再250次SDS/ARAP，单A100每对象约40分钟。视频测试过滤训练重叠后Diffusion4D305对象；4D评测Sketchfab28和Animate3D20资产分列。 按固定asset/prompt/camera/time/seed配对，分别开关tracking losses、diffusion feature与4D SH，并记录实际可见投影数。Stage 1的16 H100×12–14小时折合192–224 GPU小时；每asset约40 A100分钟属于Stage 2。训练、tracker轨迹预处理、静态asset照明烘焙、25步video采样与逐asset优化分别计时。

轨迹对应监督针对每视图的时间点，不直接提供跨视角三维真值对应。输入静态资产和4D逐对象优化构成主要条件与成本，时间SH可改变外观而不改变几何；图像一致性不替代几何/物理评测。保留动态强度、外观与语义的取舍，遮挡可见性过滤和原资产保真需单测。灯光烘焙数据与可重光照材质区别对待。 visibility来自投影/遮挡测试，tracker给出单view时间轨迹；用held-out camera、遮挡再出现、静态asset保持与3D轨迹/接触检查评价后续动态资产。时间颜色可吸收外观变化，联合报告geometry轨迹与关闭时间颜色后的render，区分颜色适配和形变贡献。

### REVIVE 3D：设置与条件

训练自由插件，默认global/local inflation c=1.5、t0=0.8、guidance7.0、50步。作者在RTX6000 Ada上报告约3分钟/图，Stage1约2分钟、Stage2约1分钟；分割、backbone和上游预训练资源分别计量。新收集2,232张平面图构成困难测试集，Art3D约100图用于额外分析。用户研究51参与者，对10随机困难图的6方法旋转展示按Quality/Volume/Details作5级评分；附录报告918 individual ratings，参与者到图像的分配未完整列出，保留原计数。完整参数选择集、重复种子及置信区间未报告。 将global/local c、初始noise、backbone、mask与seed作为联合profile保存。对同一input和mask比较prior、refined mesh及量测修复后的mesh，登记Stage 1/Stage 2各自时长和网格状态。51人、10张image、6方法、3问题和918个reported ratings沿用各自计数单位，participant×image×method×question分配表另行核对。

轮廓、部件mask与backbone共同决定结果，背面/凹部属于先验驱动的合理生成；2,232图没有3D真值，难例筛选限制总体外推。体素补洞和最大分量处理改变测量对象，需报告原mesh与修补mesh的孔、组件、薄结构存活率；低NA并不保证局部结构正确。平面卡通可能被预训练模型拉向写实风格；3分钟与50步是所述硬件/流程下成本，backbone、mask和数据许可需分别核验。编辑分支定性结果与100样本编辑基准的定量结果分开比较。 几何构建阶段排除内部空洞，量测fallback阶段执行hole filling；分别保存prior/原始输出/修复量测几何的空洞、连通域与薄结构。按backbone和输入角色家族分层，锁定mask filtering、render和point sampling协议，评价先验可控性与完整mesh可用性。


## 偏好与梯度怎样通过数据接口进入三维生成

- [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)把最终资产偏好重新编码为结构训练pair；[Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)把评估器词梯度用于扩写和教师选样。两者都在数据接口传递反馈。比较时对齐原始prompt家族、有效pair与完整生成/编码预算，再用独立judge、部件关系和几何有效率检查反馈转移的收益。

### Circular-DPO：设置与条件

DreamReward初始1,000提示×每题9个排序资产，按同prompt高低名次取pair。离线固定数据上的一轮GL→资产重采样→GS优化，未评估无限多轮自改进。测试100prompt：30来自3DRewardDB，70由Gemini2.5Pro基于全库扩写；语义独立性需按来源/族去重。20位有3D建模经验参与者各评6个随机资产，按5维作5级评分并选总体偏好；120个参与者–资产评估不是120个保证唯一资产。所读正文没有完整硬件、训练时长、具体pair数/过滤保留率或不确定性区间。 w2=σ(reward gap)/E_D[σ(reward gap)]进入βT乘子的logsigmoid内部。保存归一化使用的D、过滤前后样本、βT及margin分布；同一D上的平均权重为1这一条件，与当前batch或过滤后子集的平均值分开核对。比较循环反馈时匹配两阶段更新量、解码/voxelize/encode次数与保留pair数。

优化模型的样本仍要经过外部reward筛选，正负质量差不能由模型身份直接保证。w1保留率、w2所用归一化数据域、视角/渲染和训练预算影响可比性；固定离线一轮的结果不能外推无限循环收益。测试扩写来自全库，需核查语义重叠及judge偏好；69%人评的试次分母和评分依赖需保留。仅末阶段DPO可降IR，MVDream亦无全部指标领先；负reward的正文相对提升百分比与表值未桥接，比较保留表中原始值。

### Semantic Bias Mitigation：设置与条件

MATE-3D160prompt分8类overall质量，T3Bench300prompt分单物体、带环境单物体、多物体3组。T3评测512×512渲染，5焦距3.0/4.0/5.0/6.0/7.5；A6000-48GB上采用TRELLIS训练策略。表4完整100%样本/4扩写约25h，100%/1扩写13h，低分或梯度hard50%/1扩写10.5h。时间涵盖合成样本与微调的报告设置，不是单资产推断；具体训练pair数、步数、采样seed、人工筛选工作量及评测prompt隔离未列全。 对相同mesh构造最小文字替换，比较评估器敏感性；另以固定seed和生成预算实际改变prompt，检查局部部件与关系是否改变。将保留wh/wl、GPT-4扩写、人工过滤、CFD教师、HPS选样和student微调逐阶段登记，测试prompt及其扩写同属一个source family划分。

梯度代理依赖评估器和当前生成样本；ϕ未知时无法单靠平均质量或词梯度估计绝对统计偏差。提示扩写、人工筛选、CFD教师、HPS选样与微调共同改变训练分布，需固定样本量/预算作模块比较。评测与增强prompt的隔离和语义族交叠未核独立划分，评估器也与优化信号相关。25h学生在表列4组仍低于20h直接教师，适合考察偏好迁移/部署摊销而非整体成本支配；新增调用、资产编码与人力应计入全链成本。


## 场景输入与跨尺度层级的比较条件

- [SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)将遮挡补全的canonical资产与场景pose分开；[WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)把新细节加入native-scale surfel层。比较时保留输入支持的几何、生成的新内容和最终可见层，分别检查位姿/支撑、跨scale漂移与render透射。层级状态和多view按原始scene/source聚合，生成、优化与浏览各自计时。

### SceneMaker：设置与条件

去遮挡10K masked/text/target三元组，1K验证图/500余类别；图由GPT caption+FLUX生成，再用cutout/直角crop/brush模拟遮挡。室内MIDI3D/InstPIFu按roomID合并20K scene、1K留出，pose从零25K step；混入200K开放scene训练40K step并留1K开放test。每训练scene2–5物体；6/9物体仅图示泛化。GT mesh用于pose attention消融以隔离几何误差，Complete points为额外观测上界。主文未给全训练小时/GPU、种子及几何采点/阈值。 Table3比较同时包含25K步室内训练与40K步混合训练两个profile。保留各域的room/scene/asset ID、实际更新数和采样比例，再分别测试数据覆盖与训练预算。Table5的GT mesh和complete points各自构成输入条件，逐项与最终预测几何流程对照。

去遮挡与单图3D补全学习合理先验，隐藏真几何需独立观测；混合开放数据的室内代价与开放收益一起报告。pose归一、估计depth和mask误差向布局传播；2–5物体训练之外的泛化仍需定量密集场景测试。GT mesh/完整点上界与最终pipeline拆分，局部attention的IoU例外保留。作者发布版声明Flux Kontext+Step1X-3D上游配置，所附pose YAML为16层/50step/sep_both；正文架构图24层与实验生成器配置按版本分别记录，端到端时间/显存/模型调用成本仍需补全。 将正式24层框图与固定release的16层、50步、sep_both配置分别保存，attention dispatch及实际checkpoint对应后再解释消融。release的去遮挡/geometry上游选择和depth/mask误差同样改变最终场景，完整评价应联合记录输入保持、碰撞/支撑与任务成功。

### WonderZoom：设置与条件

8输入图含6真实/2合成，每图4新尺度共32新scene，E0到E4是同一层级序列；各法固定camera path与prompt。每新scene在9个sudoku式novel views测CLIP/感知质量；200个2AFC结果分zoom准确/视觉质量/prompt匹配，不当200独立scene或200人。对WonderWorld/HunyuanWorld/Gen3C/Voyager用官方实现，但3D与video输出接口不同。正文未给完整生成GPU/深度微调/新层迭代/调用与多尺度最坏预算，生成seconds和渲染FPS分开。 固定renderer的filter_scale、weight cutoff和focal mask后，沿scale边界测opacity、颜色、深度与有效primitive数。旧surfel保持、depth estimator微调、新surfel优化与辅助view生成各有成本；浏览器展示器和原生scale-aware renderer采用不同实现，演示FPS与论文Table3分开。

新细节受生成先验驱动，粗深度误差可传播到fine-tune/分段注册；单图和生成辅助视图的背面真实几何需独立观测。原层不重优化仍有深度微调/新surfel优化，62.1s生成与97.2FPS渲染对应不同步骤。log opacity和为1不单独保证alpha合成颜色/透射严格不变，需测多层排序、细节跨边界和新层数量增长。8源图/4新尺度/32状态与相关view样本限制长期无界推断；记录全链模型/视图/步数和内存增长。


## 生成表示、观察条件与score更新



### TRELLIS / SLAT：设置与条件

约500K Objaverse-XL/ABO/3D-FUTURE/HSSD资产，GPT-4o caption，每资产150渲染视图；CFG drop0.1。Basic/Large/XL总参数342M/1.1B/2B，XL用64 A100 40GB、400K步/batch256，lr1e-4。论文推断设置CFG3、50步；固定源码有结构与SLAT独立sampler参数，记录各阶段配置及调用数。Toys4K量化，外观默认Gaussian、几何默认mesh；人评用68文本/67图像AI条件、超过100参与者。 Table4逐阶段对比将当前阶段设为Large，同时固定另一阶段XL，结构与局部生成的消融各自解释；Table5的B/L/XL整体容量比较独立报告。记录两个sampler各自的时间坐标、步长符号、CFG和实际调用次数，再合计结构、SLAT和输出decoder时间。

适合多输出表示的原生资产生成及局部latent编辑。共享SLAT仍需专用decoder和结构/局部两阶段采样；Gaussian半透明外观不等完整物理PBR或透明mesh材质。固定latent/粗结构与全部decoder表面不变性分别测量，编辑主要定性。FD/KD随feature与renderer改变，训练数据/语义覆盖与人评AI条件要匹配；mesh有渲染监督和有限256³输出，拓扑质量需独立检查。

### MS3D / Multi-scale Latents：设置与条件

几何与纹理分训于8 A800、每GPU batch1；几何100000步/5天，纹理40000步/2天。SDF监督结合512³格心与近表面点，Dual Marching Cubes提mesh并用nvdiffrast渲染。主单图比较中MS3D、InstantMesh、MeshFormer、TRELLIS*采用Zero123++生成视图/法线，CRM/LGM沿原前端。另以GT有位姿视图做模块消融；固定24小时训练的监督比较单列。低于5秒为重建阶段，纹理模块低于1秒，外部生成前端另计。 主表采用生成多视图前端，Table2模块消融采用有位姿GT图像；将图像前端、相机对应、结构/特征和渲染监督作为独立比较轴。24小时render监督实验按其实际预算保留，表内完整配置另行列示。

生成多视图的相机、纹理与法线一致性决定后端输入质量；与真实有位姿视图分组测试可定位前端误差。Watertight预处理和连续SDF对开放薄面/复杂内部需补专门样本，层次细化的占据筛选也需检查细小结构召回。固定24小时监督比较、完整模型消融及主单图评估各保留输入/预算口径。模型支持外部图像或文本生成前端的组合，分别记录前端、重建与纹理的预算、许可及泄漏控制。

### L²-VSD / Linearized Lookahead：设置与条件

threestudio中比较SDS/VSD/ESD/L-VSD/HiFA，渲染分辨率64和256。LoRA更新步数γ=1/2/5/10及顺序诊断以汉堡提示为主；L-VSD另测学习率缩至0.1。正文一阶/高阶范数比较设η0.01；η消融0.001/0.01/0.1/1及最后层近似保持其定性设置。每迭代较VSD多1次LoRA forward，完整生成仍为小时级；正文未列完整GPU与全管线训练/生成预算，未将单步增量当总时延。

一阶lookahead为当前参数附近的局部近似，作者正文尚未给出指导此更新的完整分布目标；VSD理想梯度流的收敛条件需另行建立。主要优化诊断集中在少量提示，最后层投影省略其余层响应，复杂提示与隐藏几何需独立验证。沿LoRA方向的自动微分开销、基础score前向、渲染和全部优化轮次共同构成预算，单次额外forward不代表一次生成。复杂目标适用性按提示与视角分层，并报告随机种子敏感性和稀疏几何。

### Hi3DGen / Normal Bridging：设置与条件

法线训练结合真实域数据及从500K DetailVerse资产渲染的20M RGB-normal对；几何训练用170K清洗Objaverse及700K DetailVerse资产。LUCES-MV评法线，生成几何从22视角渲染法线。3D人评源为300×6生成：50普通用户评100×6抽样，10专业人员评20×6抽样，图像、方法、参与者为不同单位。Dora仅比较项目页示例，其余公开/商业方法的可用输入、采样和训练预算分别记录；正文未给统一GPU预算。

法线误差、噪声或伪高频会传给几何，输入细节的精确对齐需独立评价。频域SNR提供学习动机，监督梯度强弱由损失、噪声与网络共同决定。Eq4把条件score称作true velocity，比较时固定概率路径与目标转换。条件算例：给定自设路径x_t=(1−t)x_0+tε及标准高斯ε，在x_0=0、t=0.5、ε=1时，x_t=0.5，沿路径的速度为1，而条件score为−2；该算例只描述这条给定路径。作者模型目标需按实际路径、网络输出与score/velocity转换逐项对应。Dora项目例图、商业输出和不同预算分别比较。本文聚焦几何，完整纹理/PBR、制造与物理任务另设端点；全链成本累计法线、latent采样、解码和训练期在线渲染。

### DiffusionGS：设置与条件

物体解码深度0.1–4.2并裁剪中心至[-1,1]³，场景深度0–500；混合训练后只用相应分支微调。先32 A100混训40000步、每GPU batch16，再64 A100物体80000步/batch8或场景54000步/batch16；256²升至512²另训20000步。RGB L2/VGG19同时监督去噪及新视角，物体另有分布warm-up。评估每例1输入/10测试视图。256² A100的5.8秒对应图像到Gaussian，外部文本到图像/视频前端另计。

单图允许多种隐藏面解释，像素指标配合mesh/深度和遮挡分层评价；混训的视图重叠筛选与双深度范围限定泛化设置。比较DDPM时固定同一alpha_bar约定：正式稿高斯分布的条件均值写为sqrt(alpha_bar)x_0，采样表达使用alpha_bar x_0。给定alpha_bar=0.25、x_0=2的条件算例，两者均值分别为1和0.5；噪声日程、符号约定和目标转换需明确对应。后续作者Open-DiffusionGS属于重新实现并重新训练的独立版本，其配置、速度与实验按该版本解释；原论文表格另按原协议评价。所选实现覆盖扩散、解码器、renderer和pipeline，完整训练配置、数据条件与环境设置分别核对。

### ProlificDreamer / VSD：设置与条件

一般1粒子、资源限制最多4；2D隔离实验用恒等render并另测8粒子。时间从U(0.02,0.98)转U(0.02,0.5)，VSD CFG7.5、SDS100。100提示各渲染10视图共1000图，方位均匀、俯角30°；参考为50步DPM-Solver++各提示500图、共50000。25提示多粒子比较每例随机选1粒子。源码README三阶段示例为25000/15000/30000步、约27GB/<20GB/512²纹理，4粒子例100000步；这些入口预算与论文结果分列，端到端预算将调度、底座推理和全部阶段一并计时。

分布空间梯度流、精确render-score及收敛的理想条件，与有限粒子/有限LoRA更新分别评估；图像分布匹配还受多视相容性和相机采样约束。生成耗时为小时级，复杂提示与Janus仍会失败。teacher-FID反映底座外观偏好，原论文图的人评不构成同一重跑预算。作者代码提供LoRA、score接口、NeRF字段与main等组件，训练调度、依赖、数据及模型分别配置；整套生成的显存和时延按阶段核算。


## 历史保持、latent端点与部件对应



### Wayfarer / Consistency-driven Expansion：设置与条件

每步候选距离为当前非天空中位深度的1.5/1/0.5倍，最多2轮修复；新Gaussian若侵入旧径向深度0.9倍以内则删除，旧远场PSNR下降阈值1dB。24合成输入各扩一步、12户外子集，同一路线/相机评；每段13位置×4朝向、8侧向held-out相机与输入相机。5长路线输入按各方法适用路径，在初始非天空中位深度归一距离上匹配；近段0–3、远段3–10。报告生成/检查/优化/修复的全部调用，统一硬件与端到端成本表未在所读范围给出。 magnification以此前观察同一表面的最近camera距离除以新camera距离，0.8/2阈值分别控制keep、detail与create区域；paste-back还要求深度相容。world check以更新前的既有world为保持参照，0.9 radial-depth pruning同时用于初始化和densification后。

新区域主要由无参考外观和VLM判断评价，表面真值与动力学需另建测试；长路线距离匹配与同路径评估提供不同条件。修复提高外观时可能降低旧视保持，小步增加全景及优化调用，需同时比较覆盖、质量和总预算。遮挡/深度误差影响自由空间剪枝；固定PSNR阈值也依赖旧表示质量。复杂光照的跨位置阴影仍会不一致，外部生成器/检查器版本和人评聚类应固定，预印本结论按具体v1协议解释。

### ContiStyle3D / Bilinear Latent Surface：设置与条件

冻结TRELLIS.1 image-large，种子20260626，稀疏结构/辅助SLAT/纹理采样8/8/80步；两个颜色端点各Adam30步，学习率0.015、梯度clip1.0。记录设备RTX6000 Ada48GB，解码损失体素16³。调色目标和保持锚点在分支拟合前固定，共享初始化经纹理方向投影和RMS重标定。归一化、平滑邻域、调色板空间分配和部分损失子项未完整定义；冻结模型仍有逐实例生成/优化成本，未报告完整时延。 regional routing的appearance groups用归一化patch descriptor、luminance、detail和图像坐标构造，attention keys/values沿原encoder tokens。两支color fitting固定各自carrier-relative target和preservation anchor，冻结weights的设置仍含每实例采样、30次Adam与decoder-loss成本。

共享稀疏支撑固定坐标索引，解码几何仍受latent影响；软保持损失和投影仅约束所观测方向。四角双线性插值的混合导数K描述latent有限差，感知单调性、跨轴漂移和多视图深度/轮廓保持需实测。10三元组仅1内容，120生成三元组与另一bull定性网格不能扩大该量化样本。载体相关拟合需与共享残差、直接颜色赋值、固定几何Gaussian颜色优化在相同调色达成度下比较；PBR材质分解和物理光照变化另设任务，完整实现定义及重复种子/运行预算仍需补充。

### Hi3D 3.0 (Twinkle3D)：设置与条件

18页v2以33个production请求单图比较Hi3D3.0/2.1、Meshy7、Tripo3.1和RodinGen2.5，均取当期最高几何分辨率。训练步时间由约10分钟到10秒、约60×是千GPU规模同报告声明；未给完整硬件/批量/总预算，不等单卡推理加速。AE隔离比较2对象，单stage对双stage512³ refinement比较3输入，均属定性示例，缺预算匹配的因果消融。 报告2048³表面表示、最高300K geometry tokens、千卡量级训练step时间和single-stage生成分别属于表示、容量、训练吞吐与pipeline分解四个端点。单独记录模型采样步数、推理硬件和AE/生成器消融的输入与预算。

高分辨率、闭合提取和对象细节是不同端点；闭合mesh不自动具备可编辑拓扑/正确UV/物理参数。稀疏公开架构细节、缺训练预算和测试筛选ID限制复现与归因；法线参照/pose过滤/VLM rubric各带条件。首面Hi3D Team，末页25人分4 core、18 contributors、3 leaders，与元数据个人署名分层保留；首稿2026-10-08、所读v2为2026-10-24。

### SAM3D-Part：设置与条件

12页v1，mesh采81920 points=40960 uniform+40960 curvature，4096 anchors。Stage1为24-block DiT，16³ occupancy/XYZ latent解码至64³；Stage2 SLat细化。8张H100训练Stage1 60k、Stage2 40k iterations，全局batch128、AdamW峰值5×10^-5；XYZ VAE另70k、学习率1×10^-4、TV0.01/KL10^-3、EMA0.9999。推理单H100 fp16，Stage1/2各25/12步；profile batch1、2次warmup后10次均值。 Stage1 profile固定H100/fp16、batch1、25步和CFG，2次warm-up后取10次mean；full mesh encoder、Stage2的12步及交互cache更新另计。保留9位署名与作者v1中的SIGGRAPH Asia2026引用/DOI对应关系。

薄于64³voxel的藤蔓/灯架、ShapeVAE瓶颈及重叠深度层会导致平滑、误层或断裂；单视角mask与学习到的轴一致性限制闭式scale/translation对齐，cache也不保证接触/互不穿插。所读arXiv v1首稿2026-09-14，含SIGGRAPH Asia2026、2026-12-01至2026-12-04和DOI10.1145/3829340.3842187的作者版会议引用。


## 修复决策、粗几何与已实现顶点



### IterCAD (Wu et al.)：设置与条件

StageI8960图-代码pairs与StageII22000修订/停止样本来自同一SFT split；StageIII4480样本与前两阶段分离。Qwen3.5-9B和Qwen3-VL-8B各阶段1epoch、lr1e-5，GRPO每样本4rollout、最多4turn。终局STOP缺code时回溯最近有效code。Eq2的state由原始正交视图和已有think/decision/code历史构成，推理期逐轮新观测的接口另作定义。Eq10以Rfinal加format/syntax/decision项组合奖励，三项权重分别为0.10/0.05/0.20，约束格式、语法与停止/修订决策。主文给出组合及各项作用；数值比较需明确Rfinal几何函数、“充分好”的STOP阈值、训练/测试ID以及推理计时范围，分别记录训练reward、执行评估和推理观测。

单CADExpert及可执行ShapeSpec扰动限定任务分布，真实执行报错、多物体装配和跨域图纸另设测试。主文state为原始视图与自生成历史，执行评估和推理期工具观测分别解释；具体reward、决策阈值与观测接口按对应版本固定。相同backbone的阶段/多轮消融用于分析训练配方和推理修订的贡献，跨模型主表按各自配置比较。99.33%执行率、IoU91.61及原文局部时延各有独立含义；跨系统计时需匹配硬件、同步和范围。

### Seed3D 2.0：设置与条件

v1为18页。几何Stage1从256 latent/256图分辨率逐步到4096/512，再高质量SFT；Stage2由Stage1初始化，加入coarse/voxel先验。推理粗mesh在512³稀疏grid提取，高精度query剪枝支持至1536³，再QEM简化/UV。CFG蒸馏先合并正负预测，再逐步把teacher2step蒸成student1step；不据此声称全pipeline单步。感知研究招募60名有3D经验raters，每比较随机15人、超过200图prompt，允许better/same/inferior；硬件、完整训练预算和采样步数未完整列出。 粗mesh重编码后的latent与GPU voxelization/morphological dilation形成互补的Stage2条件；1536³指层级裁剪后的SDF提取支持，1024³/15s指单独remeshing模块。偏好统计按prompt、rater和opponent分层，保留same类别与实际投票数。

VLM材质描述、mass/friction与生成视频运动是先验/估计，不是实测材料和动力学真值；URDF导出或单例仿真不能外推广域sim-to-real安全。缺开放训练规模/划分、模型参数/预算和充分量化消融，独立复现与机制归因有边界。首面署名ByteDance Seed，28个人在贡献页分core/其他贡献者，保留与arXiv元数据不同的署名层次。首稿/所读日期以实际v1首面和arXiv历史2026-04-22为准，ID2605前缀不改写成五月；服务release日与论文日期分开。 附录署名分为15位core contributors、13位contributors与20位acknowledgments；前两组对应28位metadata individuals，封面ByteDance Seed团队署名单列。正式论文集年月留空，版本日期依据封面与归档submission history。

### LATO.2：设置与条件

所读18页v2。每mesh采819200 surface points，1024³聚合后压到64³/32-channel vertex latent，hidden512/8 heads；V-Flow12 blocks，T-VAE vertex bins1024、width768、latent16。可训练参数V-VAE/V-Flow/T-VAE/T-Flow约320M/160M/180M/240M，VAE含encoder和decoder、冻结条件encoder排除。AdamW学习率10^-4，8张H100；两VAE分别4/1天、两flow7/2天，V-Flow有效batch256，T-Flow按vertex token动态batch。论文未给统一采样步数/全链实测时间表；partwise要逐part生成后一次或多次T-Flow，成本随part数变。 顶点数量条件以log2N经MLP与time embedding注入adaLN。T-Flow训练随机drop coarse context，编辑时可在给定顶点集合上重采样连接；双向vertex-pair logits求和再sigmoid体现边对称性。

T-Flow按已有顶点建连接，无法纠正V-Flow几何位置错误；多part提高容量同时增加独立生成和全局连接成本。图中顶点预算0.2K→4K，实际输出例如231/4235，计数条件是可调预算、并非严格精确输出数保证。拓扑一致性需独立edge/face/流形与自交测量，UV、纹理、材质和rig不在本方法生成目标内。v1元数据10作者，v2首面和元数据11作者，在Matthias Nießner之后、Wei Yang之前新增Yuanming Hu；其余相对顺序保留，分别记录作者增加与版本日期，未推断改名。首稿2026-07-12、所读v2为2026-07-20；参考表引用LATO是另一规范ID的前期方法。


## 已给几何、输出选择与拓扑端点



### SARe++：设置与条件

每物体5120 query按面积分给碎片，ShapeVAE几何encoder冻结，TriPoSG提供纹理token；Fig2将纹理分支标为可训练；监督训练100 epochs、4 RTX4090、AdamW学习率10⁻⁴。RRF在至少15片对象上再训20 epochs，每物体采8完整候选；奖励含pose/shape/contact/verify四项，主文未给全部定义/权重。推理50步Euler、最多50碎片，每片至少20 query；硬例扩预算比较用大于15片。训练奖励使用GT质量监督，推理不调用GT奖励；计量采样、刚体配准与可选第二次结构精化。

方法依赖已给碎片的几何和表面关系，评价目标是既有物体装配恢复；新资产形状分布、缺失几何生成与物理粘合另设任务。纹理合成/烘焙的不一致、侵蚀、缺片和额外碎片会削弱局部对应。奖励细节与完整划分需要配套记录，才能逐项重建后训练设置；奖励加权与forward-process目标不直接给出物理可行保证。完整训练成本、推理硬件和真实装配操作需与query预算表分开，生成式位姿采样的收益按固定输入碎片和原生/合成纹理条件解释。

### CADMAGEDDON：设置与条件

Qwen3.8-27B FP8/vLLM、温度0.2、250K context，报告运行用4GPU tensor parallel。主表每part一次尝试，DeepCAD/BenchCAD30命令，其余60；截断回复15K→30K重试另计。BenchCAD-2公开23例取最多5次最佳，Qwen Code为2次，私榜28例/四视图输入不同。Fig3曲线按GT挑预算内最佳版本，是上界；实际driver按输入mesh残差选。单48GB可容纳模型与报告多GPU质量/成本分开，MIT代码的CAD内核/推理服务条件需配套。 driver在模型声明DONE后，以连通误差patch覆盖至少1%的target surface作为继续条件；clean residual还约束微小fragment总体积至多0.2%。budget内返回missing+extra volume最小的已保存版本，评估GT和预算曲线oracle selector分别记录。

恢复对象的完整mesh已给定，目标为既有形状的参数构造恢复；新资产形状分布、遮挡补全与缺件生成另设任务。只在CAD导出干净单part验证，未覆盖扫描噪声/缺区域/assembly。数值以literal写入，圆角/倒角可由显式solid表达，原始设计意图和参数依赖恢复另验。初始截面步长、工具能命名的几何限制表达能力。跨榜图像/mesh、公开/私有子集与best-of预算不同，不能归因模型规模；多GPU长context的30–60交互成本需完整报告。

### Nexus：设置与条件

训练约1M个Objaverse/XL mesh（<20K faces），留出500 Objaverse和900 Toys4K（<4K faces）。点条件8192表面点+normal，图像512×512；评测bbox归一[-1,1]后采50K表面点。32A100训练vertex400K、topologyAE50K、topologyflow200K步；每树层DPM-Solver20步，topology另20步。主文称≤20K faces约60s/单24GB GPU，树层、拓扑、orientation后处理与完整预算需分别计。用户研究1221个成对comparison，单位与参与者/资产数分开。

适用于原生triangle mesh的点/图条件生成，顶点仍9bit量化，误判边会漏掉后续face候选，face-edge一致性与流形/封闭/法向正确分别验收。模型未预测face normals，定向修整计入后处理。NC的dot定义、方向和数值范围需校准，不能用1.5441作法向优越性判断。图生语义、点条件retopology及高F1 AE重建各有条件，不能相互替代。连接图候选稀疏会降低实际成本，但三环枚举最坏情形仍受图密度影响；60s不是所有预算的固定时延。 GCN消融的edge F1在Table9为0.80327、相邻正文为0.88448，两个读值与各自位置同时保留；该单值归因需要明确版本/设置。独立CD/HD/ECD、image embedding与明确的AE split/Euclidean表值保持各自比较条件。

### CADFit / Residual Program Fitting：设置与条件

mesh-to-CAD使用DeepCAD复杂test 300、Fusion360 Gallery 300、ABC每档300对象，STEP face窗口1–15/16–150/151–1500。image-to-CAD每ABC档150对象、每对象1张isometric图，先Hunyuan3D再水密处理/Taubin平滑/简化。CD/IoU前作刚体及全局尺度对齐，GT归一化[-1,1]³。无先验消融随机100 loops；方法段按兼容概率独立抽样，表4讨论用ranked subset，两种选择语义需分别指定。内核调用、候选预算和上游图生费用分别计量。 以同一输入mesh对照paper的probability inclusion、Table4 ranked subset与所读commit的optional threshold filter。release默认filter关闭、beam refinement开启，beam width12/depth8；记录这些profile后再比较903.7/311.8s及候选预算。

输入目标几何决定优化目标与残差，支持可编辑程序恢复及逆向建模；图像任务的形状先验来自上游生成器。有限操作集、草图可提取性和水密布尔条件限制恢复范围，设计意图、全局最短程序及制造约束需独立检验。论文概率筛选、表格ranked描述与具体release筛选/搜索配置应分别记录；运行时需固定候选量、先验开关与搜索策略。对齐分数与上游生成时延分别报告。


## 固定条件、查询状态与相机来源



### Instruct-Particulate：设置与条件

v1为17页。16 Blackwell GPU、100000训练步/global batch128；10240 shape点压至2048 token，6层/dim768，训练4096 query、推理102400 query。loss方向/轴点/限位权重5/5/10。训练源采样权重0.17/0.10/0.18/0.22/0.33，非按物体数均匀。Lightwheel243分image-only、GT mesh、GT mesh+kinematic/点三种输入；前两种也调用VLM构造condition，image额外用HY3D3.1。数据消融取每run最佳checkpoint，选择标准/验证与测试隔离规则需要补充校准。 同caption的对称部件保留point prompts；数据增强分别drop text与point，确保每part至少保留一种条件。训练用GT part assignment路由joint loss，推理改用预测segmentation后聚合；与102400/4096的query容量变化及best-checkpoint选择分别比较。

学习输入的mesh表面已给定，输出在其上分part并赋joint参数；image到新几何由外部生成器负责，模块效果适合与静态资产可动化/恢复比较。树/type条件不能当模型无条件发现真实关节的证据，局部mask错误会传播到轴投票。作者说明资产缺物理属性、mesh可不完整/面数过高，导出可动格式后仍需仿真准备和物理检查。大规模异质弱监督不等全joint监督；最佳checkpoint选择需独立验证，GT/自动条件、外部生成器/VLM版本和成本分别固定。

### FreeScale / Certainty-Aware View Graph：设置与条件

LVSM用4输入/2target，DL3DV训练1,900 scene、官方110 test，过滤图像/COLMAP不匹配/损坏；OOD Mip-NeRF360+Tanks16 scene。小motion最大frame距≤20，大motion最小frame距≥20，帧距与物理基线分开。逐scene重建按轨迹前70% DL3DV、前80% Tanks训练，Nerfbusters沿官方protocol；虚拟pose生成不使用test camera分布。Table5 feed-forward消融只训练8K iter，与主表run分开。稀疏初始化用5% train，10/20/40/50%总体数据密度是另一消融。 同一view graph承担不同选择目标：reference selection取高重叠以相容地修图，新增pseudo-target取低重叠以补充覆盖，feed-forward batch按overlap课程调难度。所读WIoU实现对非负weighted masks求min交集与sum减交集的union，并在分母加1e-6。

重建geometry和DIFIX生成伪标签可传播错误，选择高certainty/过滤低质视图会改变训练覆盖；视锥overlap与真正可见表面需分开。新camera数据不等新三维对象/世界内容；PSNR收益解释为同scene NVS/重建改进。frame距20可对应不同速度/视差，官方zero-shot与时间外推train/test不可混合。逐scene耗时增加及参考修复预算应与额外view数量匹配，概率校准、GT几何和鲁棒外推另测。

### NAS3R：设置与条件

RE10K/DL3DV训练，ACID/DTU/ScanNet++零样本及BlendedMVS下游深度/位姿。单A100，VGGT式224²或MASt3R式256²架构，默认两context；主点居中、横纵同FOV、同scene共享内参，初始相机为identity和图像尺寸焦距。默认NVS用预测target pose，GT内参-I及深度监督finetune另列；主文精确scene数/总训练步未列。 paper默认unknown intrinsics设置与known-intrinsics-I分别计。所读selected YAML的estimating_focal=false会让encoder沿context intrinsics lifting；匹配无内参监督主表时需固定对应experiment override和数据入口，结合estimating_pose、equal_fxfy与equal_view_intrinsics记录实际条件。

架构复用与3D权重初始化分别记录；随机3D初始化路线仍使用LPIPS感知目标。共享内参/FOV假设、尺度歧义及Gaussian表面精度限制跨相机场景外推。GT内参或深度fine-tune增加监督，额外context增加观测；用各自协议解释收益。

### RnG / KV-3D：设置与条件

113.5K Objaverse训练对象，4个无位姿源视图/1目标构训练样本；GSO1030对象用4输入/10目标测试。分辨率256²、patch8，8 A800/40K步/batch96。15K消融仅44.5K对象，不能将主模型增益全归步数。相机光轴朝归一化中心、首帧定义坐标，GT尺度对齐后测点云。单目标85ms与构建源KV、全部10目标查询及点云融合分别计时；固定commit的1029目标token与当前分辨率对应。 固定source images、位置编码与eval mode时，比较一次source cache构建、多次target query与最终point fusion三个预算；更换source集合需重建state。Eq3的binary乘logits字面形式与bool SDPA的硬排除操作分开，源状态独立性以实际mask接口解释。

适合静态物体无位姿视图的补全、新视图RGBD与可重复状态查询。主要定量针对同一观察身份的GT对齐重建，隐藏面推断与完整新资产分布生成有不同端点。光轴朝中心和尺度归一化约束真实场景外推；稀疏点图累积仍可能噪声或分层。固定实现把目标token1029写死，新的分辨率需更新mask与位置协议；85ms只衡量单目标查询，不当全mesh融合时间。


## 残差证据、接触激活与条件身份



### GIFSplat：设置与条件

先训练initializer，再冻结并展开3步head监督，stage2权重[0.4,0.3,0.3]。训练使用GTpose监督，推理无需输入intrinsics/extrinsics。DL3DV按FLARE split在112未见scene用8输入/9目标、448×448；RE10K按NopoSplat设定用2输入/3目标、256×256并分small/medium/large overlap；RE训练模型在DTU用2输入/4目标跨域。全部实验4张H200141GB；DL initializer30K/head300K步，RE50K/100K。参数共享保持head大小，逐步渲染、特征提取和DIFIX调用预算随步数及view数增加；主文无完整端到端时延表。

适用稀疏观测下同scene重建和域外NVS，冻结DIFIX引入的合理细节仍需真实几何验证。推理无反传与一次网络调用分别计量，完整pipeline包含初始化、重复渲染/编码和增强器。Eq2的残差上标与Eq3使用不同，按Fig2和Eq5–6所示的当前状态→残差→下一状态理解，并保留原式；概念更新不提供单调收敛保证。正文列位置/scale/颜色/opacity残差；固定实现另含4维raw quaternion并在解码时归一化。论文结果表与源码配置分别记录，orientation效应按旋转开关与角距离消融比较。作者实现提供refinement与prior配置，实验比较按实际启用分支和checkpoint报告。

### BrepGaussian：设置与条件

ABC-NEF每对象50图，SAM mask人工脚本修正约3分钟/对象；GT从ABC采20000点。分割baseline分别接同一重建densified点或GT点；Point2CAD分别接本文标签或PCER-Net标签。patch单向均值最近距阈值0.08，多对一可匹配；主文未列完整测试对象数、全链时间/硬件和拓扑有效率。

人工约3分钟/对象与50view是输入成本，自动SAM消融单列。解析原语族限制复杂自由曲面；源选定拟合入口覆盖平面/圆柱，球和完整拓扑管线按具体版本对应。表面/曲线和分割/拓扑指标各有端点，真实scene定性与合成CAD主表分开。

### TeHOR：设置与条件

Open3DHOI仅用于评测，超过2.5K图/133物类；BEHAVE官方test约4.5K图，数据集总体8人/20对象，与test图数分列。所有比较使用Multi-HMR人体、InstantMesh对象及ZoeDepth位姿对齐的相同初始化；按GT人体root平移对齐后评CD。主结果为接触调整后mesh，†直接用Gaussian中心、无SMPL-X接触F1。非接触子集由GT无物理接触筛选，精确N未列。固定源码配置200步、init_train_step50、512²训练/800²test，SDS/接触/碰撞在门控后启用；主文总耗时/硬件和上游预算未完整列出。 paper主表采用调整后的mesh，并仅在SMPL-X topology上计contact F1；Gaussian-center dagger分支只比较其已定义的CD/Collision。所读main调用postprocessing时沿默认top10/0.2，model分别平移全human/object vertices，需保留与paper接触区域顶点调整的版本对应。

输出针对观察到的人—物实例，评测目标是GT重建与接触；二维生成先验的作用与新资产分布生成分开解释。10cm外局部接触项不给吸引梯度，接触集合和初始化会影响收敛；语义合理性与物理零碰撞另有端点。固定2D背景随新视角合成可提供上下文，也需检查跨视几何。所读源码后处理以默认阈值0.2筛近点后分别平移整个人体/对象mesh；论文描述5cm接触区域的局部顶点调整，两者的坐标尺度和后处理结果应按版本重新对齐。

### ELITE：设置与条件

MGPM在NerSemble-V2多视同步人脸视频训练，消融最大334身份，正文约400身份指数据集总体而非实际训练身份数。测试INSTA：每身份3监督帧排除末600帧，self re-enactment在600帧驱动上定量；cross re-enactment用其他序列驱动，主要可视。Stage2还使用生成图，Ngen及完整适配步数/硬件未在主文列出。每身份头像约20分钟，对CAP4D400分钟；单图增强0.3秒对18秒，为60倍，完整头像为20倍。离线追踪、先验/增强器训练和逐身份成本边界分别记录。

头像针对输入视频中的身份重建和个性化适配，先验学习、图像增强及新身份分布生成是不同任务。三个真实帧的协议还包含生成监督与离线FLAME追踪，需保留可观察信息与总预算。INSTA头部姿态变化有限，跨身份驱动的定性表现不能直接替代极端视角隐藏几何误差。非常规光照、眼镜及材质变化是正文指出的困难；图像身份相似度与真实几何/动画关节质量仍需独立检查。


## 观测接口、共享注意力与输出预算



### MatSpray / Neural Merger：设置与条件

RTX4090，几何30K+材质10K步；ARIA17对象各100训练/200评测view。NAVI实物使用可用图，平均27view/对象；Table2另有ARIA/Stanford-Orb/NeRF-Synthetic子集，消融又是未列确切N的子集。ExtR3DGS加metallic，IRGS不适用该通道。

多观测重建和条件生成的供给信息/优化预算分别比较。softmax限制漂移，所有view共同偏差仍受凸包限制；小/扁Gaussian可漏ray。重光照外观与各材质真值分开验证，有限金属均值的排除对象/N和消融总体随结果记录。

### Particulate / PAT：设置与条件

训练PartNet-Mobility/GRScenes的3800对象、50类，排除超过16关节part的对象。2048训练点一半均匀、一半来自二面角超过30度的锐边，推理102400点；150M参数、8块、8 H100/100K步/global batch128。测试PM七类及Lightwheel243对象/14类。正文指标采1000000表面点，DATA.md缓存配方100000点另列。比较连通细化/原始输出；PartField提供GT部件数、P3SAM提供GT点提示、SINGAPO best-of-10、AnyMesh获GT运动范围分别保留。

主任务在已有完整几何上恢复关节结构，原生新形状由上游提供。训练部件上限16及运动树分布限制泛化；几何或轴预测误差可保留部件穿插。论文最大树删节点表述与作者评测导出跳过不可用query并重连祖先/后代的profile分别解释。高密度点与PartField特征成本计入整体推理；URDF输出和最大展开几何需要配合实际模拟、全路径物理性及操作任务评估。

### UniLat3D / Geometry-Appearance UniLat：设置与条件

VAE与flow在64 GPUs上于两周内训练，具体GPU型号及两者分配未列。训练约450000公开3D资产，重建以颜色L1/LPIPS/SSIM、KL与占据/几何损失监督。生成用4视图DINOv2特征FD，Blender渲染FOV40°、分辨率512并归一化物体；Gaussian/mesh分开列A100时间与模型参数。19人评23图像提示、4模型选最佳，按人/提示处理重复投票。固定commit为参考推理入口，条件encoder、稀疏库、解码/修补与采样成本共同计量。 所选reference pipeline从pretrained配置的image_cond_model选择DINOv2或DINOv3；该conditioning字段与FD评价的DINOv2 encoder分别记录。默认run入口50 steps/CFG5，按论文表所用sampling、attention实现及输出类型配齐后再对齐latency。

几何/外观联合表示的收益随latent容量、训练源、decoder分辨率和修补策略变化；固定这些条件后检验统一接口的贡献。采用Findings正式13页版定义输出配置与比较条件。单flow与总延迟分开，正式Gaussian在FlashAttention-3下和TRELLIS同为3秒，mesh更高分辨率增加解码时间。参考代码的DINOv2/v3选择、16³归一化路径、稀疏依赖和模型配置各自核定；重建/渲染性能之外，材质、隐藏面与后处理敏感性需独立评估。

### OMGTex：设置与条件

FFHQ随机1000测试、LPFF1000、CANVAS专用500样本；统一FLAME UV及FreeUV几何，在渲染空间比较PSNR/SSIM/LPIPS/FID。训练总pair数、身份级train/val隔离、算力和精确采样步数主文未知。报告OMGTex7s对AvatarTex90/Soap360/FreeUV20，主文未列统一硬件和全部预处理边界。Fig1注明将输入眼镜裁剪叠到展示render，展示加工与UV模型输出分开；该说明不用于推定所有定量表是否采用叠加。

适合由观察身份恢复canonical脸UV，以及该身份的风格/区域编辑。规范UV、专用landmark和训练数据几何构造是结构先验；渲染提升不直接证明新物体几何、PBR分解或任意拓扑迁移。主评测为同身份重建，编辑分布和局部保真另行验证；固定训练/测试身份家族和共同渲染几何，再比较风格泛化与遮挡恢复。保留7s报告条件，采样步数/硬件未知时不据one-stage断言1NFE。

### C3G：设置与条件

输入图像无位姿，训练及target rendering使用已知目标相机。224x224、SH degree0、450K steps、每GPU batch8/8 H100；decoder/encoder学习率1e-4/1e-6。前4K steps低通scale由10降至0.3。RealEstate10K按12/24/36视图评价，ScanNet/Replica feature lifting使用两输入图；逐scene优化基线使用全scene图像，信息预算单列。TTO densification与feed-forward输出分别计量。

主要任务为输入条件重建与semantic lifting，可用作scene representation预算的邻近比较。36视图TTO densification将2K Gaussians增至26K。rendering FPS按纯渲染计，feature extraction/scene reconstruction预算独立；representation存储与peak GPU working memory分开。增加input views和逐scene优化改变信息/计算预算；surface metrics、segmentation与correspondence各有测量端点。

### FISHuman：设置与条件

THuman2.1筛1559扫描，每个25视图480p RGB/normal；2A100训练，AdamW lr1e-4，完整训练时长/LoRA rank未知。先300步static mesh，再200步canonical/offset联合优化、500步UV；Lap/ARAP权重.4/.03、TV.5。2K2K随机100对象、Sizer50测试，任意姿态定量；A-pose转换比较以定性为主。Human3Diffusion训练含2K2K，基线数据隔离条件分列。单A6000视频5min、remesh2min、UV10s，共430s。

适合单图人体身份的高保真逆恢复与遮挡面补全；视频先验提供生成指导，3D阶段以当前case的渲染/normal拟合为目标。view形变吸收指导差异，真实人体动作与canonical唯一性需独立约束。front-view mesh导出、A-pose外部转换和标准rig预算分别报告；主表任意姿态误差与动画/换装定性属于不同总体。保留约7min10s流程及训练/测试重叠条件，真实动作重建和新身份分布覆盖未由该主表直接评测。

