# 网格解码单元、上下文与预算

## 将主序列单元与完整解码工作分别计量

[MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html)由表面稀疏体素引导分层顶点预测；[FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html)让主Transformer每步处理一张三角面，并用CausalMLP继续预测面内九个坐标；[MeshRipple](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html)把近期结构信息放在显式frontier，并通过稀疏注意力查询历史。三条路线分别改变主序列长度、预测头工作量和历史访问，资源比较时逐项记录。

FACE的0.11描述主序列相对于9N坐标token的长度，其81倍理论attention计算缩减来自长度平方。MeshWeaver的0.18依照顶点序列L/(9N)计量。面内坐标步骤、分层预测头、点云/体素编码及图像生成器继续参与资产生产。可执行比较应同时报告条件输入准备、峰值显存、解码时间、完整资产时间、输出面数，并统一离散分辨率和质量条件。

## 先匹配供给的几何信息与测试总体

| 工作 | 条件与训练接口 | 测试总体和测量 |
| --- | --- | --- |
| MeshWeaver |800K mesh、1000–16000面；点/法向与由输入表面得到的占据体素；7bit坐标 | Toys4K来源规模4000 mesh/105类；统一seed、temperature0.5；CD/HD/有符号及绝对NC。实际eligible输出数与来源总数分别记。 |
| FACE | 约130K Objaverse、少于4000面；8192法向点、2048×64 VecSet、128bin |500 Objaverse、900 Toys4K、100 Famous；top-1确定性解码，HD/CD衡量重建。图像DiT使用50K mesh子集、每物体10视图，推理100步。 |
| MeshRipple | 约300K、五来源、500–20000面；40960采样点选16384条件点，256bin |400 artist保留mesh与500 TRELLIS生成dense mesh分开；距离用1024采样点。组件消融另用128个5000面mesh。 |

各链接会议论文提供对应的数据处理和资产引用。重建训练集时逐数据集版本保留上游许可、访问条件、成员ID与跨来源重复控制；公开集合与作者实际选取的训练子集分别建表。同名数据源不能确定相同输入、保留物体或预训练接触范围。MeshWeaver的显式表面占据尤其需要与仅有全局点云embedding的条件接口一起比较。

## 平均距离、最坏偏离和法向一起读

MeshWeaver原表CD0.116/HD0.087优于Mesh-Silksong0.140/0.106，有符号NC0.732低于0.734，绝对NC0.914高于0.900；保留原表CD ×10^-1列，跨文献对齐时先确认定义。FACE的Toys4K HD/CD0.067/0.033与MeshRipple dense CD48.73/HD0.1057属于各自总体和缩放，后者CD乘10^3。FACE所读主评测未给出确切距离采样数与平方约定，共用benchmark里这些字段保持未知。

同题消融能提供明确取舍：FACE按组件再ZYX排序使CD0.047→0.045，而HD0.103→0.110；MeshRipple对DeepMesh的dense CD50.27→48.73，而HD0.0893→0.1057。统一采样数、距离定义后，再测细杆召回、自交、连通组件、非流形边和水密性。平均表面距离与局部缺陷可以同时存在。

## 结构约束对应具体检查对象

MeshWeaver屏蔽空体素logit，将顶点锚在输入表面附近；MeshRipple限制当前root上的面附着并显式插入组件token；FACE的因果头建模面内坐标相关性，在较小decoder消融中，parallel decode的HD0.426，CausalMLP为0.103。复用时明确约束覆盖的是顶点位置、局部附着还是坐标依赖，再独立检查完整网格拓扑。

BFS遍历本身未给FIFO frontier一个普遍固定长度上界。MeshRipple用NSCA补充截断窗之外的历史；128mesh消融中dense历史CD52.43/HD0.1025，稀疏历史52.67/0.1058，适合据此建立上下文与资源的受控比较。

## 保留稀疏注意力交叉点及其窗长

MeshRipple在5000面/1000窗时，NSCA为0.253秒/24.65GB，dense为0.180秒/27.68GB；20000面/2000窗时分别为0.398秒/30.16GB与0.419秒/38.15GB。稀疏kernel收益随上下文长度和额外开销变化。50000/100000面属于资源测试，主生成训练上限仍为20000面。完整AR资产生成时间需另测。

MeshWeaver的cross-attention缓存在200mesh上将26.8→30.7 token/s，约14.5%，这是同一模型与token单位内的缓存对照。FACE图生还包括350M DiT的100步Euler；MeshRipple图生先运行TRELLIS得到mesh。新实验把上游生成、表面提取、条件编码、解码及输出验证同时纳入预算。

发展线索是把压缩解码与可访问几何状态结合：顶点占据、三角面内部依赖、frontier及历史。固定条件几何和离散设置、每次改变一个接口，在同一eligible输出总体上同时报告质量、拓扑和资源，才能解释具体收益。

## 局部patch预算与逐实例pose–mesh生成

[MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html)

从3D参考形状生成artist mesh；推断用PartField语义分区并从最低位置作BFS，训练用随机FPS/Voronoi与连通组件分区。每patch归一到[0,1]作512³局部量化，采16,384点，冻结Michelangelo编码局部/全局点云；最近512个既有边界三角形经token前缀与GRU条件注入hourglass AR。论文用整个新patch平移补偿量化位移以粘接；作者推断缝合分支对匹配的边界顶点作近邻吸附。两种补偿对非边界区域和接缝的影响需按具体版本比较。

Thingi10K本法HD0.051/CDL2(×10³)0.052/EF1 0.271；Objaverse为0.072/0.387/0.348。ShapeNet F1 0.929优BPT0.875，但HD0.037差于0.017、ECD0.052差于0.040，CDL2 0.019亦高于BPT0.012；保留取舍。27用户人评Detail-Recovery2.912对BPT1.084，Similarity-to-GT同为2.912。超过100K面展示不是所有样本平均面数或实测统一时长；边界条件、图文输入与运行时间的比较分别采用各自实验设置，主表几何结果不外推为所有条件同增。

局部量化和每patch采点同时增加有效分辨率与条件信息，架构比较需匹配输入点/face/预算。边界条件主要局部，远处对称仍可能失配；BFS、边界复制/吸附不自动保证全局流形、闭合或可动部件。整patch位移补偿与边界顶点吸附应固定版本后比较接缝和区域保持，不能混成同一算子。公开推断的训练/预处理依赖和资产/权重许可需分开核验；从完整参考形状生成mesh的结果与文字/图像端到端创作保持不同证据范围。

[PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)

Grounded-SAM/DepthPro/DINOv2-register提供实例mask、深度与图像特征；局部3D点投到对应pixel后融合，实例latent再cross-attend全场景latent。每实例用统一CE自回归预测pose角点、separator和mesh序列，8个gravity-aligned box角点复用顶点词表，EdgeRunner/BPT pose为24/16 token。局部canonical mesh再变换到全局组装，仅前景实例。作者recover_box_transform先在XZ平面LS拟合，再分解yaw/逐轴正scale和translation；保持7-DoF约定，与无约束3×4仿射求解区分。

EdgeRunner主表scene CD98.8/F1 33.55%，对DepR153.2/25.00%；object CD4.04/F1 82.27%，弱于DepR2.57/89.66%。BPT scene CD98.4/F1 32.26%，object4.57/80.30%，两backbone取舍分开。GT mask协议下仅图像feature的object CD3.64/F1 84.64%优完整4.04/82.27%，但scene F1 44.67%低完整46.15%。误差分析GTseg使scene F1从33.55%到46.15%，全部GT为68.48%，其间不是主输入模型额外收益。

目标是观察场景条件下的mesh-native生成/补全与pose组装，和无条件新场景设计采用不同任务/泛化端点。上游mask漏检会直接漏对象，hidden形状依赖生成先验；前景实例几何没有证明完整房间或跨物体碰撞正确。绝对尺度需未配准相机/尺寸评估；主表、GTmask消融及全GT上界单列。源码yaw/scale角点分解约束与一般仿射不同，保持坐标/重力轴/角点顺序后比较。压缩率、训练小时和模型推断需包括感知及逐实例生成成本，不能当整场景单步完成。


## 占据、拓扑与完整交付预算



### TOPFlow：设置与条件

约1.17M筛选Objaverse/XL资产，1024³量化、深度10，8 H20约6天/350000更新、global batch128、AdamW10⁻⁴。输入16384或40960带法线表面点；每层20 Euler，CFG2，Toys/Obj无最终数量条件，DenseMesh数量条件4000。Nexus为匹配重实现，额外参数只计vertex denoiser。温度先在128开发对象搜索125组合，再将固定选择报告于不相交256对象；4复杂度组、10000次分层配对bootstrap给95%区间，分别看顶点DCD与最终mesh。

有限255项求和对已学局部后验精确，真实后验估计、有限积分和连接仍近似；同后验因子温度的边缘保持性质在轨迹更新后不能直接当最终数量保证。零温依次选条件最大值，带并列时保留混合，不保证全模式MAP或最小几何误差。逐层同步阻止跨深度异步细化；点云含参考表面与法线，单图遮挡泛化需另设实验。独立报告支持低温DCD趋势，联合调温对顶点DCD的优势区间跨零；mesh质量与数量控制应分别验收，完整成本需包括连接和参考预处理。

### Rattan：设置与条件

约1.17M Objaverse-XL筛选mesh、少于8K顶点，1024³/深度10。Octree500000/Edge200000更新，global batch128，点云模型8GPU、图像模型16GPU；点云40960/16384点加法线，图像DINOv2-L518×518。Octree用50物理时间网格、ε0.05、M128、模式温度0.1；边50步、β0.3。Toys/Obj CFG0、Dense1、图像2。附录missed-expansion准则以预测均值代入并舍去后验方差，冻结速率采样属于近似；Nexus两阶段为匹配数据/网络/预算的控制重实现。 Dense Mesh的222个对象中，主表按BPT成功集合使用共同195个对象，另外保存Rattan的222个成功覆盖。自适应τ-leap的missed-expansion准则由预测一阶矩构造；后验二阶矩与实际NFE另行审计。

纯插入图不能撤回早期误边，3-clique可含非真实面环且未指定朝向；法线NC忽略绕序，流形性、法向、穿插和可编辑性需独立端点。稀疏状态规模不等候选pointer计算完全线性；跨深度tau-leap的均值准则舍去方差，不能作全局误差保证。多数定量来自参考表面条件，图像演示的遮挡推断需同输入基准。DenseMesh共同195例须与222例成功率分列；固定点数、顶点/连接组合、温度、基线重实现与全链预算后再比较，跨论文同名数据集也需核实际子集和归一化。

### TopoRefine / Vertex Correction：设置与条件

细/粗网格512³/64³，单元上限128顶点，encoder为1024个960维latent。计数decoder为4块/1024通道/16头，坐标为9块/960通道/15头。合成适配每GPU64例、300步warmup，BF16；干净输入概率0.15，局部增删20%–50%。坐标训练及适配均用GT-count query，推理用预测数量；超容量配对整例删除。先合成破坏，再与TaoFlowForge误差等比例混合；MeshFlow不参与适配。完整GPU数量、全阶段步数与时延未在所读设置明确。 附录的适配采用合成与TaoFlowForge样本等量混合并冻结两个decoder；细网格512³、粗网格64³及每单元128容量分别限定坐标与计数。腐败输入保留原粗单元占据，评价完整缺失单元时需配置扩展候选支持的机制。

候选粗单元来自输入占据，模型不主动提出新单元，因此整块缺失部件与大幅形状失真需要额外机制。GT-count训练与预测count推理的差异、单元容量过滤和生成器域偏移需分别校准。三边clique和法线定向没有显式流形/无自交约束；低Euler差与参考连接恢复是独立端点。LATO.2严重失真时Euler下降仍伴随低T-F1与大几何误差。私有预训数据、完整训练预算及输入顶点/面数分布限制跨系统公平比较。

### Spe3DUp / Faithful Trajectory Distillation：设置与条件

Hunyuan3D-2.1粗形接UltraShape细化，teacher50/50步且双CFG，student10/5步、无runtime CFG。主DMD训练约570 A800 GPUh，FTD约1300，延长DMD1400另作预算实验；同teacher粗形隔离refiner效应。全链时延用L20，解码子配置Field时间用A800，CPU简化16workers，硬件/阶段要分列。主文将数据和interval网格设置指向附录；精确样本数、teacher子步与版本设置需随目标实验配置提供。

匹配teacher区间终点是条件轨迹训练目标，有限步student与teacher全分布严格等价需额外证明。主文无完整样本数、划分和误差条，小幅teacher差值不能作显著质量超越。主DMD预算低于FTD，延长训练对该recipe的劣化不推广到所有分布匹配方法；重用teacher粗形显示级联上游错误。解码重算回退与分区QEM的实际预算、边界/拓扑质量应随相同目标面数共同报告；L20全链和A800 Field子实验不拼成同机时延，完整参数需匹配相应实验的附录配置。

### Meshy T2：设置与条件

115个对象、建筑、生物和角色参考照片；GT几何由Meshy6生成并降到100K triangles。可设预算的方法约4K faces/2K vertices。Retopology中MeshyT2/MeshFlow用图像+高模，AR用高模或MC预处理；image-to-mesh只给图像，AR采用图像→dense mesh→artist mesh两阶段。几何用10K表面点/bbox归一；FD固定正面相机wireframe渲染对照片。成功要求20min内、无CUDA错误且至少一个triangle，时间为成功样本中位；成功率、计时边界和剔除样本同时报告。主文无完整训练资产清单、GPU/步数与同硬件预算明细。 图像条件768×768以16大小patch形成2304个token，粗结构16³潜网格提供4096个条件token；mesh-flow阶段的voxel encoder按0.25倍学习率微调。把这些条件token、33通道含existence潜变量和输出mesh规模共同计入显存与吞吐预算。

适合紧凑图生mesh和给定高模retopology；生成同厂GT会影响基准的几何偏好。连续坐标/无焊接和VAE表示能力，需与采样网格的拓扑有效性分别验证。闭合单连通genus0三角mesh才有F=2V−4；一般用F=2V−2χ−B（B为边界边数），多component/孔洞/开放边界会改变面预算。连接分量与可编辑语义part/装配接口分别定义。跨法速度比较需统一成功截止、计时范围及成功样本统计；保留T2自身3s/6s协议，不扩成所有输入/硬件的加速保证。

### BLIP-3D / Unified Conditioning：设置与条件

Table2实数合计1915823资产：1433828真实+481995合成，PBR1516829；新增BLIP3D-Real646328，另有TexVerse494287与TRELLIS293213。三流各300K步/batch256，文本真实60%/合成10%、单图15%/多图15%。test200来自169artist，val200独立；从训练池剔除hash/精确几何重合及structure-latent cosine≥0.95的近邻。512评测、seed0；geometry n200，reference-geometry材质n199；人评5人/50例。

共同输入接口与三阶段生成分别描述；固定GT几何材质隔离形状误差，不能当完整生成mesh的端到端PBR分数。四view含对侧与未见对侧实验条件不同；盲VLM色绑定评分与人评人口分开。joint选定源码/配置与主结果cascade版本需核具体checkpoint和参数，论文规模与单份配置不可互换。

