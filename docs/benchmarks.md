[返回论文目录](../README.md)

# 数据集、指标与比较协议

先在任务和协议一致的范围内比较。下表给出评价族，再列每篇的实际数据与指标。

| 评价族 | 数据 | 常用指标 | 比较条件 |
| --- | --- | --- | --- |
| 资产与几何 | Objaverse/XL、Toys4K、Sketchfab、ABO、GSO、ShapeNet | CD/MD/F1/IoU | 归一化、采样点数、距离倍率和F1阈值必须列明；CAD/扫描/艺术资产难度不同。 |
| 部件与结构 | HSSD、3D-FUTURE、3D-FRONT、多源部件资产 | 整体CD vs 逐部件几何/语义 | 合并mesh与最佳旋转可隐藏部件错配；预处理watertight会改变原几何。 |
| 纹理材质 | 纹理/PBR资产与mesh留出集 | PSNR/LPIPS、FID/KID、金属/粗糙度误差 | 反照率不同于shaded RGB；固定HDR与未知光照重光照分开。 |
| 法线 | LUCES-MV与DetailVerse | NE/SNE、法线图指标 | 估计normal误差应与最终mesh误差关联，合成细节不保证物理正确。 |
| 场景与相机 | RealEstate10K、DL3DV、WildRGBD、UrbanScene3D | 几何accuracy/completeness、PSNR、相机误差 | Sim3对齐、输入视图与新视图、真值/估计相机分开；补全与准确度可相互牺牲。 |
| 控制与多模态 | TIGON测试集、Points-to-3D部分点云 | 文本/图像相似、known-part F1 | 额外GT观测带来信息优势；多个视角变体不等于同时多图输入。 |
| 偏好与reward | 3DRewardDB、Toys4K、MME3DR、人评 | CLIP、reward、FD/KID、胜率 | MME3DR与Toys4K同源；取最大视角reward会漏掉坏侧面；人评写样本与平局规则。 |
| 效率与规模 | 不同GPU/分辨率/采样配置 | TPS、秒数、FPS、显存、tokens | 渲染FPS不是生成延迟；解码、批均、前置生成、优化与后处理分开。 |
| 关节与可交互资产 | PartNet-Mobility、GRScenes、Lightwheel、Articraft | 罚未匹配part gIoU/mIoU/PC、展开OC、轴AE/LE | GT树/点prompt、VLM估计条件与image先生成mesh分开；只展开端点不验证全路径无碰撞。 |
| 合成弱监督 | Photo3D-MV、HY3D部分标注、CFD合成对 | 视觉真实感、part/geometry、监督粒度 | 伪GT、只有part标签、完整joint标签数量分别列；teacher偏好和验证提示隔离需说明。 |
| 优化与蒸馏 | DreamFusion gallery、COCO二维诊断 | teacher-render FID、CLIP角、LoRA loss/梯度 | 20/25prompt的小样本FID、角度下降、普通相似度上升各按原定义；2D模拟不替代3D真值。 |
| 装配与补全 | PartNeXt、Breaking Bad、MorphoSource、FRACTURA | SE3误差、PA、CD/EMD、缺件补全F-score | 有无图、GT预对齐和未对齐碎片是不同条件；组装测试与整体生成测试规模分开。 |
| CAD程序 | DeepCAD、Fusion360 Gallery、ABC | 执行无效率、IoU、CD、程序长度、内核耗时 | 语法有效不保证实体有效；先刚体/scale对齐后的几何分数不验证绝对位姿；操作集与复杂度分层要匹配。 |
| 参考资产与材质 | blip3d-test200/val200；ContiStyle3D 120triplets/10例子集 | 参考geometry上的PBR、交换色绑定、源mesh变化 | 训练hash/几何近邻过滤、artist数量、输入对侧是否可见分别记录；归一化会排除位姿/尺度误差。 |
| 显式场景扩展 | 多全景pointcloud；逐步3DGS；M3DLayout多源布局 | 像素coverage、旧视PSNR、NR-IQA、布局FID | 非黑像素coverage不验证几何；长路线按距离配对不等同一路径；资产检索和场景密度改变渲染统计。 |
| 参数化CAD | FutureCAD、HiCAD、ProCAD/DeepCAD派生集 | IR、CD/IoU、G-F1/R-F1、B-Rep grounding | 代码生成文字、手绘与GT几何监督分开；CD平方/半和/归一化和IoU-best需统一。 |
| 程序装配验收 | SPADA-Bench-Verified、CADPrompt | PR、严格APR、接口与参数扰动测试 | agent自测和benchmark黄金测试分开；可执行、几何一致、测试全过不是同一结论。 |
| 物性与关节 | PhysDB、PhysXNet、PartNet/Infinite-Mobility | 尺度/物性误差、轴/枢轴误差 | 150K弱物性/语义资产不等150K精确关节轴；VLM文字与真实动力学实测分开。 |
| 场景仿真与任务 | SceneSmith、SAGE、MansionWorld | COL/STB、资产可达、策略任务成功 | 稳定阈值、settling/修正阶段与样本数并列；可达100%仍可能任务0%。 |
| 城市与多层布局 | MajutsuDataset、Zone-Scene-10K/SCALE、ResPlan-1K | 布局FID/IoU、越界/碰撞体积、AQS/RDR | GT中心/面积的MA与文字端到端分开；AQS与TrueSkill不是同尺度。 |
| 跨尺度与人脸纹理 | Mip360/Tanks、RenderMe360、50portrait例 | PSNR/LPIPS、NR质量、ArcFace距离 | 4倍有真值与64倍无真值分开；固定mesh纹理与整体几何生成分开。 |
| 原生拓扑 | Toys4K、Meshy6伪GT图像集、原生艺术资产 | 顶点/边/面F1、CD/HD、成功率 | VAE重建不等生成；闭连通genus0计数公式不能外推孔洞/多分量/开边。 |
| 交互VR与服装 | VRSketch2Shape、GCD-MM | F@.02、CD、MMD/COV、全链耗时 | 吸附GT表面与自由手绘分开；衣片网络与MLLM/缝合时间分别列。 |
| 多模态材质 | NI-Tex测试物体、BEDLAM、CustomTex场景 | FID/KID、CLIP-I、PBR属性误差 | 10×10×42渲染不等4200独立资产；缺属性随机填充不当真实逆向GT。 |
| CAD编辑与工程图 | Parametric CAD Bench100任务、BenchCAD2、Workflow-CAD-Bench | g/s调和分、编辑分、通过阈值、运动有效率 | 连续平均不是Pass@1；几何对齐/结构门槛、原子基线反馈机会及多次尝试分列。 |
| 语义primitive城市 | KITTI360 64m块、YoCity100提示 | 布局FID、体素mIoU、VQA、扩展方差 | 类别均衡条件、布局细节与全资产质量分开；有限扩展不保证任意长度。 |
| 合成与真实任务 | GenNOCS/GenOmni、Affogato、真实36对象 | 姿态、仿真抓取、affordance aIoU/AUC | 真实对象数与多视图数分开；仿真/真实、GT形状/部分RGBD不可混列。 |
| 原生顶点/边生成 | Toys4K1068、Objaverse500、DenseMesh222 | V2S/DCD、EdgeF1、CD/HD/NC | 控制重实现Nexus与官方checkpoint区分；GT顶点连接与预测顶点整体mesh分列，距离倍率/采样数统一。 |
| 切片与局部容量 | Toys4K200、ObjXL高美学测试子集 | Betti-Err、重建/生成FID、tokens/显存 | VAE拓扑与生成拓扑分开；局部归一、全局边界、测试与上游训练重合写明。 |
| 组件交互 | PartObj200、ABO100/200、PartverseXL、3D-FRONT | part/whole CD、Self-IoU、single-forward成本 | GT布局、预测scaffold与实例mask不是同输入；合并mesh几何会掩盖部件语义错误。 |
| CAD闭环反馈 | IterCAD-Draw/Edit、CADExpert/IterCAD-RS、CADWorld200 | AUC-TR、IoU/Exec、原生结构与taskSuccess | 不同同名IterCAD严格分开；有效样本均值、失败计0的曲线、GUI与terminal协议分别列。 |
| 原生方块世界 | Dream-Cubed Minecraft1.12.2、15biome与6人作地图 | adjusted FID、block分布、人评与长世界耗时 | 词表压缩与硬保留约束；render不检查内部可玩，重复人评不能当独立用户总体。 |
| 动态mesh与头像 | BIMO400验证/20静态资产、NerSembleV2/INSTA | 轨迹L1、VBench、人评、CSIM/PSNR | 固定拓扑轨迹重采样与新动作规划分开；真实3帧、生成监督、追踪/适配和单图增强成本分列。 |

## 资源入口

[M3DLayout：数据版本、划分文件与生成基线](https://github.com/Graphic-Kiliani/M3DLayout-code) ·[BLIP-3D：test/val200、数据工具与评分说明](https://github.com/SalesforceAIResearch/BLIP-3D) ·[CRAG：装配数据准备与评测](https://github.com/ai4ce/CRAG) ·[CADFit：CAD重建与模型入口](https://github.com/ghadinehme/CADFit)

论文报告的数据版本与当前仓库发布版本可能不同。数据和预训练模型遵循各自获取条件，不能由代码许可推断其再分发权限。

### CAD与实拍资产资源

- [ProCAD dataset](https://huggingface.co/datasets/BBexist/ProCAD) ·[ProCAD tools](https://github.com/BoYuanVisionary/Pro-CAD)

- [ShapeR Evaluation](https://huggingface.co/datasets/facebook/ShapeR-Evaluation) ·[ShapeR inference/evaluation](https://github.com/facebookresearch/ShapeR)

- [HiCAD dataset/inference entry](https://github.com/zqwlearning/HiCAD-Code)

数据和权重仅提供入口；具体资产、依赖和代码遵循各来源许可。

## 计数单位、划分与版本对照

先固定任务与输入，再对照论文实验池、作者发布清单和派生记录。下列十二项按asset、pair、candidate program、shape、part及query分别计量；源CAD或数据家族是泛化与划分的比较单位。数据快照ID/日期空白表示未知值，论文日期与代码许可分别记录。

### 单位对照：Seek-CAD

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 文本需求和检索示例生成参数化CAD程序，再以渲染反馈修订；区分检索资产、文本–SSR配对、程序尝试和可编译输出。 |
| 数据来源与标注 | SSR由ABC/Onshape Developer API与FeatureScript解析，保留sketch/extrude/revolve/fillet/chamfer/shell。unsupported操作占比>0.2时过滤模型，其余unsupported操作忽略，CapType范围外的边/面引用移除；按处理后目标与原设计分别评价。 |
| 规模及计数单位 | 论文检索库10000个模型、主测试500例、消融200例；外部DeepCAD设置为4000检索/300测试。作者发布清单另报约40000个JSON CAD模型、23313个Text–SSR pairs，四份分别5199/6825/6275/5014 pairs。 |
| 划分、泛化与重复控制 | 论文声明10000检索模型与500测试分离。将原CAD、asset family、派生文本、过滤版本与测试成员对应，再比较论文池和作者发布池；23313文本配对按pair计量，约40000按CAD JSON计量。 |
| 指标、基线与预算 | 几何采用2000表面点，CD/HD/IoGT与编译成功后的G-Score按条件总体报告，同时列Pass@k和全部尝试。top3检索、1 RTX3090上的DeepSeek-R1 32B Q4及Gemini反馈，按0/1/2修订轮配对比较；DeepCAD4000/300另组。 |
| 论文版本与访问条件 | 所读ICLR2026正式PDF为21页，首稿2025-05-23、会议2026-04；正式PDF精确版本日留空。ABC/Onshape原资产及派生标注各依源条款，作者仓库MIT为软件根许可，数据权利逐源列示。 [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：CAD-Tokenizer

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 文本条件的CAD生成与指令编辑，输出参数化程序；按生成/编辑任务分别评价序列、实体几何与意图保持。 |
| 数据来源与标注 | CADFusion与CAD-Editor均派生自SkexGen。VQ使用一半训练数据，LLM还接触VQ未见样本；任务格式差异、派生关系与数据合并分别记录。 |
| 规模及计数单位 | 论文训练约100000 pairs、测试1000 pairs，编辑/生成采样比5:1。CADFusion另述200个新增测试配对；人评为5人、50例（40编辑/10生成），按各自总体计量。 |
| 划分、泛化与重复控制 | CAD-Editor沿原SkexGen划分；CADFusion来源于原训练池。源CAD/family、派生文本与任务划分联合去重；1000测试pairs与额外200配对按实际成员映射，避免把派生描述当独立形状。 |
| 指标、基线与预算 | 序列F1、配对CD、分布COV/JSD/MMD、IR、VLM分数与HE均值rank分别报告，CD/分布表倍率为100。编辑CD13.5/IR8.38对CAD-Editor40.7/1.50；LLM20epochs、4 A6000 48GB，VQ单A100 80GB，保留任务与容量条件。 |
| 论文版本与访问条件 | 所读ICLR2026正式PDF为21页，首稿2025-09-25、会议2026-04；正式PDF精确版本日留空。数据沿SkexGen及各派生集条款；FSA候选mask、VQ图元pooling与完整执行检查分别定义。 [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：GIFT

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 单图生成可执行CAD程序；训练阶段以几何反馈筛选候选程序，并将near-miss重渲染为监督，测试按单次输出与预算内best-of-k分别比较。 |
| 数据来源与标注 | GenCAD-Code/DeepCAD图像–程序配对派生训练数据，400个真实OOD图像另组。候选程序、重渲染图像与独立source design各有计数单位。 |
| 规模及计数单位 | 主文训练163K、测试约8K图像/程序pairs；Table12测试7355例。增强总体约370K examples；Appendix F以80000训练图像、29组采样配置生成约1000000程序，Table11五组selected counts为10000/20000/120000/60000/120000，总330000候选程序。 |
| 划分、泛化与重复控制 | 按source-design/family记录原始图像、候选、FULL/FAIL/SRS筛选、平衡混合与最终训练成员；将Table11阶段330000、最终370K与原163K分别列示。主文约8K和Table12的7355测试成员按各表口径报告。 |
| 指标、基线与预算 | IoU-best使用惯性归一与主轴排列；BLEU/METEOR/ROUGE为程序字符串端点，GT-oracle best-of-k另列。8 A100 80GB、每GPU batch4、最多10epochs并早停；推理候选预算与离线采样、CAD kernel验证和训练成本分开。 |
| 论文版本与访问条件 | 所读ICML2026/PMLR306正式PDF为35页，首稿2026-03-28；会议2026-07、论文集2026-09-29分别记录。原CAD、派生配对和生成增强各沿来源许可/访问条件，固定source IDs与数据版本后作泛化比较。 [Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：BRepGrounding / FutureCAD

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 详细文本描述生成或修订CAD程序，并将语言查询定位到B-Rep primitive；区分程序生成、原语grounding与几何执行。 |
| 数据来源与标注 | FutureCAD从ABC/Onshape人工设计CAD提取标准及chamfer/fillet/shell操作；文本描述与原语query由代码/渲染派生，按图像相似度去重。 |
| 规模及计数单位 | 概述约140K CAD entries、约28K advanced entries、90/5/5训练/验证/测试；Appendix C另以7168例描述advanced test，严格评测另报2个额外invalid。保留原总体与子集称谓。 |
| 划分、泛化与重复控制 | 对照CAD/family、操作复杂度和派生query IDs；DeepCAD与源集合重合，Fusion360 OOD限标准操作。7168与概述百分比分别按实际split/subset成员核对，原语组指标保存各自有效分母。 |
| 指标、基线与预算 | 2048表面点、中心/最大半径归一；CD为双向平方均值之和并乘1000。主文advanced IR1.01%采用部分操作失败仍可用的口径，strict全操作成功另报exact n/d；2/7168×100约0.0279个百分点为算术量。3 SFT epochs、每prompt8 RL rollouts、grounder40epochs分别计预算。 |
| 论文版本与访问条件 | 所读ICML2026/PMLR306正式PDF为16页，首稿2026-03-12，所见arXiv v2修订2026-04-26；会议2026-07、论文集2026-09-29与正式PDF版本日分别记录。数据与派生文本沿ABC/Onshape及发布条件，源码配置与数据权利分列。 [Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：CRAG / MorphoSource

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 给定语义部件或碎片（可附参考图像）预测装配位姿并生成缺失几何；装配形状、生成评测形状与fragment分别计量。 |
| 数据来源与标注 | PartNeXt语义部件、Breaking Bad人工破碎物体和MorphoSource虚拟破碎数据分别组织。MorphoSource正文称10 categories，Table6列8个解剖groups，样本同为3347。 |
| 规模及计数单位 | PartNeXt源资产23519，装配训练15563/评价3903 shapes；生成评价另为4626 shapes。MorphoSource八组1130/1015/489/198/173/129/125/88合计3347，保留分类与解剖分组两个层次。 |
| 划分、泛化与重复控制 | 按原shape/asset family及fracture增强ID分组，分别处理完整/缺件、有图/无图设置。完成基线可接收GT预对齐碎片与图像，CRAG联合解对齐；同一参考图与几何证据下比较。 |
| 指标、基线与预算 | 装配PA按part CD<0.01，另报旋转/平移RMSE、shape CD；生成CD-L1、CD-L2/EMD与F-score按原倍率。4626生成案例中TripoSG有1157解码失败（25.0%），解码总体与有效几何均值分开。论文100K warm-up/150K joint steps、32 H200约3天，global batch256/128。 |
| 论文版本与访问条件 | 所读ICML2026/PMLR306正式PDF为15页，首稿2026-02-26、会议2026-07；精确正式PDF版本日留空。原资产、虚拟破碎变体和各来源许可/访问条件分列；taxonomy到anatomy的对应关系按源映射保存。 [Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：Dream-Cubed

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 输入biome、时间及可选已给定block，直接生成32³ Minecraft类别block ID；按chunk、block词表、源世界/地图和渲染图分别登记。 |
| 数据来源与标注 | Minecraft1.12.2的自然地表、地下与村庄来自程序世界；另经创作者许可采集6个人作地图。biome标签及地图名构成条件，core和人作增强分别训练。 |
| 规模及计数单位 | 概述core1667781 chunks；Natural1521781+Cave146000=1667781。Table1的15行合1846052，其中Village178271；人作地图358762 chunks单列。core词表117、人作增强177 block，按各来源集合及交叠关系比较。 |
| 划分、泛化与重复控制 | 保存世界seed、地图、空间chunk位置、biome、过滤和train/validation/test成员；每biome生成100例、15类合1500渲染图，并用100 held-out chunks作真实参考。15类基础与21类增强按共同类别及固定权重比较。 |
| 指标、基线与预算 | 同骨干MD4/DDPM按采样步数分组；patch2/4对应4096/512 tokens，以20/160 epochs配平token暴露量，chunk重复次数另列。raw FID59.26/59.29与减真实参考后的13.36/13.38分开；19参与者、512模型对模型2AFC trials按人及biome聚合，逐trial每侧显示4个chunk。 |
| 论文版本与访问条件 | 首稿/所读v1为2026-04-22，NeurIPS2026录用与正式出版日分别记录。根软件Apache2.0；Minecraft素材、地图创作者许可与派生数据使用按各来源条款。数据版本以world/map/chunk清单对应。 [Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1) |
| 数据快照ID / 日期 |  |

### 单位对照：ZoneMaestro / SCALE

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 输入设计指令，经功能区图生成室内物体、布局及推导房间边界；SCALE测试时使用文字，生成阶段的floor-plan图像用于构造与筛选指令。 |
| 数据来源与标注 | Zone-Scene-10K来自InternScenes，GT布局反向派生推理链。SCALE由LongCat图像和GPT-4o-mini反推指令，经过格式/质量过滤、语义去重、cache augmentation及balanced sampling。 |
| 规模及计数单位 | SCALE raw22050图像/22050指令，Table10原始行合22043、中间去重行合1324，最终824指令=563几何约束+261控制；focus七组235/149/129/104/82/75/50合824。每层保留指令/图像/来源ID及被选成员。 |
| 划分、泛化与重复控制 | Zone-Scene训练8500/验证500/测试1000，按InternScenes来源隔离；GRPO从训练集取5120例，每cycle2560。SCALE正文CLIP与附录text-embedding-3-large cosine0.8按实际去重阶段对应，保存筛选seed及原始到最终成员映射。 |
| 指标、基线与预算 | OOB/Col体积端点、0.05m导航网格和六维judge各自计量；训练8A100、Qwen3-8B，两轮各SFT2 epochs/GRPO40步，Table11另列self-distillation3轮。10人排序、30评者/20case指令研究及50-case stress各自汇总。 |
| 论文版本与访问条件 | 所读ICML2026正式49页版，首稿2026-05-04；会议2026-07与论文集2026-09-29分记。InternScenes、生成图像/指令和上游生成器依各来源访问条款，采用带筛选阶段与成员ID的SCALE版本进行比较。 [Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：Pano3DComposer

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 输入单张全景及物体mask，生成canonical物体、背景和object-to-world变换；分别保存room、scene、panorama、object和生成视图单位。 |
| 数据来源与标注 | 3D-FRONT提供GT mesh，Structured3D提供全景/GT depth；生成资产拟合mesh的双向CD或可见depth到资产的单向CD+mask形成伪几何监督。 |
| 规模及计数单位 | 论文约30000 rooms/1200 held-out rooms；作者发布README另列6240 train scenes/200 test scenes。按scene→room→panorama/object以及来源数据集对应成员，再比较论文与发布配置。 |
| 划分、泛化与重复控制 | 以room及资产family检查训练/测试交集，保留真实全景的来源与有效样本；GT mesh监督、GT depth监督和推断估计depth分组。论文单全景TRELLIS/Alignment-VGGT/Depth-Anywhere与发布多全景Amodal3R/OmniVGGT/DA3按checkpoint与配置对应。 |
| 指标、基线与预算 | 分别报告scene/object CD、F-Score与bbox IoU及采点/阈值/尺度。训练单4090对齐约2天，C2F总4 GPU-day；主流程20s、加C2F24s随物体数登记。C2F最多5步、改善阈值0.001、固定scale；GT伪几何oracle按额外信息端点列示。 |
| 论文版本与访问条件 | 所读CVPR2026正式10页版，首稿2026-03-06、会议月2026-06，精确正式读版日留空。根代码MIT；Amodal3R S-Lab1.0非商业条件、OmniVGGT MIT和原数据许可分别适用。 [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：Affostruction / Toys4K / Affogato

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 校准RGBD及功能文字生成完整对象和3D affordance热图；主动观察以预测热图选下一相机，按object、query、view及threshold保存评测成员。 |
| 数据来源与标注 | 重建训练使用3D-FUTURE/HSSD/ABO与Affogato train，Affogato训练替换来源重叠的Objaverse-XL；功能监督仅来自Affogato train。Toys4K含4000 toy对象，抽1250用于重建。 |
| 规模及计数单位 | Toys1250对象与作者README所列Affogato1000 test对象分库登记。partial默认首query，all_queries使用全部5 queries；按相同object集合报告query权重及有效view序列。 |
| 划分、泛化与重复控制 | 固定object UID、asset family、query、seed、checkpoint与来源交集。GT完整形状grounding、单RGBD partial和主动多view分组；active-view以GT heatmap最小可见性选择初始相机，后续以预测热图选view。 |
| 指标、基线与预算 | 重建IoU/CD/F@0.05、完整GT的aIoU/AUC/SIM/MAE与partial五阈值0.1/0.2/0.3/0.4/0.5各自汇总。论文主表recon IoU32.67、Fig4 single33.32→8view46.65、release36.27分profile；paper/release partial为9.26/.1044对11.56/.0988。8A100训练1M steps，A6000重建4.74s+功能2.46s=7.20s、16.35GB按阶段报告。 |
| 论文版本与访问条件 | 所读CVPR2026正式11页版，首稿2026-01-14、会议月2026-06。作者仓库根MIT文本署Microsoft；原对象、功能标注、模型和机器人平台按各组件条款，配套object/query/split及checkpoint版本。 [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：GenNOCS / GenOmni

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 类别文字经人工筛选depth parent、纹理变体及image-to-mesh生成canonical资产，再合成RGBD/mask/NOCS/6D标签，分别用于pose transfer与仿真/实机抓取。 |
| 数据来源与标注 | 每类100 depth parents×10纹理形成1000输出。BlenderProc分别生成全合成与混合真实RGBD背景/阴影，SAPIEN以V-HACD碰撞代理和场景尺度/密度进行抓取监督。 |
| 规模及计数单位 | GenNOCS为6类/6000 meshes/600K images，GenOmni为153类/153K meshes/1.2M images。抓取训练每类取100对象、共600 meshes；实机36 unique objects/108 pose estimates，检测与抓取各列实际尝试/成功分母。 |
| 划分、泛化与重复控制 | 同depth parent的10纹理共同分组，保存prompt、人工筛选、生成seed和真实background ID；按parent/background/category分别测试泛化。REAL275下游pose、约100K-image消融、full-data/refinement以及四格texture train/test为独立协议。 |
| 指标、基线与预算 | alignment97%/96%配角度容差、对称及parent样本单位；pose Avg为10种阈值分数均值，仿真grasp/bi/voxel IoU另列。约100K消融阴影变化34.75−30.83=3.92、33.24−29.07=4.17；固定阴影换mesh34.75−33.24=1.51。full-data58.49按其配置对照，实机laptop检测100%/抓取0%按类别分析。人工筛选<10min/category、NOCS准备约2h与生成预算分记。 |
| 论文版本与访问条件 | 所读CVPR2026正式10页版，会议月2026-06；首稿及精确正式日期留空。源生成器、真实背景、资产和标注依各来源条款，数据发布版本由parent/mesh/image及划分清单标识。 [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：SceneMaker

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 输入遮挡场景图像，经对象去遮挡、canonical geometry与pose估计组合3D场景；asset、room、scene、image/view和对象单位分别记录。 |
| 数据来源与标注 | Objaverse筛选透明、缺BSDF/albedo、纯色/过暗材质，得到约90K资产，以Polyhaven环境/纹理地面和随机旋转组合200K场景/8M图像。去遮挡另用GPT caption/FLUX及合成cutout/crop/brush生成监督。 |
| 规模及计数单位 | 室内MIDI3D/InstPIFu按room ID合20K scenes，留1K test；混合200K open-set训练另留1K open test。去遮挡10K三元组、1K验证图/500余类别按独立阶段登记。 |
| 划分、泛化与重复控制 | 以room/source asset family及renderer版本保存成员与有效失败数。论文室内25K steps、混合40K steps配平数据与训练预算后比较。发布YAML的midi及openset索引切片，连同实际loader语义、过滤与object列表对应到论文测试成员。 |
| 指标、基线与预算 | 去遮挡PSNR/SSIM、对象CD/F-score/volume IoU与场景CD-S/FS-S/IoU-B分组，固定采点、尺度和阈值。GT mesh pose消融与Complete points按额外输入列示；2–5对象训练与6/9对象示例按条件列示。论文24层图与发布16层/50steps/sep_both按checkpoint比较。 |
| 论文版本与访问条件 | 所读CVPR2026正式11页版，首稿2025-12-11、会议月2026-06。根代码Apache2.0，Objaverse原资产、Polyhaven和FLUX/Flux Kontext/Step1X-3D/MoGe各按来源条件；作者数据入口与数据成员/版本清单对应。 [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf) |
| 数据快照ID / 日期 |  |

### 单位对照：WonderZoom

| 字段 | 对照口径 |
| --- | --- |
| 任务与输入输出 | 输入源图及各尺度文字，逐层生成多尺度3D世界，以scale-aware surfel opacity连接尺度边界；统计source hierarchy、新尺度state、novel view及人评trial。 |
| 数据来源与标注 | 测试8源图含6真实/2合成，跨field/city/forest/underwater；同一源图的E0–E4构成层级，细尺度新物体由生成先验补充，比较采用相同camera path与prompt。 |
| 规模及计数单位 | 每源4个新增尺度，共32个新state；每state9个novel views，设计上32×9=288个state-view位置。以8个source hierarchies为聚合单位，报告有效位置及失败；200个2AFC结果另列参与者、method/criterion分配及重复关系。 |
| 划分、泛化与重复控制 | 按源图、prompt family、camera轨迹及上游版本配对；render指标先按state、再按hierarchy汇总。scale边界测颜色/opacity/depth与有效primitive数，源surfel保持、depth微调和新增surfel优化分别登记。 |
| 指标、基线与预算 | CLIP、CLIP-IQA+、Q-align、NIQE测语义/感知，2AFC分zoom/质量/prompt。每新scale生成62.1s与原生渲染3.40GB/97.2FPS为不同步骤；opacity调制消融对照7.96GB/1.4FPS，内存变化4.56GB/57.29%、FPS比69.43仅在该渲染条件比较。浏览器展示器按其实现另列。 |
| 论文版本与访问条件 | 所读CVPR2026正式11页版，首稿2025-12-09、会议月2026-06。作者自有代码许可grant状态：空白；第三方组件含非商业条款，源图、生成器及场景各按原入口访问条件，数据版本与scene/scale/camera清单对应。 [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf) |
| 数据快照ID / 日期 |  |

## 逐篇数据与指标

| 论文 | 数据 | 指标 | 协议 |
| --- | --- | --- | --- |
| [Wayfarer / Consistency-driven Expansion](https://arxiv.org/abs/2612.04915v1) | 24合成全景；5长路线输入；7场景人评 | Start PSNR/LPIPS；CLIP-IQA+/Q-Align；coverage；历史far-field PSNR | 24个两全景场景同pose评，12户外子集；长路线5输入按各方法路径但匹配归一化距离；27人评7场景。R2修复上限，候选1.5/1/.5×当前非天空median depth。 |
| [TopoRefine / Vertex Correction](https://arxiv.org/abs/2612.05606v1) | Objaverse/TexVerse/内部数据；TaoFlowForge/MeshFlow各300 | CD-L1/HD/ECD↓、NC↑、按reference面数归一化Euler差↓；vertexF1 | 近900K私有/公开mesh重建预训，约400K TaoFlowForge生成-GT配对与合成破坏混合；两生成器各300测试、同参考资产且训练排除；MeshFlow未见适应。 |
| [SARe++](https://arxiv.org/abs/2612.05199v1) | BreakingBad Everyday/Artifact（合成纹理）；OmniObject3D传原texture；RePAIR原生纹理。FantasticBreaks/FRACTURA补充结果未核未引用。 | PA@fragmentCD&lt;.01；object CD×10^-3；rotation RMSE度/translation×10^-2；query预算时延。 | 5120query面积分配，监督100epoch/4RTX4090；K≥15后训20epoch，50Euler步，最多50fragment。四项reward为pose/shape/contact/verify，但精确定义/权重在外部补充未取，推理不需GTreward；纹理合成可利用训练GT装配，不作为测试额外GT。 |
| [DuetCrafter / Hybrid Agentic Modeling](https://arxiv.org/abs/2612.06105v1) | 16例多类型复杂物体；约650K训练资产；生成参考/多视图 | CLIP-T/I（100×2.5尺度）、SigLIP2-I、VLM Geo/Aes/Sem；阶段耗时 | 16例benchmark，4正交clay renders；同Astra(high)代理比较，另Sol(high)消融。合并正文附录：约650K资产，四视图训练32GPU27K步，SMD32GPU6K步得4步学生；独立图像生成与模型调用成本另计。 |
| [ContiStyle3D / Bilinear Latent Surface](https://arxiv.org/abs/2612.05511v1) | MorphAny3D/StyleSculptor/DiDE来源参考；120triplets及10例子集 | CLIP-I↑、颜色MS-SWD/C-Hist↓、灰纹LPIPS↓/SSIM↑、VLM-C/T、源mesh CD/HD | 10内容×12纹理=120triplets/480端点，15palette循环；参考/几何评估只10triplets；固定seed，TRELLIS1 image-large冻结，采样8/8/80步、调色30iter。 |
| [BLIP-3D / Unified Conditioning](https://arxiv.org/abs/2612.04855v1) | 资产数与PBR子集、200对象/169作者、199材质样本、40交换色对/80prompt、5评者/50例分别计。test/val从所有池移除为作者协议，跨baseline私有训练不可独立穷尽验证。源许可、派生合成和各encoder/VAE依赖条款分别保留；公开数据规模及仓库声明不等已取得所有素材。 | 几何CD/F@0.01/0.05/NC/HD95；固定reference几何材质LPIPS/PSNR/SSIM/FID/CLIP-FID/CMMD。文本H-CLIP/KD/FD与prompt相似分开，稀有概念无GT。四view含对侧，三view排对侧分别测DINO相似；交换色对由blind VLM judge评分并与第二judge核一致。 | Table2实数合计1915823资产：1433828真实+481995合成，PBR1516829；新增Real646328，另有TexVerse494287与TRELLIS293213。三流各300K步/batch256，文本真实60%/合成10%、单图15%/多图15%。test200来自169artist，val200独立；hash/精确几何/latentcos<0.95排训练近邻。512评测、seed0；geometry n200，reference-geometry材质n199；人评5人/50例。 |
| [Split-and-scale](https://neurips.cc/virtual/2026/poster/153852) | 训练/验证/测试对象、200重建/2000生成对象、150输入视图、100监督视图与16M采样点分别计。LiTo按本题划分留出不代表其他baseline也留出；美学筛选与跨模型训练暴露随结论保留。Gaussian外观、mesh decoder和flow点云分别描述，源资产权利/渲染许可另核。 | LPIPS/PSNR/SSIM；mesh与flow点云CD分别报告。生成FID与表列KID10^-3，input/horizon/random相机分组。Table1显存及单forward+backward时间为训练步，非每对象生成耗时；FLOPs按backward为forward两倍估计。 | Objaverse-XL/TRELLIS子集80/10/10。重建从美学最高1000个测试对象中随机取200，1036²、150视图回投影取16M点、100监督视图。生成用美学最高2000测试对象，另分input/horizon/random camera；CFG3，450K步/batch256。作者明确这些测试对象在TRELLIS及TRELLIS2训练集中。 |
| [StructParts](https://neurips.cc/virtual/2026/poster/153133) | Partverse-XL；PartObjaverse-Tiny200；ABO200；Hunyuan3D/P3-SAM脚手架。 | part/shape CD、F@.05/.10；scaffold噪声和标签扰动；训练GPUh。 | PartverseXL36K物体/240Kparts，watertight remesh，8H200四天40K步=768GPUh。PartObj200 UID留出：GT bbox/mask的逐part归一，预测scaffold的整体归一分列；另同预算重训X-Part。 |
| [HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101) | ShapeNet55类中的Chair/Airplane/Car；Lamp/Vessel在同PDF附录。 | 1-NNA(CD/EMD)距50%的绝对差；COV(CD/EMD)；组件消融。 | ShapeNet椅/飞机/车，32³ patch4，1000DDPM步，10Kepochs batch512；HMC尺度3/4/5、窗64；条件VAE latent64单独2000epochs。主表训练bank抽样与VAE生成条件分列，消融较小2000epoch配置。 |
| [DirectUV](https://neurips.cc/virtual/2026/poster/153147) | 训练单位为约100K有纹理mesh，来自TexVerse、PartNext、Objaverse；测试GSO 200对象，UV岛分组77/48/23/46/6，合计200。高岛数泛化组为held-out TexVerse 220/134/64对象，合计418，分别10K–20K/20K–50K/>50K岛。每对象多视图渲染相关，不能作为新增独立对象；六对象最高GSO岛数组另记48渲染。论文给出训练排除声明，精确对象ID与验证集规模未列；源资产与模型访问/许可各按官方条款处理。 | 全局albedo PSNR/SSIM/FID/KID；表1 KID按论文列值保存，表8明确KID×10^4，跨表比较先统一倍率。接缝协议匹配同一表面边两侧内移一texel的UV条带，GT-referenced discrepancy为预测跨缝RGB跳变幅度与GT幅度之差的绝对值，RGB归一化[0,1]。按投影覆盖union mask区分visible/unseen并报告区域PSNR/SSIM/LPIPS增量；岛数分组比较逐图指标并保留对象N。 | TexVerse/PartNext/Objaverse合并筛约100K textured meshes，1024×1024纹理/CCM，过滤过多面、低质UV及严重碎片。四个方位0/90/180/270度、仰角5度；每步随机0/1/2/4投影视图并混合shaded/albedo扰动。8 A800、batch16/GPU、170K步。测试200个GSO对象，论文声明与训练不重叠，同mesh/单张正面参考；全方向albedo渲染含上下视角。另有418个held-out TexVerse对象按UV岛数分组。推断Kiss3dGen多视图→粗UV→28 Euler步；单A100-80GB、batch1的1024²去噪36.40秒/18.04 GiB，512²为13.38秒/15.20 GiB，计时只覆盖去噪。 |
| [Mesh BDF](https://neurips.cc/virtual/2026/poster/154136) | TexVerse；Toys4K；TRELLIS.2生成稠密资产。 | CD×10^-3、HD、\|NC\|；严格体素单位vertexF；同面数QEM比较。 | TexVerse筛180K，8H200，VAE16小时/flow24小时；Toys4K200个≤10K面、100个≤40K面。先TRELLIS.2生成稠密mesh，再给AR基线采样点；本文还取得对应shape latent，输入信息不完全同构。几何比较对该稠密生成mesh而非艺术原始GT，30K采样点。 |
| [Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806) | Minecraft1.12.2；Dream-Cubed core/6个人作地图（作者授权采集）。 | adjusted per-biome FID；人评胜率及试验数；block分布；长世界H100耗时。 | 15biome/117block、人作增177词表；每biome100生成、合1500图，减真实参考FID。MD4/DDPM同patch2；patch4更省但结构/可控下降。19校内Minecraft熟悉者2AFC，可转动观察；世界扩展5×5/4×4有限展示。 |
| [MoCA](https://neurips.cc/virtual/2026/poster/153055) | PartObjaverse-Tiny200；ABO100；3D-FRONT/MIDI处理划分；Trellis500K消融。 | 合并点CD/F@.1/.05、Self-IoU；scene/object CD；单forward毫秒。 | 近2M公开/专业混合watertight part资产，512token40K步→1024token10K，32H20；scene追加10K/8H20。PartObj200/ABO100；PartCrafter用front图其他随机图。Scene3D-FRONT输入含额外实例mask；&gt;16实例主要定性。 |
| [SILSA](https://neurips.cc/virtual/2026/poster/149726) | 训练mesh、每轴窗口/384token、16³anchor、256³解码网格、200测试对象、50真实图分别计。保持源ID/资产许可/归一化/训练排重和测试图像来源；真实图缺少GT几何时，不把它们自动加入需要GT的拓扑统计。主文未逐项给两个测试群体的指标样本对应。 | 重建CD/F@0.01/0.005/IoU/平均Betti误差；生成CLIP/FD/KD/PSNR/LPIPS/COV/MMD。PSNR用dB差描述；KD持平单列。显存、固定token及表列秒/shape分别记，仍有三维体解码与提面成本。拓扑平均误差和逐对象精确拓扑正确率分别测。 | Trellis500K训练；200随机Toys4K资产和50真实图像，作者声明与训练无重合，具体成员/检查方式主文未列。VAE训练显存以batch4/单A100测，Table3推断标为端到端每shape秒，完整计时边界/采样设置需随实现核对。所读v2为2026-11-25；NeurIPS poster2026-12-12，正式论文集日期未知。 |
| [Workflow-CAD](https://arxiv.org/abs/2611.38444) | Workflow-CAD-Bench；CAD-1K/Fusion360/AutoMate抽库；Text2CAD200独立测试。 | all-checks Pass@1、加权geometry/structure、33连续驱动+17三pose运动、tokens；Text2CAD所有caseIoU与仅成功CDHD分列。 | 200任务＝100text+50drawing+50assembly；约50专家作、150LLM在专家持续指导下造。主Qwen3.8FlashNextFP8 temp0/medium无cache；part40调用，assembly每part40+装配100；SolidWorks2025。人类机械专业研究生每task2小时。 |
| [TOPFlow](https://arxiv.org/abs/2611.37005) | Objaverse/XL；Toys4K；DenseMesh生成资产。 | CD×10³、HD×10²、NC；V2S×10³、DCD、F@1/128；denoiser参数。 | 1.17M Objaverse/XL，8H20六天350K更新；1024³八叉树逐层20Euler，输入16K/40K表面点及法线。Toys1068/Obj500/DenseMesh222留出；Nexus为控制重实现非官方checkpoint。125温度组合在128物体测试，正文另指独立验证在同PDF附录，未当主结果等价独立证据。 |
| [Rattan](https://arxiv.org/abs/2611.36991) | Objaverse-XL；Toys4K；DenseMesh；DINOv2/VecSet条件。 | CD×10³、HD×10²、NC（10⁵采样）；GT顶点EdgeF1；训练更新数、vertex-stage NFE/H20秒。 | 1.17M ObjXL&lt;8K顶点，1024³；Octree500K/Edge200K更新，50步网格adaptive tau-leap，边50步。Toys1068/Obj500/DenseMesh222；16K/40K点输入，Nexus两阶段控制重实现。连接独立实验使用GT顶点，主mesh使用预测顶点；图像条件仅定性主图。 |
| [Spe3DUp / Faithful Trajectory Distillation](https://arxiv.org/abs/2611.34141v1) | 主文未明确完整训练/测试数据与样本数，未取外部附录；条件为图像与粗几何 | CD×1000↓、F@.01/normal↑、silhouetteIoU/ULIP↑、完整链路时长 | Hunyuan3D2.1粗形+UltraShape细化，teacher50/50有CFG，student10/5无runtimeCFG；L20计延迟，FTD约1300A800GPUh，主DMD570、延长1400预算另报；同teacher粗形隔离refiner效应。 |
| [CADMAGEDDON](https://arxiv.org/abs/2611.22563) | DeepCAD；Fusion360；MCB；BenchCAD；CADENA-Bench；BenchCAD2。 | IoU/GMS在有效几何上均值，CD8192点中位×10^3、IR；BenchCAD2 .8校正voxelIoU+.2Betti、surfaceF1/成本。 | DeepCAD/Fusion/MCB各300、BenchCAD1000、CADENA60；主表一次尝试/30或60命令，FP8可装单48GB但报告主实验四GPU tensor-parallel/250Kcontext。BenchCAD2公开23件best-of≤5，QwenCode对照best-of2，不与主表一次混同。 |
| [Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659) | Parametric CAD Bench v3 100任务/130原生参考文档，100最终reference统计687features；不是CADBench/BenchCAD/CAD-bench。 | mean continuous task reward、perfect reward=1率、geometry/spec分量、zero/exception；API成本/scorepoint、完整trial分钟。 | 2026-09-24固定版本13完整model-agent系统、每task一个finaltrial；例外0，overall按30/30/40加权。95%区间针对100任务样本而非重复运行方差；create-edit由同agent从文本造base，不是给外部CAD编辑。 |
| [BrickWright](https://arxiv.org/abs/2610.31651) | BrickNet-512；LDraw部件目录；拓展图条件/29K砖场景/编辑/运动仅定性。 | collision/floater-free、有效率、component/part数；VQAScore/PE/SigLIP2；validate调用、耗时/美元。 | BrickNet512文本，4种agent同$5/sample预算，触预算取最新产物。主表含专家复查可能false-positive；无API与无validator分别消融，但后者同时撤render工具。成本按2026-10含缓存；宏/工具动作不是学得policy权重。 |
| [SightCAD](https://arxiv.org/abs/2610.11954) | SceneNet嵌入CAD-Recode/Text2CAD；DeepCAD/Fusion360；T-LESS；MP6D。 | IR、有效样本medianCD/mIoU、失败计0的mIoUeff；policy-neutral与coadapted分列。 | CADRecode523K/Text2CAD44K置7种SceneNet房间/三种遮挡，gt表面8K点raycastfeasibility；K1–5。约4Ktest政策比较用绝对尺度；跨方法各自unitcube，Deep/Fusion各100、TLESS30合成/138真实、MP6D20/200；实拍额外align-net/吸附网格，canon额外SAM/曝光/背景。 |
| [IterCAD (Hu et al.)](https://aclanthology.org/2026.emnlp-main.1466/) | IterCAD-Draw1000；IterCAD-Edit200；Text2CAD8046；CADPrompt200。 | IR；成功执行样本的Mean/MedianCD（表值×10^3）；全样本CD-TR/AUC-TR：x=-log10τ∈[1,5]、401等距点、梯形积分除区间长度4，失败/缺失/非有限/负final_cd保留分母且不召回；平均轮次。 | 8A100、SFT3epochs，RL组8/最多5轮，K2；Draw1K/Edit200/Text2CAD8046/CADPrompt200。格式严格，违例整轨迹invalid；Mean/MedianCD仅有效样本，AUC-TR将失败计零且按固定log容差积分。 |
| [CADWorld](https://arxiv.org/abs/2609.16251) | CADWorld200：63Sketch、77Part、25Assembly、15CAM、3FEM与其余17应用任务；FreeCADUbuntuVM。 | 严格taskSuccess；保存/结构/几何/工艺诊断；all-run与success-only动作/成本/时间；GUI/terminal协议。 | 11工作流、183知识点，约1300人工时；100有precondition、122instruction images。7agents同VM最多100GUI步，可每步多动作；不同API/上下文差异保留。人类87%是一名专家参考pass，不是工程师总体调查；terminal50任务另设协议。 |
| [IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020) | CADExpert；IterCAD-RS中间状态，包含正确STOP与可执行但几何有误的REVISE。 | IoU、Mean/MedianCD、Exec；多轮停止比例；同backbone单/多轮消融。 | StageI8960pairs，II22000，III4480；Qwen3.5-9B及Qwen3VL8B，三阶段各1epoch/lr1e-5；RL组4、最多4轮。主文未展开几何reward精确定义/判停阈值，完整配置需对照补充说明。 |
| [RA-CAD](https://arxiv.org/abs/2608.05714) | 清理后的CADFusion与Text2CAD参数序列；基础line/arc/circle及extrusion token。 | tokenF1、CD均值/中位、IR；主表统一×100，不能混用其他CAD论文倍率。 | CADFusion20K/Text2CAD60K清理GT不可实例，保留90/5/5，Text2CAD仅intermediate描述。9epochs/r32冷启；FAO组8/批16/最多5轮，2×4090（正文括注48GB未细分单卡/总量）。Repeat5基线取首个可执行，不是最佳几何。 |
| [Meshy T2](https://arxiv.org/abs/2607.28675) | 115对象/建筑/生物/角色；Meshy6生成参考几何，非真实扫描GT。 | CD/HD/绝对normal一致性；wireframe render FD(Inception/DINO)；非流形边/tri-to-quad；成功率/中位全链时间。 | 115参考照片，GT为Meshy6生成后降到100Ktri；约4Kface，10K采样点/bbox归一CDHD；retopology模型有mesh条件，image-to-mesh仅图，AR先图生dense再retopo。20分钟/无CUDAerror/至少1face为成功，time为成功样本中位。 |
| [Nexus](https://doi.org/10.1145/3811344) | Objaverse；Toys4K；真实图定性。 | CD/HD；edge CD；边/面F1与Elo/成对偏好；图条件ULIP/Uni3D。原文NC定义/范围不一致，不用该项跨法排名。 | 约1M Objaverse/XL&lt;20Kfaces；500 Objaverse/900 Toys4K留出。32A100，vertex400K/AE50K/topo200K；各树层20步及topo20步。点条件8192点/normal，CDHD以bbox\[-1,1\]和50K表面点；图条件另DINOv3。 |
| [SphericalDreamer / Panorama Fusion](https://proceedings.mlr.press/v306/schnepf26a.html) | 论文公开文本prompt集；合成户外自然场景；无真实3D GT | BRISQUE↓、非背景像素Coverage↑、长路径渲染、总时长 | 主评N3全景，场景尺度对齐后每场景20旋转/20平移/20组合相机，以透视相机量化；户外自然场景为主。A100的Table10报告总39m19s，包含视频渲染2m36s，调和融合14m41s。 |
| [PhysForge / KineVoxel Injection](https://proceedings.mlr.press/v306/yang26cf.html) | PhysDB；PhysXNet；PartObjaverse-Tiny；PartNet-Mobility/Infinite-Mobility | 规范化空间几何CD/F1；bbox/voxelIoU；物性表的MAE与文本CLIP；joint-axis/pivot error。PhysXNet绝对尺度MAE单位cm，PhysDB单位m；共同五类与全类关节分别评估。 | PhysDB150K Objaverse对象的人机注释不含精确全量轴；连续关节训练另用PartNet/Infinite-Mobility。评PartObjTiny200、PhysXNet1000、PhysDB1000、关节340；mask与GT部件数条件分列。 |
| [CADFit / Residual Program Fitting](https://proceedings.mlr.press/v306/nehme26a.html) | DeepCAD；Fusion360 Gallery；ABC | 对齐后对齐后CD↓、体积IoU↑、IR↓、程序长度、运行时；mesh-to-CAD与含上游生成器的image-to-CAD分别计量。；mesh-to-CAD与含上游生成器的image-to-CAD分别计量。 | DeepCAD复杂test300、Fusion360300、ABC易中难各300；图生CAD每档150，以Hunyuan3D加封闭/平滑/简化为上游；CD与IoU前作刚体及全局尺度对齐。无先验消融随机取100个loop，与学习先验的候选预算对比。 |
| [CRAG / Joint Flow](https://proceedings.mlr.press/v306/jiang26ab.html) | PartNeXt；Breaking Bad everyday；MorphoSource虚拟碎裂；FRACTURA真实骨折定性 | 组装RE/TE↓、PA（部件CD<10^-2）↑、全形状CD↓；生成CD-L1×10^-2、CD-L2/EMD×10^-3、F-score@1%/5%、解码失败率，任务与单位分开。 | PartNeXt2–20部件，训练15563/组装评3903；生成任务另4626形状，不能混同。100K+150K步，32H200约3天。完整/缺件与有无参考图分别比较，补全基线获得GT预对齐额外条件。 |
| [ProCAD / Clarify Before You Draw](https://proceedings.mlr.press/v306/yuan26p.html) | DeepCAD-derived Text-to-CadQuery；synthetic ambiguity；100 human cases | CD表值×1000↓，所选源码为双向平方最近邻均值半和；IR↓与成功几何CD分开；Efficiency是问题匹配/冗余得分，Resolution是澄清解决得分，均非实测时长。 固定作者源码的CD返回两向最近邻平方距离均值的半和；pipeline在GT与生成mesh各自调用normalize_mesh后采8192点。对应归一化与采样实现决定单位和随机性，比较时统一这些条件。 | 10K清洁语料；coder训练1600/测试1000，2H200两epoch。clarifier6063/2469约半明确半模糊，GPT5mini模拟及Haiku外测；人测setup抽100case，标注者有原精确规范和参考图，IR有效分母/重复平均未列。 |
| [VLM3D / Differentiable Critic](https://proceedings.mlr.press/v306/bai26d.html) | GPTEval3D110 prompts；native24案例 | 六维GPT-Elo↑；CLIP-D/FID/CLIP-FID/Geo↓；时间 | 优化分支用110 GPTEval3D prompts、GPT4o-mini pairwise Elo，单A100每资产2.2h。native分支50步约60s，另24个展示案例prompt；优化与native设置、骨干版本和样本选择分别记录。 |
| [XSpecMesh / Multi-head SD](https://proceedings.mlr.press/v306/chen26dn.html) | Objaverse约10K训练shape；200个上游模型生成的参考mesh，难度约20%/40%/40%；示例图来自Hunyuan3D2/TRELLIS仓库。70名参与者、每问卷20case，1400回答不当独立参与者数。 | CD/HD↓；SCR=接受token数/解码步数；step latency与完整mesh序列时长分别计；watertight/two-manifold ratio↑、boundary/nonmanifold edge ratio↓；人评选择。 | 约10K Objaverse；两A800约8h，先head30epochs再head+LoRA10epochs（rank16/alpha32），D4、delta0.5、骨干loss权重50。200测试mesh由Hunyuan/TRELLIS仓库示例图的生成资产构成，非真实扫描GT；各采1024表面点，RTX3090计完整mesh序列。70人×20case=1400评分。 |
| [FutureCAD / BRepGround](https://proceedings.mlr.press/v306/li26jd.html) | FutureCAD standard/advanced；Fusion360；Onshape | G-F1/R-F1、BRepGround mAP/F1；CD为双向平方最近邻均值之和，表值×1000；IR按kernel有效性。所选评测代码CD只聚合valid，分组命令F1只聚合valid且该组F1>0的记录，分别保留分母。 | 约140K CAD，90/5/5划分，约28K含高级操作；3epochSFT、GSPO每prompt8rollout；grounder40epoch。详细说明输入；Fusion360仅标准操作。CD取2048点、质心居中/最大半径单位球归一化。高级主评允许部分primitive失败。 |
| [TextMesh4D / JDF](https://proceedings.mlr.press/v306/dai26h.html) | 基线论文prompt合集；人评31参与者/48 prompts/五维1–5评分。无真实4D GT；输入text、image、video或3D与零样本/数据驱动基线分组，演示内容不是同条件独立重跑。 | 多视多帧CLIP↑、GPT-4V选择、人评AQ/SQ/MQ/TA、GPU与耗时 | 逐prompt静态+动态优化约1.5h，RTXA5000/24GB；Adam lr0.01。31参与者在48 prompts上对五维作1–5评分；多视多帧CLIP和GPT4V选择另计。附录区分官方重跑、作者重实现及项目演示视频来源。 |
| [TIMI / ISG+SGU](https://proceedings.mlr.press/v306/cai26n.html) | 3D-FRONT；Real-Data；FLUX.1 Kontext合成；500例扩展集 | CD-S/O、FS-S/O；实例质心集合的双向最近邻Euclidean LCD；SSR=min(Npred,Ngt)/max(Npred,Ngt)是数量一致比；500例表给边际95%CI，不能直接推出配对差显著性；时间。 | Hunyuan3D2.0默认推理，Grounded-SAM masks，前4层/前15步，alpha .1、sigma1.5；30个3D-FRONT合成、20真实、20FLUX风格例。合并附录另报告500例及TRELLIS迁移。 |
| [SceneSmith / Designer-Critic-Orchestrator](https://proceedings.mlr.press/v306/pfaff26a.html) | SceneEval-100等210prompt；ArtVIP/HSSD；Drake scene simulation | 人类偏好、CNT/ATR/OOR/OAR、对象比例OOB；COL为穿透>1mm对象比例↓、STB阈值稳定率↑；NAV/ACC及机器人任务成功；报告研究成本/吞吐设置时长。 | 210prompt=179房间/31多房；205完整参与者、3051有效比较。Drake COL为对象穿透>1mm比率；STB在5秒/1ms步长下测<1cm位移及<0.1rad旋转，墙顶固定、地毯排除；baseline补V-HACD/统一密度物性。 |
| [SPADA / Test-Driven CAD Assembly](https://proceedings.mlr.press/v306/zheng26q.html) | SPADA-Bench-Verified；CADPrompt | IR↓、IoU↑；CD为双向非平方Euclidean均值半和、HDD为最大最近邻距离，表尺度10^-3；PR为任务内测试均值，APR为可执行且全部benchmark测试通过的任务比例。 | SPADA-Bench-Verified含10K单件/1.7K装配，SCAD/CadQuery/build123d；默认Gemini3flash；500assembly反馈消融、100part+100assembly反思子集与全测试分开。200任务verifier审计；2000表面点、ICP刚体对齐后测距离。 |
| [SAMT / Face-Specialized Mesh+Texture](https://proceedings.mlr.press/v306/wang26bf.html) | Ava-256、FaceScape、NPHM整理成35K头mesh，1300+身份、20+表情/身份；50 portrait相似度case与RenderMe-360几何测试分别计量。完整身份级训练/测试去泄漏控制及几何评测样本数未明。 | CD↓、F1↑、ULIP/Uni3D↑、CLIP↑、FID-CLIP/CMMD/ArcFace↓ | 35K watertight头、1300+身份/20+表情，Ava256/FaceScape/NPHM；2048×64latent，backbone5e−6/LoRA2e−4且joint训练。无GT相似度50例，RenderMe360测CD/F@0.01（样本数未明确）；纹理固定同一无纹理mesh。 |
| [HiCAD / CMTA+SARL](https://proceedings.mlr.press/v306/zhang26de.html) | HiCAD/DeepCAD；synthetic sketches；100 human-drawn sketches | IoU↑、IR↓、CD×1000 mean/median↓、face graph GED reward | Qwen3VL4B、4A10080GB、SFT2epoch；DINOv3相似&gt;.99去重后DeepCAD原划分82075/4536/4015；100test对象由人手绘，专用baseline同数据重训。 |
| [DoSs / Superquadric Diffusion](https://proceedings.mlr.press/v306/liu26eo.html) | ShapeNet三类；Marching-Primitives分解 | 1-NNA接近50%更好、COV↑、状态KB、去噪时间 | ShapeNet Chair/Airplane/Car经Marching-Primitives预拟合；每类4000epochs，单4090约2h/2GB；100步去噪，2048表面点评分。 |
| [ZoneMaestro / Zone-Graph+Z-GRPO](https://proceedings.mlr.press/v306/zhang26fl.html) | Zone-Scene-10K/InternScenes；SCALE824 | OOB/Col为体积数值↓（所读主表未注明统一量纲）、物体数；GPT4omini六维1–10分、人类名次↓；0.05m占据网格NAV/WFR/ACC/MCW/REACH/E-NAV；生成成功和LLM调用。 | Zone-Scene10K=8500/500/1000，InternScenes来源不交叠；8A100 Qwen3-8B，两轮各SFT2epoch/GRPO40步。SCALE由22050图像/指令筛至824，生成时只文字。人评排序10人，独立指令研究30评者/20case。 |
| [LabBuilder / LabForge+LabGen](https://proceedings.mlr.press/v306/cao26ad.html) | LabForge176注释实体含试剂/仪器/房间设施，非176独立mesh；实验库七类反应，benchmark30流程。KB条目/所需资产/生成布局/转换/策略episode分别计；主比较表未列重复生成次数、独立holdout和完整资产许可清单，按来源版本记录上游访问权。 | OB/CN为每布局违规数；Asset为场景全部所需资产齐全的二值均值。Step Nav聚合有序转换，Prot.Nav要求全过；化学分数先乘资产齐全再跨场景平均，附录另有几何eligible、关键类worst-three和储存/玻璃平均。语义0–10；策略SR/SPL目标0.5m。 | 同30筛选实验/注释资产池；Holodeck+额外给相同结构协议，其他baseline导航按其接口不适用。知识库176实验室实体与30流程任务分开。规划半径0.3m，策略成功阈值0.5m；步骤转换/整协议导航分列，停止可按可达/平台期/迭代上限，预算随运行记。 |
| [HIVE-3D / Hierarchical Voxel SR](https://proceedings.mlr.press/v306/zang26c.html) | Objaverse-XL10K；3D-FRONT；真实场景照片 | CD↓、F-score↑、IoU↑、耗时；渲染SSIM/PSNR/LPIPS/CLIP | 1万ObjaverseXL物体/24视角训练，4RTX4090；3D-FRONT及真实照片测试；与整体/组合管线分开比较。 |
| [GIFT / Geometric Feedback Tuning](https://proceedings.mlr.press/v306/giannone26a.html) | GenCAD-Code/DeepCAD；400 OOD images | IoU-best↑、不同采样预算的meanIoU、文本相似指标 | GenCAD-Code163K训练/8K测试，另400真实图OOD；训练扩至约370K、最多10epoch通常3–4；IoU-best先惯性归一化/主轴排列取最大，有GT的离线验证仅用于训练。 |
| [CG-MLLM / TokenAR+BlockAR](https://proceedings.mlr.press/v306/huang26be.html) | Trellis500K、Objaverse++/MIX用于三维训练，LLaVA-OneVision用于图文；Toys4K heldout。资产、渲染图、短合成caption、问卷和评分点分别计量；所读设置未给出完整资产级去泄漏审计。 | p-FID/p-KID↓、CLIP/IQA+/MUSIQ↑、人评；caption BLEU/ROUGE/METEOR↑ | Trellis500K/Objaverse++高美学子集及LLaVA-OneVision；Toys4K heldout；16H20，latent512→4096，condition dropout0.9→0.1，50采样步CFG7.5；100份问卷约2400评价点，非100名独立参与者。 |
| [A3PL / GCO](https://proceedings.mlr.press/v306/guan26g.html) | 五任务共享DeepCAD来源，非五套独立来源语料；输入模态/表示分别记录。新实验保留规范对象ID、预处理、划分、文本/视图衍生和上游权利；确切split计数及CD无效样本处理留未知字段。 | primitive/extrusion F1、mean/median CD显示×10^3、IR；表示不同的DeepCAD/Drawing2CAD baseline F1空格与0分区分。语法符合、实体可执行、设计忠实度分开，距离采样/norm/invalid处理随协议记录。 | 五个DeepCAD来源任务/模型：DeepCAD序列、Text2CAD/CADFusion文本、Drawing2CAD SVG、DeepCAD-LFA点云；8RTX3090，各基线原设置。两几何权重10，ESAug概率分别0.7/0.5/0.1按任务配置；主设置未列统一成员划分、N或CD无效输出eligible规则。 |
| [3D MeanFlow / PointPlug](https://proceedings.mlr.press/v306/zhong26b.html) | ShapeNet airplane/chair/car分类训练；每个测试shape的20个partial分别评估后取均值，200观测点→2048输出点。nuScenes验证及KITTI测试用于检测；形状、partial、帧和ROI分别计量。 | 补全CD×1000/EMD×100↓；无条件生成1-NNA接近50%；检测AP/NDS及每帧端到端时长；单shape采样前向另计。 | ShapeNet三类独立训练；每shape20视图各200观测点→2048输出；A800 batch1前向计时，baseline主表时长引自原论文；nuScenes/KITTI只补Car，报告全检测链延迟。 |
| [Instruct-Particulate](https://arxiv.org/abs/2606.14699v1) | Lightwheel243/14类；HY3D-Bench-Part-Level117K；Synthetic27K；Articraft10K；PartNet/GRScenes | part匹配precision/recall；罚未匹配gIoU/PC/mIoU；完全展开OC；关节角度AE/位置LE | v1合并正文17页；PartNet2.3K/GRS1.8K＋117K普通parts＋27K伪运动parts＋10K Articraft；采样权重.17/.10/.18/.22/.33。16Blackwell/100K/b128，shape10240点、query4096、6层dim768。Lightwheel243按image/mesh/GT运动条件三组；消融选每run最佳checkpoint。 |
| [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) | 训练合并Objaverse++/ShapeNet/3D-FUTURE/HSSD/ABO；Toys4K来源4000mesh/105类，与实际eligible输出数分开。点/法向与表面占据体素均是条件信息；跨来源重复和训练测试成员另记。 | CD按原表×10^-1列保留显示值、HD、有符号NC及绝对NC；压缩L/(9N)，N为三角面数；200mesh上的token/s另计编码和完整资产耗时，独立检查自交/流形/水密性。 | 800K多源mesh、1000–16000面，600M/24层、7bit、16×8分层；8GPU每卡batch4、200K步约两周，GPU型号所述设置未列。Toys4K统一seed和temperature0.5；缓存吞吐单独取200mesh，同GPU。 |
| [GaussianZoom / Geometry+Semantic LoD](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) | Mip-NeRF360；Tanks&amp;Temples | 4倍PSNR/SSIM↑、LPIPS/FID↓；16/32/64倍CLIPIQA/MUSIQ↑、NIQE↓ | 有pose低清多视；Mip360 1/8→1/2、Tanks1/4→1；每8帧留出；初始3DGS30K步、每级4倍、单4090；64倍ROI为相机视锥交集。 |
| [LaviGen / Dual-Guidance Self-Rollout](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) | 训练资产、约15K场景、测试布局、8–10对象/布局、43评者/430回答分别计。保存源资产许可、scene家族与训练测试重叠、给定家具及初始scene、摆放顺序。输出占据用于布局和资产配准，家具几何来自条件资产。 | CF碰撞自由、IB边界内、Pos/Rot文本位置/旋转一致、PSA物理语义复合分数；无GT时GPT-4o结合顶视/侧视评分，人评偏好另列。逐布局/对象分母及碰撞阈值随协议保留，秒包括哪些生成/配准步骤需明确。 | 约500K ObjXL/ABO/3D-FUTURE/HSSD资产作base20epoch，约15K3D-FRONT/InternScenes scene作teacher20K步、distill5K步；顺序可由语义编码或用户指定。LayoutVLM同benchmark的8–10对象布局，CF/IB/Pos/Rot/PSA均0–100；43评者各10题，共430回答。主文未列完整测试scene数、硬件及ICP计时边界。 |
| [HOG-Layout / Hierarchical Force Optimization](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) | SceneEval-100；3D-FUTURE；Objaverse | CNT/ATR/OOR/OAR↑、object/sceneCOL↓、SUP/NAV/ACC↑、OOB↓、时长 | SceneEval100/10房型，共同GPT4o与3DFUTURE/Objaverse；编辑10场景30指令；15参与者10scene/方法，7分评价；LayoutVLM使用相同对象列表。 |
| [FreeScale / Certainty-Aware View Graph](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) | DL3DV-10K；Mip-NeRF360；Tanks&amp;Temples；Nerfbusters | PSNR/SSIM↑、LPIPS↓、重建时间 | DL3DV1900训练/110测试，4输入2target；OOD Mip360/Tanks16scene；小motion≤20帧、大motion≥20；逐场景OOD按前70%训练，虚拟位姿不使用测试分布。 |
| [Image-Guided Geometric Stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) | 输入为既定三角mesh和4–12张风格图，输出保持面连接关系的风格化mesh；2K–20K为每mesh顶点数，500为近似encoder拟合的图-latent对数，8为人评任务样本数，32为参与者数。参考风格、源形状及PartField语义部件来自不同处理阶段；主文没有公开完整训练/验证/测试与跨风格泄漏排除清单，素材授权按来源分别核对。原论文给出GeoStyle项目入口，定量复核以会议正文为准。 | 人评包括geometry alignment、content preservation与aesthetic style transfer；排名转换为降序分数，Fig6为6方法图形汇总。近似encoder、cage和symmetry消融为图示；文本+图像条件与局部选区编辑亦为定性。比较时补充选区外顶点位移、翻面/自交率及源拓扑保持，区分固定连接、有效曲面和风格感知。主文没有给三项汇总的精确表格数值、置信区间或误差条。 | 源mesh通常2K–20K顶点；4–12风格图训练rank16 LoRA，近似encoder拟合500图-latent对，逐资产进行粗/细两阶段优化。比较Paparazzi、Neural 3D Renderer、MeshUp、Text2Mesh、TextDeformer共5基线/6方法：后两者用同组图像CLIP替换文字embedding，MeshUp先Textual Inversion再DeepFloyd-IF。32参与者各对8样本、3标准排序后转高分优先得分；样本是形状/风格任务，不把受试者或视图当独立mesh。主文未列完整GPU、LoRA/粗细迭代预算、总耗时、源mesh/风格图访问与划分清单。 |
| [HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) | 文本输入加指定MANO pose/shape，输出NeRF与可导出mesh。45个文本条件/3D模型、5400渲染视图、30个人评prompt、50参与者是不同单位；人评与定量prompt重合关系及完整逐题清单未在主文列出。该方法依赖已训练的SD1.5/ControlNet1.1与MANO先验，没有本轮新训练扩散基础模型的3D配对训练集；渲染相关性与上游先验数据覆盖应纳入评测。MANO模型、扩散权重和threestudio依赖分别按官方访问和许可处理。 | CLIP-L14衡量文字与渲染一致性，FID比较渲染与扩散生成参考分布，HPSv2为学得的人偏好代理；人工另评geometry、texture、text consistency，1–8高分优先。三组件消融报告CLIP-L14，并用侧视图展示形变。物理手形、关节/指骨正确性和跨视一致性需几何端点，图像分布分数与主观排名各有范围；多视图按45个模型分组。 | 正文使用A6000 48GB，2000步初始化约15分钟，8000步SDS约45分钟/30GB；同姿态初始化可跨prompt复用，换姿态需重审。定量45个prompt对应45模型，等间隔视角5400渲染，每模型120视图；FID参考由预训练扩散模型生成。人评50人、年龄21–35、30prompt、8方法，盲测随机顺序视频，1最差至8最佳。固定源码配置总24000步、warmup2000，README另称10000步约45分钟；成本与正文2000+8000协议分别列。mesh导出约300K顶点后还需独立rig。 |
| [Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) | UrbanScene3D；100宽场景；14场景人评 | 输入视图PSNR/SSIM/LPIPS；CD/F1@.05；CLIP/HPSv3/IntraLPIPS | 主配a=b=2、stride因子4；100宽场景图以输入视图比PSNR等，UrbanScene3D45图/GT mesh比几何，10人评14场景。SynCity为文本输入，对照先ChatGPT出图再给Extend3D。 |
| [NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) | scene/video、context/target view、图像像素和深度点分别计。保存RE10K/DL3DV/跨域测试来源与划分、视频/轨迹去重、帧间距curriculum和许可。训练target图用于target pose预测，context Gaussian受mask隔离；预测相机与GT相机渲染是不同协议。 | NVS PSNR/SSIM/LPIPS；pose AUC@5/10/20度，整体误差为rotation/translation角误差最大；depth abs-rel及1.25内点率。相机、几何和渲染联合评价，尺度对齐/内参供给/预训练与上下文数随数值保留。 masked context-to-context路径约束单样本Gaussian状态的输入依赖；target图像仍用于训练target pose和photometric loss。以相同context数量/初始化/内参条件分别读取pose AUC、depth rel与NVS，测试camera-depth共同补偿和渲染质量之间的差异。 | RE10K/DL3DV训练，ACID/DTU/ScanNet++零样本及BlendedMVS下游深度/位姿。单A100，VGGT式224²或MASt3R式256²架构，默认两context；主点居中、横纵同FOV、同scene共享内参，初始相机为identity和图像尺寸焦距。默认NVS用预测target pose，GT内参-I及深度监督finetune另列；主文精确scene数/总训练步未列。 |
| [TopoMesh / Topo-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) | Sketchfab320K；Thingi10K；Objaverse；DoraBench；TopoBench；Toys4K | CD×1e5/F1/绝对法线一致性/F1Sharp；FID/KID；重网格时间 | 320K Sketchfab，64A800；VAE700K/DiT800K步渐进。重网格Objaverse/Thingi10K各500；DoraL3L4约1400与TopoBench1000；多数1024³，TRELLIS仅256³。 |
| [TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) | TRELLIS500K；Toys4K；UniLat1K | CLIP/FDDINOv2；仅mesh的ULIP/Uni3D | 文本分支从UniLat骨干训练1M步/batch256，双路桥接50K步/64A800；Trellis500K训练。Toys4K/UniLat1K各用front/top/bottom三种参考视角测试，非每例同时输入三图；mesh与3DGS分别评价。 |
| [SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) | 服装对象、纸样panel/边/缝对、图像/文本条件、构造重试次数分别计。继承GCD-MM划分和GarmentCodeData来源，保留ID/身体配置/纸样族排重与源许可。README500样本是仓库配置说明，选定归档没有该名单内容；论文精确对象数留空。 | 纸样Vertex/Rot/Transl L2及panel/edge/stitch准确率；网格MMD-CD/COV-CD、首次成功平均采样数、分阶段秒。Table4给定纸样构造CD/EMD/MMD/COV与全管线指标分开；连接、体碰撞、形变和布料物理分别评。 | GCD-MM官方train/val/test；每模型4A100约3天，λreg1/stitch1000/normal0.01、边带宽10/α100。主表直接评GarmentSewer输出，未再物理仿真。Table2全管线与Table4纸样条件构造消融总体分开；主文未列测试数量/计时设备。固定源码README另列500样本benchmark及H100结果，非自动等同论文样本。 |
| [Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) | 对象/场景、24条件view、50000采样点与可见子集、GT partial prior/VGGT估计、渲染测试view分别计。保留资产ID/划分/训练测试重叠和源许可；GT深度可见点比纯单图多观测，实测噪声/密度/传感器校准另作协议。 | RGB PSNR/SSIM/LPIPS、表列DINO(%)向下，CD/F-score和normal PSNR/LPIPS。全几何与可见支撑区域分开；保留距离尺度/F阈值/对应规则，主文未知项不补造。源观测误差、补全区域误差和边界误差各有端点。 | 3D-FUTURE/HSSD/ABO训练，每对象24 view、采50000表面点，由渲染深度和容差抽可见点。4A100/20K步/batch8，结构50采样步；Toys4K对象与3D-FRONT场景各分真partial点和单图VGGT估计点两条件。Pix3D只展示真实图定性；主文未列精确train/test对象数、几何F阈值及全链耗时。 |
| [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) | 10场景与实例/参考/相机/渲染图/迭代分别计；保留sceneID、实例参考分配、UV预处理和资产权利。逐实例接口显式给分配信息，拼图接口不同；主文未给大型独立holdout和完整材质通道GT评测。 | 图参考CLIP-I/CLIP-FID、文本CLIP-T/IS、Q-Align IQA/IAA；Q-Align为学习式评估而非人评人数。RGB/albedo与roughness/normal/metallic/重光照端点另测，同scene/object视图相关。 | 同SceneTex的10个3D-FRONT场景，已给几何/UV/实例；5000预采相机、30000迭代，单A800每场景约48小时、4096²。前5000步禁SR，后权重1.2。外部单图baseline接拼图，本文接逐实例参考；文本比较另经论文GPT-4v参考prompt构造路线。 |
| [MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) | 训练对象/UV岛/生成条件view/rendered目标view、两200对象测试、10遮挡例分别记；重展UV、规范ID、划分去重和上游许可随版本记录。生成条件与GT rendered条件难度不同，同对象视图相关。 | 端到端FID/KID，KID保留原文×10^-4显示约定；重建/冲突PSNR/SSIM/FID/KID另有总体。遮挡为选定mask/zoom区域，保存image/region采样、聚合和对象级不确定性。 | MaterialAnything/Objaverse约80K，合部件并xatlas重展UV，六768²view/1024²UV；lighting和MVAdapter redraw按所述20%概率增强。端到端200GSO/200DTC用生成多view；重建/冲突另用六rendered view、26周围测试view，backview以strength0.5重绘。遮挡仅10例；主文未列完整GPU/训练步/全耗时。 |
| [MANSION / Verified Multi-Floor Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) | T2D/RPLAN；ResPlan-1K；MansionWorld/AI2-THOR | micro/macroIoU↑、layout CN/OB↓、floor-object reachability↑、长程任务成功 | MansionWorld&gt;1000建筑、2–10层/&gt;10000房；T2D和ResPlan1K，MA用GT中心/面积；4房型每法10run、52人偏好，跨楼任务每设置10trial。 |
| [PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) | 3D-FRONT/3D-FUTURE；Pix3D/Matterport3D/ScanNet定性 | CD/CD-S×1e-3；F1@.002；对象独立归一与全场景对齐 | 3D-FRONT22673训练图；8H100，BPT18h/EdgeRunner2天。对象4096/8192点，scene16384；3DFRONT对象100场景/全场景156，10K点/F1@.002；scene整体scale+translation对齐，real只定性。 |
| [Pano3DComposer / Alignment-VGGT](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) | 3D-FRONT；Structured3D；real panoramas | scene/object CD↓、F-score↑、bboxIoU↑、分阶段时长 | 约30K房间1200留出，3DFRONT mesh/Structured3D depth监督；4090两天对齐、另两天C2F，batch1；C2F最多5步、CD改善阈值.001；真实全景主要定性。 |
| [FACE / Face ARAE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) | 130K重建训练、50K图像latent子集、500/900/100测试总体及380K内部扩展集分别记录。作者称测试不参与训练；成员ID与跨源/同族重复控制另列。图生仅与EdgeRunner展示样例比较。 | 表面采样HD/CD；主评测未列确切距离采样数和平方/非平方约定。主Transformer N对9N坐标长度，压缩0.11；81倍为self-attention理论长度平方比，完整耗时含encoder、面内九步和图像DiT。 | 500M ARAE，130K Objaverse&lt;4000面、8192法向点、2048×64 VecSet、128bin；8A100-80GB/100K步，top-1确定性解码。测试500Obj/900Toys/100Famous；图像DiT350M、50K×10view、32A100/400K步、100步Euler。较小decoder做消融；large1.2B同时改380K内部集、65536点与1024bin。 |
| [RnG / KV-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) | Objaverse113.5K；GSO1030 | RA/RT/AUC；source/target depth Rel/a1；PSNR/SSIM/LPIPS；融合点云CD；单目标推理延迟 | 113.5K Objaverse资产；4无位姿输入/10目标GSO；256²patch8，8A800/40K步/b96。15K消融只44.5K数据；GT相机与物体归一化，光轴朝中心。 |
| [GIFSplat](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) | DL3DV；RealEstate10K；DTU跨域。 | PSNR/SSIM/LPIPS，overlap/输入视图/分辨率分列；主文未列完整时延。 | DL3DV 112未见场景8输入/9目标448²；RE10K2输入/3目标256²，按overlap分层；DTU2输入/4目标OOD。4H200141GB；DL initializer30K/head300K，RE50K/100K；训练有GTpose监督，推理不输入相机。 |
| [BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) | CAD对象、50观测view、每图mask/人工修正、GT20000点/重建densified点、面片/边缘分开计。保留ABC-NEF ID、mask版本、split/训练重叠和原语分布及许可。ABO/手机照片为定性实景，不直接加入主表总体；20/30/40/50视角消融保留观测预算。 | patch/edge Precision/Recall/F1按方向最近距阈值匹配，非一一分配，分割碎片与合并可能改变P/R。surface/curve CD按表×10^-2、HD×10^-1，类型分别比较；闭合/流形/拓扑及制造约束需独立指标。人工mask与自动SAM作为不同条件。 | ABC-NEF每对象50图，SAM mask人工脚本修正约3分钟/对象；GT从ABC采20000点。分割baseline分别接同一重建densified点或GT点；Point2CAD分别接本文标签或PCER-Net标签。patch单向均值最近距阈值0.08，多对一可匹配；主文未列完整测试对象数、全链时间/硬件和拓扑有效率。 |
| [TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) | 单张观察图及由其提取的描述，输出同一场景的人—物重建。Open3DHOI超过2.5K图与133类别，BEHAVE约4.5K测试图、总体8受试者和20对象均为不同单位；不把类别或帧当独立场景。论文未给测试对象级交叠清单、非接触子集N及所有先验训练数据的泄漏审计。文本来自VLM，human/object初始几何与背景来自不同上游模型；数据、SMPL-X、扩散和重建器分别遵循官方访问条款。 | CDhuman/CDobject以厘米对预测与GT表面比较，先做人体root位置对齐；Contact为SMPL-X表面距对象5cm内的顶点接触F1，拓扑需与GT对应。Collision按人体顶点落入对象mesh的比例评，沿用表中0.xxx数值，百分数换算另标。Gaussian中心†与mesh端点的几何误差分列，†无接触F1。输入视图重建、语义合理性、非接触子集和可执行物理任务分别评价。 active-contact集合非空时，Eq3可分为active点比例乘这些点的平均nearest distance；空集合时该loss为0。active比例与条件均距同时记录，区分局部接触范围和配准质量。10cm优化门限、5cm mesh/contact评价门限及release默认0.2坐标阈值分别保留，配齐坐标scale后再桥接。 | Open3DHOI仅用于评测，超过2.5K图/133物类；BEHAVE官方test约4.5K图，数据集总体8人/20对象，与test图数分列。所有比较使用Multi-HMR人体、InstantMesh对象及ZoeDepth位姿对齐的相同初始化；按GT人体root平移对齐后评CD。主结果为接触调整后mesh，†直接用Gaussian中心、无SMPL-X接触F1。非接触子集由GT无物理接触筛选，精确N未列。固定源码配置200步、init_train_step50、512²训练/800²test，SDS/接触/碰撞在门控后启用；主文总耗时/硬件和上游预算未完整列出。 |
| [BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) | DeformingThings4D Animals、ObjaverseV1/XL构成BIMO；来自OmniMotionGPT的人工描述及GPT-5生成/审查caption，每序列三描述。训练序列/帧/400验证、20静态对象/16渲染帧、20评者/每人10例分别计；同对象motion/资产来源排重与许可另存。主生成对象没有GT运动。 | VBench OC/SC/TF/AQ/DD为渲染视频指标，人评TA/MP/ME；400验证上轨迹/实例平均L1，Table2显示×10^-2。秒/动画与峰值GB单列。Eq11文字把r定义于预测位移场的邻点L2距离，其相邻时刻变化与实际位置边长/应变分别测量。 | BIMO38944序列/3682790帧，原长5–200，留400设计验证；每步采4096点→512token、k=Tprime16。论文报告VAE/velocity均用8L40七天，未从该句推总计十四天。主生成20个无GT motion静态mesh，16帧固定视图VBench；两video baseline额外用Kling视频。20评者各10例、1–5分；效率单A100。 |
| [SAGE / Simulation-in-the-Loop Scene Agent](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) | generated bedroom/kitchen/livingroom；IsaacLab；pick-place/mobile manipulation | VLM视觉分、collision↓、stability↑、policy success↑ | gpt-oss120B代理/Qwen3VL30B，三房型各10scene；稳定阈值120step后位移.2m或转角8°；策略28K演示264物体/近50K演示50scene，3留出scene各90初态。 |
| [ActionMesh / Temporal 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) | 128动画场景、其中32消融、每场景帧/mesh/采样点、真实video及前景mask分别计。保留动画资产ID、来源许可、train/test/来源家族排重；主文未给完整训练划分列表。reference帧选择、可见部件和外部生成video纳入条件记录。 | CD-3D每帧独立ICP后CD；CD-4D仅首mesh求全局ICP后固定用于整序列；CD-M全局对齐后首帧近邻对应再双向跟踪距离。固定连接、对应质量、自交和实际物理分列；全attention的计算量随NT平方，FlashAttention优化实现/内存。 | ActionBench128 Objaverse动画场景，32场景消融；Consistent4D/DAVIS为定性，DAVIS先分前景。主表所有时间单H100，约2分钟为视频到动画核心；文本入口另接图像/视频模型。训练总样本/GPU/步数主文未列。逐帧ICP、首帧全序列ICP与首帧对应跟踪分别评。 |
| [ShapeR / Metric Multimodal VecSet](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) | 600K artist meshes；Aria Synthetic Environments；ShapeR Evaluation178objects | 归一化CD×100↓、NC↑、F1@1%↑、用户偏好 | 训练每对象2视图、推理最多16张280²；Aria visual-inertial SLAM+3D检测，SAM2清理误点并机器caption；7段录制178对象，参考mesh由内部生成/人工修正而非全量真实扫描。 |
| [ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) | 输入单目人物视频与FLAME追踪结果，输出该身份可驱动Gaussian头像。NerSemble-V2为多视/多表情先验训练数据，334是最大训练ID消融；INSTA为说话视频测试，3真实监督帧、600 held-out帧与生成图是不同单位。主文未列INSTA身份总N、逐身份帧索引、Ngen和上游训练/测试身份相似性审计；按身份分组评测，不把600连续帧当独立人。FLAME、视频素材及SD-Turbo等模型的许可/访问分别处理。 | Self re-enactment用PSNR/SSIM/LPIPS及身份CSIM；最终avatar的CSIM与增强器生成图的身份CSIM分开。Cross re-enactment与未见视角/表情主要为可视检验，主文没有对应全量独立数值。每图秒数、每身份分钟和离线训练/追踪预算分别计。帧数/训练身份数消融显示质量—时间取舍，图形趋势保留为趋势，不读取未经表列的精确均值。 固定FLAME tracking、real-frame indices、clean-reference选择与generated-view/expression分布，分别比较enhancer图像CSIM、final-avatar CSIM及极端视角几何。按identity汇总self/cross re-enactment，给出真实帧、生成帧和离线prior/enhancer训练三个信息/预算来源。 | MGPM在NerSemble-V2多视同步人脸视频训练，消融最大334身份，正文约400身份指数据集总体而非实际训练身份数。测试INSTA：每身份3监督帧排除末600帧，self re-enactment在600帧驱动上定量；cross re-enactment用其他序列驱动，主要可视。Stage2还使用生成图，Ngen及完整适配步数/硬件未在主文列出。每身份头像约20分钟，对CAP4D400分钟；单图增强0.3秒对18秒，为60倍，完整头像为20倍。离线追踪、先验/增强器训练和逐身份成本边界分别记录。 |
| [Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) | Toys4K；Affogato（完整GT形状grounding与单RGBD补全分别评测）。 | geometry IoU/CD/F@.05；RGB/normal PSNR/LPIPS；affordance aIoU/AUC/SIM/MAE、5阈值aCD；A6000时延。 | 3D-FUTURE/HSSD/ABO/Affogato训练，避用与测试来源重叠ObjaverseXL；1M步8A100、batch8/GPU、1–8随机视图。Toys1250对象，Affogato测试；主动选视在Furniture子集从GT热图可见性最低视图起步。 |
| [Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) | RealEstate10K/DL3DV10K/Co3Dv2/WildRGBD/TartanAir等 | RGB PSNR/SSIM/LPIPS/VBench；点云Accuracy/Completeness/CD；相机AUC30 | 10类数据逾300K场景；adapter24H20，25帧15K步后49帧6K；Wan49帧560²训练8K步。1/2/全图序列条件各1/3；RGB各200序列，几何300+300+80，Umeyama对齐后FPS2万点。 |
| [Muses / Skeleton-to-SLAT Composition](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) | 30 compositional prompts；10-example human preference；300 skeleton cases | CLIP/VQAScore↑、视觉/文本偏好、模块失败率↓ | TRELLIS CFG5/25steps、单A6000，单例宣称&lt;1min；自动30例、60人评10例；每复杂度100骨架分别评分类与LLM计划失败，属于模块评测。 |
| [MatSpray / Neural Merger](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) | ARIA对象/各物体观测和测试view、NAVI实物、重光照/消融子集分别计。多实观测和逐对象优化重建，适合作给定mesh材质生成的逆渲染邻近比较；相机/normal/掩码/预测器/照明定义观测接口。 | 材质分通道及新光照PSNR/SSIM/LPIPS；零误差金属图PSNR可无穷，有限均值排除对应对象，另保留eligible总体。不适用通道与实测失败分开；优化迭代、各阶段和全流程时间分别计。 | RTX4090，几何30K+材质10K步；ARIA17对象各100训练/200评测view。NAVI实物使用可用图，平均27view/对象；Table2另有ARIA/Stanford-Orb/NeRF-Synthetic子集，消融又是未列确切N的子集。ExtR3DGS加metallic，IRGS不适用该通道。 |
| [MatLat / MatVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) | 40723资产、128保留mesh、每mesh20视图分别计；同对象视图相关。作者报告保留mesh不参与训练，跨源相似对象/预训练接触仍需成员级控制。对象/通道/相机/HDR及代码/数据/权重权利分开。 | CLIP空间FID、Inception KID、文本图像CLIP、roughness/metallic RMSE、c-PSNR与每PBR纹理秒数；正文将c-PSNR描述为可见对应pixel比较，详细聚合/eligible不在主文，不补造完整公式。 同一mesh的20幅渲染相关，置信度估计保留mesh级单位。 | 40723 Objaverse-XL PBR训练资产，每mesh26视图，Bootstrap3D/Cap3D caption；128保留mesh各20视图，同相机/随机HDR对照GT。VAE/flow200K/20K步，Frozen-VAE另分45K flow匹配所报整体训练计算；外部baseline沿用各自官方权重/默认配置，仅渲染评测共享。 |
| [O-Voxel / SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) | Trellis500K筛PBR＋TexVerse；Toys4K；Sketchfab90；100AI图 | 全表面MD/F1与可见外表面CD/F1；Table1的MD和CD显示值均乘10^6，阈值列标为F1_1e-8与F1_1e-6；法线PSNR/LPIPS、CLIP/ULIP2/Uni3D、偏好。 | VAE16H100/batch128，DiT约1.3B每阶段、32H100/batch256；约800K资产与16视图；512³到1024³渐进训练，A100计时。Toys4K和90个细节/材质Sketchfab留出；100合成提示、约40人偏好。 |
| [Particulate / PAT](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) | PartNet-Mobility沿用既有split，GRScenes全部关节训练资产；Lightwheel243对象14类，正文CC-BY-NC未列许可版本。软件/数据权利分开；完整静态mesh可采内部几何，Hunyuan生成输入为定性端到端应用。 | 质心Hungarian匹配、预测/GT集合双向平均；未匹配gIoU=-1、mIoU=0、PC为输入bbox对角线一半。静态分部和最大展开几何分开；whole-object CD是运动代理，端点之外需测中间碰撞/任务。实际缓存点数与版本随结果记录。 | PartNet-Mobility/GRScenes 3800对象50类，排&gt;16parts；150M/8层、8H100/100K步/global-batch128。训练2048点半均匀半锐边，推理102400点。PM七类测试与Lightwheel243/14类分开；正文指标1M点，作者DATA.md缓存示例100K点作为版本设置另记。GT部件数/点提示、best-of-ten及GT运动范围分别标注。 |
| [SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) | 3D-FRONT/InstPIFu/MIDI3D；Objaverse开放集合成场景；真实图仅定性。 | 去遮挡PSNR/SSIM/CLIP；scene/object CD与F-score；bbox IoU。 | 10K合成去遮挡三元组、1K图500余类验证；3D-FRONT20K场景对齐roomID，1K留出；另90K Objaverse资产组成200K开放场景/8M图。pose25K步室内或40K混合，训练2–5对象，&gt;5仅定性泛化；pose消融给GT mesh。 |
| [AR3D-R1 / Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) | Toys4K800；MME3DR249/5类；8400训练提示 | CLIP；Inception/DINO KID与Inception FD；多reward消融 | 8400短caption训练、G8/每轮一次更新；Toys4K800随机题与从同源选249难题MME3DR。主文未列完整GPU/训练步预算；二阶段由规划文本衔接，未证明对第一mesh作局部保持编辑。 |
| [UniPart / Geom-Seg VecSet](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) | 300K分部对象，ABO/Objaverse/Objaverse-XL来源按正文引用7/9/10核准；原始/修补mesh、part与latent mask分别计。跨来源重复、对象级划分和资产许可另记，修补可改变开口与薄层。 | 合并mesh CD×10^2/F1@0.1×10^2/IoU×10^2；VAE另用CD×10^4/F1@0.01×10^2；最佳四旋转与固定姿态另计，整体几何与部件边界/语义/运动分开测。 | 300K ABO/Objaverse/Objaverse-XL部件对象，连接性标注/爆炸图筛选、winding修补与最近原面标签转移；Hunyuan3D-2.1初始化，8A800-80GB/batch32。合并全部部件评几何，归一[-1,1]、四个直角旋转取最好；mesh输入对手额外Hunyuan对象。主设置未列确切测试数/成员与完整分割量化。 |
| [WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) | 6真实/2合成输入；四次放大场景；WonderWorld/HunyuanWorld/Gen3C/Voyager | CLIP/CLIP-IQA+/Qalign/NIQE；2AFC；新增尺度秒数；渲染FPS/显存 | 8输入图×4新尺度=32新场景，固定提示和相机路径；9新视点自动指标、200次2AFC；新增surfel优化opacity/方向/尺度，位置和颜色固定。 |
| [Photo3D / Photo3D-MV](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) | Photo3D-MV10K；GSO/OmniObject3D/DTC400；ImageNet1000 | CLIP/KID；MANIQA/MUSIQ；NIMA/Aesthetic；Gemini胜率与1–5真实感 | 8H20；TRELLIS1.1B/100K/b1，TexGaussian10K/b5，Step1X10K/b1；512²、DINO升1024。实扫GSO/Omni3D/DTC400与审美筛ImageNet1000，后者Gemini抽完整前景；20人/每方法20对象人评。 |
| [MeshRipple / Frontier AR](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) | Objaverse-XL/GObj/ShapeNet/Toys4K/3D-FUTURE；400artist保留与500合成dense总体分别记。跨来源成员重复独立控制；图生先TRELLIS输出mesh，再取点条件；3D-FRONT示例先壳/家具bbox后逐家具生成插入。 | CD显示值×10^3、HD、有符号NC，1024表面点；root对照MMD/1-NNA/COV；资源表为不同context/window下time和GB，完整资产生成耗时另计。局部root附着、组件控制和全局水密/自交分别测量。 | 约300K多源、500–20000面/组件和相交筛选，256bin、100类root头、[4,4,9]hourglass；40960点选16384条件点，1K面窗/20K生成上限，16A800/16天。artist300GObj+50Toys+50ShapeNet，dense500TRELLIS；距离1024点，消融128个5K面mesh，资源表平均128迭代且窗长随规模变。 |
| [VRSketch2Shape](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) | 四类别900真实：chair300、其余table/cabinet/airplane各200；合成20838、真实500/400和3DVRChair1005分开。15采集者/约225人时、40人评草图/100 sketch-shape对、38评者/1900评分分别计。保留ShapeNet资产、采集者/对象划分排重、snapping开关和源许可；自由20例没有GT几何。 | 论文CD×1000与F@0.02、4096表面点及GT box尺度对齐；零样本chair消融与四类真实微调测试分列。Likert1–5衡量对应，人评人数/草图数不等。RTX4090全链时间含encoder、denoise及SDF+MC，模型训练与合成草图预处理另记。 | 20838合成训练，900参考表面snapping真实草图来自15人，500微调/400测试；3DVRChair803/202另列。合成200epoch/batch16、真实300epoch/batch12、100DDIM步。指标每mesh4096点，按GT包围盒平移/尺度对齐，论文F阈值0.02。40额外草图=20自由+20参考，38评者各50对，共1900评分。 |
| [TEXTRIX](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) | 训练资产/占据voxel/空间分辨率/latent通道/图像/mesh分别计。两组各100不是已确认200唯一对象；随机RGB部件码、上游mask合并与聚类改变标签定义；给定几何和position/UV map保留在条件接口。 | 正面PSNR/SSIM/LPIPS、新视角CLIP/CLIP-FID、分组mIoU。1024³分辨率与稀疏voxel数量/显存分开；主表为颜色/标签，PBR逐通道另评价。查询需核坐标/角点权重/常量保持/接缝。 | Objaverse/XL来源2048×2048纹理/标签与条件图；32A100、每GPU batch16、约30K步，1000训练timestep/15推理步/guidance3。正面重建和新视角分开；随机/复杂分割各100mesh，复杂阈值&gt;10000锐边经DORA识别。主文未列确切纹理N/成员划分/两组重叠。 |
| [Fast3Dcache / PCSC+SSC](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) | 71对象、每对象12视图、852图像条件与生成样本分别计；保留筛选、背景移除、对象ID和视图归属，按对象分组评估不确定性。无新增训练；推断缓存调度仍有模型相关参数。Toys4K许可与上游模型许可分别核对。 | 结构阶段表列iter/s、TFLOPs、归一化对齐后的CD与F-score@0.05。实测吞吐、计算量和质量分别记录；同对象视图相关。完整链预算应记录该阶段耗时占比f，再用1/((1-f)+f/S_stage)估计理想总加速并实测。 | 单RTX4090/FlashAttention；Toys4K筛71对象×12固定视图=852单独输入的图像条件，来自同对象的视图相关。单位立方体归一化+ICP、F阈值0.05。只测初始稀疏结构阶段，SLAT/纹理/完整资产链另计；表吞吐单位保留iter/s。 |
| [CaliTex / PAA + CRA](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) | 80K对象、六训练view、32评测view、测试mesh、25评者分别计；对象ID/来源权利/游戏资产许可/pose/holdout随版本保存。PartField聚类与已验证语义标签分开，边界token可重叠分组。 | albedo FID/CLIP-FID/CMMD/CLIP-I/LPIPS，人评Qual/GeoAlign/MVCons；MV-MSE在六view的有效同位置投影pixel上比较，阈值/可见性/空pair与聚合均属协议。一致性与参考忠实度分别测量。 | 80K ObjaverseXL/Texverse、六768²及随机参考；FLUX.1-Kontext/LoRA16，8GPU约600GPUh。每mesh32albedo测试view，角色随机姿态参考/A-pose目标；25人1–5评分。主文未列总测试对象数、完整采样预算或MV-MSE数值对应阈值。 |
| [MajutsuCity / Layout-Asset-Material](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) | MajutsuDataset Layout/Elevation；building assets；material/skybox | 布局FID/KID↓、IS↑；SVC/SRC/MTF/LA绝对分与TrueSkill排序 | OSM13300布局/高度512²；1000建筑资产、2300PBR/1000HDR；4A100100epoch、batch128，DDIM50/CFG9；场景案例均Hunyuan3D，GPT5与20人AQS/RDR。 |
| [Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) | 100文本城市提示与生成城市/街区；Wikipedia规划参考。 | VQAScore；五维GPT5/人工偏好胜率；街区美学/对齐；扩展VQA变异系数。 | 100城市提示（30%人工/70%GPT4o），GPT4o/GPTImage1/Hunyuan3D API；GPT5与10人五维成对评价、重复两次；扩展5城各4步，并有8步定性例。 |
| [PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) | 训练Objaverse/3DFront；三个来源各300测试。PartField随机簇数定义部件及条件点标签；mesh/part/token块/点分别计。来源同名不能确定对象级保留关系，跨源重复与训练测试成员另列。 | CD为平均平方最近邻距离，显示值×10^3；HD、EMD、F1，主指标段未列F1阈值与确切距离点数。Table3为每mesh平均秒数与每块去噪步；块内并行、块间顺序和反复去噪分别计量。 | 约81K Objaverse/3DFront筛选对象，任一部件token>1024即排除该样本；0.3B/4096上下文/1024块；8H100-80GB三天后4H100两周。Objaverse/HSSD/3DFront各300随机测试，主设置未列成员去重清单；条件消融继承完整模型再多训原步数30%。 |
| [NI-Tex](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) | Objaverse/TexVerse通用PBR与BEDLAM服装序列训练；DeepFashion2野外图用SAM2 mask；工业和Hunyuan3D生成目标mesh分列，4D-Dress同人跨姿态定性。编辑图、帧mesh、跨帧配对、物体与序列分别计，配对组合规模不等实物数。精确train/val/test成员、源间重复及逐资产许可未知。 | KID/FID为渲染图分布指标，真实metallic/roughness误差未量化。SSIM派生UQ是学习式IQA分数。Eq7的iUQ/icvg是argmax选中视图索引，不是质量百分比；正文平均像素和该式像素求和的实际候选权重需随实现明确。 | 100K Objaverse/90K TexVerse、150K余BEDLAM帧mesh及50K编辑图；8H200约10天512²。BEDLAM原无MR，roughness均匀随机\[0,1\]且metallic固定0；主文Fig6目标帧几何条件澄清了段落命名。10对象/10参考多视图KID，固定42随机seed。 |
| [LATTICE / VoxSet](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) | 约2B生成模型64GPU不足24小时为该训练阶段预算；VAE、外部粗几何生成、全链成本另计。LATTICE-Bench(R)为细节资产重建集，主文未列精确对象数/完整划分；生成相似度和商业模型偏好总体分别记录，商业人评人数未知。 | 重建点到面CD×10^4、F1×10^2且阈值0.001；ULIP/Uni3D文本/图像相似为生成指标，分别报告。token数需连同通道数、query支撑、图像条件与解码成本比较；人评图纵轴写胜率差而图注写胜率，暂不引用其数值。 | 0.6–4.5B系列，主对照1.9B；DINOv2G/1022图像条件。query消融各200K步；训练到6144token，推断可采更多query；重建归一化\[-1,1\]、点到面距离、F1阈值.001。 |
| [NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) | 给定mesh/参考图；同MaterialMVP测试集，精确成员与独立对象数未知。训练数据规模、划分、跨源重复和资产许可未知。点云颜色PSNR与六正交渲染视图的PSNR*/SSIM*/LPIPS*分开；多视图仍属于同一资产。2D分割颜色作为输入的part语义探索，与有监督真实part标签评测分别解释。 | 生成albedo：cFID/CMMD/CLIP-I/LPIPS；VAE：点云颜色PSNR和六视图渲染PSNR*/SSIM*/LPIPS*。UDF几何辅助监督与颜色重建各有目标；几何条件、一步生成及PBR应用的图示不提供独立系统量化。 | NaTex-2B训练最多6144个64维token，重建推断比较6144/12288/24576。生成量化沿MaterialMVP同测试集及albedo协议，商业模型图示使用其自身几何，非相同mesh对照。PBR需训练同架构的独立材质生成器；5步refine和1/5/10步生成仅有定性图。训练源规模、精确测试对象数、硬件/采样全链时间未完整列明。 |
| [FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) | ShapeNetV2；Toys4K；私有100K混合；gObjaverse | CD/HD（5000表面点）/bboxIoU；TPS与对应骨干加速 | 约100K ShapeNetV2/Toys4K及获许可私有资产，过滤&gt;1万面；测试留出ShapeNet500和gObjaverse500；16H20训练3–10天，H20测试TPS；MeshRFT只重建骨干，未含M-DPO。 |
| [LoG3D / LoG-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) | 约500K训练mesh、UDF有效体素、UBlock、latent token、测试mesh和渲染法线图分别计；保留源资产/过滤/划分/许可证及重叠对象控制。iHome私有访问和确切数量未列；2048³是场分辨率，非样本数或输出顶点数。 | Table1 CD×10^5、F1@0.001/0.01×100；NMSE为渲染法线误差，SNE聚焦锐利区域。与LATTICE点到面CD×10^4保留各自距离/归一化/显示倍率。重建表与图生3D定性结果分别记录，渲染视图按对象分组。 | 约500K ABO/HSSD/Objaverse-XL过滤资产，8H20/5天/batch1，先1024³再微调2048³。Toys4K细节子集和私有iHome类别OOD，精确测试数/成员未列。主量化为VAE重建，图生3D为§4.4/Fig5定性；baseline存在256³和1024³分辨率差。 |
| [CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) | Toys4K；GSO；真实场景/多视图为定性扩展；训练以TRELLIS3D prior为基础。 | 可见geometry MaskIoU/CD均值与中位/F@.01/.05；输入PSNR/SSIM/LPIPS；四视图CLIP。 | Toys4K约3K/GSO约1K；可见点由深度反投影，按MoGe尺度/shift对齐，VGGT另给GTmask。输入视图按各方法相机重渲，完整3D仅四新视图CLIP/定性，PAC消融GT粗几何/pose与采样分列。 |
| [UniLat3D / Geometry-Appearance UniLat](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) | ObjaverseXL/ABO/3D-FUTURE/HSSD；Toys4K；复杂1000资产集 | CLIP↑、DINO-FD↓、ULIP/Uni3D↑、VAE PSNR/SSIM/LPIPS、分表示时长 | 约450K公开资产，64GPU约两周；Toys4K3218与自建复杂集500Sketchfab+500Toys；19人评23图prompt。正式Findings主表以A100区分普通attention/FlashAttention3，GS与mesh分别计时。 |
| [M3DLayout / Text-to-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) | M3DLayout：3D-FRONT5754、Matterport3D1684、Inf3DLayout13929 | 分来源FID/KID↓、CLIP↑、1–5人评、物体数量/密度 | 采用CVPR正式版21,367布局/433,842实例；Inf3DLayout13,929占65.2%；同1500 prompts生成，参照三来源分别算FID/KID；42志愿者评15场景、3房间类型。 |
| [MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) | 310K资产；ShapeNet100；Thingi10K100；Objaverse100 | HD/CDL1/CDL2×1e3；NC/F1；锐边ECD/EF1；四项人评 | DeepMesh0.5B初始化；310Kmesh含90K连通标注，32H20/7天，9K滑窗50%重叠，temp.5。ShapeNet/Thingi10K/Obj各100，27专业用户评10模型的3/2/1/0名次。 |
| [PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) | KITTI-360；Argoverse2结果仅外部补充未取未核。 | 原语AP3D/AP50；地面MSE/IoU；体素IoU/mIoU；BEV语义FID/IS及分布P/R；原生存储/均场景时间。 | KITTI360 64×64m块，61913训练/1233测试姿态、16合并类；地面256²，514查询，DiT-B/L/XL均250DDPM步；生成参考来自训练集，precision/recall取最远分布1K参考/k3；本文平衡三植被条件，基线无条件。 |
| [UniTEX / LTM](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) | 输入为textureless mesh与单参考图，输出完整RGB/diffuse texture；阶段1为六正交视图，每视图512²，阶段2为部分有色点云和三维颜色场。艺术家mesh与Craftsman/Hunyuan生成mesh分组；查询点、UV texel、渲染视图、mesh对象及人评选择为不同单位。主文没有给训练总N、完整split或对象级泄漏清单；Meta 3D TextureGen评测引用本身不提供本研究全量ID。作者仓库入口含FLUX纹理/去光照实现；底层模型、资产与数据授权分别适用。 | 艺术家mesh用CMMD/FIDCLIP/CLIPscore/LPIPS；生成mesh用CLIPscore和偏好占比。补全表2 PSNRuv覆盖全部有效UV，PSNRuv*只在不可见区域；渲染PSNR/SSIM/LPIPS另列。TF表4取消部分纹理融合，报告PSNRuv及渲染PSNR。Drop训练报告秒/iteration和GB，两者为训练成本。各表固定输入、渲染、mask与单位后比较，偏好百分比保留原始总体范围。 | 艺术家mesh按Meta 3D TextureGen评测设置；生成mesh由Craftsman和Hunyuan3D 2.0产生，分别测视觉/语义和人偏好。补全比较固定同一stage1生成图、比较Paint3D-UVpaint/TexGEN/LTM；全有效UV与不可见UV分开。TF消融直接查询全模型，取消partial texture blending，与补全表2口径不同；部分消融使用较少训练迭代。Drop训练耗时/显存在A800、batch4测，同迭代预算，38.76→21.50秒/步、69.2→53.6GB；训练总对象数、训练/验证/测试精确划分、整系统推断时间和主文人评样本/人数未列。 |
| [ViLearn / Visibility Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) | 270K消融/1.1M规模资产；Hi3DEval510；AI590 | Floaters；IS-AS最大视角normal-DINO；GP/GD视觉judge；到目标指标所需训练步 | 32A800；.39B消融270K数据8天，1.1B/1.1M规模17天；256→1024→2048/4096token。1100图=Hi3DEval510+AI590；IS-AS在512视角中取最佳DINO法线相似。 |
| [Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) | 100文本提示；GSO/Objaverse-XL50；转台人评30 | CLIP B32/B16/L14；CD/VolumeIoU/PSNR/SSIM/LPIPS；人评 | 100 ChatGPT提示、16方位平均CLIP；图生GSO/ObjXL50个、256²；30人看120帧转台评对齐/画质/一致性。多backbone沿默认超参和seed；主文未列MLLM具体版本/调用和候选预算及完整时间。 |
| [OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) | CANVAS多风格配对纹理；FFHQ；LPFF；艺术家修订及生成模型辅助。 | 渲染PSNR/SSIM/LPIPS/FID；UV landmark L2；梯度/ControlNet消融；区域编辑定性。 | FFHQ1000/LPFF1000/CANVAS500专用test；各方法转换同FLAME UV、同FreeUV geometry渲染比较。训练总规模/算力、精确采样步数主文未全列，不能把one-stage解释为1NFE |
| [Nestwork](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) | 3111房屋图与原6813房屋、room/furniture节点、8渲染view/布局、10随机布局/输入、3训练seed分别计。输入提供节点数、类型与拓扑，mask仅减少类别信息。源3D-FRONT/3D-FUTURE权利和家具shape-code覆盖分别记录；文本先解析成图，解析误差主文未单列。 | 类色渲染FID/KID(表KID×100)，家具对非零3D IoU碰撞率，adjacent/far边满足百分比；walk为房间收缩0.3m且家具footprint扩0.3m后的最大连通自由区/总自由区，按屋聚合。类别KL、10样本box大小/位置m/yaw弧度多样性另列。 | 3D-FRONT6813房屋过滤成HG-FRONT3111图、70/15/15划分；AE400epoch、DDPM2000epoch/200步，单A10040GB。HouseDiffusion重训250K步接DiffuScene，在RoomGraph条件比较，均报3seed均值±标准差。每布局8个256²类色view；边界修整/加门窗只用于可视化，不入指标。 |
| [Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) | MATE-3D160；T3Bench300；CFD合成增强 | MATE8类overall质量；T3Bench质量/对齐归一化0–100；词梯度；GPU时间 | MATE-3D160/T3Bench300评测；A6000-48GB，四扩写全数据约25h，hard50%约10.5h；threelis同策略，主文未列新增pair数/完整步数/评测提示与训练生成提示隔离。 |
| [MeshFlow / MeshVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) | 私有600K；Toys4K | CD/HD；压缩率；邻接F1；平均推断时间 | 约600K私有专业资产；VAE233M/DiT427M；Toys4K点云条件，GT采5000点；CD/HD×100，速度按FastMesh多物体batch平均口径，不是逐个AR响应延迟。 |
| [C3G](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) | RealEstate10K；ScanNet；Replica；VGGT/DINOv2/DINOv3对应特征。 | PSNR/SSIM/LPIPS；Gaussian数/存储/渲染FPS；分割mIoU/Acc；PCK@10px。 | 无输入位姿的前馈重建，但训练/目标渲染使用已知相机；RealEstate10K按12/24/36视图评测。ScanNet/Replica两输入图与使用全场景图的逐场景优化基线分列；TTO启用densification后不再是2048个Gaussian。 |
| [FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) | THuman2.1；2K2K；Sizer；SHHQ真实图定性。 | CD/P2S厘米、normal consistency；PSNR/SSIM/LPIPS；分阶段A6000时延。 | THuman2.1筛1559扫描、每个25个480p视图，2A100；300步static初始化+200步形变joint+500步texture。2K2K100/Sizer50测试，任意姿态定量，A-pose重姿态条件仅定性；最终取front-view形变mesh，不是多视角同时导出一张动态表面。 |
| [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) | DreamReward；3DRewardDB来源及Gemini扩写提示 | ImageReward/HPSv2/Reward3D/CLIP；五维人评 | DreamReward1000提示/每题9个排序资产；测试100提示含30个3DRewardDB来源、70个由全库扩写，不能视作完全独立语义集。20名有经验参与者各评6资产；主文未列完整硬件/步数。 |
| [GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) | GenNOCS3D/GenOmni3D；NOCS REAL275；Replica与真实背景；六类真实抓取。 | 规范朝向一致率；对称性aware位姿阈值/IoU；仿真grasp success/表面误差/体素IoU；真实类别检测/抓取成功。 | GenNOCS6000mesh/600K图、GenOmni153Kmesh/1.2M图；初图人工筛选&lt;10分钟/类，NOCS约2小时人工。100K图数据消融与完整数据+refinement分列；真实36物体/108视图，不能将模拟抓取替代实机结果。 |
| [ArtiCAD](https://arxiv.org/abs/2604.10992) | ArtiCAD-Bench120；CADPrompt200；ACD354。 | Geometry/Detail/Motion judge分；compile success；IoGT/PCD/HD；restingCD/IoU与movableType/F1；重试轮。 | 120任务含90开放设计与30Fusion2–6parts；默认Gemini3Flash，3个VLM打1–5分，success仅含全部parts且编译。CADPrompt200同Gemini3Pro/Refine2，1K点ICP+unitcube；ACD354对齐后测静态几何与joint类型/F1。 |
| [L²-VSD / Linearized Lookahead](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) | DreamFusion gallery20；2D Gaussian示例；20提示的3D场景 | CLIP角度（↓，非普通相似度↑）；FID对teacher二维分布；LoRA预测/修正范数 | threestudio下SDS/VSD/ESD/HiFA，64/256render；DreamFusion gallery随机20prompt/FID对teacher2D样本；诊断主要汉堡单prompt，多η/最后层为定性。主文未列完整GPU/配置预算，生成仍需小时。 |
| [Hi3DGen / Normal Bridging](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) | DetailVerse700K；Objaverse170K；LUCESMV | 法线角误差NE/锐边SNE；22视角法线；人评几何遵循 | 法线含真实集与500K合成资产约20M图对；几何170K Objaverse+700K DetailVerse。LUCESMV测法线；三维人评从300×6生成中抽100×6给50普通用户、20×6给10专业人员。 |
| [DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) | ABO/GSO；Objaverse/MVImgNet；RealEstate10K/DL3DV10K | PSNR/SSIM/LPIPS/FID；27人14对象的1–7分人评；端到端生成秒数 | 32A100混训40K步，64A100对象80K/场景54K，256→512再20K；30步DDIM；每对象1输入/10测试视图。730K Objaverse+220K MVImgNet及RE10K/DL3DV；速度256²/A100。 |
| [MS3D / Multi-scale Latents](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) | Objaverse；GSO1030；OmniObject3D1038；480文本prompt | RGB/normal PSNR↑、LPIPS↓、F-score↑、CD↓；重建耗时 | Objaverse过滤数据、watertight预处理；8A800，几何100K步5天/纹理40K步2天；GSO1030/OmniObject1038，20K表面点与GT对齐。单图先Zero123++生成多视RGB/normal；480文本prompt亦经外部多视图。 |
| [TRELLIS / SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) | TRELLIS500K；Toys4K；AI生成68文本/67图像 | 重建PSNR/LPIPS/CD/F1/normal；生成Inception/DINO/PointNet++ FD/KD；CLIP；人评 | 500K ObjXL/ABO/3DFUTURE/HSSD；2B XL/64A10040GB/400K/b256，CFG3/50采样设置；Toys4K量化，GPT4/DALLE3提示人评&gt;100人、68文本/67图像。 |
| [ProlificDreamer / VSD](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) | 100文本prompt；25多粒子prompt；MSCOCO2014val1K；15人评prompt | 3D-FID对二维teacher图；2D-FID；多粒子样例；人评偏好 | 一般n1粒子、最多4，CFG7.5对SDS100；正文36页含合并附录。100prompt×10view/1Krender对50K teacher2D参考；n4仅25prompt随机取1粒子；2D实验COCO1K对全val；109人/15prompt比较原论文图。 |

## 关节蓝图与连续颜色场的评测数据

### ArtLLM: Generating Articulated Assets via 3D LLM

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)

过滤后的20673个铰接对象：PartNet-Mobility2168、PhysX3D7672、Infinite-Mobility10833，合并覆盖43类别。初始程序生成约12K与最终10833分列；去除超过20关节及微小部件，固定关节合并、几何/关节共同归一化。主测试77对象/7类别；消融144对象另计。完整验证集、跨来源重复控制及逐资产许可未知。

主评测沿SINGAPO划分，PartNet-Mobility中7类别77对象从训练留出。输入图先由Hunyuan3D 3.0生成mesh；各方法预测和GT做尺度/偏移、轴向转换，再按部件中心Hungarian匹配。分数先按类别计算、再宏平均；URDFormer仅5类别。固定关节合并，ArtAny检索库去掉GT部件。Table3另以PartNet-Mobility训练30 epochs并报告144个测试对象，成员表与主77对象分开。

部件mIoU/CD；关节类型准确率、轴角度误差、轴最小距离/支点误差、范围IoU和运动图准确率。按类别宏平均，不将77对象视作百分比的共同整数分母。19秒计时的硬件与前置mesh/XPart/修整阶段分解未知；真实轨迹在仿真中回放3任务为应用展示。

### Lafite: A Generative Latent Field for 3D Native Texturing

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)

训练单位是约1M个3D资产，聚合源的逐项数、训练/验证/测试成员表及跨源去重规则未知。约800个mesh与200张参考图不是800个独立参考条件；同图生成的形状按条件分组。训练发光材质做色彩合成，剔除outline shell；这些归一化后的颜色定义需保留。人评20用户、每人30例、总600次选择，独立不同测试例数量未知。

约1M带纹理资产来自Objaverse、Objaverse-XL和TexVerse。VAE600K步、16 A100、batch16；albedo flow500K步、32 A100，64³后128³，PBR阶段再微调；AdamW1e-4。VAE约2M表面点、缓存latent约5M点为训练描述；Table3另列20480–4096000点消融。生成测试约800个商业模型mesh，来源为200张prompt图，按3规范视图评测。

VAE：多视渲染PSNR/SSIM/LPIPS，衡量已知纹理重建。生成：unshaded/shaded FID与CLIP/DINO特征FD/KD。下述生成数值采用unshaded设置；PBR材质与默认材质比较需固定roughness和照明。人评为三个候选中的选择比例；Table4为独立VAE设计消融。


## 动态场与Navmesh条件场景

### Diff4Splat: Repurposing Video Diffusion Models for Dynamic Scene Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html)

约130000筛选训练scene/video；7合成源TartanAir、MatrixCity、PointOdyssey、DynamicReplica、Spring、VKITTI2、MultiCamVideo及2真实源RealEstate10K/Stereo4D。源池scene/frame数量不当最终筛后数量。真实源度量尺度借助SfM及已知相机高度/物体尺寸人工缩放的稀疏锚点，再拟合深度scale/shift；不是仅靠相对深度恢复绝对尺度。各源保留成员、划分、跨源去重与权利条款未完整列明。

训练40K步256²静态、40K步512²静态、20K步动态，合计100K步，32 A100约7天；推理30去噪步，之后LDRM前馈重建，无逐scene优化。评测32个不同文本场景各配5条相机轨迹，形成160条件样本；轨迹不是独立scene。主表30秒与AC3D+Mosca45分钟按各自系统边界记录，硬件/精确帧长未知。

FVD/KVD、CLIP语义/审美、QA；MASt3R匹配数和前景/背景一致性为视觉代理；相机RPE不是GT场景几何或真实运动误差。相机路径由显式场渲染执行，控制保真与隐藏形状真实性分别评价。引用主表的一致性百分尺度与内附表C的0–1值分开。

### WorldGen: From Text to Traversable and Interactive 3D Worlds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)

AssetGen2及scene训练来自内部artist资产库，规模/划分/许可与访问条件未公开列明。scene part数据经VLM筛scene、顶点焊接/连通拆分、保留ground、合并小part及质量过滤。mesh增强训练以2×2/3×3物体网格构造低容量重建退化，再按已知网格位置提取粗part；加入floater/缺面等扰动。50个navmesh测试scene与分解测试总体分开，后者精确scene/part数未知。

navmesh主量化为50个程序scene，每scene10–30物体、中等垂直变化；几何归一到[-1,1]³，重提navmesh后ICP对齐再算CD。分解另用合成scene，将对象/地形联合watertight得到whole及GTpart。逐GTpart找最近预测部件，非一对一匹配。图像验证IoU阈值、重试次数及完整系统硬件/训练预算未列全；约1分钟是分解阶段。

归一化且ICP对齐的navmesh CD量测形状对齐，不能同时作为绝对布局、全路径可走率或游戏任务成功。分解为GT→nearest-predicted部件CD/F-score@0.01/0.02/0.03/0.05，额外预测部件惩罚和唯一对应未定义。逐物体增强/全场风格主要是定性展示。


## Track4DGen静态资产动画协议

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)

训练MV-Video来自Animate3D，当前论文未重复给完整规模和成员。Diffusion4D移除与Animate3D训练重叠后305对象；另有Animate3D视频测试。Sketchfab28将四点灯光/直接间接反射烘焙到顶点色后转Gaussian，不能当无光照albedo；另20个Animate3D资产。每资产源许可、数据开放版本、训练近邻控制与用户分配表未知。

Stage1每动画16帧/4视，20 epochs、16 H100约12–14小时，25采样步；论文batch1024=16动画组×4视×16帧，不当1024独立对象。Stage2先750重建迭代再250次SDS/ARAP，单A100每对象约40分钟。视频测试过滤训练重叠后Diffusion4D305对象；4D评测Sketchfab28和Animate3D20资产分列。

视频I2V基于DINO、运动平滑/时间保真、flow动态强度与LAION审美；4D为CLIP object/frame对图像/文本及复合CLIP-C，权重未完整列出。人评20人、1–5分，四个分项在Fig11实际UI分别列reference image、text、visual、motion；题数/每人对象分配未知。语义/视觉分数与几何对应、物理运动各自评价。


## DirectUV与UniTEX的纹理评测单位

### DirectUV

训练单位为约100K有纹理mesh，来自TexVerse、PartNext、Objaverse；测试GSO 200对象，UV岛分组77/48/23/46/6，合计200。高岛数泛化组为held-out TexVerse 220/134/64对象，合计418，分别10K–20K/20K–50K/>50K岛。每对象多视图渲染相关，不能作为新增独立对象；六对象最高GSO岛数组另记48渲染。论文给出训练排除声明，精确对象ID与验证集规模未列；源资产与模型访问/许可各按官方条款处理。

TexVerse/PartNext/Objaverse合并筛约100K textured meshes，1024×1024纹理/CCM，过滤过多面、低质UV及严重碎片。四个方位0/90/180/270度、仰角5度；每步随机0/1/2/4投影视图并混合shaded/albedo扰动。8 A800、batch16/GPU、170K步。测试200个GSO对象，论文声明与训练不重叠，同mesh/单张正面参考；全方向albedo渲染含上下视角。另有418个held-out TexVerse对象按UV岛数分组。推断Kiss3dGen多视图→粗UV→28 Euler步；单A100-80GB、batch1的1024²去噪36.40秒/18.04 GiB，512²为13.38秒/15.20 GiB，计时只覆盖去噪。

全局albedo PSNR/SSIM/FID/KID；表1 KID按论文列值保存，表8明确KID×10^4，跨表比较先统一倍率。接缝协议匹配同一表面边两侧内移一texel的UV条带，GT-referenced discrepancy为预测跨缝RGB跳变幅度与GT幅度之差的绝对值，RGB归一化[0,1]。按投影覆盖union mask区分visible/unseen并报告区域PSNR/SSIM/LPIPS增量；岛数分组比较逐图指标并保留对象N。

### UniTEX / LTM

输入为textureless mesh与单参考图，输出完整RGB/diffuse texture；阶段1为六正交视图，每视图512²，阶段2为部分有色点云和三维颜色场。艺术家mesh与Craftsman/Hunyuan生成mesh分组；查询点、UV texel、渲染视图、mesh对象及人评选择为不同单位。主文没有给训练总N、完整split或对象级泄漏清单；Meta 3D TextureGen评测引用本身不提供本研究全量ID。作者仓库入口含FLUX纹理/去光照实现；底层模型、资产与数据授权分别适用。

艺术家mesh按Meta 3D TextureGen评测设置；生成mesh由Craftsman和Hunyuan3D 2.0产生，分别测视觉/语义和人偏好。补全比较固定同一stage1生成图、比较Paint3D-UVpaint/TexGEN/LTM；全有效UV与不可见UV分开。TF消融直接查询全模型，取消partial texture blending，与补全表2口径不同；部分消融使用较少训练迭代。Drop训练耗时/显存在A800、batch4测，同迭代预算，38.76→21.50秒/步、69.2→53.6GB；训练总对象数、训练/验证/测试精确划分、整系统推断时间和主文人评样本/人数未列。

艺术家mesh用CMMD/FIDCLIP/CLIPscore/LPIPS；生成mesh用CLIPscore和偏好占比。补全表2 PSNRuv覆盖全部有效UV，PSNRuv*只在不可见区域；渲染PSNR/SSIM/LPIPS另列。TF表4取消部分纹理融合，报告PSNRuv及渲染PSNR。Drop训练报告秒/iteration和GB，两者为训练成本。各表固定输入、渲染、mask与单位后比较，偏好百分比保留原始总体范围。


## 几何风格化与手形生成协议

### Image-Guided Geometric Stylization

输入为既定三角mesh和4–12张风格图，输出保持面连接关系的风格化mesh；2K–20K为每mesh顶点数，500为近似encoder拟合的图-latent对数，8为人评任务样本数，32为参与者数。参考风格、源形状及PartField语义部件来自不同处理阶段；主文没有公开完整训练/验证/测试与跨风格泄漏排除清单，素材授权按来源分别核对。原论文给出GeoStyle项目入口，定量复核以会议正文为准。

源mesh通常2K–20K顶点；4–12风格图训练rank16 LoRA，近似encoder拟合500图-latent对，逐资产进行粗/细两阶段优化。比较Paparazzi、Neural 3D Renderer、MeshUp、Text2Mesh、TextDeformer共5基线/6方法：后两者用同组图像CLIP替换文字embedding，MeshUp先Textual Inversion再DeepFloyd-IF。32参与者各对8样本、3标准排序后转高分优先得分；样本是形状/风格任务，不把受试者或视图当独立mesh。主文未列完整GPU、LoRA/粗细迭代预算、总耗时、源mesh/风格图访问与划分清单。

人评包括geometry alignment、content preservation与aesthetic style transfer；排名转换为降序分数，Fig6为6方法图形汇总。近似encoder、cage和symmetry消融为图示；文本+图像条件与局部选区编辑亦为定性。比较时补充选区外顶点位移、翻面/自交率及源拓扑保持，区分固定连接、有效曲面和风格感知。主文没有给三项汇总的精确表格数值、置信区间或误差条。

### HandDreamer

文本输入加指定MANO pose/shape，输出NeRF与可导出mesh。45个文本条件/3D模型、5400渲染视图、30个人评prompt、50参与者是不同单位；人评与定量prompt重合关系及完整逐题清单未在主文列出。该方法依赖已训练的SD1.5/ControlNet1.1与MANO先验，没有本轮新训练扩散基础模型的3D配对训练集；渲染相关性与上游先验数据覆盖应纳入评测。MANO模型、扩散权重和threestudio依赖分别按官方访问和许可处理。

正文使用A6000 48GB，2000步初始化约15分钟，8000步SDS约45分钟/30GB；同姿态初始化可跨prompt复用，换姿态需重审。定量45个prompt对应45模型，等间隔视角5400渲染，每模型120视图；FID参考由预训练扩散模型生成。人评50人、年龄21–35、30prompt、8方法，盲测随机顺序视频，1最差至8最佳。固定源码配置总24000步、warmup2000，README另称10000步约45分钟；成本与正文2000+8000协议分别列。mesh导出约300K顶点后还需独立rig。

CLIP-L14衡量文字与渲染一致性，FID比较渲染与扩散生成参考分布，HPSv2为学得的人偏好代理；人工另评geometry、texture、text consistency，1–8高分优先。三组件消融报告CLIP-L14，并用侧视图展示形变。物理手形、关节/指骨正确性和跨视一致性需几何端点，图像分布分数与主观排名各有范围；多视图按45个模型分组。


## 人—物与身份重建的生成先验

### TeHOR

单张观察图及由其提取的描述，输出同一场景的人—物重建。Open3DHOI超过2.5K图与133类别，BEHAVE约4.5K测试图、总体8受试者和20对象均为不同单位；不把类别或帧当独立场景。论文未给测试对象级交叠清单、非接触子集N及所有先验训练数据的泄漏审计。文本来自VLM，human/object初始几何与背景来自不同上游模型；数据、SMPL-X、扩散和重建器分别遵循官方访问条款。

Open3DHOI仅用于评测，超过2.5K图/133物类；BEHAVE官方test约4.5K图，数据集总体8人/20对象，与test图数分列。所有比较使用Multi-HMR人体、InstantMesh对象及ZoeDepth位姿对齐的相同初始化；按GT人体root平移对齐后评CD。主结果为接触调整后mesh，†直接用Gaussian中心、无SMPL-X接触F1。非接触子集由GT无物理接触筛选，精确N未列。固定源码配置200步、init_train_step50、512²训练/800²test，SDS/接触/碰撞在门控后启用；主文总耗时/硬件和上游预算未完整列出。

CDhuman/CDobject以厘米对预测与GT表面比较，先做人体root位置对齐；Contact为SMPL-X表面距对象5cm内的顶点接触F1，拓扑需与GT对应。Collision按人体顶点落入对象mesh的比例评，沿用表中0.xxx数值，百分数换算另标。Gaussian中心†与mesh端点的几何误差分列，†无接触F1。输入视图重建、语义合理性、非接触子集和可执行物理任务分别评价。 active-contact集合非空时，Eq3可分为active点比例乘这些点的平均nearest distance；空集合时该loss为0。active比例与条件均距同时记录，区分局部接触范围和配准质量。10cm优化门限、5cm mesh/contact评价门限及release默认0.2坐标阈值分别保留，配齐坐标scale后再桥接。

### ELITE

输入单目人物视频与FLAME追踪结果，输出该身份可驱动Gaussian头像。NerSemble-V2为多视/多表情先验训练数据，334是最大训练ID消融；INSTA为说话视频测试，3真实监督帧、600 held-out帧与生成图是不同单位。主文未列INSTA身份总N、逐身份帧索引、Ngen和上游训练/测试身份相似性审计；按身份分组评测，不把600连续帧当独立人。FLAME、视频素材及SD-Turbo等模型的许可/访问分别处理。

MGPM在NerSemble-V2多视同步人脸视频训练，消融最大334身份，正文约400身份指数据集总体而非实际训练身份数。测试INSTA：每身份3监督帧排除末600帧，self re-enactment在600帧驱动上定量；cross re-enactment用其他序列驱动，主要可视。Stage2还使用生成图，Ngen及完整适配步数/硬件未在主文列出。每身份头像约20分钟，对CAP4D400分钟；单图增强0.3秒对18秒，为60倍，完整头像为20倍。离线追踪、先验/增强器训练和逐身份成本边界分别记录。

Self re-enactment用PSNR/SSIM/LPIPS及身份CSIM；最终avatar的CSIM与增强器生成图的身份CSIM分开。Cross re-enactment与未见视角/表情主要为可视检验，主文没有对应全量独立数值。每图秒数、每身份分钟和离线训练/追踪预算分别计。帧数/训练身份数消融显示质量—时间取舍，图形趋势保留为趋势，不读取未经表列的精确均值。


## Realiz3D域数据与几何一致性

120K为训练资产数，4视图/资产与2×2图格为相关渲染；拟真池也是base模型生成图，和被拍摄照片分开。40为纹理/多视图评测对象，20为调参held-out对象，42×4=168为ImageNet类别筛选参照图。内部资产、base模型与完整训练split/访问许可未在所读版本给出；上游训练是否含参照对象/类别没有独立泄漏审计。mesh纹理由normal/position与文本生成RGB后投影，LGM是文字多视图分支的上游3D提升器；不把多视图或参照图数当独立资产数。

内部120K合成3D资产，每个4个512²正交视图及normal/position；拟真训练池由同一base T2I按相同文本生成每prompt4图，训练时单图attention且不使用视向描述。评测40个Sketchfab对象，另20 held-out对象选一次域切换参数。ImageNet参照由LLM选42类别、CLIP各取4验证图并分割，共168参照图，按类别与对象保留分组。64 H100、batch8、lr5e-5训练10 epochs，独立adapter训3 epochs；batch全局/每卡口径未列。DDIM50步；调参少于1小时，不是逐样本调参或端到端推断时长。

纹理分支将生成图回投mesh再渲染同视角，用PSNR/SSIM/LPIPS衡量自投影一致性；文字多视图分支先经LGM再测重投影。FIDB/KIDB对同prompt的base生成拟真图，FIDI/KIDI对筛选ImageNet图，分别测先验保持与有限真实图参照下的分布距离。CLIP测文字对齐；这些指标不等真实几何GT或PBR参数误差。40对象/168筛选参照下没有报告置信区间，分别保存参照池和对象单位。


## 体积生成与无mask编辑的计量

### REVIVE 3D

2,232为测试输入图像数，涵盖人、动物和角色，筛选了少阴影/遮挡等易平面化案例；无对应3D真值。ModelNet40用于类别级指标直觉核验；Art3D约100图与Edit3DBench编辑示例分别列出，后者仅展示定性编辑。所读版本没有新图集逐图来源/许可、去重族划分和完整访问条件，上游backbone接触过的角色/图像亦无独立审计。生成输出是显式mesh；多视图渲染、参与者、图像和评分数为不同单位。

训练自由插件，默认global/local inflation c=1.5、t0=0.8、guidance7.0、50步。作者在RTX6000 Ada上报告约3分钟/图，Stage1约2分钟、Stage2约1分钟；分割、backbone和上游预训练资源分别计量。新收集2,232张平面图构成困难测试集，Art3D约100图用于额外分析。用户研究51参与者，对10随机困难图的6方法旋转展示按Quality/Volume/Details作5级评分；附录报告918 individual ratings，参与者到图像的分配未完整列出，保留原计数。完整参数选择集、重复种子及置信区间未报告。

Compactness C=36πV²/S³，NA=1−H(p)/log128，p为面积加权面法向128球面bin概率；高C与低NA分别表征紧实体积与分散法向。先合并mesh、移到质心、以定向包围盒最长边归一为1；watertight且V/S有效时直接测，其他mesh用pitch0.02体素、填洞/闭运算、保留最大6连通分量后算体积/表面积并clip C到[0,1]。这些处理可抹去细孔、碎片，球状膨胀也可提高体积代理；用Uni3D/ULIP图像–点云cosine和输入语义共同判断。固定方向bin下另查旋转敏感性；无3D GT时不把这些数值当Chamfer准确度。

### AnchorFlow

100为编辑样本/任务数，每项含指令、源3D、源图和目标图；各20动作变化、增物、删物、替换、风格变化。源几何来自Objaverse-XL，最终正面视角/编辑可行性筛选引入条件选择偏差，100个样本不保证100个独立设计族。目标为图像编辑模型生成图，没有逐顶点编辑3D真值。图像构建模型的暴露和源资产族交叠未独立核查；完整样本版本、权重/API/资产使用权需要各自访问条款，论文方法描述不等数据授权。

T50、source guidance3.5、target7.5、nmin1/nmax41为默认；另比较(nmax,target)=(35,5.0)/(37,6.0)/(41,7.5)。100个Eval3DEdit样本按5类别各20均衡；源Objaverse-XL模型经aesthetic≥7.0筛选，Gemini2.5Pro生成类别/指令，8视角选图并由Nano Banana生成目标，最终优先正面源条件。H100(96GB)上报告单次3D编辑26.71秒；文本/视觉API条件构建、采样随机性和资源许可另计。方法无需新训练，未提供完整独立参数选择split、family泄漏或多种子区间。

EVA02-E-14-plus CLIP：每个编辑mesh渲染6个512×512视图、仰角15°、半径2.4，平均与目标生成图的CLIPimg及与源caption+指令所生成目标caption的CLIPtxt。论文将前者作identity代理，实际直接测目标图一致性；应另测未编辑区与源mesh的几何保持、背面正确性和编辑成功。100任务×6视图为相关重复观测，按任务和5类别分组；六视角相似度与mesh面/顶点对应误差的单位分开。


## 组相对奖励与跨阶段偏好数据

### AR3D-R1 / Hi-GRPO

8,400是训练文字提示数，800与249分别是随机和困难评测对象数，MME-3DR来自105类别Toys4K，按空间结构、机械可供性、生物有机形状、稀有世界知识与风格化划分5组。两种测试不是不同来源的独立跨域数据集；对象和6个渲染视角分开计量。训练caption来自多个3D数据源，完整提示/实例去重、设计族划分和上游覆盖未知；Toys4K、基座、reward权重与代码的访问条件/许可各自核验，无新数据/权重获取。 800对象和249对象均源于Toys4K；六view设计分别对应4800和1494个render位置，按object/source family聚合，未列ID交集时不把二者相加当独立资产。8400训练prompt、8条description/group、每description的对象和实际有效view各自计数，checkpoint前训练暴露与新RL prompt去重分列。

8,400短caption作训练prompt；每prompt G=8个描述，各生成3D对象，基础比较每轮1次policy更新。奖励、dynamic sampling、token聚合、KL/clip和Hi-GRPO逐步比较，不能把全部差值归给单个奖励。测试随机Toys4K800对象，以及同Toys4K来源的MME-3DR249困难对象；主文声明困难对象不用于既有生成模型/RL训练，完整族级交叠与预训练泄漏未独立核。每对象6视图用于reward；完整GPU小时、训练轮数/λ及所有算法超参未在所读会议正文列全。

CLIP测文本与渲染语义；KDincep/KDdinov2与FDincep测渲染特征分布，表中KD统一乘100，不能当未缩放值或几何误差。六视图HPS/Unified取max使最佳视角受益，另以Qwen多视一致性及点云部件judge覆盖空间端点；需要保留最差/均值视角、未见prompt和judge分歧。机械可供性类别上的渲染CLIP未验证关节运动、物理可行性或因果推理。固定生成基座、render/材质设置、提示集和训练预算比较奖励与算法。 release中的exp(ℓ−stopgrad(ℓ))前向值为1，对ℓ的导数为1，因此仍有policy-gradient信号；它与保留old-policy logprob并重复clip更新的算子不同。一次on-policy更新在ratio=1处的局部梯度应与重复更新/clip区间行为分开比较。reward函数异常在该选段给整个batch该分量常数.5；常数分量在group中心化时可抵消，需另报失败率与缺测情况。

### Circular-DPO

1,000是初始偏好prompt数，9是每题排序资产数，未提供固定实际训练pair数；100是测试prompt数，30/70按原库与生成扩写分组。DreamReward与3DRewardDB的具体实例/文本交叠、全部train/validation/test划分和上游预训练覆盖未在所读正文完整列明；用同源语义簇控制泄漏。20是参与者人数、6是每人评估资产、5是评分维度与量表等级。论文题名和正式元数据采用Jiarui Ma，实际会议PDF首面写Jirui Ma，分别保留版本署名；数据和基座许可另查。

DreamReward初始1,000提示×每题9个排序资产，按同prompt高低名次取pair。离线固定数据上的一轮GL→资产重采样→GS优化，未评估无限多轮自改进。测试100prompt：30来自3DRewardDB，70由Gemini2.5Pro基于全库扩写；语义独立性需按来源/族去重。20位有3D建模经验参与者各评6个随机资产，按5维作5级评分并选总体偏好；120个参与者–资产评估不是120个保证唯一资产。所读正文没有完整硬件、训练时长、具体pair数/过滤保留率或不确定性区间。

ImageReward、HPSv2、Reward3D及CLIP从渲染/多模态评估偏好和文字一致性；五维人评涵盖text-asset alignment、3D plausibility、texture/geometry details及text-geometry alignment。固定prompt、renderer、视角与基座比较GL、GS和数据回路，完整渲染视角/随机seed协议未列全。评分模型用于pair筛选/加权可能与终测judge相关，应保留独立人评及几何validity；这些reward不直接给出GT拓扑或物理可用性。负数reward用原始分数/差值解释，避免无依据的相对百分比。


## 词语覆盖、外部修正与几何端点

### Semantic Bias Mitigation

160与300是评测prompt数，8与3是各自协议组数；扩写数0/1/4、训练样本50%/100%与最终独立资产数分开。MATE四单物体组为Basic/Refined/Complex/Fantastic，四多物体组为Grouped/Action/Spatial/Imaginative。CFD是合成资产教师，GPT-4与人工筛选共同决定文字池；新增pair总数、来源prompt族、训练/验证/测试去重和上游重叠未完整提供。评估器、CFD、TRELLIS、HPSv2及生成图/mesh各自访问许可需分开核查，未获取数据集或权重。

MATE-3D160prompt分8类overall质量，T3Bench300prompt分单物体、带环境单物体、多物体3组。T3评测512×512渲染，5焦距3.0/4.0/5.0/6.0/7.5；A6000-48GB上采用TRELLIS训练策略。表4完整100%样本/4扩写约25h，100%/1扩写13h，低分或梯度hard50%/1扩写10.5h。时间涵盖合成样本与微调的报告设置，不是单资产推断；具体训练pair数、步数、采样seed、人工筛选工作量及评测prompt隔离未列全。

MATE-3D各组overall质量平均分与T3Bench质量/对齐分是不同量表；后者将原质量[−2.5,2.5]、对齐[1,5]转换到[0,100]。词importance是评估器分数对token embedding的敏感度，不能从梯度幅度推出生成器的因果偏差或理想ϕ误差。固定评估器和render/焦距比较，并引入独立judge、人工部件核对和未见语义族；质量/对齐分、梯度分布与GPU小时分别记录，不当表面拓扑或几何真值误差。

### Thoughtful3D

100是文字prompt数，16是每对象CLIP评测视角，50是从两3D数据源共同选取的对象数而非每库50；256×256为图生输入分辨率。30是参与者数、120是每对象转台帧数，3是人评维度，不能乘成独立资产。文中2个Google Images高分辨率示例用于定性展示，与上述有几何GT的50对象分开；输入/样本ID、完整随机划分和上游覆盖未列全。ChatGPT、MLLM/图像教师版本、数据集/资产/API使用条款各自核验。

文字评测100个ChatGPT生成prompt，每对象均匀360°方位16视图平均CLIP；图生任务从GSO/Objaverse-XL共选50对象，每个单张256×256输入。5个text-to-3D基线与2个image-to-3D基线沿官方或threestudio默认配置，控制相同参数/seed；新增MLLM调用、DDIM候选、轮数/阈值、transition窗口、λ与Top-K仍需独立预算。用户研究30参与者看每对象120帧旋转视频，评对齐/画质/多视一致性；完整量表锚点、实际试次分配、误差条与端到端时间未在所读正文列全。

文字分支用CLIP ViT-B/32、B/16、L/14，按16视图平均衡量渲染语义；均值提高可由整体语义/外观改善产生，需另测最差视角、重复部件与跨视对应。图生分支用CD/VolumeIoU测几何，PSNR/SSIM/LPIPS测视图质量；比较前固定坐标归一化、采样、相机与材质条件，具体全套细节未列全。跨视U-Net特征相近是语义代理，不能直接当GT几何对应或隐藏面保证；人评的对齐/画质/一致性与几何指标分别报告。


## 四视图外观与可见性分组计量

### Photo3D / Photo3D-MV

Photo3D-MV10K对象，覆盖LVIS1.2K类别中的373类；每对象4正交图与对应生成几何/latent形成关联监督，图数不当独立资产。增强图由GPT-4o生成，基础几何来自TRELLIS，并非真实隐藏面观测或全表面纹理真值。400实扫资产与1,000筛选ImageNet图为两个测试池，审美筛选/前景补全改变原分布；训练与测试实例/类别交叠和上游暴露未完整审计。原数据、API产物、模型/decoder和权重许可需分别核验，无数据/权重/媒体获取。

8 H20、AdamW。TRELLIS1.1B训100K步、batch1/lr1e-4；TexGaussian的Objaverse预训练文本模型训10K步、batch5/lr4e-4；Step1X纹理模型10K步、batch1/lr1e-4。输入输出512×512，DINO matching升到1024。测试从GSO/OmniObject3D/DTC审美筛400资产，另ImageNet审美筛1,000图，经Gemini-2.5-Flash抽取完整前景、BLIP-2生成描述。20人按1–5真实感评分，表注明每方法20对象；具体试次分配、训练batch全局/每卡、GPU小时及新图API成本未列全。

CLIP/KID比较render与输入图的保真/特征分布；MANIQA/MUSIQ估计render质量，NIMA/Aesthetic估计审美。Gemini-2.5作模型间pairwise胜率，人评1–5真实感；筛样审美分与终测审美judge相关，需保留筛选/未经补全输入的分组结果。单向最大patch匹配允许多预测patch复用同一目标patch，没有显式位置或一一对应约束；另测表面对应、轮廓、遮挡与新光照材质以检验结构/PBR保持。几何与外观指标、20评测对象/20参与者和胜率比较对的单位分开。

### ViLearn / Visibility Learning

270K/1.1M是训练数据样本规模，0.39B/1.1B是模型参数量，256/1024/2048/4096是形状latent token数；visible-point query数与shape token数分开。1,100评测图包含510 Hi3DEval多物体组合与590 AI角色/动物图，不保证等量独立资产或完全无训练族重叠。GT可见表面与固定相机只在训练预处理使用，推断1/3比例来自训练统计。完整资产版本、实例/族/类别划分、上游预训练暴露和各源许可/访问条件需分别核验。

AdamW lr0.0001、32 A800、BF16。0.39B消融用270K样本约8天，1.1B规模用1.1M样本约17天，同规模baseline保持训练条件。消融token进度为256(0–20K步)→1024(20K–40K)→2048(40K–110K)；大模型80K–110K再到4096。评测1,100输入图=Hi3DEval510+AI590；可见分组在数据准备中预先计算，训练与预处理/大模型上游成本分计。全局batch、完整数据划分/种子与总活跃GPU小时未列全；比较到达特定指标的训练步数。

Floaters统计3D mesh不连通组件，表中聚合计数不是成功率百分比；小组件阈值/清理规则需固定。IS-AS用MoGe-2估计输入法线，与mesh从512 canonical viewpoints渲染的normal图作DINOv2 cosine并取最大；它允许最佳旋转对齐，应另报输入相机固定视角结果。GP/GD由人类/GPT-4o评分训练的模型对360°render评几何合理性/细节，不能代替隐藏表面GT。收敛加速以同指标门槛的训练步数计，不混入每步成本、推断时延或完整预处理成本。


## patch拼缝与pose–mesh条件计量

### MeshMosaic

310K是训练mesh数，90K是具连通组件信息的子集；组件/表面patch不自动等可动语义部件。3个测试池各100对象，16,384是每patch采点而非每整物体一次采点；baseline整物体单套点与本法多patch点输入预算不同。27为参与者、10为评测模型、5为方法、4为评分维度，名次分不是独立资产数。训练/测试来源族交叠、资产版本/许可和PartField/Michelangelo上游暴露需分别核对；代码根LICENSE为AGPL-3.0，模型/数据权限另列。

DeepMesh0.5B初始化，310K训练mesh含约90K连通组件标注；32 H20 96GB训7天，lr1e-4→1e-5 cosine，9K token滑窗/50%重叠，temperature0.5，KV cache。随机分patch数按Nfaces/2000乘λ∈[0.5,2.5]，推断由PartField默认分区。ShapeNet/Thingi10K/Objaverse各100个评测对象；27名专业用户看10模型，对5方法按4项标准给top3赋3/2/1分、其他0分。完整划分/重复种子、逐patch总成本与生成时长未在会议正文给全。

表1 HD、CDL1与ECD保留原量纲；仅CDL2列显示×10³，NC/F1/EF1为各自一致性或F-score。锐边ECD/EF1比较细节保持，阈值、采样/归一化需固定；正文没有完整所有边界/流形/碰撞设置。人评Neatness/Artistry/Similarity-to-GT/Detail-Recovery是top3名次平均分，最高3而非5级满意度。联合报告点预算、face/token数、接缝孔洞、远距离对称与编辑保持，区分几何保真、艺术拓扑和语义部件能力。

### PixARMesh

22,673是训练场景图而非独立房间或独立物体，3D-FRONT包含超过16K个3D-FUTURE对象mesh；同一资产可跨图/房间，需按实例/资产族防泄漏。100/156分别为对象指标与场景指标使用的场景数，不当作同一测试总体。4096/8192对象点、16,384全景点和每mesh10K评测点的角色不同。mask决定哪些前景对象存在，未建墙/地；图像、资产与房间计数分开。源数据、Grounded-SAM/DepthPro/DINOv2、基座与权重权限各自核验；代码根LICENSE为CC BY-SA 4.0。

3D-FRONT训练22,673场景图，资产来自3D-FUTURE且经planar decimation；对象评测100场景、scene评测156。8 H100、AdamW lr1e-4/500 warm-up/cosine；BPT约18h，EdgeRunner约2天。对象点BPT4096/EdgeRunner8192，全场景16,384；训练竖轴旋转[−45°,45°]、scale[0.75,1]、shift[0,0.2]及depth jitter0.02。real Pix3D/Matterport3D/ScanNet用PerspectiveFields估相机，仅定性结果。完整上游感知/逐实例AR/评测配准耗时与训练族划分需独立计量。

mesh采10K点，F1阈值0.002；CD/CD-S按×10⁻³显示，F1是百分比。object评测先各自unit-cube归一化，scene评测组装后作global scale+translation对齐；这些端点不验证未经配准的绝对米制尺度/位置。CD-S为单向覆盖指标，方向与遗漏实例协议需固定。主表用估计感知，表3用预测depth+GT mask，GT depth/layout组合是单独上界；不能把oracle结果当真实输入。对layout/shape联合与分开预测比较时，分别记录对象几何、场景覆盖、碰撞与上游检测。


## 跨层可达、静态稳定与任务成功

### MANSION / Verified Multi-Floor Layout

MansionWorld作者报告>1,000建筑、2–10层、>10,000房间，建筑/楼层/房间/任务变体是不同计数。官方[MansionWorld入口](https://huggingface.co/datasets/superbigsaw/MansionWorld)由作者仓库链接；场景资产、定制AI2-THOR、跨层技能与数据许可/版本需分别核验。T2D是RPLAN派生，ResPlan-1K是外部分布子集，MA几何监督不当纯文字输入；同楼任务变体需按楼体/资产族划分。物件剪枝后可达100%对应保留对象，未单独保证原始需求对象全部覆盖。

T2D/RPLAN统一polygon→raster标签图比较micro/macroIoU；MA明确提供GT房间centroid seed与GT面积，端到端使用Moonshot-v1-8k或Gemini-2.5-Pro分别比较。ResPlan抽1K平面图并映射CHD类别，CHD保持zero-shot未重训，近50%样本超过8房。物件放置4房型×每法10 run，另52参与者偏好；跨楼检索/配送任务按1/2/4层设置各10 trial。完整LLM/API成本、随机seed、几何分辨率及训练/测试重复族控制未给全。

microIoU汇总像素，macroIoU按房间类别平均；统一栅格化仍有有限分辨率效应，记录坐标与量化协议。放置表中#Obj为对象数、小物件括号另列，#CN为碰撞对象对数、#OB为越界对象、#Rch为floor-object可达百分比，不能混成同一比例。用户偏好Realism/Diversity/Layout与任务成功/检索进度/导航进度分开。跨层skill通过卸载当前floor并加载目标floor实现高层过渡，连续楼梯动力学与实机任务需独立端点。

### SAGE / Simulation-in-the-Loop Scene Agent

论文策略数据为>28K抓放演示/264独特对象，以及近50K移动操作演示/50 scene；演示、对象、场景与重复起始状态分开计量。作者[项目资源入口](https://nvlabs.github.io/sage/)另列SAGE-10k为10,000 scene、50房型/风格、565K生成对象，属于资源集合说明，不能替代论文50训练scene的任务协议。新资源具体版本日/许可与完整数据划分需核验；物体pose/类别增强共享原场景/生成教师，按场景与资产族控制泄漏。

代理/工具LLM为gpt-oss-120b，视觉为Qwen3-VL-30B-A3B-Instruct。主scene比较3房型各10 scene；critic消融3房型各5 scene，两个总体分开。Isaac稳定判据为120 simulation steps后对象位移>0.2m或转角>8°即不稳，碰撞另用trimesh。policy rollout在IsaacLab/L40S模拟，3个held-out scene各90随机初始状态；Pick-and-Place单policy，Mobile为4阶段。完整生成/仿真/模型/API训练预算、物性标定和全部种子/拆分未给全。

GPT-4.1对Realism/Functionality/Layout/Completeness评分；collision为3D mesh碰撞比例，stability为短时模拟后稳定对象比例，0.2m/8°/120step定义需随质量/摩擦/碰撞体保持一致。静态稳定接近100%不直接验证抓取可达、关节/可变形动力学或实机成功。policy成功在held-out scene与90初态上平均；privileged planner可见完整3D，learned policy看局部RGB-D。论文policy baseline去掉critic、以检索替代生成/固定pipeline模拟他法，与scene主比较的官方实现不是同一对照。


## 联合latent与层级约束的评价端点

### Gen3R

10类混合数据合计>300K多视图scene：RealEstate10K、DL3DV-10K、ACID、TartanAir、KITTI-360、Waymo、Co3Dv2、MVImgNet、Virtual KITTI 2、WildRGB-D，带相机标定；MLLM生成text。RE10K沿官方train/test，其他约90% scene随机训练、余下test。训练几何来自VGGT teacher输出，scene与sequence/帧/点数量分开；跨数据源近重复、teacher预训练重叠与随机拆分种子未完整说明。各原数据许可/访问与版本分别适用，论文与[作者项目](https://xdimlab.github.io/Gen3R/)提供方法入口；聚合数据的独立许可/完整scene清单未列出。

adapter用24 H20，560×560/25帧训练15K iter，per-GPU batch2/accum4得总192；49帧再6K，batch1/accum8。Wan2.1 I2V-camera模型49帧、8K iter、batch4、24 H20；text dropout20%、camera dropout50%。外观各抽RE10K/DL3DV 200 sequence且给camera；几何Co3Dv2/WildRGB-D各300、TartanAir80 sequence。全图重建沿用几何序列但移除camera条件。WVD为作者按相同训练策略重实现，其他baseline用官方实现；2-Stage为同训练集RGB生成再VGGT，保持条件/预算分别比较。

RGB用PSNR/SSIM/LPIPS与VBench I2V Subject/Background/Imaging Quality，外观与几何分开。点云先Umeyama对齐GT，再对双方FPS各20K点，测Accuracy/Completeness/CD，距离越低越好；配准后距离不评绝对尺度，单向精度与覆盖须并列。相机控制用AUC@30，同时涉及相对旋转/平移；有camera的生成与无camera的all-view重建保留不同条件。VAE-only重建、完整扩散与两阶段生成采用独立端点。

### HOG-Layout / Hierarchical Force Optimization

SceneEval-100提供室内text描述与约束；3D-FUTURE和Objaverse提供检索3D资产，输出为对象ID/位置/yaw/尺度/支撑关系组成的新布局及渲染。100评测scene、30编辑prompt与15受试者各自计量。方法不训练新的布局生成网络，使用预训练LLM/VLM与规则/资产检索；规则库覆盖、资产族近重复与benchmark重叠需随检索语料固定。论文给出各原资源引用，完整规则库/资产子集、版本日和许可/访问条件需按原资源确认。

SceneEval-100为100文本scene/10房型/3难度，统一GPT-4o和3D-FUTURE/Objaverse资产；LayoutVLM用本方法同一对象列表与text，检索条件共享。GPT-5评SP 0–100，LONG-CLIP-L评图文。编辑基于10scene/30指令，5简单scene对象<5、5复杂scene对象>7，每scene增删移。15人评价每方法10scene，7分量表，均值±离散度按原表报告；受试者与场景为不同重复单位。完整硬件/API/token、种子及端到端计时边界未给全。

CNT/ATR度量对象数量/属性，OOR/OAR度量对象间/建筑关系，均为百分比↑。COLob和COLsc分别为对象/场景碰撞百分比↓；SUP/NAV/ACC为支撑、导航、可达↑，OOB越界↓；SP与CLIPsim、生成秒数分别记录。Eq10净力/力矩先在各对象上求范数再求和，小残差可能含相反约束抵消；与每项约束满足率分开。支撑/碰撞代理和VLM语义评分与动力学/机器人闭环用不同验证端点。


## 多尺度生成、几何真实性与全链成本

### GaussianZoom / Geometry+Semantic LoD

Mip-NeRF360与Tanks&Temples提供真实多视图/相机及可降采样参考图；输入和监督的分辨率、视点留出分别固定。帧间相关性与同场景重复分开于独立scene，正文没有完整scene数/各级ROI图像数。4倍HR有参考；16/32/64倍生成细节无对应真值，样本域限于相机视锥交集。原数据的许可、访问和版本条件分别适用，论文及[作者项目](https://zju3dv.github.io/GaussianZoom/)为方法入口；分层高斯与预训练SR/VLM的版本、许可各自管理。

Mip-NeRF360原图约3000×4000，LR1/8→HR1/2；Tanks&Temples1/4→1，均4倍。每8帧留1测试，其余训练；64倍ROI取相机frustum交集，测试focal1→64轨迹。初始RaDe-GS30K iter，DLoRAL为SR骨干，Chain-of-Zoom微调的Qwen-VL-2.5-3B-Instruct生成prompt；每级s=4，loss权重HR0.6/LR0.4/geo0.05，单RTX4090。SuperGaussian对照以BasicVSR替换原VideoGigaGAN，需固定该替代配置；SRGS/Sequence Matters依各实现生成SR图再训练GS。完整耗时/显存/各级迭代与VLM调用预算未列全。

4倍报告PSNR/SSIM↑、LPIPS/FID↓，FID比较渲染与GT图特征分布。16/32/64倍使用CLIPIQA/MUSIQ↑、NIQE↓，只评价无参考感知质量；与真实高频几何/材质恢复分别验证。SR序列FVD↓用于时序/跨视分布一致性代理，不能直接替代几何对应/遮挡错误测量。LoD核验时固定ψ=d/f与s=4、创建/渲染camera及各层opacity组合；Eq9对ψ′/ψ的对数距离对称衰减，单primitive权重在1达峰，4与1/4为0。

### Extend3D

100宽场景输入图来自多类合成/真实来源，UrbanScene3D45带GT mesh图像用于独立几何评测；14人评场景和10参与者是分层单位。输入是单图+MoGe-2估计几何，输出宽场景结构/SLAT及可渲染3D；点先验覆盖已见表面，遮挡由生成先验补全。模型training-free指不重训TRELLIS，模型预训练数据与评测近重复需单列；100图与45对的重叠/拆分、资产族和具体版本未完整说明。原图/UrbanScene3D/预训练模型各自许可和访问条件分别适用。

主设置a=b=2、division d=4；100宽场景输入图用估计camera渲染回输入view评RGB，UrbanScene3D45 image/GT mesh对评几何；10人对14 image/scene按几何、忠实、外观、完整性偏好。SynCity文本输入，对照先ChatGPT把keywords变image再给Extend3D；该图像生成阶段属于条件链。d=2/4/8消融与逐步加初始化/SS/SLAT区分；under-noise表用n_iter=1且无优化，0.6/0.8与等噪0.6/0.6、0.8/0.8及over-noise0.8/0.6分开。主正文未给完整硬件/迭代/时间预算，不能据training-free推断低成本。

输入视角LPIPS↓/SSIM↑/PSNR↑度量条件图重建，不能替代未见camera质量；几何CD↓/F-score@0.05↑保持GT配准/归一单位相同。正文未给全0.05阈值对应的物理单位及采点/配准细节，跨方法须固定。人评为四维win rate%，50%按平手解释；CLIP/HPSv3↑评文本/观感，Intra-LPIPS↓为同scene patch间距离，独立于精确几何。latent36倍扩展是表示范围，物理覆盖需在标定尺度另测。


## 全景与开放集生成的坐标和评测条件

### Pano3DComposer / Alignment-VGGT

3D-FRONT提供房间/GT mesh，Structured3D提供photorealistic全景/GT depth；伪几何先拟合实际生成形状，避免直接沿用不同GT物体pose。room、object、rendered view与test panorama分别计量；room留出之外的资产族/近重复隔离、真图样本数和全部版本日未给全。论文30K/1,200协议与作者发布版README的6,240 train/200 test scene清单是不同记录，不能互换。原数据与生成器/背景模型分别保留访问和许可条件；[作者项目](https://qiuzidian.github.io/pano3dcomposer-page/)提供方法入口。

3D-FRONT与Structured3D约30K room、1,200留出；前者mesh监督，后者GT depth+mask监督，真实全景泛化以定性为主。冻结DINOv2与VGGT frame-attention，batch1、lr1e-4 cosine，CD/PGD/mask权重0.1/1.0/0.1；单4090对齐2天，C2F总4 GPU-day。SceneGen用8×4090×7天适配panorama。C2F最多5步，估计panorama depth反投影点云的CD改善<0.001停止，单步无梯度优化但有反复渲染/网络推断。文本任务另经Diffusion360生成全景，前置成本单列。

CD-S/CD-O↓分别测scene/object，F-Score-S/O↑与IoU-B↑分别测点集覆盖和bbox重合；正文未给全F阈值、采点数和归一尺度，跨论文比较需固定。GT mesh双向CD、GT depth部分点到生成物的单向CD和推断估计depth的停止CD使用不同信息。C2F固定scale的pose细化与真实几何改进分开；分阶段秒数按object/step计，背景/物体生成/对齐/refine总链成本与单次网络时长分别报告。

### SceneMaker

开放数据以Objaverse90K筛选资产组合200K scene/8M image：排透明、缺BSDF/albedo、纯色或过暗材质，Polyhaven环境与纹理地面，并随机转物体。资产、scene、image单位区分，按scene留出不能自动消除资产族/生成教师泄漏。MIDI test1K、强遮挡室内1K、开放1K为不同评测组；真实图主要定性。作者[数据入口](https://huggingface.co/datasets/LightillusionsLab/SceneMaker)与论文提供资源路径，数据版本日、许可/原资产访问与精确拆分分别核定；不把发布集条目数混成论文训练数。

去遮挡10K masked/text/target三元组，1K验证图/500余类别；图由GPT caption+FLUX生成，再用cutout/直角crop/brush模拟遮挡。室内MIDI3D/InstPIFu按roomID合并20K scene、1K留出，pose从零25K step；混入200K开放scene训练40K step并留1K开放test。每训练scene2–5物体；6/9物体仅图示泛化。GT mesh用于pose attention消融以隔离几何误差，Complete points为额外观测上界。主文未给全训练小时/GPU、种子及几何采点/阈值。

去遮挡PSNR/SSIM针对合成target，CLIP针对类名；物体生成CD/F-Score/VolumeIoU与scene CD-S/FS-S、object CD-O/FS-O、bbox IoU-B分开。pose消融GT mesh与最终预测geometry有不同输入，Complete points是额外几何信息条件。几何阈值/归一与采点预算须固定；CD距离、F覆盖和bbox重合可出现方向不同的变化，分组记录室内/开放域及遮挡程度。无碰撞/沉降或下游任务成功指标，不能由pose IoU直接推出。


## 城市布局、视觉排序与有限扩展协议

### MajutsuCity / Layout-Asset-Material

OSM来源13,300 layout/height样本、5语义类，GPT-5-mini生成文本；覆盖多洲城市，必须按区域/城市隔离近重复。3D资产为10建筑风格×20类型×5商业生成系统得1,000模型；其单位不同于layout样本或真实建筑数。另有2,300套PBR材料与1,000 HDR skybox，来源AmbientCG/PolyHaven等并有文本元数据。论文对材质库写CC0框架、生成建筑资产按各自条款，不能扩展成全库统一授权。作者[数据入口](https://huggingface.co/datasets/SereinH/MajutsuDataset)提供集合路径；版本日、完整split与资产级条款分别核定。

layout/height为512×512，AdamW lr1e-5、4 A100/100 epoch/global batch128；两阶段均DDIM50step/CFG9.0，生成在单A800。案例所有3D资产用Hunyuan3D，其他生成器用于数据资产库，条件分开。布局对InfiniteGAN/CityDreamer/CityCraft比FID/KID/IS；场景对CityDreamer/GaussianCity/UrbanWorld/CityCraft，以GPT-5和20人评SVC/SRC/MTF/LA。AQS为1–10绝对分；RDR每图至少10成对比较，再用TrueSkill汇总。完整测试数量/拆分、各阶段调用/延迟/内存与评审不确定性未列全。

FID/KID↓、IS↑衡量2D城市layout分布，条件满足/路网连通需另测。场景SVC为结构/视图一致性、SRC丰富复杂度、MTF材质纹理、LA光照气氛，均基于多视render评审；AQS 1–10和TrueSkill RDR是不同尺度。GPT/用户、人/图/成对比较为不同重复单位；同一图反复比较需按图或scene汇总。渲染偏好和VLM形状校准与点云/mesh真值误差、碰撞、导航/工程约束使用独立端点。

### Yo’City

评测100城市prompt和生成city/grid集合，Wikipedia corpus作参考规划知识；prompt、city、district、grid、视图及judge次数分别计量。人工与GPT prompt覆盖风格/城市功能但不等真实城市重建GT；地图不作为输入，生成器预训练/百科/参考city重叠仍影响泛化。无新任务专用训练集拆分，模型API版本、Wikipedia快照、scene数/每scene view/扩展任务原始清单与资源许可细节未完整列出；应保存固定prompt族/资产族和区域条件以比较。

100城市文本prompt，30%人工/70%GPT-4o；GPT-4o规划、GPT-Image-1编辑、Hunyuan3D API转3D。比较TRELLIS/Hunyuan3D/CityCraft/SynCity，同prompt测VQAScore；GPT-5及10人对5视觉维度成对评胜率，每比较重复2次。分层规划消融与单阶段共用同one-shot示例。扩展量化为5城各4次任务，沿global city prompt评每步VQA，较长扩展例仅定性。完整API费用、生成/重试次数、端到端时长、场景/裁判抽样及误差条未给全。

VQAScore测城市prompt与render语义；五维Geometric Fidelity/Texture Clarity/Layout Coherence/Scene Coverage/Overall Realism是GPT-5/人工成对视觉偏好，胜率%与真实mesh误差分开。grid Alignment用grid图与城市query的VQA，Aesthetic为10分预测器；不同量表不混合。扩展VQA变异系数仅描述有限序列的相对波动，需结合均值、最坏步及失败比例；全局稳定分数不直接量测新增格约束/路网连通或碰撞。


## 新尺度内容与已有场景view数据增广

### WonderZoom

测试8源图跨field/city/forest/underwater，其中sunflower/coral合成，其余真实公开图；32是生成的新尺度状态，9 view是同状态重复观察，原图/层级/视点应分层汇总。文本可插入粗层未含的新物体，细尺度没有真实对应GT。初始scene、prompt族、camera路径、生成器/预训练重叠影响比较；来源许可和发布scene/上游模型版本条件分别适用。论文及[作者项目](https://wonderzoom.github.io/)为入口；现有小规模例与任意尺度数的长期稳定性需分别测试。

8输入图含6真实/2合成，每图4新尺度共32新scene，E0到E4是同一层级序列；各法固定camera path与prompt。每新scene在9个sudoku式novel views测CLIP/感知质量；200个2AFC结果分zoom准确/视觉质量/prompt匹配，不当200独立scene或200人。对WonderWorld/HunyuanWorld/Gen3C/Voyager用官方实现，但3D与video输出接口不同。正文未给完整生成GPU/深度微调/新层迭代/调用与多尺度最坏预算，生成seconds和渲染FPS分开。

CS=CLIP对prompt，CIQA=CLIP-IQA+，QIQA/QIAA为Q-align质量/美学，NIQE↓；均为render语义/感知端点，另设真实几何/遮挡一致性。2AFC偏好与自动指标分列；Time是生成一个新尺度scene秒数，FPS/GB是给定多尺度表示渲染。Eq4相邻同位置surfel的log权重和为1，alpha前向合成还依基础opacity/颜色/排序，权重互补与最终像素恒定分别验证。

### FreeScale / Certainty-Aware View Graph

输入为带pose的真实scene image sequence和重建GS，输出free-view image/pose对，供原scene/NVS模型训练。DL3DV、Mip-NeRF360、Tanks&Temples、Nerfbusters数据来源/版本和许可分别适用；scene、实拍view、生成view与训练batch分开。作者定义将离散采集Sk扩成同scene Fk，缺完整合成view数量/每scene分布、资产/区域近重复和预训练重叠说明。保持官方test场景及时间拆分，避免图/参考检索读到test images/poses，质量过滤选择偏差单列。

LVSM用4输入/2target，DL3DV训练1,900 scene、官方110 test，过滤图像/COLMAP不匹配/损坏；OOD Mip-NeRF360+Tanks16 scene。小motion最大frame距≤20，大motion最小frame距≥20，帧距与物理基线分开。逐scene重建按轨迹前70% DL3DV、前80% Tanks训练，Nerfbusters沿官方protocol；虚拟pose生成不使用test camera分布。Table5 feed-forward消融只训练8K iter，与主表run分开。稀疏初始化用5% train，10/20/40/50%总体数据密度是另一消融。

PSNR/SSIM↑、LPIPS↓度量目标view渲染，Time以分钟记录逐scene重建；未提供独立mesh/深度GT误差。certainty是opacity/volume启发式分数，WIoU投影mask不自动代表遮挡真值或校准概率。不同数据组、小/大frame motion、zero-shot模型与逐scene训练保留独立协议；表5随机FV的PSNR小升与LPIPS变差并列。报告图生成/过滤/DIFIX/训练全链预算与实际新增view单位。


## 度量形状生成与稀疏view重建

### ShapeR / Metric Multimodal VecSet

600K artist-created meshes用于对象预训，Aria Synthetic Environments提供更真实遮挡和SLAM噪声的对象crop微调；该600K资产来源的逐库规模、许可与重叠控制未在主文细分。ShapeR Evaluation含7个实景序列、178对象完整参考mesh、校准图像/pose、SLAM点和机器caption；这是生成后人工校正参考，不能按178真实扫描mesh理解。官方入口为https://huggingface.co/datasets/facebook/ShapeR-Evaluation；数据与权重按各自数据卡/模型卡访问。官方数据卡元数据2026-01-21标CC BY-NC4.0且non-gated；评测集与训练资产逐对象去重和validation拆分未在主文细分；代码根CC BY-NC4.0及NOTICE依赖条款分别适用。

先用visual-inertial SLAM、3D检测及SAM2清理bbox内误点，再选view并机器caption。训练每对象2视图，推理最多16张280×280图像。主评测为7段不同杂乱scene录制中的178对象；完整参考mesh由内部image-to-3D理想条件生成后人工修正/对齐。单图生成基线人工挑清晰view并交互SAM2分割，ShapeR用自动多视pose/度量点，输入条件分组比较。偏好表合计660 responses，81.11%是对Hunyuan3D-2.0的胜率，responses与参与者数分开。固定代码提供quality16views/50steps、balance16/25、speed4/10配置；论文主表未给对应端到端计时或训练GPU预算。

论文主表定义归一化空间的Chamfer ℓ2 Distance、NC和F1@1%，CD列显示×100；按论文条件读取2.375/.810/.722。固定代码evaluation/eval.py使用双向平均最近点距离L1、双方坐标乘2×max(bounds)，F阈值linspace(1/144,2,1000)[10]≈0.026895；其长度与归一化单位桥接决定可比性。保留论文主表与release评估约定的区别，跨实现排名先固定距离幂次、scale、点采样、F阈值和后处理；归一化分数与绝对尺寸误差分别报告。

### GIFSplat

DL3DV与RealEstate10K提供室内/室外scene训练及held-out NVS，DTU只作RE训练模型的域外评测；DL112的单位是未见scene，8/9和2/3、2/4分别是输入/目标view。保持官方FLARE/NopoSplat评测分割，不把跨view目标数当独立scene样本；训练scene总数、validation细分、跨库去重及各库许可未在主文完整列出。数据入口按论文引用的DL3DV、RealEstate10K和DTU官方资源，各自访问条件独立。资源包括CVF开放正文与已核作者实现，数据与权重按各自资源条款访问。

先训练initializer，再冻结并展开3步head监督，stage2权重[0.4,0.3,0.3]。训练使用GTpose监督，推理无需输入intrinsics/extrinsics。DL3DV按FLARE split在112未见scene用8输入/9目标、448×448；RE10K按NopoSplat设定用2输入/3目标、256×256并分small/medium/large overlap；RE训练模型在DTU用2输入/4目标跨域。全部实验4张H200141GB；DL initializer30K/head300K步，RE50K/100K。参数共享保持head大小，逐步渲染、特征提取和DIFIX调用预算随步数及view数增加；主文无完整端到端时延表。

PSNR↑、SSIM↑、LPIPS↓衡量held-out view渲染，固定输入view数、分辨率、overlap和pose条件后比较。RE的small/medium/large与average分开，DL和DTU跨域分别报告。观测残差、生成增强残差与真实几何误差是不同量；主表未独立测mesh/深度/材质精度。多步监督与共享参数不能推出每个scene每一步误差严格下降，时延还需逐步渲染/编码/DIFIX与初始化的统一硬件测量。


## RGBD功能补全与物体相机联合生成

### Affostruction

3D-FUTURE、HSSD、ABO提供对象/场景资产，Affogato train提供功能标注；明确避开与Affogato测试来源重叠的Objaverse-XL，但其余跨库重复和逐类train/val数未在主文细分。Toys4K的4000 toy对象中抽1250作重建评测，单位是对象；Affogato complete/partial共享test split和不同输入协议。固定release README列Affogato1000 test对象，partial默认每对象首query，可切all5queries，不能把query数当新对象。官方论文/项目入口https://chrockey.github.io/Affostruction/，上游数据、模型和机器人平台采用各自访问/许可；仓库根MIT文本署Microsoft，第三方和数据权利单列。

重建训练用3D-FUTURE/HSSD/ABO和Affogato train，以Affogato train替换有来源重叠的Objaverse-XL；affordance仅用Affogato train。训练1M步、8A100、batch8/GPU、AdamW lr1e-4、10%无条件dropout，每轮随机1–8view。Toys4K评1250对象，Affogato partial只用首RGBD；complete输入GT形状。主动view用Furnitures test子集，初始view按GT热图可见性最低选择，再比较预测热图、随机和固定轨迹。RTX A6000时延分重建/affordance；论文重建5采样步对TRELLIS25步。

重建测volumetric IoU、CD、F-score@0.05，随机view半径2/FoV40°的RGB与normal测PSNR/LPIPS（-N为normal）。GT完整形状的grounding测aIoU/AUC/SIM/MAE；partial在整个对象含未观测区的点集上按0.1/0.2/0.3/0.4/0.5五阈值平均IoU/CD，同时受几何和功能定位影响。32.67是重建IoU，19.1是GT形状aIoU，9.26是单RGBD完整对象aIoU，各自输入/统计对象分开。报告重建/grounding时间和峰值显存；热图分数与真实操作成功率分别测量。

### CUPID

Toys4K和GSO用于主文对象级测试，约3K/1K是作者评测描述，Toys4K数据集总名额与实际测试数量分开。训练依托TRELLIS canonical资产先验，场景遮挡适配用随机conditioning mask；完整训练资产构成、逐对象去重、validation及评测抽样ID未在本篇主文细分。GSO真实物体并不意味着本实验提供真实不可见面几何终测。官方入口https://cupid3d.github.io；作者代码根MIT，README列diffoctreerast/Modified Flexicubes的独立条款；数据、权重与子模块按各自许可和访问条件。

主评测Toys4K约3K合成对象、GSO约1K真实对象；按深度/相机反投影GT点，完整3D方法只渲染可见深度形成点集，再用MoGe scale–shift对齐。VGGT额外用GTmask，条件单列。输入一致性按方法的估计相机重渲；OpenLRM/LaRa用GTintrinsics。完整3D量化在Toys4K绕竖轴均匀4view计算CLIP，pose-conditioned消融区分GT粗几何/pose与第一阶段采样。主文未列精确train/val拆分、训练GPU/步数或同硬件端到端时延。场景/多view扩展主要为定性，后续GenSfM结果另列。

可见几何报告MaskIoU、CD mean/median和F@0.01/0.05，保留MoGe scale–shift对齐以及VGGT GTmask条件。输入图重渲用PSNR/SSIM/LPIPS，表中SSIM以96.81等百分制显示。完整物体量化是4新view的CLIP图像相似度，分别用ViT-B/16与ViT-L/14；语义相似、可见几何和不可见面真实误差各有含义。UV/camera对应的拟合误差与多对象全局scale/pose配准分别报告，输入PSNR提升本身不等于全场景几何提升。


## 原生网格拓扑与预算比较

### Meshy T2

115资产是策划评测集，包含照片及同厂Meshy6产生的100K-triangle参考，数据来源与真实扫描几何分开；训练artist mesh的总规模、许可、train/val/test去重和115样本的来源分布未完整列出。方法训练mesh flow时scaffold来自GT体素化，推理来自首阶段生成，保留条件分布差别。原文Lighthouse照片单独标CC BY-SA4.0，仅适用于该照片。资源入口为arXiv2607.28675，首次2026-07-28、所读v3为2026-08-12；正文开放访问与代码/权重/训练资产的许可范围分别核查，作者Code入口保持空。

115个对象、建筑、生物和角色参考照片；GT几何由Meshy6生成并降到100K triangles。可设预算的方法约4K faces/2K vertices。Retopology中MeshyT2/MeshFlow用图像+高模，AR用高模或MC预处理；image-to-mesh只给图像，AR采用图像→dense mesh→artist mesh两阶段。几何用10K表面点/bbox归一；FD固定正面相机wireframe渲染对照片。成功要求20min内、无CUDA错误且至少一个triangle，时间为成功样本中位；成功率、计时边界和剔除样本同时报告。主文无完整训练资产清单、GPU/步数与同硬件预算明细。

CD/HD由10K均匀表面点测平均/最大偏差，NC取双向最近邻face normals的绝对点积均值↑。FD按Inception-v3和DINOv2分别报告；它们是wireframe分布对参考照片的距离。非流形边均值是count，位置编码消融的非流形edge ratio是比例；tri-to-quad为Blender默认可合并三角形百分比，均与语义部件/关节可用性分别测。N个latent槽只保证保留顶点数≤N；训练pad比例p给出期望范围[N/(1+p),N]，学习到的existence选择本身不强制下界。面数随Euler特征和边界改变。

### Nexus

约1M Objaverse/ObjaverseXL训练mesh按<20K faces筛选，Objaverse测试500取自非训练部分；Toys4K测试900且<4K faces，作者称两测试集均不入训练。数据资产逐项许可、跨库内容去重和validation拆分未完整列出。真实图主要为定性，50随机图生结果为展示样本，不当独立几何GT测试集。正式入口DOI10.1145/3811344，ACM TOG45(4)Article71，出版元数据2026-07-03；所读arXivv1为2026-07-15/13页，registry页码1–14与该PDF分页分开。论文CC BY4.0，数据/代码/模型采用独立条款；Code入口空。

训练约1M个Objaverse/XL mesh（<20K faces），留出500 Objaverse和900 Toys4K（<4K faces）。点条件8192表面点+normal，图像512×512；评测bbox归一[-1,1]后采50K表面点。32A100训练vertex400K、topologyAE50K、topologyflow200K步；每树层DPM-Solver20步，topology另20步。主文称≤20K faces约60s/单24GB GPU，树层、拓扑、orientation后处理与完整预算需分别计。用户研究1221个成对comparison，单位与参与者/资产数分开。

点条件用50K表面点CD/HD，edge-only采样的ECD另列；图条件同时报CD/HD及ULIP/Uni3D图像–3D embedding余弦。AE的edge/face precision/recall/F1测连接恢复，生成质量与其分开。人评以1221对比较估Elo和偏好率；Elo1440.4不是样本数。NC原文定义为相邻face normal平均dot，却列[0,2]范围及1.5441，跨法法向排名需先明确单位/变换；此处采用CD/HD/ECD和明确的AE连接指标比较。


## VDF与分层矩阵的输入和指标

### LATO

约400K混合训练资产及200 artist/200 generated-dense测试分别计量；生成dense参考与真实扫描真值分开。作者称artist hold-out，但跨源资产去重、逐库份额和validation细分未完整列出。城市扩展示例来自网站收集数据，未给可直接沿用的数据规模/统一许可。首次arXiv2603.06357为2026-03-06，author PDF排版页脚为2026-03-09；ICML2026 PMLR306:162865–162881为独立正式记录。author code根MIT，第三方/数据/权重分别授权。

约400K训练资产取TRELLIS-500K/Objaverse/Toys4K/ABO，保留开放mesh。artist测试200来自G-Objaverse/Toys4K/ShapeNet；dense测试200由TRELLIS生成。VAE每mesh819200表面点，8H100训练4天、batch8/GPU；两flow合计7天、effective batch128。几何条件主表用与基线point cloud同源的GT结构voxel，图生结构flow另作定性。H100单batch计时跨200mesh，按实际输出face数列点，不能当固定面数一一配对。所读author v1为16页；PMLR正式17页版本身份另核。

VAE表报告dense/artistic的CD-L2、CD-L1、HD和绝对NC；生成表在几何条件下报告CD-L2/HD/绝对NC，保持两列总体与AE端点分开。计时同时给实际face数和单H100条件；全部顶点对的连接推理有二次规模成本，parallel flow与复杂度独立分别理解。连通边、三角face、流形、开放边界和法向一致性分别评测；边图相同的开放/闭合face集合需要额外face判别。

### Mesh Silksong

gObjaverse母库约280K并不等于最终100K混合训练量；test reserve1200与主表500样本不是两套新增训练数据。非流形预处理在量化/增强后进行，连接分量与语义零件/可动物理part分开。论文主表完整mesh、训练token上限与长尾重采样条件需要保留；跨库重复、类别划分和逐资产许可未完整说明。正式ICLR2026题名/6作者与author MeshSilksong项目、arXiv2507.02477v3前置信息对应；首次2025-07-03、所读v3为2026-03-02，正式出版具体月/日留空。论文CC BY4.0、代码MIT，上游Michelangelo和权重/数据各自授权。

约100K训练mesh混合gObjaverse/ShapeNetV2/3D-FUTURE/Toys4K；过滤>10000tokens及每层>200vertices。保留1000 gObjaverse+200其他来源作评测，主表在留出gObjaverse随机500mesh上比较；非流形微调消融为新50K/仅manifold13K与1000测试，另列。模型24layers/hidden1024约500M，16H800约15天；4096表面点条件，7bit量化。先约100epochs instance-balanced，再200epochs过渡class-balanced。图/文字先用TRELLIS/LumaGenie生成dense mesh，再采4096点，不当直接单图/文本AR条件。

CD/HD评几何，NC与绝对NC分别测有向/无向normal一致性。CompressionRatio=token_length/(9×faces)，bits-per-face=token-per-face×log2(vocab)，在同7bit量化下同时比较词表与序列长度。通常约4tokens/vertex和2tokens/face，对应约.22压缩比；近似面顶点关系受边界/Euler特征影响。词表10267、token上限10000、每层vertex上限200分别是不同预算，连接分量数量与独立资产数量也分开。


## 骨架组合和结构化布局的输入与指标

### Muses / Skeleton-to-SLAT Composition

本方法免新增训练，使用预训练TRELLIS/Puppeteer/LLM/图像编辑先验；源资产及可骨架化类别决定适用范围。自动30例、人评10例/60参与者、3档各100骨架是不同统计单位，无法合并为独立生成资产总数。主文未给统一训练/验证/测试分割、prompt去重和完整源资产许可清单。作者项目为论文/示例入口，底座、生成资产及第三方模型各自授权；保持首次arXiv2026-01-06和正式CVPR2026-06两条时间线。

TRELLIS CFG5.0/25采样步，Puppeteer block depth1，Qwen-Plus与FLUX.1 Kontext；单RTX A6000声称单例低于1分钟，缺逐阶段/远程服务计时拆分。自动指标随机30样本；60名志愿者对10例选择视觉/文字偏好。稳健性每复杂度100骨架，关节数<25/[25,40]/>40和degree≥3节点数<3/[3,5)/≥5分层；分类和LLM失败分别统计，缺共同失败交叉表。

CLIPScore和VQAScore衡量文字—渲染图一致性；主表视觉/文字数值为人评偏好比例，VQA1使用CLIP-FlanT5、VQA2使用ShareGPT4V。模块失败率需保留复杂度、每档分母及串行依赖；跨模块重叠未知时不能相加成整体失败率。表面CD、接缝几何、拓扑、关节运动和接触力学需另设端点，固定voxel支持与图像风格一致不直接保证这些属性。

### M3DLayout / Text-to-Layout

正式三来源布局数5754/1684/13929，实例39494/21212/373136；Inf占布局65.2%。登记对象总433842，大小列169966+263866=433832，相差10，两个原表字段保持分别记录。标注包含全局、大家具关系及小物体安排，来自模板/GPT-4o/抽样人工检查。代码MIT；作者数据入口[Dataset](https://huggingface.co/datasets/Metaverse-AI-Lab/M3DLayout)的素材/扫描/衍生数据须各核许可。版本与scene/room/house单位分开，来源分train/val文件不能独自证明跨房屋隔离或无资产泄漏。

正式CVPR版21367布局/433842对象；三个来源分别计算FID/KID，同1500提示用于各法，检索与渲染策略也影响分布。人评42参与者/15场景/3类房间，6项1–5评分。正文把精确train/val划分、完整预算和数据消融转至另文，当前主表不补造细节。固定commit配置给120扩散槽、AR长度121、1000训练时间步和v参数化、loss_iou=true；这些配置与正式epsilon目标的实际运行关系分开，未测碰撞率。

FID及KID按3D-FRONT/Matterport/Inf参照分组，KID表头尺度×0.001；CLIP为文本—渲染余弦，1–5人评六维含文本/视觉/丰富度/位置/朝向/总体偏好。评测源码用ViT-B/32，先截300字符再tokenize，异常样本跳过后均值；保留成功pair分母和长文本token截断设置，300字符不保证符合token窗口。物体数、密度、碰撞/支撑关系和新几何质量是独立端点。


## 城市原语和规范对齐资产的总体与指标

### PrITTI

训练/测试的61913/1233单位是pose中心布局块，附近块可能共享城市内容，保持空间分组和场景身份。KITTI-360提供原语/地面标注，稀有类合并成16类；11对象类与5地面类各有表示。Argoverse2被正文指向独立补充，当前主表只支持KITTI-360范围。原数据、标注和底座模型按各来源条款使用；正式CVF June2026和首次arXiv2025-06-23分开，正式PDF具体发行日未知。

KITTI-360以64×64m、ego中心块构成61913训练/1233测试pose，16合并语义类；作者称尽量减少空间重叠，具体splitID不在主表。地面256²、每分支32通道，物体encoder/decoder各6层、514查询。生成用训练集作参照，256²语义BEV评FID/IS；P/R选最远分布1000参照/k3。各法生成同参照数、250 DDPM步；本法平衡3档植被条件且无CFG，基线无条件。计时各100样本、层级基线累积各层，主文硬件/完整训练预算未知。

重建IoU为前景占据、mIoU排除空类；AP3D排除vegetation ellipsoid，平均IoU阈值.05–.50，AP50固定.50；高度MSE表标×10^-2。生成FID/IS/P/R刻画训练参照的语义BEV分布。每样本2.52MB为原生表示体积，非GPU峰值或模型权重。语义原语编辑、地面/对象一致、道路连通/碰撞和照片级纹理质量分别验收；使用相同条件分布、参照选样和预算再比较生成指标。

### GenNOCS/GenOmni

GenNOCS3D/6D、GenOmni3D/6D把mesh、类别和标注图数量分开；同100深度父模板的纹理兄弟应按模板分组检查泄漏，实际train/val父ID和类别隔离未给完整清单。混合渲染复用真实RGBD背景/深度和阴影，合成目标标注与真实像素来源分别说明。NOCS REAL275为下游测试，仿真抓取和实机6类不是同一总体。作者项目是数据/论文入口，具体数据/底座模型/素材许可各自确认；正式CVF2026-06，首次稿与正式PDF具体日未知留空。

每类100深度模板×10纹理形成1000输出；GenNOCS6类6000mesh/600K图，GenOmni153类153Kmesh/1.2M图。主表100K图的5个数据消融用DualPoseNet测REAL275；完整数据+refinement的58.49另列。抓取只选每类100、共600mesh训练，比较native/randomized纹理的交叉条件。实机36unique对象/108pose估计，检测与grasp分别给百分比，真实抓取试次分母未知。筛图<10min/类与完整NOCS约2h人工分别保留；image→mesh<1min与全流程约3min/资产是不同计时范围。

规范朝向一致率按NOCS/Omni类别分别报告，未给统一角度容差/抽样置信区间；位姿按对称性aware旋转/平移阈值及IoU50/75评分，Avg是10个异质阈值指标的算术均值，不是单一pose正确率。仿真用grasp success、双向表面误差bi、体素IoU；真机检测与抓取分别保留各自分母语义。模板相关几何多样性、规范朝向、下游重建/抓取和源资产质量应分别量测。


## 身份重建中的UV和表面评测条件

### OMGTex

CANVAS是多风格脸图—UV配对数据，来源含已有脸纹理、AvatarTex几何辅助、Kontext增强和人工艺术家修订；FFHQ/LPFF为真实脸测试来源。500 CANVAS test是样本数，身份和风格家族的独立性、源pair兄弟分组及训练总量未完整说明。推理脸图输入免额外geometry，训练标注构造和统一渲染仍各有几何条件。arXiv v1首次提交2026-05-25，所读正文为CVF正式2026-06会议版；原数据、底座和衍生纹理许可分别适用。

FFHQ随机1000测试、LPFF1000、CANVAS专用500样本；统一FLAME UV及FreeUV几何，在渲染空间比较PSNR/SSIM/LPIPS/FID。训练总pair数、身份级train/val隔离、算力和精确采样步数主文未知。报告OMGTex7s对AvatarTex90/Soap360/FreeUV20，主文未列统一硬件和全部预处理边界。Fig1注明将输入眼镜裁剪叠到展示render，展示加工与UV模型输出分开；该说明不用于推定所有定量表是否采用叠加。

主表渲染PSNR/SSIM/LPIPS/FID与landmark L2分别测外观和UV组件位置；固定canonical UV/共享几何后解释不同方法。RGB贴图、可重光照PBR、遮挡补全和局部编辑保持分别评估。频率SNR描述信号可观测性，训练梯度还取决于损失/时间权重，单一自然图像能谱无法唯一决定高频监督强度。one-stage指流水线组织，精确NFE和gradient修正次数需随配置报告。

### FISHuman

THuman2.1训练扫描、2K2K/Sizer测试对象与SHHQ/自采真实图定性分开。每scan的25个RGB/normal view为相关配对观测，未提供完整身份级跨库去重/validation比例和合成view训练隔离清单。推断的背面与遮挡部位由视频先验补充，其后mesh拟合仍针对输入身份。数据、Wan2.1、repose模型和外部rig工具有各自许可/访问条件；CVF2026-06，首次稿/正式PDF具体日未知留空。

THuman2.1筛1559扫描，每个25视图480p RGB/normal；2A100训练，AdamW lr1e-4，完整训练时长/LoRA rank未知。先300步static mesh，再200步canonical/offset联合优化、500步UV；Lap/ARAP权重.4/.03、TV.5。2K2K随机100对象、Sizer50测试，任意姿态定量；A-pose转换比较以定性为主。Human3Diffusion训练含2K2K，基线数据隔离条件分列。单A6000视频5min、remesh2min、UV10s，共430s。

几何CD/P2S以厘米、NC另计；渲染PSNR/SSIM/LPIPS刻画同输入身份的外观恢复。4D中的索引为view，评价应分canonical mesh、各view形变和最终front-view输出，不据view-dependent offsets解释真实时间动作。共享连接/UV对应与唯一canonical分解分别验证；同一形变结果可由canonical与offset补偿得到，需明确锚定条件才能比较canonical语义。可编辑外观、标准rig和实测动画稳定另设端点。


## 逐部件网格的布局条件、单位与预算

### FullPart

PartVerse-XL来自Objaverse-XL：mesh连通/UV/material线索结合SAM-2/Samesh预分割，再以Blender人工合并/分拆/剔除，保留纹理；Qwen2.5-VL用整物与孤立part的对应视图生成caption。40K对象、320K parts及100测试对象单位分开，身份/资产家族级splitID、validation比例和各原始资产许可未完整列出。作者[项目](https://fullpart3d.github.io/)为资源入口，数据/模型/原资产各自授权。首次及所读arXivv1为2025-10-30；ICLR2026正式身份单列，正式月/日未知。

PartVerse-XL报告40K对象/320K部件、超过200类别；主表100人工选取的未训练对象测试。8A100依次训练layout96h/batch64、结构144h/batch8、纹理144h/batch8。训练按box大小取最大30部件；每对象24渲染view随机选1，条件drop.1，CFG3.5。推理NMS IoU.7、过滤非box形状，超过30部件以固定前轮global tokens的序贯采样扩展。Part-CD在相同layout boxes下测，布局生成误差与局部几何分别评估；完整推理时延/显存主表未给。

全对象F-score阈值.1、CD和ULIP语义分数，与固定相同box条件的Part-CD分别解释。正文未细列所有距离归一化/平方约定，跨库绝对值比较需统一尺度。每部件64³局部分辨率、2048³位置地址和最大30 parts是不同预算；inter-part全token注意力成本随部件/token总数增加。语义部件、mesh界面对应、关节可动性与碰撞/装配有效性分别测，图示编辑保持与量化稳定性也各有端点。


## 图文条件、资产重叠与原生PBR压缩的指标

### TIGON

训练集TRELLIS-500K；Toys4K约4K对象/105类别，UniLat1K为500 Sketchfab＋500 Toys4K对象，后者与Toys4K有重叠，合并分析应按唯一资产去重。官方作者[项目](https://jumpat.github.io/tigon-page)与[代码](https://github.com/Jumpat/tigon)为资源入口；数据、权重和上游资产分别遵守许可，完整训练/验证/测试资产族划分与跨源去重ID未在主文列出。首次arXiv为2026-03-22，正式CVPR2026论文集为2026-06；所读正式PDF未标精确发行日。

TRELLIS-500K训练；图像分支采用UniLat3D权重，文本分支改CLIP编码器，1M步/batch256/lr1e-4，再50K步/lr1e-5，以64 A800、BF16、ZeRO-2训练。Toys4K与UniLat1K按front/top/bottom参考视角设置评估；主文未列每视图输出分母与聚合权重，单图与多图接口需分别记录。Table2按mesh/3DGS和条件组合分层；Table3固定图文输入比较bridge、joint fine-tuning和融合规则。完整训练耗时、NFE与双路推断延迟未列明。

CLIP与FDDINOv2基于生成/GT渲染；ULIP与Uni3D为图像—点云对齐，仅用于mesh输出。Table2跨模态信息增益与Table3固定输入架构消融分别比较，保持渲染、视角、输出表示和预训练条件。UniLat1K含Toys4K子集，不能把两表当独立重复；对齐得分也需与孔洞、法线、部件和任务可用性各自检验。

### O-Voxel / SC-VAE

训练来自Objaverse-XL、ABO、HSSD中有PBR的TRELLIS-500K子集，再加TexVerse至约800K生成资产。16视图/资产是条件渲染数，非独立对象数。Toys4K及90 Sketchfab用于重建；100 AI图是生成条件而非100个有GT新对象。论文称测试未见，完整资产族/近重复划分ID和validation比例未列；合成条件图的新颖性需与训练对象语义重合分开核。官方[作者源码](https://github.com/microsoft/TRELLIS.2)为入口，MIT根源码条款、权重、数据和上游资产许可分列。首次2025-12-16；正式CVPR2026论文集为2026-06，所读PDF精确发行日未知。

VAE从TRELLIS-500K筛PBR资产，16 H100/batch128；生成集扩至约800K，按资产渲染16图，DiT各约1.3B参数、32 H100/batch256。512³→1024³渐进，latent32³→64³。重建在Toys4K和90个复杂PBR Sketchfab留出资产评估；生成用100 AI条件图，约40人偏好。主文所有runtime称A100：Table1仅decoder，Fig8完整1024³为20秒/增加计算为20＋3秒；固定commit README的1024³约17秒标H100，硬件和端点分列。

全表面MD为双向point-to-mesh距离并含内部结构，外表面CD来自可见表面点；Table1两者显示值均×10^6，F1列字面标1e-8与1e-6，保留阈值约定并校准距离实现。法线PSNR/LPIPS、CLIP/ULIP2/Uni3D、偏好与PBR属性渲染各有端点。16倍是空间下采样；9.6K token及306K维latent不能与别法9.6K/77K当同容量。decoder秒数、完整采样、输入预处理及递归次数分别计时。


## 推测生成与连续连接的总体、预算和指标

### FlashMesh

ShapeNetV2、Toys4K与商业授权私有mesh混合约100K，测试各500个ShapeNet/gObjaverse mesh。训练资产数、测试对象数和5000表面采样点分开计；完整族级split、validation和跨源近重复ID未给，ShapeNet留出不等于私有混合的全局去重。入口为正式[论文](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)及PDF，数据依各来源条款访问。首次arXiv2025-11-19，正式CVPR2026论文集2026-06；所读正式PDF精确发行日未知。

约100K ShapeNetV2/Toys4K及获许可私有资产，过滤面数>10000；测试为训练外ShapeNet500和gObjaverse500。16 H20训练，0.5B/1B/Mesh-RFT/2B变体为3/5/5/10天，lr8e-5。H20测TPS，默认面/点草稿18/15；Mesh-RFT基线只复现hourglass骨干，不含M-DPO。主表、消融表与大小模型保持各自参数和分母，完整每对象响应时延、分辨率及采样策略另计。

CD/HD由生成与GT各5000个均匀表面点计算，bboxIoU刻画全局框；TPS为生成token总数/总秒数，速度倍率以同骨干TPS为分母。token预算、实际顶点/面数、模型大小和硬件应与几何误差共同保存。接受token均值、草稿长度和验证开销有不同分母；吞吐、完整对象延迟、拓扑有效性与精确采样分布保持分别评估。

### MeshFlow / MeshVAE

训练为约600K专业艺术家私有mesh，正文没有可公开下载的完整训练集与族级split ID；Toys4K为标准测试源，输入GT表面点为形状条件，不能把条件信息隐去比较无条件生成。训练/validation/测试去重与许可证须随数据使用单列。官方[作者源码](https://github.com/facebookresearch/meshflow)采用FAIR Noncommercial Research License v1，2026-05-26更新；研究用途、上游组件与受控权重访问条件分别保留。首次稿件日未知，正式CVPR2026论文集2026-06；所读正式PDF精确发行日未知。

约600K私有专业资产；VAE233M、encoder/decoder各8层/1024维；DiT427M、18层/1024维。Toys4K点云条件测试，GT采5000点，正文称各比较模型未在该测试集训练。Table2的CD/HD×100，计时沿FastMesh多对象batch平均口径；其AR数字多从FastMesh表引用。主文硬件、完整训练GPU时和具体batch分母未列。正式正文默认修补k<5边界环；固定commit的run调用decode_latent默认fill_holes=False，20为关闭状态下潜在max_cycle_size，按实际profile分组。

生成CD/HD×100及平均输出顶点数，AE重建CD与编码压缩率、边F1分别计量。预测法线使NC异常偏高，作者未报告NC；表面距离不覆盖翻面、孔洞和连通错误。Table3各值×100，边F1 88.82与92.65分别对应4倍/2倍压缩。正文Eq2写d≤τ，但Eq4正边loss与固定源码extract_mesh为d>τ，精确连接复现先固定分数方向，保留原始两种写法。


## DMC原生生成与观察对象补全的协议

### TopoMesh / Topo-VAE

Sketchfab320K训练mesh；重网格1000对象与Dora复杂形状1400、按锐边选的TopoBench1000是不同协议组。TopoBench来源Objaverse、Thingi10K、Toys4K，跨组可能共享资产，合并统计需ID去重。训练/validation/测试资产族分割、近重复ID与完整逐资产许可未在主文列出。官方[作者项目](https://logan0601.github.io/projects/topomesh/index.html)与论文为入口；源资产依来源条款访问。首次arXiv2026-03-25，metadata v2为2026-03-26；实际所读为CVPR2026正式11页正文，论文集2026-06，精确发行日未知。

320K Sketchfab训练，64 A800、lr0.0001；VAE batch64在32³/64³/128³各160K/160K/380K步，共700K；DiT batch512各200K/300K/300K步，共800K。重网格测试Objaverse/Thingi10K各500；AE用Dora L3-L4约1400及TopoBench1000。Table2除TRELLIS256³外均1024³。Table3 mesh-loss/render-loss前两行是单形状过拟合，后三行是Dora分辨率对照；生成另在Toys4K评估。

CD显示值×10^5、F1、绝对法线一致性ANC与F1-Sharp分列；F1-Sharp在二面角锐于30度的边角附近取点，锐边选样会改变评估总体。AE表同时保存latent数及每token维数；生成表用FID/KID而非重建CD。Table4 KID显示×10^3。重网格表均18.5秒与28.7MB、Fig6单例14.6秒、局部attention74GB→3.8MB分别计端点，局部map内存不作整模型峰值。

### RnG / KV-3D

训练用Objaverse LVIS/LGM筛选113.5K对象，测试Google Scanned Objects1030；对象、输入视图、目标查询和像素/点样本区分单位。GSO跨来源测试与渲染条件有明确界限，训练资产族近重复和完整validation split未列。官方[项目](https://npucvr.github.io/RnG/)及[作者源码](https://github.com/XiangMochu/RnG)提供入口，MIT根条款与VGGT/数据/权重条件分开。首次arXiv2026-03-01；所读CVPR2026正式11页正文、论文集2026-06，PDF精确发行日未知。

113.5K Objaverse训练对象，4个无位姿源视图/1目标构训练样本；GSO1030对象用4输入/10目标测试。分辨率256²、patch8，8 A800/40K步/batch96。15K消融仅44.5K对象，不能将主模型增益全归步数。相机光轴朝归一化中心、首帧定义坐标，GT尺度对齐后测点云。单目标85ms与构建源KV、全部10目标查询及点云融合分别计时；固定commit的1029目标token与当前分辨率对应。

RA@5/RT@5/AUC@30与source/target depth Rel/a1分组；新视图PSNR/SSIM/LPIPS和多视融合CD评估同一观察对象的恢复。GT相机和估计相机、已知/未知尺度、源与目标视角分别比。全attention与masked的图像分数比较不替代KV状态不变性；单目标内存/FLOPs/延迟不等完整mesh生成预算，CD也需配合遮挡区、对齐及融合协议。


## SLAT经典表示的条件、总体和多输出指标

### TRELLIS / SLAT

500K资产来自Objaverse-XL、ABO、3D-FUTURE、HSSD，Toys4K被列为训练外测试源。资产、每资产150视图和人评68文本/67图像是不同单位；主文未列完整资产族split、validation比例和近重复ID。AI条件新颖性不自动证明与训练资产语义隔离。官方[项目](https://trellis3d.github.io/)与[源码](https://github.com/microsoft/TRELLIS)提供入口，MIT根源码、数据与模型/上游组件条件分别记录。首次稿件2024-12-02沿既有arXiv记录，所读CVPR2025正式12页正文的论文集月为2025-06，精确发行日未知。

约500K Objaverse-XL/ABO/3D-FUTURE/HSSD资产，GPT-4o caption，每资产150渲染视图；CFG drop0.1。Basic/Large/XL总参数342M/1.1B/2B，XL用64 A100 40GB、400K步/batch256，lr1e-4。论文推断设置CFG3、50步；固定源码有结构与SLAT独立sampler参数，记录各阶段配置及调用数。Toys4K量化，外观默认Gaussian、几何默认mesh；人评用68文本/67图像AI条件、超过100参与者。

AE外观PSNR/LPIPS与mesh CD/F-score/normal渲染分组；生成FD/KD按Inception-v3、DINOv2、PointNet++特征分别计算，Table2 KD显示×100。CLIP与人类偏好各有条件总体。Gaussian/RF外观和mesh几何不能混作同一decoder指标；64³×8与32³×64改变空间组织和通道数，稀疏active token数也需保存，完整采样与decoder计时另列。


## 部件坐标与连接场的总体、预算和指标

### StructParts

训练单位为PartVerse-XL约36K对象及240K部件，条件图像每对象24视图；测试为PartObjaverse-Tiny的200对象和额外ABO固定200对象。GT部件标签用于GT-layout测量，预测条件来自Hunyuan3D/P3-SAM；UID隔离针对PartObjaverse-Tiny测试对象。测试组与view、part计数分别保留。作者项目页提供数据和处理说明入口，数据许可及访问要求按各原始数据源核定。

PartVerse-XL约36K对象/240K部件，经cuBVH水密重建，每对象24条件视图；8张H200训练4天、40K步，分配预算768 H200-hours。PartObjaverse-Tiny的200对象UID从训练排除。GT-layout协议按GT部件bbox分别归一化[-1,1]，预测scaffold协议按整形状归一化[-1,1]；两种协议分别报表。同预算X-Part使用相同Hunyuan初始化、数据、每part 512 token和768 H200-hours；另列作者发布X-Part的约2M训练对象/128 GPU设置。

按GT-layout部件归一化坐标报part CD及F@0.05/0.10；分别报GT-layout组装形状和预测scaffold整形状CD/F-score。几何扰动以bbox对角线的5%法向噪声控制，标签扰动以边界体素20%改变测量。GPU分配用H200-hours，整体系统成本另含粗mesh生成、分割和编辑重采样。part级、对象级指标与计算预算分列，保持各表CD的原始显示尺度。

### Mesh BDF

TexVerse约180K训练资产，输入含表面几何、连接和材质；训练BDF标签仅在相交网格边定义。Toys4K评估的200对象和100对象是两个复杂度组，其交集大小未报告；额外QEM评估100个输出，分别保留对象、输出face与30K采样点单位。作者项目及仓库提供方法和codec入口，数据访问及许可按TexVerse/Toys4K原始发布条件执行；主几何表使用生成dense参考，原始艺术资产对应的泄漏/形状准确率需独立测量。

筛选TexVerse约180K训练资产；8张H200、batch 8，BDF VAE训练16小时、flow训练24小时，学习率1e-4、weight decay 0.01，CFG条件丢弃0.1。上游先验预训练另计。Toys4K分200对象0–10K face和100对象0–40K face两组；每mesh采30K表面点。先从输入图像生成TRELLIS.2 dense mesh，AR基线接收该mesh表面点，BDF还接收其shape latent；几何参照为同一生成dense mesh。另取100输出、约8K–12K face，与QEM配平输出face数。

主表CD显示列标×10^-3，保留原数值；HD及绝对normal consistency评估生成dense参考的表面保持。顶点重建F1按0.5/1/2/3 voxel长度阈值，和30K表面采样指标分开。同face预算QEM表控制输出复杂度。BDF标签归一化为(3x-1)/2，仅对有效相交边算BCE并加重顶点邻域；该监督信号与最终闭合性、流形性、面朝向及原始物体准确率分别测量。


## 组件路由与逆向程序恢复的比较条件

### MoCA

训练近2M是带part标注的mesh资产数，公开/专业来源比例与测试重叠控制未完整披露。对象测试PartObjaverse-Tiny为200对象、ABO为100对象；场景采用MIDI处理的3D-FRONT，训练另加每scene 4张isometric渲染和随机纹理墙/地板，最多32实例。消融另用Trellis-500K、最多16part、每part 512token。mesh、part、scene与view为不同单位。作者项目提供方法和资源入口；数据许可与专业素材访问条件分别按原始来源核定。

近2M公开/专业混合水密part标注mesh，最多32组件；32 H20训练512 token/40K步，再1024 token/10K步，总batch 1024。场景在8 H20额外10K步微调，图像与实例mask组成7通道条件、图像编码器LoRA随DiT更新。CFG丢条件概率0.1、AdamW/BFloat16。PartObjaverse-Tiny 200对象、ABO随机100对象；PartCrafter用front view，其余对象基线随机view。场景按MIDI处理3D-FRONT测试集；超过16实例主要定性。单H20、每part 1024 token计一次forward。

对象CD与F@0.10/0.05在所有part融合表面点上计算，没有生成part到GT part的对应；Self-IoU衡量部件交叠，越低越好。场景分别报scene和object CD/F@0.1及Self-IoU。运行时单位ms，对4/8/16/32part的local/routing/global和整模型单forward分列；这些分项与完整采样、VAE解码、峰值显存分别测量。

### CADFit / Residual Program Fitting

DeepCAD官方test中按STEP face挑选复杂300形状；Fusion360 Gallery 300形状尽量均匀覆盖face复杂度；ABC各Easy/Medium/Hard 300对象，图像输入另各150对象。对象、STEP解析face与输出三角face分别计量。上游图生mesh与原始CAD目标是不同几何参照。先验从优化程序使用的草图生成正负标签，精确训练/测试重叠控制需按原始数据说明核对。项目链接提供实现入口；数据访问许可按DeepCAD/Fusion360/ABC各原始发布执行。

mesh-to-CAD使用DeepCAD复杂test 300、Fusion360 Gallery 300、ABC每档300对象，STEP face窗口1–15/16–150/151–1500。image-to-CAD每ABC档150对象、每对象1张isometric图，先Hunyuan3D再水密处理/Taubin平滑/简化。CD/IoU前作刚体及全局尺度对齐，GT归一化[-1,1]³。无先验消融随机100 loops；方法段按兼容概率独立抽样，表4讨论用ranked subset，两种选择语义需分别指定。内核调用、候选预算和上游图生费用分别计量。

对齐后对称CD、体积IoU及无效程序比例IR分别衡量表面误差、实体匹配和执行有效性；程序长度与运行秒数另列。对齐移除了绝对pose/scale误差，IoU匹配不能识别唯一设计历史。表3在复杂DeepCAD的300对象上比较IoU与有效程序长度，mesh输入和image输入使用不同测试样本数；候选选择、搜索与上下游成本保持显式。


## 结构条件与原生block的数据和指标

### HilbertGen-3D

ShapeNet全库概述为51127形状/55类；本文主比较训练Chair/Airplane/Car，Lamp/Vessel在同PDF附录，类别范围与全库规模分开。推理bank仅从训练split建立；VAE学习训练形状条件分布，评估参考split单列。代码配置每形状采2048点，validation脚本从每文件10000:12048区间取点，并作8对8组及3次置换平均；该接口与主表/敏感性设置分别标识。作者仓库提供方法实现入口，ShapeNet访问及许可沿原数据发布条件。

ShapeNet的Chair/Airplane/Car为主实验，点云2048点配置，32³体素、patch4、1000 DDPM步；batch512训练10000 epochs，HMC尺度3/4/5、窗口64、瓶颈深4。条件VAE latent64、batch256另训2000 epochs，beta0.05。主表bank/VAE分列；Airplane消融batch128/2000 epochs，敏感性用4 seeds 0/11/12/13、validation N664。源码另有reference/test条件默认入口；复现bank/VAE表时显式选择对应条件来源，并固定评估split和分组协议。

CD/EMD定义生成与参考点云之间的距离，再计算1-NNA及COV百分比。1-NNA按距50%的绝对差判断分布可区分性，低于50时仍按距离解释；COV为参考形状被生成集覆盖的比例，单独量测几何质量。主表bank/VAE、较小消融及validation分组统计分开。Hilbert重排保留已体素化质量，广义维数对排序不变；孔洞、连通性及Betti/persistent-homology需要独立拓扑测量。

### Dream-Cubed

Minecraft1.12.2的32³ chunk为资产单位，core词表117 block，另6个人作地图加入358762 chunks、扩为177 block。p3 overview报告core1667781 chunks；Table1的15行合计1846052，其中Village178271，除去该行合1667781。Natural小节1521781加Cave146000也等于overview；这些来源口径分别列示，唯一去重core总数及集合重叠未建立。人作地图经作者允许采集，数据与游戏素材/代码许可分开；官方仓库链接原始数据入口。

每biome生成100样本，15类合1500渲染图；以validation参考计算FID，并减去100 held-out chunks的真实参考FID。MD4/DDPM在patch2同骨干比较，MD4另有patch4。附录训练batch512/4 H100，patch2为20 epochs、patch4为160以配平patch-token数量；CFG丢条件0.2、采样scale4.0。训练文字报告约192 GPU-hours覆盖全部模型，逐模型分配未列。19名校内Minecraft熟悉者做2AFC、可转动视图；同一人的重复trial保留聚类关系，512模型对模型trial用于FID一致性。

调整后per-biome FID为生成FID减真实参考FID，测渲染外观分布；block频率/词表覆盖、内部空心、地下结构、通行及操作任务另测。2AFC报告胜率、trial数与参与者数，不将trial等同独立参与者。FID与人评的关联以同一生成样本和biome差值分层；CFG典型模式偏好与真实性分别解释。训练预算、chunk采样和世界扩展H100耗时分别列示。 逐biome的真实参考FID在同一比较中固定后，减去它保持该biome的模型排序；跨biome平均还需固定类别集合和权重。固定源码的calc_fid先取两目录FID，再对成功返回的biome求算术均值，缺少参考目录时跳过该类；所读路径未执行真实参考FID相减。结果同时记录raw/adjusted口径、实际类别覆盖和缓存参考统计，避免将运行输出直接对照Figure2。词表覆盖和JS统计排除air，地下结构、通行与用户条件正确率各用独立端点。


## 静态几何、法线监督与关节评估

### Particulate / PAT

PartNet-Mobility沿用既有训练/测试split，GRScenes使用全部关节训练资产；合计3800训练对象/50类不等于各源全库规模。Lightwheel为独立243对象/14类关节估计基准，正文称CC-BY-NC但未指定许可版本。完整mesh点采样可访问外部图像不可见的内部表面。Hunyuan生成mesh例图用于展示上游生成加关节推断；完整图文到可交互资产量化总体另列。官方项目提供数据入口，数据与软件使用条件分别核定。

训练PartNet-Mobility/GRScenes的3800对象、50类，排除超过16关节part的对象。2048训练点一半均匀、一半来自二面角超过30度的锐边，推理102400点；150M参数、8块、8 H100/100K步/global batch128。测试PM七类及Lightwheel243对象/14类。正文指标采1000000表面点，DATA.md缓存配方100000点另列。比较连通细化/原始输出；PartField提供GT部件数、P3SAM提供GT点提示、SINGAPO best-of-10、AnyMesh获GT运动范围分别保留。

以部件质心距离作Hungarian集合匹配，分别在预测和GT两集合取平均；未匹配项gIoU=-1、mIoU=0、PC罚输入bbox对角线一半。静态分部与最大展开后的关节几何分开；OC为whole-object双向CD，PC为部件级CD。最大展开端点是运动代理，全路径碰撞、可达和操作成功独立测量。连通细化、点采样密度、树导出重连及特权输入随结果标识。

### Hi3DGen / Normal Bridging

DetailVerse总700K合成mesh，法线训练使用其中500K资产形成20M图像对；170K Objaverse用于几何训练。约14M DiffusionDB raw prompts经LLaMA整理、FLUX.1-Dev生成、OrientAnything过滤、TRELLIS提升和人工/自动清洗。LUCES-MV是现实法线评估数据；完整训练/测试重叠控制未在所读正文中详细列出。资产、RGB-normal对、prompt与渲染视角分别计量，数据、基础模型和代码许可沿各原发布条件核定。

法线训练结合真实域数据及从500K DetailVerse资产渲染的20M RGB-normal对；几何训练用170K清洗Objaverse及700K DetailVerse资产。LUCES-MV评法线，生成几何从22视角渲染法线。3D人评源为300×6生成：50普通用户评100×6抽样，10专业人员评20×6抽样，图像、方法、参与者为不同单位。Dora仅比较项目页示例，其余公开/商业方法的可用输入、采样和训练预算分别记录；正文未给统一GPU预算。

NE为平均法线角误差、单位度；SNE在锐边区域强调细节。生成几何的法线评价采用22视角，图像到法线指标与完整3D几何/用户偏好分别报告。用户偏好关注输入图像的整体形状和局部细节一致性。DetailVerse sharp-edge统计保持原检测器和mean/median口径；视觉锐利度、可见面一致性、隐藏面正确率及材质质量是不同端点。


## RGB扩散与层次SDF重建的数据和指标

### DiffusionGS

训练物体来源为Objaverse 730000与MVImgNet 220000，保留各自3D资产/多视角样本定义；Objaverse每物体渲染32随机视图、50°视场。场景来源RealEstate10K约80000视频片段、DL3DV-10K 10510视频/96复杂场景类，视频数与mesh数分开。RealEstate10K采用标准训练/测试划分；物体测试ABO与GSO。数据清理、跨源重叠和隐藏面的真实几何需按资产ID另核。论文/作者项目提供资源入口，各原数据的许可和访问条件独立。

物体解码深度0.1–4.2并裁剪中心至[-1,1]³，场景深度0–500；混合训练后只用相应分支微调。先32 A100混训40000步、每GPU batch16，再64 A100物体80000步/batch8或场景54000步/batch16；256²升至512²另训20000步。RGB L2/VGG19同时监督去噪及新视角，物体另有分布warm-up。评估每例1输入/10测试视图。256² A100的5.8秒对应图像到Gaussian，外部文本到图像/视频前端另计。

PSNR/SSIM/LPIPS评价已选测试视图，FID评价渲染分布；共享3D渲染的一致性与隐藏几何准确度分别测。27名参与者对14物体按1–7评分，参与者、物体和评分单位分开。Table2为连续加入模块的累积消融，前一步到后一步的增量依赖已有模块。RPPC对单位方向d可由Plücker矩m经p=d×m换算，反向m=p×d；比较时固定射线、归一化和相机范围，检验参数化的学习效果。

### MS3D / Multi-scale Latents

训练为筛选后的Objaverse子集，正文未列该子集资产总数；每物体36视图，两个俯仰层各24与12，预处理为watertight mesh计算SDF。测试GSO全1030物体；OmniObject3D文字称每类随机5个、合计1038形状，保留两项来源陈述，具体类别采样清单需核。评估每形状均匀采20000表面点并与GT对齐。文本示范使用DreamFusion/MVDream来源的480 prompts。训练/测试资产ID、跨源重复及前端预训练重叠需单独记录，原始数据许可与访问沿各发布方；公开作者源码入口留空。

几何与纹理分训于8 A800、每GPU batch1；几何100000步/5天，纹理40000步/2天。SDF监督结合512³格心与近表面点，Dual Marching Cubes提mesh并用nvdiffrast渲染。主单图比较中MS3D、InstantMesh、MeshFormer、TRELLIS*采用Zero123++生成视图/法线，CRM/LGM沿原前端。另以GT有位姿视图做模块消融；固定24小时训练的监督比较单列。低于5秒为重建阶段，纹理模块低于1秒，外部生成前端另计。

颜色/法线PSNR与LPIPS测视图重建，F-score与Chamfer distance测对齐mesh表面，20000点为每形状单位；正文所读范围未明确F-score距离阈值。分开统计真实多视图输入、生成多视图前端和文本条件，按前端与资产split配对比较。多尺度/单尺度、DINO/SAMv2及稀疏卷积消融共同固定输入和训练预算。GT视图的模块消融数值与主单图流程独立，局部纹理耗时和全流程延迟分别报告。


## 粒子蒸馏与局部lookahead的数据和指标

### ProlificDreamer / VSD

三维评估采用来自DreamFusion/Magic3D/Fantasia3D的100文本提示，25为其中随机子集；每提示物体、视图和图像参考分别计量。2DFID从MSCOCO2014 validation随机取1000提示，每提示随机取1生成图，对全validation图像分布。人评为15提示/109志愿者、文字报告1635成对判断；基线展示使用原论文图，参加者重复判断按人和提示聚类。本文无需新3D训练集；2D底座预训练、COCO数据及底座模型的访问许可分别沿发布方，作者代码根Apache2.0。

一般1粒子、资源限制最多4；2D隔离实验用恒等render并另测8粒子。时间从U(0.02,0.98)转U(0.02,0.5)，VSD CFG7.5、SDS100。100提示各渲染10视图共1000图，方位均匀、俯角30°；参考为50步DPM-Solver++各提示500图、共50000。25提示多粒子比较每例随机选1粒子。源码README三阶段示例为25000/15000/30000步、约27GB/<20GB/512²纹理，4粒子例100000步；这些入口预算与论文结果分列，端到端预算将调度、底座推理和全部阶段一并计时。

3D-FID实为3D结果的2D渲染与teacher2D图像之间的FID，另列真实表面、跨视隐藏几何、Janus和可编辑性。固定512²与退火设置的SDS/VSD比较有助于隔离score更新；2D恒等render实验检验采样算法。单粒子随机种子、多粒子共同优化、每例随机选1的FID分别解释；完整多样性需测所有粒子覆盖和质量。CFG比较写出有效条件/无条件系数；源码训练guidance与2D采样helper的同名scale采用相差1的系数约定。 100提示、每提示10视图对应1000渲染，参照每提示500图合50000；这些单位分别记录。25提示多粒子比较按每提示随机1粒子的规则评量选取后的边际分布，全部粒子的覆盖度和物体间多样性单列。

### L²-VSD / Linearized Lookahead

定量评估从DreamFusion gallery随机抽20文本提示，另有2DGaussian分布示例用于隔离优化顺序/过拟合。提示数、视图数与teacher参考图像数需分别报告；所读主文未完整列出后两项，不能按提示数补成图像样本量。无需新增3D训练集，依赖已有2D扩散底座。底座预训练重复、提示选择、相机分布与参考采样设置在复核时单列，数据/模型许可按原发布方。

threestudio中比较SDS/VSD/ESD/L-VSD/HiFA，渲染分辨率64和256。LoRA更新步数γ=1/2/5/10及顺序诊断以汉堡提示为主；L-VSD另测学习率缩至0.1。正文一阶/高阶范数比较设η0.01；η消融0.001/0.01/0.1/1及最后层近似保持其定性设置。每迭代较VSD多1次LoRA forward，完整生成仍为小时级；正文未列完整GPU与全管线训练/生成预算，未将单步增量当总时延。

CLIP计算图文嵌入余弦相似度后取角度，表中↓代表较小角度更好，单位未在所读正文明确；FID比较随机渲染图像与文本条件teacher图像分布。隐藏面几何、跨视身份和Janus分别量测，2Dteacher-FID与几何真值指标各自解释。LoRA去噪loss、预测范数、一阶/高阶校正范数用于优化诊断，不能单独替代3D输出质量。20提示的小样本比较保留提示清单、视图与重复随机种子，最后层近似比较同时列总预算和floaters。


## 统一latent与世界扩展的数据和指标

### UniLat3D / Geometry-Appearance UniLat

训练来自Objaverse(XL)、ABO、3D-FUTURE、HSSD，约450000为筛选资产量。测试Toys4K全3218物体；复杂集为500 Sketchfab加500 Toys4K，总1000，和Toys4K主测试集合存在来源重叠，分组比较。另有GSO几何评估；所读正文未列GSO测试物体总数与训练跨源去重清单。图像条件取既有方法或由VLM生成，与真实照片分列。数据、底座模型与网站访问条件独立于作者代码根Apache2.0；源码以参考推理为资源入口。

VAE与flow在64 GPUs上于两周内训练，具体GPU型号及两者分配未列。训练约450000公开3D资产，重建以颜色L1/LPIPS/SSIM、KL与占据/几何损失监督。生成用4视图DINOv2特征FD，Blender渲染FOV40°、分辨率512并归一化物体；Gaussian/mesh分开列A100时间与模型参数。19人评23图像提示、4模型选最佳，按人/提示处理重复投票。固定commit为参考推理入口，条件encoder、稀疏库、解码/修补与采样成本共同计量。

CLIP测渲染/条件图像相似度，FD用DINOv2特征；表中ULIP/Uni3D乘100。GSO的CD表值按10⁻³尺度，F-score阈值0.01；VAE PSNR/SSIM/LPIPS与生成分布指标分别比较。单flow统计生成阶段数，端到端仍包含稀疏化、两类decoder及mesh后处理。参数规模消融与联合/分离dense VAE消融固定任务解释，Gaussian外观质量、mesh几何和物理材质各设测量端点。

### Wayfarer / Consistency-driven Expansion

评估单位分别为24两全景场景、12户外场景、5长路线输入、8消融世界及4自由空间剪枝场景。人评27参与者覆盖7场景，每对手8问题：4路线视频与4截图；sharpness/fidelity各216回答、stability/completeness各108，合648维度判断。参与者、场景、问题和维度判断分别计量，重复评分按人/问题聚类。系统使用现成图像生成器、VLM、PaGeR/WorldMirror与ArtiFixer，无新增训练集；外部模型/API、生成素材与输入图像的访问许可分别保留。

每步候选距离为当前非天空中位深度的1.5/1/0.5倍，最多2轮修复；新Gaussian若侵入旧径向深度0.9倍以内则删除，旧远场PSNR下降阈值1dB。24合成输入各扩一步、12户外子集，同一路线/相机评；每段13位置×4朝向、8侧向held-out相机与输入相机。5长路线输入按各方法适用路径，在初始非天空中位深度归一距离上匹配；近段0–3、远段3–10。报告生成/检查/优化/修复的全部调用，统一硬件与端到端成本表未在所读范围给出。

Start PSNR/LPIPS测输入视图保持；CLIP-IQA+/Q-Align测无参考渲染外观。Coverage为不透明度至少0.5的像素占比，不能直接当新区域几何真值。远场PSNR测已观察位置保留，VLM一致性与人评按问题/模型版本记录。长路线表按配对距离范围取样，Wayfarer在不同对手配对中的样本和数值可不同。用户overall按648维度判断汇总，27参与者仍为聚类单位；静态可探索世界、光照、物理与交互各设评价端点。


## 顶点修正与碎片装配的数据和指标

### TopoRefine / Vertex Correction

重建训练接近900000筛选mesh，来自内部集合、Objaverse和TexVerse；其中私有比例与完整许可未列。适配另含近400000 TaoFlowForge生成—参考配对，以及参考顶点合成破坏。测试TaoFlowForge/MeshFlow各300生成mesh，共用参考资产集，测试资产排除训练；两生成器结果按配对参考比较，不把600结果当600独立参考资产。额外LATO.2测试用于大结构缺失/失真的失效分析。数据访问、生成器版本、参考frame与配对许可分别记录，作者项目为资源入口。

细/粗网格512³/64³，单元上限128顶点，encoder为1024个960维latent。计数decoder为4块/1024通道/16头，坐标为9块/960通道/15头。合成适配每GPU64例、300步warmup，BF16；干净输入概率0.15，局部增删20%–50%。坐标训练及适配均用GT-count query，推理用预测数量；超容量配对整例删除。先合成破坏，再与TaoFlowForge误差等比例混合；MeshFlow不参与适配。完整GPU数量、全阶段步数与时延未在所读设置明确。

逐资产计算并在生成器内macro平均：CD-L1/ECD/Euler表值乘100，HD/NC乘10。Euler误差为绝对Euler特征差除参考面数；与表面几何、边连接和非流形分开。T-F1按0.005D/0.01D阈值匹配端点与参考边，D为参考bbox对角线；NME为超过2面关联的唯一无向边百分比。eV/eF为顶点/面数比的绝对自然对数。顶点F1、几何误差、T-F1、数量误差与NME共同评价，避免单一封闭性指标掩盖删面。

### SARe++

Breaking Bad Everyday/Artifact采用non-volume-constrained破碎设置并合成纹理；OmniObject3D将源mesh原纹理传播到碎片，RePAIR使用原生扫描纹理。几何输入、GT位姿、接触图和破裂区标签均为训练监督，合成纹理与原生RGB分别评价。主文报告四组数据，完整训练/验证/测试资产数和固定划分未列；Fantastic Breaks/FRACTURA的独立补充结果不混入主表。需按完整物体ID去重分组，再记录每物体碎片、query和候选单位，原数据许可与纹理生成工具访问条件分别遵守。

每物体5120 query按面积分给碎片，ShapeVAE几何encoder冻结，TriPoSG提供纹理token；Fig2将纹理分支标为可训练；监督训练100 epochs、4 RTX4090、AdamW学习率10⁻⁴。RRF在至少15片对象上再训20 epochs，每物体采8完整候选；奖励含pose/shape/contact/verify四项，主文未给全部定义/权重。推理50步Euler、最多50碎片，每片至少20 query；硬例扩预算比较用大于15片。训练奖励使用GT质量监督，推理不调用GT奖励；计量采样、刚体配准与可选第二次结构精化。

PA为碎片放置CD低于0.01的比例，表值为百分比；整物体CD乘10³显示，旋转RMSE为度、平移RMSE乘100显示。PA计碎片，物体CD计装配，不能按query数当独立样本。区分SARe-Gen基线、同纹理分支置零控制、随机纹理、对齐纹理及完整RRF；分别检验输入证据与后训练目标。50步采样和query预算时延按相同硬件/碎片难度比较，接触质量、缺件鲁棒性及真实粘合强度各需独立测量。


## 接触装配与外观控制的数据和指标

### DuetCrafter / Hybrid Agentic Modeling

评测为16个代表案例，涵盖角色、动物、家具、建筑等，多部件复杂度不同；案例是资产单位，4视图为同资产观测，不能作为独立样本倍增。约650000生成器训练资产的来源组成、许可和与16例的重叠清单未在所读设置完整列出；固定训练/验证/测试ID及基准访问条款需配套记录。按完整资产ID控制泄漏，部件数量和布局提示分别记录；项目页提供方法入口，资产、基础模型与外部图像服务的访问和使用条件分别核查。

多视图生成训练约650000资产、32GPU、27000步、每GPU batch4；SMD蒸馏32GPU、6000步、batch8，学生以4Euler步且每步仅条件前向生成单部件。全局与部件图像均用GPT Image 2接口。代理比较共用GPT6-Astra(high)，另列GPT6.1-Sol(high)及同Sol消融。16例统一居中/最长边归一化并渲染4正交clay视图；时延几何/纹理用单H100，需同时记图像API、推理、装配与重试成本。

CLIP-T/I对4视图平均并采用100×2.5显示尺度；CLIP-T文字为参考图生成的固定描述，CLIP-I用原图。SigLIP2 So400m/16、384×384按归一化图像embedding计算。VLM Geo/Aes/Sem各轴原始1–10分以clip((s−1)/9,0,1)归一化，衡量可见几何/美感/语义。PartCrafter额外部件数、OmniPart掩码、FullPart的3D框及FlexPart的2D提示均列输入条件；4步仅指原生部件学生，端到端分钟数和接触/穿插需独立量化。

### ContiStyle3D / Bilinear Latent Surface

10内容图×12纹理图配对，15调色板循环指派，共120三元组、480端点GLB；参考来自MorphAny3D、StyleSculptor与DiDE。Table7将参考一致性/几何/部件消融限定为10三元组、1个内容物体，不能把生成覆盖当量化覆盖。连续交互消融仅fireplace的两张7×7网格，bull另有定性网格。完整split/原图去重/许可和访问条款未列全，按内容ID划分再记录三元组、端点和视图单位；训练基础模型来源另记，外部比较行的评测集合/实现匹配单独核查。

冻结TRELLIS.1 image-large，种子20260626，稀疏结构/辅助SLAT/纹理采样8/8/80步；两个颜色端点各Adam30步，学习率0.015、梯度clip1.0。记录设备RTX6000 Ada48GB，解码损失体素16³。调色目标和保持锚点在分支拟合前固定，共享初始化经纹理方向投影和RMS重标定。归一化、平滑邻域、调色板空间分配和部分损失子项未完整定义；冻结模型仍有逐实例生成/优化成本，未报告完整时延。

F11的256×256标准视图用CLIP-I、5尺度RGB MS-SWD、每通道8bins HSV Bhattacharyya C-Hist和灰度参考LPIPS/SSIM；SSIM表值乘1000。主文命名InternVL2.5-8B为VLM评估器，附录称身份/提示/量表/聚合未明确，保留这一报告差异和未校准条件。几何为各mesh独立居中/单位球后100000点CD/HD，表值乘100，剔除绝对位姿/尺度偏差。网格RGB MAE在0–255前景并集计算，每方向42邻接对；25严格内部点与联合角点分别报告。 bilinear曲面的latent导数为∂F/∂β=ΔCs+αK、∂F/∂α=ΔT+βK，mixed derivative为K。将source-adjacent边界、joint corner的代数恢复与25个严格interior点的decoded目标达成分端点评价，按相同palette attainment比较几何与跨轴变化。


## 占据后验与离散增长的数据和指标

### TOPFlow

Toys4K1068、Objaverse500、DenseMesh222个测试对象按UID排除训练。前两组来自既有mesh，DenseMesh是生成式模型输出的稠密资产；表面同时提供条件点与比较参考，任务为点云条件紧凑mesh生成。附录将参考最长bbox边归一化为1.98，UID种子源42；温度开发128与报告256对象互斥，并按参考顶点复杂度均衡。需保存实际对象ID、参考mesh/法线预处理、基础生成器版本及许可；资产、条件点、生成mesh和采样查询各有计数单位，数据集入口由论文追溯原始发布者。

约1.17M筛选Objaverse/XL资产，1024³量化、深度10，8 H20约6天/350000更新、global batch128、AdamW10⁻⁴。输入16384或40960带法线表面点；每层20 Euler，CFG2，Toys/Obj无最终数量条件，DenseMesh数量条件4000。Nexus为匹配重实现，额外参数只计vertex denoiser。温度先在128开发对象搜索125组合，再将固定选择报告于不相交256对象；4复杂度组、10000次分层配对bootstrap给95%区间，分别看顶点DCD与最终mesh。

mesh CD为双向未平方点到连续三角面距离均值，乘1000；采样HD乘100，NC取法线绝对内积、忽略朝向，每个mesh表面100000面积均匀查询。V2S直接测生成顶点到参考表面；DCD对唯一顶点按最近匹配重数惩罚局部集中，指数距离系数1000。表面F-score用每个mesh表面20000点、阈值1/128，为4最细体素宽度，表值百分比且依赖连接模型。温度配对区间以对象重采样，顶点指标、mesh指标与分辨率/条件输入共同记录，跨论文DenseMesh表需重新匹配评测集合和归一化。

### Rattan

训练与测试严格分离；Toys4K1068与Objaverse500对象筛至不超过4000面，64–8136顶点。DenseMesh基准有222个约500000三角面的生成资产；BPT在27例无有效mesh，Table1全部方法仅在共同195例上比较，Rattan自身222例均成功。222库存、195比较子集和27失败例分开，不能称Table1覆盖全部222。GT顶点连接实验、预测顶点完整mesh、单图定性各自计量。保存完整ID/失败规则/上游生成器版本，图像与点云条件分列；原数据和模型许可及访问条件沿论文原始入口核查。

约1.17M Objaverse-XL筛选mesh、少于8K顶点，1024³/深度10。Octree500000/Edge200000更新，global batch128，点云模型8GPU、图像模型16GPU；点云40960/16384点加法线，图像DINOv2-L518×518。Octree用50物理时间网格、ε0.05、M128、模式温度0.1；边50步、β0.3。Toys/Obj CFG0、Dense1、图像2。附录missed-expansion准则以预测均值代入并舍去后验方差，冻结速率采样属于近似；Nexus两阶段为匹配数据/网络/预算的控制重实现。

CD为100000点对连续三角面的对称未平方距离乘1000，HD采样最大值乘100，NC使用绝对法线内积；评估在归一化[−1,1]³坐标。GT顶点上的Edge F1=100×2|E∩Egt|/(|E|+|Egt|)，与面朝向/流形及完整mesh质量不同。训练加速4.9–12.0倍按达到固定指标的更新数，需另核每步时间和VAE训练成本。H20表的NFE/秒仅覆盖顶点生成；主表控制相同输入与匹配Nexus，其他基线条件接口不同，跨论文DenseMesh按实际195子集重评。


## 工程动作与条件轨迹的数据和指标

### Workflow-CAD

Workflow-CAD-Bench共200任务＝100文本部件、50三视图、50运动装配，装配含629组件出现次数。约50案例由专家直接做，其余约150由LLM在持续专家指导下构造，每例至少一次复核，文字/图纸从完成模型导出。workflow挖掘来自CAD-1K/Fusion360/AutoMate；案例构造覆盖与真实用户泛化分别评价。外部Text2CAD从DeepCAD测试去重后按序列长度分层取200；固定ID、与挖掘库的重叠和提示生成模型版本须记录。任务、部件角色与原始CAD模型单位分开，原始数据条款与基准非商业许可分别追溯。

主比较用Qwen3.8-Flash-Next-FP8、温度0/medium、禁cache；part最多40调用，assembly每part40及装配100调用，SolidWorks2025。Atomic API是一次性完整计划，无中间观察/修复；Workflow是闭环，0.78对0.21包含交互策略差异。另有固定同loop/backend/预算的专家设计与数据挖掘workflow对照。人类为3名机械研究生各做200任务、每题2小时，输入相同但工具/时间预算需分别记录。代码PolyForm Noncommercial1.0.0、基准CC BY-NC4.0，商业软件许可另备。

Pass@1要求一次自主多轮运行交付物通过全部检查；加权几何/结构分数与core-form率分别报告，评估只读最终CAD与rubric。33装配驱动旋转输入，常用121帧/1圈，两个多周系统361帧/3圈；原生穿插只查13帧。另17装配各3指定pose，关键点通过后才给无碰撞/稳定信用。三视图用silhouette/depth/thickness投影并搜索24正向轴旋转，不含镜像。Text2CAD IoU含失败零分，CD/HD仅成功例，需同时列成功率和超过固定cube的例数。 主assembly失败分层按先part generation、再structure、再motion的首次失败归类：50任务中25通过，1/8/16分别落入三类。motor组按121或361帧计算轨迹，interference仅13帧；pose组按3个配置计算，两组分别保留gate和覆盖率。

### Spe3DUp / Faithful Trajectory Distillation

输入为参考图像，粗形输出mesh再供细化；训练数据latent/图像对、训练/验证/测试数量和完整划分在主文未列。真实参考图像对应资产重建与类别层面生成分别定义，不能以摘要的输入一致性替代泄漏审计。正文描述同测试集的粗形/全链/固定teacher粗形实验，应保存资产ID、参考mesh、相机、归一化和seed对齐后再汇总。基础模型数据与条件编码器来源沿原始论文追溯；数据规模、许可、访问条件和模型权重条款未核字段留空。

Hunyuan3D-2.1粗形接UltraShape细化，teacher50/50步且双CFG，student10/5步、无runtime CFG。主DMD训练约570 A800 GPUh，FTD约1300，延长DMD1400另作预算实验；同teacher粗形隔离refiner效应。全链时延用L20，解码子配置Field时间用A800，CPU简化16workers，硬件/阶段要分列。主文将数据和interval网格设置指向附录；精确样本数、teacher子步与版本设置需随目标实验配置提供。

CD表值乘1000，F-score阈值0.01，法线一致性、silhouette IoU与ULIP-2分别衡量几何和图像对应。固定teacher粗形的refiner表与各自产粗形的cascade表不同；silhouette示例经pose/scale对齐。解码表以原始decoder输出为参考的表面偏差，与到真实目标的CD分开，Field时间/整体时延也分开。单DiT倍速、匹配后处理下5.9全链倍速和对原始teacher7.7全链倍速各有基线，不能将阶段10.0/19.9倍直接汇总成总速。


## CAD恢复与原生生成评估的数据和指标

### CADMAGEDDON

DeepCAD/Fusion360/MCB各300、BenchCAD1000、CADENA-Bench60，另BenchCAD-2公开23。前三组按face-count三分位各取100，BenchCAD随机抽样；CADENA按6家族各10、筛5–95百分位，4参考mesh修复后主表计入，附录另报56未修复例。全部输入为CAD导出的干净单件mesh；训练语料污染、真实扫描缺损与装配泛化另查。完整样本ID、修复版本、原frame和许可随原始数据入口保存；同一part的多次attempt和保存版本不能作独立资产数。

Qwen3.8-27B FP8/vLLM、温度0.2、250K context，报告运行用4GPU tensor parallel。主表每part一次尝试，DeepCAD/BenchCAD30命令，其余60；截断回复15K→30K重试另计。BenchCAD-2公开23例取最多5次最佳，Qwen Code为2次，私榜28例/四视图输入不同。Fig3曲线按GT挑预算内最佳版本，是上界；实际driver按输入mesh残差选。单48GB可容纳模型与报告多GPU质量/成本分开，MIT代码的CAD内核/推理服务条件需配套。

参考bbox最长边归一化到1，在参考frame比较。IoU/GMS仅在有几何输出例上平均，IR另给；CD为8192表面点的对称距离、跨part中位数乘1000。BenchCAD官方64³体素IoU按交付STEP计失败0，与Table1自有IoU分开。BenchCAD-2为0.8校正128³体素IoU+0.2 Betti拓扑项，并报sF1、≥0.9例数及全部attempt成本。输入mesh残差不使用GT程序；Fig3的GT最优预算曲线与实际交付平均有不同选择器及失败分母。

### Parametric CAD Bench v3

100任务按30/30/40加权，创建编辑各有base和target，共130参考文档；100最终reference统计687 feature对象，不能把文档/对象数当任务数。Generic Part::Feature也计feature，数量不证明可编辑性。输入工程图含尺寸/截面/视图，完整规格和参考仅grader可见；create-edit不提供外部CAD起件，两份交付不证明继承历史。公开任务带来泄漏风险，需记录训练来源未知、taskID、版本和家族相关性。官方cadbench.ai/Harbor/HF分别提供协议/运行与数据入口，许可和访问条件按实际版本核查。

固定2026-09-24快照、13完整model-agent系统，每task取一个final trial；FreeCAD1.1.0、Harbor0.23.0、schema1.3、validator0.6.0/v2 scorer分别为版本标识。参考和grader与agent隔离。95%区间为100任务样本均值±1.96标准误，模型配对按taskID，非重复运行方差；不同harness版本、预算和image bridge配置仍混杂。成本按完整100任务API支出/0–100分数，时延含setup/agent/verifier，不能视为模型单次推理。

主指标为mean continuous task reward，perfect仅reward恰1，scored/positive/exception数分开。OBB误差≥10%、面数>5000或face/vertex相差>50%触发几何0；体积0.1%误差满分、1%归0。规格默认失败预算min(n,10)，n≥10时每错0.1；H(g,s)任一0则0，强几何不能补规格0。配对95%区间反映固定task样本差，≤0.05奖励差仅为描述相似，不证明统计等价；成本/分数是观察比例而非提升一分的边际成本。


## 砖块构建与遮挡视图的数据和指标

### BrickWright

512提示来自对人类砖块构建的VLM描述；LDraw17000+是库件数，生成part数/独特part-ID/连接组件均为不同单位，不能作提示样本数。图条件、场景、最多29667砖的示例、编辑、关节和受限库件扩展为定性展示。需固定512提示ID、各agent版本/种子、catalog和connector版本及人类复查规则；公开提示与基础模型训练重叠未给完整审计。数据/几何入口沿BrickNet和LDraw原始发布，代码MIT不自动覆盖库件、渲染器及商标的许可。

BrickNet-512文本、4 agent backend均用High reasoning，每例5美元预算，超预算取最新完成产物。基线有通用文件/脚本权限，BrickWright限build.py、工具和text-only explore，接口权限需一并记录。主表为潜在false-positive经LEGO专家复查后的数值，复查包括≤0.2mm位移可解碰撞和缺connector注释情况。“去validator”也去render/内置物理检查，仍可自写检查；不能只归因单模块。固定commit代码MIT，零task-specific微调，外部库/渲染资源条款另记。

主表分别计valid、collision-free、floater-free和component数，再用VQAScore/PE/SigLIP2测提示相符；几何可行与语义保真分开。valid@k为前k次validate至少一次所有固定和自测通过的比例，不等第一次生成成功率；最终valid率可包含更多修订。token统计含cached input与reasoning/output，费用为2026-10含cache折扣，时长按完整每提示运行。物理检查覆盖容差碰撞/支撑/连接，静力稳定、载荷、真实装配顺序和连续运动碰撞需独立端点。

### SightCAD

CAD-Recode523K与Text2CAD44K物体嵌入7种SceneNet房间、floor/wall/corner三遮挡；每placement渲染36张256×256图，图像数与物体数分开。policy测试4000物体，固定placement；跨方法DeepCAD/Fusion各100，T-LESS30合成/138真实多视图集合，MP6D20合成/200真实集合。真实和canon是同捕获集合的不同像素协议，不能合计为新物体。保存物体ID、训练/测试与家族重叠、相机/anchor/scene版本，原数据许可和图像访问条件沿官方来源核查；真实相机pose使用GT注释。

K为1–5，generator由cadrille/Qwen2-VL约2B初始化。SA-max用GT表面8000点raycast和可见面积阈值0.01定义可行性/覆盖；训练GT可见性gate不当现实传感能力。联合阶段G4/4GPU/global batch64、generator后训G8/每GPU12/温度0.9、KL0.02；每阶段1epoch。policy-neutral固定同generator，co-adapted每policy/K有配套generator。真实工业输入加align-net和20°格点吸附，canonicalization另含SAM/曝光/背景合成，额外模块与输入改变需计量。

IR计执行失败或空solid；median CD乘1000与mIoU仅有效例，mIoUeff给失败0。policy比较共享canonical frame和绝对尺度；跨方法各自单位立方归一化，剔除绝对尺度差，不能混作尺寸精度。K只限送generator的视图，不含selector看完36图的采集/编码成本。成对4000对象bootstrap95%区间与Wilcoxon检验表征固定测试集合；已共同适配generator的增益与固定policy-neutral的选图增益分开，raw-real/canon输入条件分别报告。


## 原生CAD交互与修复的数据和指标

### CADWorld

200任务覆盖11工作流和183知识点，来自FreeCAD能力、教程/文档和人为补覆盖，约1300人工时。Sketch63/Part77/Assembly25/CAM15/FEM3，其余17为外观、点云、宏、测量、mesh和TechDraw；100任务有precondition，122是指令图片数。190覆盖任务加10短任务构成评测suite，类别非均衡。原生任务、VM和参考资源走作者项目入口，源码归档未给LICENSE文件，代码/VM/FreeCAD/任务资源许可分核；无训练集分配或基础模型泄漏的完整审计。

200任务/7agent共享Ubuntu22.04的Docker/QEMU/KVM环境，最多100 GUI model steps、上下文10近期turn；一step可含多个动作，不能把平均动作104.6与步上限混同。主GUI排除直接文件/FreeCAD脚本权限；terminal50任务子集另评估。VM默认64GB磁盘/8GB RAM/8CPU，1920×1080截图。专家87%是单名专家参考pass；provider reasoning、坐标转换和开放模型serving配置不同。需固定VM、FreeCAD、任务/检查版本、预算及模型接口再比较。

Success/Score是全检查通过的二元量，几何近似不提供partial credit。Appendix E把Finish定义为没有normalized execution error，含成功例；Table3 caption“finished but wrong”的表述与此不一致，使用具体字段定义，避免把Finish当互斥失败率。分别报告all-run/finish-only/success-only token、动作、费用和时间，时间仅排除固定启动grace；11诊断类按首个适用检查分配，F11是评估基础设施不可用。token含provider报告的reasoning，unknown成本留空，低动作数配成功分母解释。

### IterCAD (Wu et al.)

全部实验在CADExpert正交带尺寸图到可编辑CAD代码任务，IterCAD-RS为中间状态监督而不是独立跨域测试。8960源pairs和22000派生样本非互不重复物体，4480另分RL数据也需物体家族级划分/泄漏控制。扰动涵盖body、cut、hole_pattern、edge_finish及额外modifier，保持可执行使学习聚焦几何错误和适时停止。主文未给完整test规模、派生关系清单或数据访问/许可展开，沿CADExpert原始入口核实。

StageI8960图-代码pairs、StageII22000修订/停止样本来自同SFT split；StageIII4480样本与前两阶段数据分离。Qwen3.5-9B和Qwen3-VL-8B各阶段1epoch、lr1e-5，GRPO每样本4rollout、最多4turn。终局STOP缺code时回溯最近有效code。奖励Rfinal加format/syntax/decision，权重0.10/0.05/0.20；主文没有展开Rfinal几何公式和判停充分好阈值，这些定义需按具体实现固定。复现需训练/测试ID、reward实现与推理计时边界。

IoU报告体积重叠，Mean/MedianCD报告点云几何差，Exec计可执行比例，均需保留数据子集和失败处理/归一化口径。STOP累计比例按turn分析计算预算，终局effective code回溯与最后一条code文本不同。99.33%是有限测试执行率，不能推出尺寸公差、建模意图或真实工程可用的等价成功率。主文给单轮/多轮平均时间但未给硬件、计时范围或同步细节，速度数字只作该报告内上下文；完整reward/决策阈值和CD尺度需实现校准。


## 执行后批评与可动装配的数据和指标

### RA-CAD

CADFusion和Text2CAD转成统一参数序列，删除GT无法实例化样本后约20000/60000例，train/val/test保留90/5/5。Text2CAD仅用intermediate描述，不能混入更详细level当同输入比较。基本line/arc/circle和extrusion的F1计量不同，代码序列、CAD物体和文字标注版本分别保存。需公开cleaning后ID、家族重复与划分映射以核泛化/泄漏；原始数据入口和访问/许可沿两数据集官方发布，本文未给完整派生集许可条款，当前无已核作者Code。

Meta-Llama3-8B以LoRA冷启9epoch、r/alpha32、lr1e-4；FAO lr1e-6、每输入8轨迹/batch16、最多5turn。终局奖励0.1基本sketch-token平均F1+0.9exp(-gamma CD)，gamma1；不可执行时CD项0，KL beta1e-3、clip下/上0.2/0.3。主文报告2张RTX4090并括注48GB，未据此推断每卡显存。Repeat-5取首个可执行样本，Turns-5可用反馈继续改写；匹配执行预算与几何选择规则，8-shot通用模型和专域训练分条件比较。

主表所有指标乘100，保留该倍率再解释平均/中位CD、IR和token F1，不能和其他CAD论文未归一指标直接排大小。Avg F1只平均line/arc/circle，Ext F1另列；CD度量实例几何，IR度量执行无效比例。终局reward的exp(-CD)使用奖励定义中的距离尺度，未直接把展示表值代入指数。批评接受/迭代次数与最后模型质量分别计量，奖励改善不能验证每条批评事实正确；文字+执行诊断条件也与图像输入方法分开。

### ArtiCAD

ArtiCAD-Bench120的开放设计无唯一GT几何，Fusion30有装配/逐部件参考图；CADPrompt200测单部件文本生成，ACD354测单图可动容器，三者任务和计数单位分开。动态Good/Issue库会把先前任务信息带入后续任务，需固定任务顺序、初始库和检索快照并检查测试泄漏。数据来源、Fusion/原数据许可、VLM访问和FreeCAD版本分别核，论文project提供资源入口，当前未核作者源码。多视图/关键帧是judge观察数，不作独立物体样本量。

默认Gemini3Flash，120任务由90开放设计和30 Fusion装配组成，后者2–6部件；开放90含50可动/40静态，输入text/image/both比例30/30/40。单VLM基线也允许最多5修复重试。3个judge按1–5给几何/细节/运动分，静态Motion默认5但不纳入其average。Success仅指全部部件存在且有效编译。CADPrompt200用同Gemini3Pro、Refine-2，1000点ICP后unitcube；ACD354按bbox对角线归一后ICP，协议与native尺寸保持分开。

Geometry/Detail/Motion是judge Likert分，compile Success与几何/运动正确性分开。3-rater mean ICC(2,3)>0.81与Krippendorff alpha0.58–0.64描述judge一致性，不作工程真值。CADPrompt失败PCD/HD记sqrt(3)、IoGT0，IoGT是bbox overlap而非完整solid IoU；ICP/unitcube移除姿态/绝对尺度差。ACD resting CD/IoU和movable type/F1分开，joint类型正确也不保证轴线/连续路径正确。静态Motion默认值和是否参与均值保留，重试成本另记。


## 条件可动化的数据和指标

### Instruct-Particulate

Table4列PartNet-Mobility2300、GRScenes1800、generic part-segmented117000、伪kinematic parts27000、Articraft10000。前两类和agent来源提供可动监督，117000仅caption/parts，27000多视颜色分部投回3D且遮挡区域可未标，不能把总物体数当完整joint真值数。伪资产432类，agent200类；Lightwheel243物体/14类独立作评测口径。需固定原资产ID、来源划分、类别/家族重叠、VLM/标注版本及许可；作者project给原资源入口，本文不赋予合并资产统一许可。

v1为17页。16 Blackwell GPU、100000训练步/global batch128；10240 shape点压至2048 token，6层/dim768，训练4096 query、推理102400 query。loss方向/轴点/限位权重5/5/10。训练源采样权重0.17/0.10/0.18/0.22/0.33，非按物体数均匀。Lightwheel243分image-only、GT mesh、GT mesh+kinematic/点三种输入；前两种也调用VLM构造condition，image额外用HY3D3.1。数据消融取每run最佳checkpoint，选择标准/验证与测试隔离规则需要补充校准。

不同part数先按质心距离Hungarian匹配，匹配gIoU≥0才计有效pair，precision/recall与几何指标分开。rest-pose gIoU/PC/mIoU描述分部，articulated gIoU/PC/OC在所有可动joint到预测上限时测，OC是整物体Chamfer。AE为轴角误差，LE为位置误差；上限单姿态不检验整段轨迹碰撞或静力稳定。GT condition/点与VLM condition提供不同信息预算，固定输入组后解释数值。计入外部mesh生成/VLM调用、密集query与几何拟合，feed-forward网络不等全pipeline一次调用。


## 检索反馈与CAD原语token的数据和指标

### Seek-CAD

SSR数据从ABC经Onshape Developer API/FeatureScript解析，保留支持的sketch/extrude/revolve/fillet/chamfer/shell。unsupported命令占比超过0.2才过滤模型，其余未支持命令忽略；CapType不可引用的交集边/面也会从refinement删除，因此目标几何可能是处理后版本。10000库与500测试声明不重叠，外部4000/300独立设置；仍需固定源CAD/家族ID、文本注释和处理映射，核训练泄漏与原ABC/Onshape许可/API条件，本文不提供这些资源统一许可。

10000模型检索库，bge-m3与全文分数权重0.3/0.7、top3；DeepSeek-R1 32B Q4在1张RTX3090，context15000、temperature0.7/top-p0.8，Gemini2.0判断反馈。正文实现和Table2采用1轮修订，并比较0/1/2轮；方法段另写上限2，图中也有k2标注，需按实验具体轮数/调用预算比较。2000点几何采样，500例主测、200例消融，外部DeepCAD4000检索/300测试；版本/成本、检索与渲染耗时分别计量。

CD/HD/IoGT及Gemini1–5 G-Score仅在编译成功例计算，必须配Pass@k成功覆盖，不能把conditional质量当全样本成功率。Novel用ResNet50渲染相似度阈值0.8和比例0.8定义，衡量对检索库的图像距离而非版权或真实设计创新。Pass@k计k次生成至少一次编译，修订后新增错误可降低该值。逐步反馈人工“有帮助”分类与独立盲测/几何真值分开，报告初始、最终、失败分母和完整API/渲染预算。

### CAD-Tokenizer

数据来自SkexGen格式转换的CADFusion与CAD-Editor，VQ只用一半训练数据，LLM还见未被VQ encoder训练过的样本。作者称两任务内容不同而合并时未进一步去重；CAD-Editor沿原SkexGen划分，CADFusion全部源自其train，并额外标200pairs作test。应固定源CAD和家族级交叉去重/派生映射、任务分母及测试来源，样本pair数不等独立物体数。官方作者仓库当前搜索资料为待发布说明，公开Code留空，资源许可沿SkexGen及两个派生集各自条件。

VQ encoder/decoder各5层、codebook2048/dim512，lr3e-4、最多250epoch/early-stop25；对齐只训练2adapter。LLaMA3-8B context1024/dim4096、LoRA r/alpha32、20epoch/lr1e-4。VQ在1张A10080GB、LLM在4张A600048GB；训练约100000pairs，测试1000，编辑/生成采样5:1。primitive上限12=9loop+3extrusion，约900/90000序列被过滤。Algorithm1写mask乘logits后argmax，二元乘法对负logit不能实现硬屏蔽，复现需明确invalid置负无穷等语义。

F1-skt/ext计序列匹配，CD计配对几何，COV/JSD/MMD计分布，IR计无效比例；分布量和CD均乘100。VLM按0–10评分，HE为越低越好的平均rank；5人对50例(40编辑/10生成)盲去模型名排序，GPT4o不参加HE，不能当1000测试全量人工率。编辑任务复制原始CAD也可能有高分布分，因此需配指令满足、预期修改及未编辑结构保留。FSA语法有效与solid有效、尺寸和编辑正确分层报告。


## 多阶段几何材质与感知偏好的数据和指标

### Seed3D 2.0

数据经历格式/几何/UV清理、类别自适应多视视觉去重、VLM六维评分与caption、预训练/SFT分流及后者人工核验、保锐watertight remesh、条件渲染。报告给流程而未披露训练资产总数、来源比例、train/val/test ID和重叠审计，不能用模型能力替代规模/泄漏证明。感知测试超过200 prompts与60/15 raters是不同计数单位，不相乘推独立对象或总投票量。官方入口为模型服务及技术报告，服务访问/价格/资产使用权沿作者当期条款，本文未发布统一开放数据/权重许可。

v1为18页。几何Stage1从256 latent/256图分辨率逐步到4096/512，再高质量SFT；Stage2由Stage1初始化，加入coarse/voxel先验。推理粗mesh在512³稀疏grid提取，高精度query剪枝支持至1536³，再QEM简化/UV。CFG蒸馏先合并正负预测，再逐步把teacher2step蒸成student1step；不据此声称全pipeline单步。感知研究招募60名有3D经验raters，每比较随机15人、超过200图prompt，允许better/same/inferior；硬件、完整训练预算和采样步数未完整列出。

shape-only与end-to-end textured两设置作盲配对偏好，reported win rate配保留same选项；精确prompt/投票分母、raters跨比较复用和不确定区间未完整报告。图中5个近期外部模型另加Seed1.0自家基线，区分外部范围与全部比较范围。感知偏好评估视觉几何/材质效果，不直接度量真实物理参数、碰撞或操纵成功率。suite的URDF、VLM质量/摩擦估计和IsaacSim示例需配实测参数/任务协议另验；保锐remesh的1024³/15秒仅对应该处理模块。


## 带纹理三维变形的数据单位与渲染协议

### Interp3D

Interp3DData共57个source–target pair，easy/medium/hard各19，来自Objaverse-XL、TRELLIS仓库与Sketchfab，按几何/拓扑差异、纹理丰富度分级，涵盖人、物体、建筑和卡通。每pair生成7状态，pair数、状态数和渲染视图分计；不同pair是否复用同一端点未给对象ID审计。作为冻结先验的评估集合，无新训练划分；先验训练数据重叠、train/val/test资产清单及分级标注一致性未完整给出。作者称研究使用符合各资产许可，不能推成整个集合统一开放许可；官方项目页及论文是入口，下载/再分发应逐资产核权利。

所读v1共22页，主实验使用TRELLIS，structure和SLAT两阶段各25 denoising steps，grid N=64、SLAT C=8；最大patch边长4并逐步缩小，非64边长。Beta(5,5)给7状态非均匀插值系数，单NVIDIA RTX A5000；training-free指冻结已有生成先验，整段推理仍含端点生成与中间状态两阶段采样。对照MorphFlow、经二维变形再lift的DiffMorpher/FreeMorph、接入三维先验的AID-I/AID-O，比较依赖这些适配。未报告逐case全链时间、峰值显存或重复seed预算；LN3Diff/3DTopia-XL迁移仅给定性例子。

FID参照source/target render分布，对2个随机中间状态每状态render1000图；正文说PPL/LPIPS平均64视图，附录另写64 intermediate frames与沿路累计，复现需明确相机×状态的嵌套和采样seed。PPL以source–target感知距离归一化，LPIPS看邻帧，低变化可能同时压低指标，应配端点保持与形状/纹理质量。附录P-KID用PointNet形状分布，CLIP-Dis/Sim看邻帧语义。人评30人、每人15 cases；表列54.12% overall，但450次未加权单选的整数分母无法直接还原该两位小数比例，需原始选择数及聚合/缺失规则，比例保留为论文reported值。


## 分离顶点拓扑生成的数据单位与预算

### LATO.2

自然资产约450K，合并TRELLIS500K、Objaverse/Objaverse-XL、3D-FUTURE、Toys4K和ABO；另100K程序mesh用cube/cylinder/cone/sphere及细分、变形、扭转、组合构建。两类数据单位分别是资产与合成mesh，来源之间是否去重、各来源占比、完整train/validation/test ID、held-out测试数和类别划分未披露，不能把450K+100K直接当独立唯一对象。GT顶点输入的T-VAE重建与V-Flow新顶点生成的测试前提分开。作者项目/论文提供方法入口，原数据各自的许可和访问条件需逐源核；未发布整个合并集统一再分发许可或训练重叠审计。

所读18页v2。每mesh采819200 surface points，1024³聚合后压到64³/32-channel vertex latent，hidden512/8 heads；V-Flow12 blocks，T-VAE vertex bins1024、width768、latent16。可训练参数V-VAE/V-Flow/T-VAE/T-Flow约320M/160M/180M/240M，VAE含encoder和decoder、冻结条件encoder排除。AdamW学习率10^-4，8张H100；两VAE分别4/1天、两flow7/2天，V-Flow有效batch256，T-Flow按vertex token动态batch。论文未给统一采样步数/全链实测时间表；partwise要逐part生成后一次或多次T-Flow，成本随part数变。

CD(L2)、CD(L1)、HD和|NC|测surface误差及法线一致性，表中0.0000是显示精度，不能推严格零误差或无洞/无自交。顶点occupancy另以ACC/F1/Recall/IoU评价；offset可改善连续坐标而不变voxel分类。训练pair候选含正边、近邻hard negatives和随机easy negatives，默认推理对全部顶点对打分为O(N²)，loop恢复面需另核流形/边界与定向约束。Table2对照采用可用checkpoint或发布结果、默认分辨率且无额外后处理；完整split、点采样数/seed和配准归一化需配齐。Table2与Table3 full V-Flow/T-Flow行的HD/|NC|不同，按各表保留，跨表排序需同测试协议。 GT adjacency仅经encoder attention mask进入T-VAE，测试重建与生成按GT-Verts、V-VAE和V-Flow三类vertex来源分别对照。Table2与Table3的full pipeline各自保留CD(L2)/CD(L1)/HD/|NC|，配齐split、采样点、预算与归一化后再建立跨表桥接。


## 对象细节与选择式部件生成的数据协议

### Hi3D 3.0 (Twinkle3D)

33输入、526个铭文GT字符及328个Q-Judger渲染图分单位；训练资产来源/规模/划分和测试重叠未披露。每系统前后2视图×5系统×33输入名义330，报告328图的缺失/筛选对应未说明。normal指标只取高置信pose子集，需各系统纳入ID和阈值；不可假定所有指标同一分母。原论文是技术报告入口，商品服务与数据/代码/权重许可分别核，未据产品宣传宣称研究数据开放。

18页v2以33个production请求单图比较Hi3D3.0/2.1、Meshy7、Tripo3.1和RodinGen2.5，均取当期最高几何分辨率。训练步时间由约10分钟到10秒、约60×是千GPU规模同报告声明；未给完整硬件/批量/总预算，不等单卡推理加速。AE隔离比较2对象，单stage对双stage512³ refinement比较3输入，均属定性示例，缺预算匹配的因果消融。

silhouette IoU在35°垂直FOV下逐系统拟合pose；normal多尺度bandpass以单目法线估计为参照，richness惩罚过量/不足细节、envelope容忍微小错位，测估计器一致性而非真实3D误差。back-view VLM completeness在0–1间，Qwen-Image-Bench rubric为0/60/100且依赖外观，不能将四指标都称与材质光照无关。PaddleOCR读取clay render；人评报same-or-better，包含平局，人数、票数和置信区间未给。 OCR字数按526 GT减87 miss减7 wrong得到432 correct，precision按432/(432+7+1)的440个识别字符计算；hallucination按1/(526+1)计算。对33输入的normal高置信pose子集、328张Q-Judger图和人评tie总体分别保存ID/分母，再比较指标与严格偏好。

### SAM3D-Part

Objaverse/Objaverse-XL/ABO/3D-FUTURE/HSSD构成原始约446k资产，保留2–32 parts，按连通分裂/近碰撞合并，再人工剔除不合理part至187k资产；资产数不等part/查询数。主测试500资产与训练分开，另PartObjaverse-Tiny及无GT的商业生成in-the-wild集合，后者仅定性。未给完整划分ID、跨源家族去重和全部part数。各原始数据许可/访问各自核，paper的CC BY4.0不外推到数据/源码/权重。

12页v1，mesh采81920 points=40960 uniform+40960 curvature，4096 anchors。Stage1为24-block DiT，16³ occupancy/XYZ latent解码至64³；Stage2 SLat细化。8张H100训练Stage1 60k、Stage2 40k iterations，全局batch128、AdamW峰值5×10^-5；XYZ VAE另70k、学习率1×10^-4、TV0.01/KL10^-3、EMA0.9999。推理单H100 fp16，Stage1/2各25/12步；profile batch1、2次warmup后10次均值。

同2D mask给各方法；P3-SAM分解结果用最大GT-part BBox IoU作oracle选件，读者应保留其有利条件。CD/F1-0.05/F1-0.1按GT bbox到[−0.5,0.5]³的坐标约定报告，另BBox IoU看对齐。训练保留SAM2 mask IoU>0.6；鲁棒性100 cases各6视角/6点击，视角实验用GT mask，点击实验用SAM2，±是该变动设置的离散性，不作总体置信区间。Table5只对应Stage1采样profile，含encoder/Stage2/交互的全链成本另计。


## 顶点、面与部件解码的比较条件

- [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html)用表面占据支架限制顶点支持域，[FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html)缩短主Transformer面序列但面内仍有9坐标预测；[PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html)每部件重复去噪，[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html)在整体后逐part生成双坐标latent。固定输入mesh/点/法向/占据条件，再分别报主AR步、面内步、每块去噪和全链时间；整体CD也需配部件对应/边界与固定姿态评价。

### MeshWeaver的协议补充

800K多源mesh、1000–16000面，600M/24层LLaMA3-style、7bit、16×8分层；8GPU每卡batch4、200K步约2周，AdamW学习率1×10^-4余弦降至1×10^-5，GPU型号未列。Toys4K统一seed和temperature0.5；缓存吞吐单独取200mesh，同GPU。

CD按原表×10^-1列保留显示值、HD、有符号NC及绝对NC；压缩L/(9N)，N为三角面数；200mesh上的token/s另计编码和完整资产耗时，独立检查自交/流形/水密性。

先匹配表面占据、点/法向信息、面数范围与训练预算，再解释压缩收益。占据约束定位顶点，连边自交与全局拓扑仍需独立测量；7bit限制细节。压缩和token吞吐分母不同，前置编码和上游图生另计。

### FACE / Face ARAE的协议补充

500M ARAE，130K Objaverse<4000面、8192法向点、2048×64 VecSet、128bin；8A100-80GB/100K步，Muon学习率6×10^-4、weight decay0.1，top-1确定性解码。图像DiT350M、50K×10view、32A100/400K步，Muon学习率1×10^-4且无weight decay，100步Euler；测试500Obj/900Toys/100Famous。较小decoder做消融；large1.2B同时改380K内部集、65536点与1024bin。

表面采样HD/CD；主评测未列确切距离采样数和平方/非平方约定。主Transformer N对9N坐标长度，压缩0.11；81倍为self-attention理论长度平方比，完整耗时含encoder、面内九步和图像DiT。

每面一token对应主Transformer，面内九坐标仍因果预测；81倍attention理论比与完整实测加速分开。large同时改变数据、采样、分辨率与模型，无法单独归因规模；薄结构可被点采样遗漏。图像生成展示和重建表分别解释。

### UniPart / Geom-Seg VecSet的协议补充

300K ABO/Objaverse/Objaverse-XL部件对象，连接性标注/爆炸图筛选、winding修补与最近原面标签转移；Hunyuan3D-2.1初始化，8A800-80GB/batch32，AdamW weight decay0.01、CFG dropout0.1。合并全部部件评几何，归一[-1,1]、四个直角旋转取最好；mesh输入对手额外Hunyuan对象。主设置未列确切测试数/成员与完整分割量化。

合并mesh CD×10^2/F1@0.1×10^2/IoU×10^2；VAE另用CD×10^4/F1@0.01×10^2；最佳四旋转与固定姿态另计，整体几何与部件边界/语义/运动分开测。

合并整体几何留给部件对应/边界独立评价；姿态敏感任务保留固定姿态分数。整体VAE规模不变与两阶段/逐部件L×2d工作量分别计算。训练GT whole条件与推理生成条件不同；连接性标签与watertight修补影响部件定义，复杂结构可几何/语义失败。

### PartDiffuser的协议补充

约81K Objaverse/3DFront筛选对象，任一部件token>1024即排除该样本；0.3B/4096上下文/1024块；8H100-80GB三天后4H100两周。Objaverse/HSSD/3DFront各300随机测试，主设置未列成员去重清单；条件消融继承完整模型再多训原步数30%。

CD为平均平方最近邻距离，显示值×10^3；HD、EMD、F1，主指标段未列F1阈值与确切距离点数。Table3为每mesh平均秒数与每块去噪步；块内并行、块间顺序和反复去噪分别计量。

上游分割/点特征与eligible部件筛选纳入预算，1024token部件限制复杂度。条件消融是完整模型继承后的额外适应实验，与等预算从零训练分开。减步带来时间/几何取舍，距离与语义可编辑/自交/拓扑另测。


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


## 连接、face与patch对应的输出条件



### LATO：设置与条件

约400K训练资产取TRELLIS-500K/Objaverse/Toys4K/ABO，保留开放mesh。artist测试200来自G-Objaverse/Toys4K/ShapeNet；dense测试200由TRELLIS生成。VAE每mesh819200表面点，8H100训练4天、batch8/GPU；两flow合计7天、effective batch128。几何条件主表用与基线point cloud同源的GT结构voxel，图生结构flow另作定性。H100单batch计时跨200mesh，按实际输出face数列点，不能当固定面数一一配对。所读author v1为16页；PMLR正式17页版本身份另核。 把连接头的方向对称化与概率阈值一起固定。固定release使用σ(l_ij+l_ji)；正文的“两输出平均”需注明平均发生在logit还是probability域。当两个方向logit均为1时，和后sigmoid为.8808，平均logit后为.7311，在.8阈值下会有不同边选择；这是条件算例。阈值.5时两种logit缩放保持相同符号判定。

适用于以显式vertex/edge结构为目标的条件生成。固定author release以输入mesh的128³占据为条件、采用512输出配置，图像→structure链的预算单列。比较三个端点：顶点位置与边集合、三角face集合、训练目标。开放四面体的3个面与闭合四面体的4个面共享同一K4图的6条边，all-3-clique恢复得到4个triangle；要求保留开口的任务应逐face评价，并记录补洞、isolated-vertex rescue、长边过滤和normal修整。所读2026-03-06 v1中，ASL正类项在γ+=0时为log(p)，对p的导数为1/p；最小化该字面项偏向降低p。训练损失符号、目标优化方向与正式版本的对应关系单独核对；现有推理片段的适用范围是上述条件生成与装配流程。

### Interp3D：设置与条件

所读v1共22页，主实验使用TRELLIS，structure和SLAT两阶段各25 denoising steps，grid N=64、SLAT C=8；最大patch边长4并逐步缩小，非64边长。Beta(5,5)给7状态非均匀插值系数，单NVIDIA RTX A5000；training-free指冻结已有生成先验，整段推理仍含端点生成与中间状态两阶段采样。对照MorphFlow、经二维变形再lift的DiffMorpher/FreeMorph、接入三维先验的AID-I/AID-O，比较依赖这些适配。未报告逐case全链时间、峰值显存或重复seed预算；LN3Diff/3DTopia-XL迁移仅给定性例子。 对应关系需保存一对一索引、相似度阈值和未匹配位置的处理。若保留匹配1→2，却把未匹配的2直接回退到2，两个source会占用同一target；这个条件算例说明“原位回退”还需满足整体双射约束，实际实现应逐步核对。

语义/结构差距较大时，过渡可能塌向端点；平面卡通等OOD输入的几何受TRELLIS先验影响。所读2026-01-20 v1的Eq2/4使用所有j,k或p,q的双重求和，完整target置换保持全对总和。条件算例：2×2单位相似矩阵的两种置换均给出双和2，逐配对目标则为2或0。比较时固定实际pairwise assignment目标、阈值、未匹配patch规则和一对一约束，并将该印刷表达与作者实现分别归属。ICLR2026正式身份依据官方论文集；上述方法与数值的阅读范围为2026-01-20 v1，正式正文的公式与结果对应关系另核，正式出版具体日留空。


## 分层网格的压缩条件与实际输出



### Mesh Silksong：设置与条件

约100K训练mesh混合gObjaverse/ShapeNetV2/3D-FUTURE/Toys4K；过滤>10000tokens及每层>200vertices。保留1000 gObjaverse+200其他来源作评测，主表在留出gObjaverse随机500mesh上比较；非流形微调消融为新50K/仅manifold13K与1000测试，另列。模型24layers/hidden1024约500M，16H800约15天；4096表面点条件，7bit量化。先约100epochs instance-balanced，再200epochs过渡class-balanced。图/文字先用TRELLIS/LumaGenie生成dense mesh，再采4096点，不当直接单图/文本AR条件。 将7-bit量化、训练前non-manifold处理、采样token合法性、layer face解码和manifix后处理分别设为检查点。固定release在layer matrix尺寸不符时抛异常，部分解码异常会提前退出；保留完整输出、截断输出与无效样本的各自数量。manifix还需记录修复开关、实际删/加face数量和异常回退，测试调用者的默认选项单独核对。

适用于点条件低多边形mesh生成和几何重拓扑。合法分层编码、量化后的几何保真、token预测有效性与修复后拓扑分别测；BFS相邻层边约束本身不替代完整manifold验证。源码manifix=true会返回原始/修复faces两份，修复含face删除和补洞，异常时回退原faces，评测需固定开关与失败处理。release README的100K lite checkpoint与原始训练/上游模型条件分开。连通分量token有助小结构表达，语义part可编辑性和真实关节/装配接口需独立验证。 固定release按layer矩阵构造三角形，层内使用cycle_basis中长度为3的环，再去重；这个具体face构造器与任意3-clique枚举分别对应不同输出规则。所读selected注释将此解码器标为旧版并提示某些拓扑的朝向误差，实际normal一致性须按raw/fixed分别测量。manifix删除非保留face并补长度至6的边界环；修复异常回退raw face。将这些release条件与正文的构造性质及正式版本分别对应。


## CAD原始意图、编译覆盖与mask条件



### Seek-CAD：设置与条件

10000模型检索库，bge-m3与全文分数权重0.3/0.7、top3；DeepSeek-R1 32B Q4在1张RTX3090，context15000、temperature0.7/top-p0.8，Gemini2.0判断反馈。正文实现和Table2采用1轮修订，并比较0/1/2轮；方法段另写上限2，图中也有k2标注，需按实验具体轮数/调用预算比较。2000点几何采样，500例主测、200例消融，外部DeepCAD4000检索/300测试；版本/成本、检索与渲染耗时分别计量。 Table2的0/1/2轮在500个输入上分别给Pass@2 .77/.72/.55，几何指标只在编译成功的输出上算。比较轮次时同时报告初始/最终成功集合、全部尝试和失败，另在相同成功ID交集上做配对几何比较。Pass@2涉及两次生成，不能作为单次输出质量的直接权重；反馈、语法修复、render和检索调用数分别计。

几何与G-Score按编译成功子集评估，更多修订会改变被测子集，需同时报告失败覆盖。CapType无法引用部分布尔交集实体，数据处理会删这些引用/忽略unsupported操作；复杂度和真实工程公差外推受限。LLM本地部署仍依赖Gemini API视觉反馈，schema/RAG语料准备和检索泄漏影响效果。方法文字与图示的轮数不一致，采用明确实现/Table2的一轮设置并保留变体；VLM与CoT一致不保证原需求完整满足。

### CAD-Tokenizer：设置与条件

VQ encoder/decoder各5层、codebook2048/dim512，lr3e-4、最多250epoch/early-stop25；对齐只训练2adapter。LLaMA3-8B context1024/dim4096、LoRA r/alpha32、20epoch/lr1e-4。VQ在1张A10080GB、LLM在4张A600048GB；训练约100000pairs，测试1000，编辑/生成采样5:1。primitive上限12=9loop+3extrusion，约900/90000序列被过滤。Algorithm1写mask乘logits后argmax，二元乘法对负logit不能实现硬屏蔽，复现需明确invalid置负无穷等语义。 分别核对FSA的候选token集合和VQ primitive的masked max pooling。B.1文字描述零掩码相乘后max，Figure8标注对选中token作max；若允许feature为负数并在完整张量上直接max，零填充可能胜过选中值。应明确选中索引、padding值和编码器值域，再对相同primitive比较pooling结果。

FSA提供有限语法与0–63离散值等候选范围；闭合几何、公差、编辑意图和未编辑结构保留各有评价端点。分别固定Algorithm1的候选token选择、数值mask语义和primitive pooling的索引/轴。条件算例：值[-2,-1]与二元mask[1,0]相乘得到[-2,0]；作logit argmax时选择被排除的第二项，限定候选集合则选择第一项；作完整feature max时结果为0，选中token的max为−2。索引筛选、padding排除与编码器值域决定这些算子的实际行为，应与作者实现逐项对应。两个同源派生任务按内容差异直接合并，家族/测试关系按源ID核对。分布指标可能偏好保留原物体，VLM与50例人工rank按各自人群和任务解释；单一sketch-extrude数据的复杂CAD迁移、curve/loop变体及其具体设置分别评价。


## 策略梯度与编辑方向的实际运行条件



### AR3D-R1 / Hi-GRPO：设置与条件

8,400短caption作训练prompt；每prompt G=8个描述，各生成3D对象，基础比较每轮1次policy更新。奖励、dynamic sampling、token聚合、KL/clip和Hi-GRPO逐步比较，不能把全部差值归给单个奖励。测试随机Toys4K800对象，以及同Toys4K来源的MME-3DR249困难对象；主文声明困难对象不用于既有生成模型/RL训练，完整族级交叠与预训练泄漏未独立核。每对象6视图用于reward；完整GPU小时、训练轮数/λ及所有算法超参未在所读会议正文列全。 固定group内prompt/description/asset顺序、有效样本与reward失败mask，再比较max/mean view聚合。单阶段release把semantic与mesh token拼接后按有效token总数平均loss；若两响应长度为1和9，其权重为.1/.9，逐响应平均则为.5/.5，这是给定长度的算例。两阶段方法还需分别对应high/low group和λ反馈，完整调用与GPU预算独立记录。

最大视图奖励可能掩盖坏侧面；多个learned judge仍可能共享偏差，需要独立几何/部件任务与未见来源验证。MME-3DR是同源困难集，CLIP改善的适用范围是渲染语义和特征分布；高低层文字规划没有自动保证局部顶点保持。单阶段policy-gradient源码的reward汇总、token损失和KL约定需与论文GRPO/DAPO及两阶段配置逐项对应，比较时固定实际实现和资源预算。权重/基座/辅助模块许可与全链渲染、judge和训练成本分计。

### AnchorFlow：设置与条件

T50、source guidance3.5、target7.5、nmin1/nmax41为默认；另比较(nmax,target)=(35,5.0)/(37,6.0)/(41,7.5)。100个Eval3DEdit样本按5类别各20均衡；源Objaverse-XL模型经aesthetic≥7.0筛选，Gemini2.5Pro生成类别/指令，8视角选图并由Nano Banana生成目标，最终优先正面源条件。H100(96GB)上报告单次3D编辑26.71秒；文本/视觉API条件构建、采样随机性和资源许可另计。方法无需新训练，未提供完整独立参数选择split、family泄漏或多种子区间。 v1 Eq10的gradient含(2−t)，直接代入Eq11另一个(2−t)会得到平方因子；Algorithm1只用一次。t=.5且给定同一δ时系数分别2.25/1.5，不能通过未说明的步长约定自动等同。作者release的anchor启用分支中，还把velocity difference与anchor regularizer相加，需明确signed dt、scheduler sigma、模型t归一化与anchor开关后逐步比较。

单步噪声端估计与Jacobian标量近似是实际机制，逐时对齐下界没有约束跨时中点方差，需同时观察锚漂移、语义与几何保持。VAE重建已会损失高频脸部/衣服细节；用重建基线区分编码损失与编辑损失。正面视角、目标编辑图和CLIP评价共享语义偏好，6视角分数未验证未编辑区对应或真实新几何。正文更新表达与算法1的时间因子需固定具体采样约定后逐项比较；保留参数敏感性、删除类退步和26.71/25.77秒成本差，不外推为全部类别同增。


## 候选选择与体素指标的比较条件



### Thoughtful3D：设置与条件

文字评测100个ChatGPT生成prompt，每对象均匀360°方位16视图平均CLIP；图生任务从GSO/Objaverse-XL共选50对象，每个单张256×256输入。5个text-to-3D基线与2个image-to-3D基线沿官方或threestudio默认配置，控制相同参数/seed；新增MLLM调用、DDIM候选、轮数/阈值、transition窗口、λ与Top-K仍需独立预算。用户研究30参与者看每对象120帧旋转视频，评对齐/画质/多视一致性；完整量表锚点、实际试次分配、误差条与端到端时间未在所读正文列全。 候选数n、judge数m时，一次选择涉及m×n个候选评分和m张票；实际调用批处理与缓存可改变请求数。控制候选/反思轮数、teacher版本、平票规则和调用成本，再比较规划、修正与特征约束。

规划、反思与投票由外部模型执行，所述改进适用于该推断/优化流程；生成器内部结构推理、CLIP语义与几何保持各有评价端点。prompt混合固定嵌入和时间约定：Eq2定义S_o/S_a/S_h，Eq6采用S_c，需明确S_c与已定义符号的对应。跨视特征比较分别标明B个视图、N个图像特征、M个文本特征和Top-K轴；正文Q为B×N×D、文本K为B×M×D、所选查询为B×K×M×D，而Eq13的配对求和上限写为N，数值算子需给出实际视图索引、词/特征顺序、对应与可见性。多judge可能共享偏差或平票，具体tie-break、阈值与候选预算影响输出。50对象的图生几何与100prompt文字分支分别解释，隐藏面正确性另设测量；全链计入MLLM、图修正、render和优化成本。

### Dream-Cubed：设置与条件

每biome生成100样本，15类合1500渲染图；以validation参考计算FID，并减去100 held-out chunks的真实参考FID。MD4/DDPM在patch2同骨干比较，MD4另有patch4。附录训练batch512/4 H100，patch2为20 epochs、patch4为160以配平patch-token数量；CFG丢条件0.2、采样scale4.0。训练文字报告约192 GPU-hours覆盖全部模型，逐模型分配未列。19名校内Minecraft熟悉者做2AFC、可转动视图；同一人的重复trial保留聚类关系，512模型对模型trial用于FID一致性。 patch2/4分别为4096/512个patch token；20/160 epochs配平token暴露量时，patch4重复看chunk的次数为8倍，attention/MLP成本与实际GPU时间仍各自记录。2AFC每侧展示同一来源4个chunk，trial是来源集合比较；相同biome、参与者和重复抽样的依赖保留。

渲染FID覆盖外观而内部/地下/可达性需真实block级测量；CFG会加强biome原型，19名熟悉用户的重复偏好试验支持有限人群判断。core概述与逐biome表的计数口径需保留原始来源，不据此反推唯一无重叠总量。滑窗重叠一致性与长期可玩规划是独立端点；用户条件另含air以防图案被埋。旧版游戏及词表压缩限制内容表达，地图/渲染/全部训练环境与代码组件各有资源要求。 15类基础模型与Table5人作增强后的21类均值覆盖不同类别集合；59.26与87.69的整体差不能单独归因为加入人作数据，先在共同15类逐项比较。固定MD4选段只更新mask位置，能解释已给定token保持；空mask训练回退、末步强制揭示与采样回退还需按实际调用配置复核。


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


## 原生CAD状态、观察条件与轨迹反馈



### Parametric CAD Bench v3：设置与条件

固定2026-09-24快照、13完整model-agent系统，每task取一个final trial；FreeCAD1.1.0、Harbor0.23.0、schema1.3、validator0.6.0/v2 scorer分别为版本标识。参考和grader与agent隔离。95%区间为100任务样本均值±1.96标准误，模型配对按taskID，非重复运行方差；不同harness版本、预算和image bridge配置仍混杂。成本按完整100任务API支出/0–100分数，时延含setup/agent/verifier，不能视为模型单次推理。

几何gate依赖面拆分/feature构造，合法等价几何可能得不到g=1；规格检查覆盖编码维度，不能认证全部功能、未来编辑或制造性。两阶段构造不测试外部文档维护，也未证明base历史被复用。100精选单body任务不覆盖assembly mating/FEM/完整曲面，任务家族依赖限制泛化。未知训练语料/公开资产与provider实现变化限制污染判断；单次finaltrial不能估计run-to-run鲁棒性。同名CADBench/BenchCAD/CAD-bench是不同基准，原快照与后续榜单/验证器版本需分开。

### CADWorld：设置与条件

200任务/7agent共享Ubuntu22.04的Docker/QEMU/KVM环境，最多100 GUI model steps、上下文10近期turn；一step可含多个动作，不能把平均动作104.6与步上限混同。主GUI排除直接文件/FreeCAD脚本权限；terminal50任务子集另评估。VM默认64GB磁盘/8GB RAM/8CPU，1920×1080截图。专家87%是单名专家参考pass；provider reasoning、坐标转换和开放模型serving配置不同。需固定VM、FreeCAD、任务/检查版本、预算及模型接口再比较。 输入打包把precondition文件先装入VM，再经截图呈现；image/file受限模型采用当前截图、压缩轨迹或带标签的多图参考。将观测打包、动作序列长度、允许接口与原生artifact evaluator一起固定，比较GUI持续状态和terminal代码接口的条件。

检查约束任务指定的原生特征、步骤和尺寸，几何等价但不同构建树可能被判失败；这适用于保留可编辑工程流程的比较。200任务中Sketch/Part较多，小类别和单专家参考限制总体推断。明确目标/提供资产覆盖的是封闭任务，开放需求澄清和设计权衡需另设。GUI与terminal权限/子集不同、模型接口和上下文非完全匹配；现有Harbor adapter包含verifier调度但依赖外部原生getters/metrics与任务VM，选中源码不代表完整运行或论文环境。

### SightCAD：设置与条件

K为1–5，generator由cadrille/Qwen2-VL约2B初始化。SA-max用GT表面8000点raycast和可见面积阈值0.01定义可行性/覆盖；训练GT可见性gate不当现实传感能力。联合阶段G4/4GPU/global batch64、generator后训G8/每GPU12/温度0.9、KL0.02；每阶段1epoch。policy-neutral固定同generator，co-adapted每policy/K有配套generator。真实工业输入加align-net和20°格点吸附，canonicalization另含SAM/曝光/背景合成，额外模块与输入改变需计量。 联合阶段的generator监督门限采用每view覆盖0.05、累计覆盖0.3；SA-max可行性门限0.01作用于候选view。区分visibility gates、选择策略及最终几何评价。推理generator输入K图，selector仍编码完整36图。

方法学习的是既有候选集合的子集选择，所有36图已编码，不等只采K张的在线相机控制。训练/仿真可行性由GT几何场景构造，真实相机pose依赖注释，部署需替代这些观测和对齐假设。先selector RL+generator SFT再冻结selector做RL，没有端到端可微CAD路径。跨方法单位归一化不检验绝对尺寸，canon提升包含输入域改变。单物体sketch/extrude prior、合成房间与额外align-net限制真实遮挡/复杂曲面/装配推广；输入部分图像的隐藏几何推断应与完整目标mesh恢复分任务。

### RA-CAD：设置与条件

Meta-Llama3-8B以LoRA冷启9epoch、r/alpha32、lr1e-4；FAO lr1e-6、每输入8轨迹/batch16、最多5turn。终局奖励0.1基本sketch-token平均F1+0.9exp(-gamma CD)，gamma1；不可执行时CD项0，KL beta1e-3、clip下/上0.2/0.3。主文报告2张RTX4090并括注48GB，未据此推断每卡显存。Repeat-5取首个可执行样本，Turns-5可用反馈继续改写；匹配执行预算与几何选择规则，8-shot通用模型和专域训练分条件比较。 AppendixD的每input采样8条轨迹，16个prompt合128条，mini-batch8、每GPU micro-batch4；prompt和每turn response各上限1024 tokens，超长序列报错。主文命名AgentLightning，附录描述verl与异步vLLM，训练环境匹配需记录两处接口与版本。

输入是文字、参数序列及执行状态/诊断，未直接观察渲染视觉；有限sketch/extrude语法限制广域CAD代码推广。去critique连同多轮控制改变，需要固定轮数/预算来单独测试批评质量；通用模型8-shot与任务训练模型不是等训练条件。清理不可实例GT会改变样本分布，90/5/5比例不足以替代家族泄漏审计。缺逐轮收敛、语义批评准确率与作者实现核查，终局F1/CD反馈不能推出每步推理或工程意图正确。


## 装配接口、验证器总体与完整预算



### DuetCrafter / Hybrid Agentic Modeling：设置与条件

多视图生成训练约650000资产、32GPU、27000步、每GPU batch4；SMD蒸馏32GPU、6000步、batch8，学生以4Euler步且每步仅条件前向生成单部件。全局与部件图像均用GPT Image 2接口。代理比较共用GPT6-Astra(high)，另列GPT6.1-Sol(high)及同Sol消融。16例统一居中/最长边归一化并渲染4正交clay视图；时延几何/纹理用单H100，需同时记图像API、推理、装配与重试成本。 Fig8阶段时间为planning2分27秒、decomposition8分25秒、generation19分04秒和assembly37分07秒；四项相加4023秒，Fig7完整流程4015秒。保留原始两组时间及8秒差异，额外核对聚合口径。固定同一已生成part meshes的直接装配对照另列，评价装配harness的作用。

整物体与部件图像的随机性会传播到接触标记、比例和形变，ARAP的局部刚性正则需与可见轮廓、薄部件和装配约束共同检查。Geo由渲染判断，物理稳定性、穿插体积和真实可制造性各需独立端点。16例缺少重复种子和统计不确定度，外部图像/推理接口版本影响可移植性。原生4步成本仅覆盖单个学生采样，装配仍占主要时延；复用部件、并行分支与总API调用预算应在相同案例下比较。

### Workflow-CAD：设置与条件

主比较用Qwen3.8-Flash-Next-FP8、温度0/medium、禁cache；part最多40调用，assembly每part40及装配100调用，SolidWorks2025。Atomic API是一次性完整计划，无中间观察/修复；Workflow是闭环，0.78对0.21包含交互策略差异。另有固定同loop/backend/预算的专家设计与数据挖掘workflow对照。人类为3名机械研究生各做200任务、每题2小时，输入相同但工具/时间预算需分别记录。代码PolyForm Noncommercial1.0.0、基准CC BY-NC4.0，商业软件许可另备。

Atomic与闭环对照同时改变动作粒度、观察和恢复，单项贡献由同loop组件消融更清楚。采样运动与13帧穿插检查覆盖有限，动力学、载荷和连续碰撞另设验证。基准由同工作流可构造oracle保证覆盖，不等真实工程任务覆盖；专家设计与挖掘目录的操作集合也不同。系统限原生参数solid/机制，不覆盖完整曲面/钣金、CAM或仿真。用户协作和修改既有CAD未纳入基准；环境版本、商业软件、预算与案例ID需配套，重复运行不确定度和生产部署需独立评估。

### BrickWright：设置与条件

BrickNet-512文本、4 agent backend均用High reasoning，每例5美元预算，超预算取最新完成产物。基线有通用文件/脚本权限，BrickWright限build.py、工具和text-only explore，接口权限需一并记录。主表为潜在false-positive经LEGO专家复查后的数值，复查包括≤0.2mm位移可解碰撞和缺connector注释情况。“去validator”也去render/内置物理检查，仍可自写检查；不能只归因单模块。固定commit代码MIT，零task-specific微调，外部库/渲染资源条款另记。 主表人工复核对可由最多0.2mm位移解决的collision及缺connector标注情况按已定规则处理；例如Codex(Sol) collision-free增加1.4个百分点。自动验证器规则、人工复核规则及原始/复核后计数构成不同评价层。

有效率由库件、connector完整性、0.1mm内缩容差和接地/向上支撑规则定义，有限测试的100%不推出任意提示保证。单组件对单对象合理，多对象场景可有多个组件；连通性不是固定validator强制的通用一组件约束。关节树pose与闭环机构/连续路径不同，稳定性和实际搭建序列尚需力学/规划验证。去validator同时去视觉render，模块归因需匹配观察工具。图条件与约29000砖大场景仅定性，商业agent版本/价格/缓存和库版本影响可移植比较。

### ArtiCAD：设置与条件

默认Gemini3Flash，120任务由90开放设计和30 Fusion装配组成，后者2–6部件；开放90含50可动/40静态，输入text/image/both比例30/30/40。单VLM基线也允许最多5修复重试。3个judge按1–5给几何/细节/运动分，静态Motion默认5但不纳入其average。Success仅指全部部件存在且有效编译。CADPrompt200用同Gemini3Pro、Refine-2，1000点ICP后unitcube；ACD354按bbox对角线归一后ICP，协议与native尺寸保持分开。 评测复用经验库时固定初始Good/Issue集合、任务顺序及每次写入后的检索snapshot；对称derived parts沿相同刚体变换同步几何和connector。记忆增量、geometry生成和deterministic assembly分别计成本，匹配相同backbone与5次repair上限。

关节树限制排除闭链，树拓扑与frame/尺寸一致、连续无碰撞、静力稳定及真实载荷各需检查，不能由无环直接推理全部约束可满足。文中connector使重试从指数转线性的说明依赖条件独立和重试分布假设，未据此采用通用复杂度保证。motion主要看有限关键帧，judge一致性不替代力学验证。去rollback同时去VLM验证、经验库随任务更新、不同backbone和归一化会影响归因；保留120有限测试与全部编译成功的实际口径。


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


**官方数据入口与访问：** [KITTI-360](https://www.cvlibs.net/datasets/kitti-360/)采用CCBY-NC-SA3.0，下载/使用需注册并说明用途；[Waymo Open Dataset](https://waymo.com/open/)通过官方Google登录入口访问并遵循其数据条款。网页访问条件核对日2026-12-13。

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

## GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.pdf) · [Code](https://github.com/terencepp/GIFSplat)

作者实现以AnySplat初始化并读取observation/prior两类feature residual。所见RefinementHeadCfg默认enabled=False、num_refine=3、num_blocks=6、state_channels=256、num_heads=4、window_size=128、grid_resolution=384，loss_weights=[0.4,0.3,0.3]；实验配置决定实际开启的branch。应固定配置、checkpoint、view与refinement轮数，再比较observation-only和带DiFiX cue的分支。作者自有源码声明CC-BY-NC-4.0，AnySplat派生部分与其他组件按各自许可；模型和数据条件独立核验。

## OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.pdf) · [Code](https://github.com/XZT24/OMGTex)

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

## ActionBench：配对样本与跟踪点单位

作者链接的[ActionBench数据卡](https://huggingface.co/datasets/facebook/actionbench)以128个视频/动画点云配对样本为评测单位，每样本包含16帧带alpha的RGBA图像，以及逐帧100000个跟踪表面点；6通道存储xyz和法向。数据卡采用[-1,1]^3归一化与Blender相机约定X_cam=X@R^T+T、视线沿-Z，按对象uid组织预测与参考。访问条款见[FAIR Noncommercial Research License](https://huggingface.co/datasets/facebook/actionbench/blob/main/LICENSE.txt)及其适用使用政策；v1文本的2025-08-18是许可版本日期。

## Photo3D-MV：论文与发布对象口径

作者链接的[Photo3D-MV发布数据卡](https://huggingface.co/datasets/LaPetitRose/Photo3D-MV)列出10268个对象、52个tar分包与约256GB的README规模描述；平台总文件量另显示274GB，两个显示字段各自保留。论文/项目的10K对象与373类、每对象四视图沿其研究口径记录。发布目录按对象ID组织realistic.png、rgb_grid.png、slat.npz、mesh.obj、meta.json及normal/position文件；slat通过TRELLIS.1解码。按对象ID、相机、几何及重编辑图像的版本对应关系组织比较，生成器/API、输入资产与模型各保留对应来源条款。

## LATTICE：阶段资源与提交日期字段

[作者项目](https://lattice3d.github.io/)按coarse结构与细节几何两个阶段组织流程，前者可采用Hunyuan3D-2等生成器，后者由LATTICE生成。项目模型浏览器展示Hunyuan3D2.5生成资产，论文的LATTICE-Bench(R)重建评价沿各自对象清单与协议记录。资源比较分别列出coarse输入、VoxSet/query配置、细节解码和整链路成本。[arXiv v1提交历史](https://arxiv.org/abs/2512.03052v1)记录2025-11-24 03:22:19 UTC，作为reported submission时间；首次公开日期和CVPR正式读版日期各自单列。

## NaTex：同图同几何与albedo展示条件

[作者项目](https://natex-ldm.github.io/)的遮挡、对齐与一致性展示采用共同输入图像和几何。其性能展示将商业系统的自有几何与其他方法共用的Hunyuan3D2.5几何分组，渲染统一采用albedo。组织比较时先在共同mesh、输入图像与渲染条件下比较纹理，再将自有geometry组作为整系统条件记录。材质、五步refinement与分割/分区着色案例保留各自输入和任务标签，定量结果沿MaterialMVP评价协议解释。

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
