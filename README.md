# Awesome 3D Generation

三维生成论文、代码与评测资源，覆盖原生表示、直接网格、部件结构、材质、条件补全、场景状态及分数蒸馏。分别比较外观、几何、可编辑性、可执行性与物理可用性，保留上游条件和完整系统预算。

[研究地图](docs/research-map.md) · [三维表示](docs/representations.md) · [网格与部件](docs/mesh-parts.md) · [CAD与装配](docs/cad-verification.md) · [纹理材质](docs/textures.md) · [条件与场景](docs/scene-control.md) · [效率与成本](docs/efficiency.md) · [分数蒸馏](docs/score-distillation.md) · [偏好与强化学习](docs/post-training.md) · [数据与指标](docs/benchmarks.md) · [发展脉络](docs/development.md) · [时间线](docs/timeline.md) · [论文详解](docs/paper-notes.md) · [作者实现](docs/implementation.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)


[![将顶点位置与网格连接分成两条生成路径](assets/figures/nexus-fig-02.png)](assets/figures/nexus-fig-02.png)

**将顶点位置与网格连接分成两条生成路径。** Nexus先用层级八叉树生成顶点，再以Topology VAE及扩散生成连接嵌入，解码成原生网格。完整框架保留点云/图像条件、粗到细顶点状态、拓扑生成和最终mesh，比较顶点质量、连接有效性、提取开销及最终表面。

图2 · Hanxiao Wang et al. · [Paper](https://arxiv.org/abs/2607.13563) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**研究资源：** [数据与指标](#数据与指标) · [作者实现与资源](#代码与资源) · [图源与许可](docs/figure-credits.md)

## News

- **2026-12-15**：更新[数据计数与版本对照](docs/benchmarks.md)及[发展比较](docs/research-map.md)。按CAD配对、原生block、对象/query、场景/view区分来源与划分；将共享表示、功能接口、场景验证和CAD契约的监督、几何/任务端点及完整成本并列，配套论文与发布实现的版本条件。

- **2026-12-14**：补充[MeshMosaic](https://github.com/Xrvitd/MeshMosaic)固定入口的patch完整性、拼接与修复输出条件，以及[NAS3R](https://github.com/ranrhuang/NAS3R)相机预测、图像优化和scene分数聚合的比较协议。

- **2026-12-14**：补充[LaviGen](https://github.com/fenghora/LaviGen)固定训练入口的优化器分组、交替更新与EMA导出条件，以及[Gen3R](https://github.com/JaceyHuang/Gen3R)的验证子集和adapter恢复配置，用逐项版本与数据ID对齐论文比较设置。

- **2026-12-14**：补充[HilbertGen-3D](https://github.com/shixuanli01/HMC-DiT3D)固定采样入口的bank条件抽样、随附reference来源与payload身份字段，明确独立评测split、点选取和论文bank/VAE配置的对齐方式。

- **2026-12-14**：补充[Nestwork](https://github.com/shuhanmomo/Nestwork)归档预处理入口的unit缓存复用、过滤与家具上限顺序、抽样ID列表及朝向处理条件，按原始house映射对齐数据划分和子集比较。

- **2026-12-14**：补充[LabBuilder](https://github.com/che-0212/LabBuilder)归档批处理中的协议匹配、任务分母与并发预算；梳理[WonderZoom](https://github.com/jin-cao-tma/WonderZoom)训练checkpoint和场景持久化的状态范围，增加保存与重载结果的比较条件。

- **2026-12-14**：依据[IterCAD作者评估指南](https://github.com/KnowledgeXLab/IterCAD/blob/main/eval/README.md)，补充重复采样、多轮反馈、指标纳入人群与续跑标识的比较条件，并核对完整Apache-2.0许可和安装环境划分。

- **2026-12-14**：补充[FreeScale](https://github.com/mvp-ai-lab/FreeScale)固定评估入口的训练参考、DIFIX配置和逐视图指标范围；整理[BrepGaussian](https://github.com/yjx2851/BrepGaussian)第二阶段特征训练参数及rasterizer组件的研究/评估使用条款，两项按重建邻近研究导航保留。

- **2026-12-14**：补充[MatLat](https://github.com/KAIST-Visual-AI-Group/MatLat)固定纹理管线的相机、UV投影与材质导出条件；整理[AR3D-R1](https://github.com/Ivan-Tang-3D/3DGen-R1)单阶段训练器的描述/对象分组、本地归一与渲染到奖励视图预算，细化方法比较协议。

- **2026-12-14**：补充[Easy3E](https://github.com/linchanyi/Easy3E)示例中的原始视图、条件图、遮罩与CFG对应；整理[Lyra源码许可](https://github.com/nv-tlabs/lyra/blob/main/LICENSE)及原版各组件的版本、生成观测和计算预算对应，按模型与第三方组件分别记录使用条款。

- **2026-12-14**：补充[NI-Tex](https://github.com/SII-Hui/NI-Tex)固定入口的相机/PBR/UV对应及超分、烘焙预算；整理[MajutsuCity](https://github.com/LongHZ140516/MajutsuCity)阶段worker调度、进程状态与逐资产验收，细化端到端比较条件。

- **2026-12-14**：补充[SAGE](https://github.com/NVlabs/sage)当前物理critic的沉降、判据、对象分母和运行配置对应；整理[MeshRipple](https://github.com/MayMhappy/MeshRipple)固定源码的分层缓存、编译/预热和解码预算，连接协议版本与效率比较。

- **2026-12-14**：补充[Extend3D](https://github.com/SNU-VGILab/Extend3D)的SS/SLAT入口预算与网格导出后处理；整理[BiMotion](https://github.com/wangmiaowei/BiMotion)的归一化统计版本、实际mesh采样配置和输入帧/采样帧计量，明确跨设置比较条件。

- **2026-12-14**：补充[GeoStyle](https://github.com/changwoonchoi/GeoStyle)近似编码器拟合与复用的预算分支；整理[HandDreamer](https://github.com/SamsungLabs/HandDreamer)双步数配置、checkpoint恢复和网格导出设置，连接生成阶段预算与几何评价条件。

- **2026-12-14**：补充[CRAG](https://github.com/ai4ce/CRAG)阶段初始化/续跑配置、逐对象类别日志和子模块对应；整理[HiCAD](https://github.com/zqwlearning/HiCAD-Code)预测缓存、原始响应、候选预算与CAD执行/几何评价的阶段关系。

- **2026-12-14**：补充[ShapeGen4D](https://arxiv.org/abs/2510.06208)姿态注册、拓扑转换和纹理传播的分阶段协议；整理[Helix4D](https://arxiv.org/abs/2605.26109)逐帧/固定变换几何评价、视频总体及材质与帧采样条件。

- **2026-12-14**：补充[Omni-3DEdit](https://github.com/mt-cly/Omni3DEdit)逐对过滤、视图分块和相机输入的发布实现条件；细化[TouchDream](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)有效触觉位姿、chart/点数与分阶段评价预算。

- **2026-12-14**：整理[NeuROK](https://chen-geng.com/neurok/)交互条件与扫描预处理预算；补充[3D-Fixer](https://github.com/HorizonRobotics/3D-Fixer)自建测试集的有效对象/场景分母、距离定义、共享GT变换与组件使用条款。

- **2026-12-14**：补充[BrickNet](https://github.com/kulits/BrickNet)模型/路径/caption数据口径和碰撞版本；整理[Sculpt4D](https://github.com/TencentARC/Sculpt4D)帧窗口、训练划分模板及学术用途条款。

- **2026-12-14**：补充[BrepARG](https://github.com/123qiang06/BrepARG)配套词表与尝试/生成/水密模型分母；整理[HiFi-BRep](https://github.com/1nnoh/HiFi-BRep)发布版4096样本评估、STEP序列化和数据清单的版本对应。

- **2026-12-14**：接入[LumiTex](https://github.com/LumiTexPBR/LumiTex)作者代码，分列发布流水线的视图、光照与材质通道；补充[FlashWorld](https://github.com/imlixinyang/FlashWorld)卸载预算、量化路径及独立资源发布日期。

- **2026-12-14**：补充[3DrawAgent](https://github.com/Qi-CVLab/3DrawAgent)经验库更新、推理入口及分支token预算；接入[ScenDi作者项目](https://xdimlab.github.io/ScenDi_website/)，整理粗Gaussian场、细化视频与数据划分的资源接口。

- **2026-12-14**：整理[DreamCS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)奖励模型、优化器与评价资源的版本对应；补充[Stroke3D](https://github.com/Whalesong-zrs/Stroke3D)作者代码入口、逐指标三投影择优及SKA-DPO发布数据约定。

- **2026-12-14**：补充[SceneTok](https://github.com/mohammadasim98/scenetok)压缩/场景先验的资源版本与发布日期；细化[3DEditFormer](https://github.com/LVLab-SMU/3DEditFormer)图像和表面指标的JSON缓存、运行顺序及评价总体对应关系。

- **2026-12-14**：补充[HIVE-3D](https://github.com/xbdff/HIVE-3D-Code)源码、模型与第三方组件的条款范围；整理[CG-MLLM](https://github.com/dreaming-huang/CG-MLLM)多任务/专用checkpoint的输入条件及独立发布日期。

- **2026-12-14**：细化[Anchor4D](https://arxiv.org/abs/2612.01125)长序列尾窗、mesh导入与顶点接口；补充[SphericalDreamer](https://github.com/AntoineSchnepf/SphericalDreamer)分阶段资源、根许可与第三方组件的版本记录。

- **2026-12-14**：补充[PixWorld推理指南](https://github.com/SensenGao/PixWorld/blob/main/infer/README.md)的camera、PLY激活及点数/视频预算约定；整理[LucidLyra](https://research.nvidia.com/labs/sil/projects/lucidlyra/)仿真、编辑与资产提取的模块接口。

- **2026-12-14**：补充[CADWorld](https://cad-world.github.io/)论文/扩展运行分组及predict、ATIF step、执行动作的对应关系；完善[DuetCrafter v2](https://arxiv.org/abs/2612.06105v2)部件工具、刚体配准和ARAP装配的版本记录条件。

- **2026-12-14**：加入[SAM3D-Part作者源码](https://github.com/Jiahao620/sam3d-part)与组件许可入口，区分两阶段配置和可选细化；补充[Hunyuan3D-Buffalo](https://tencent-hunyuan.github.io/Hunyuan3D-Buffalo1.0/)论文/项目资源公告日期及四任务接口。

- **2026-12-14**：补充[ArtLLM](https://authoritywang.github.io/artllm/)的源码MIT全文与模型卡入口，并将[Seed3D2.0技术报告](https://seed.bytedance.com/en/public_papers/seed3d-2-0-advancing-high-fidelity-simulation-ready-3d-content-generation)的2026-04-22记录和2026-04-23服务公告分开，标明公告所述访问路径。

- **2026-12-14**：补充[LATTICE v1](https://arxiv.org/abs/2512.03052v1)报告的提交时间及coarse/detail资源阶段，并将[NaTex](https://natex-ldm.github.io/)的共同图像/几何、商业自有几何和albedo展示条件分别列明。

- **2026-12-13**：补充[ActionBench](https://huggingface.co/datasets/facebook/actionbench)的样本/帧/跟踪点单位、相机和访问条款，以及[Photo3D-MV](https://huggingface.co/datasets/LaPetitRose/Photo3D-MV)的10268对象发布口径与文件组织，分别保留论文和发布记录。

- **2026-12-13**：补充[LaviGen固定源码](https://github.com/fenghora/LaviGen/tree/b96c0890fbb118e1d561a47cd98c682c08fde619)的Apache2.0根许可、QwenImage文件来源及TRELLIS/teacher组件入口，按Stage1与Stage2 checkpoint组织资源说明。

- **2026-12-13**：将[Gen3R](https://github.com/JaceyHuang/Gen3R)、[MeshMosaic](https://github.com/Xrvitd/MeshMosaic)与[None-to-All](https://github.com/ranrhuang/NAS3R)的资源说明对应到固定作者版本，补充MIT/AGPL根许可、文件来源和渲染器子模块版本，按组件列明访问范围。

- **2026-12-13**：补充[VRSketch2Shape固定评测入口](https://github.com/chenyizi086/VRSketch2Shape/blob/bd6af992427a0c3d0dabad58b2b65aa9fab5cbde/infer.py)的对角线/最长边坐标比较，以及[ShapeR固定评测入口](https://github.com/facebookresearch/ShapeR/blob/d4402f55dc698104c69aaa7b5dc5e2c8e03bacd6/evaluation/eval.py)的距离矩、bounds尺度和F阈值关系，用共同采样与明确变换组织评测对照。

- **2026-12-13**：补充[Gen3R固定作者版本](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/train_geo_adapter_pl.py)的SmoothL1、camera-token空间归约和KL分支权重，按论文目标与发布配置组织adapter及KL消融的对照。

- **2026-12-13**：基于[GeoStyle](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)的Poisson恢复和[BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)的样条拟合方程，补充局部形变响应、短序列秩条件及物理时长校准的比较协议。

- **2026-12-13**：补充固定作者版本的[BrepGaussian](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/BRep/surface_fitting_pipeline.py)交线支持与端点容差，以及[CADWorld](https://github.com/Zdong104/CADWORLD/blob/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a/adapters/cadworld/src/cadworld/task-template/tests/verifier.py)的多指标归约和诊断协议，细化几何闭合性、任务成功率与连续reward的对照条件。

- **2026-12-13**：补充固定作者版本的[MajutsuCity](https://github.com/LongHZ140516/MajutsuCity/blob/8cd8c9847f901f087f16e7993c869e1077bad5f5/utils/buildings_extract.py)布局计数与GeoJSON坐标，以及[NI-Tex](https://github.com/SII-Hui/NI-Tex/blob/20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83/hunyuanpaintpbr/unet/model.py)的batch监督分支和多视图噪声层级，细化建筑数量、几何尺度及材质训练的对照条件。

- **2026-12-13**：补充固定作者版本的[CRAG](https://github.com/ai4ce/CRAG/blob/dab3f2ed832cecc48aad236f3bb933cf93dd3b6c/source/utils/evaluation.py)指标归约与[MatLat](https://github.com/KAIST-Visual-AI-Group/MatLat/blob/a0ce5d359bb58cad503099d109955b1c88dbab05/mcgen/matdiff/training/flow.py)监督表示，按part/对象/point单位及time分组对齐评测和训练比较。

- **2026-12-13**：固定[ELITE作者实现](https://github.com/kaist-ami/ELITE/tree/58a7a71dc3e922f589f87882de46154594da0bc3)版本，补充epoch/批次预算、训练/评测帧边界、初始化checkpoint来源及PSNR/SSIM的mask与batch归约比较条件。

- **2026-12-13**：加入[ELITE作者实现](https://github.com/kaist-ami/ELITE)，补充真实/合成帧适配的源码参数，按帧划分、配置与完整适配预算比较头像重建。

- **2026-12-13**：补充[GIFSplat固定实现](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/anysplat.py)的quaternion解码、参数诊断量单位和固定证据/状态传递路径，明确论文残差定义与源码配置的比较条件。

- **2026-12-13**：补齐[OMGTex首稿提交时间](https://arxiv.org/abs/2605.25778)，与CVPR论文集月份分别记录；补充[GIFSplat冻结观测编码器](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/heads/observation_features.py)的归一化、特征阶段和固定权重比较条件。

- **2026-12-13**：核对[DuetCrafter v2](https://arxiv.org/abs/2612.06105v2)首面署名与版本日期，保留v1完整署名历史；固定[GIFSplat作者实现](https://github.com/terencepp/GIFSplat/tree/86009c8095cf20391dc3292f56671665fc391899)版本，补充prior相机与refinement开关的比较配置。

- **2026-12-13**：加入[MatSpray](https://github.com/cgtuebingen/MatSpray)作者实现入口，补充SVD材质监督的预处理配置，以及训练循环的视角选择、采样分块和预算比较条件。

- **2026-12-13**：加入[GIFSplat](https://github.com/terencepp/GIFSplat)与[OMGTex](https://github.com/XZT24/OMGTex)作者实现入口；补充residual refinement的配置开关和texture alignment示例配置，按branch、checkpoint及额外优化预算比较。

- **2026-12-13**：加入[Helix4D](https://arxiv.org/abs/2605.26109)的O-Voxel三阶段、首帧anchor与低频RoPE时间分配；补充[Anchor4D](https://arxiv.org/abs/2612.01125)的测地attention、component-aware motion VAE及tracker反馈，明确可变拓扑mesh序列与固定拓扑轨迹的比较合同。

- **2026-12-13**：加入[TouchDream](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)的生成触觉chart、对称先验组合及GT参考条件；补充[ShapeGen4D](https://arxiv.org/abs/2510.06208)沿表面追踪latent、共享噪声和跨token时间attention，区分16帧主表、8帧消融及几何/渲染测试总体。

- **2026-12-13**：加入[3D-Fixer](https://arxiv.org/abs/2604.04406)的fragment锚定、coarse-to-fine与ORFA，以及作者Nov26修订版的object归一协议；补充[Omni-3DEdit](https://arxiv.org/abs/2603.17841)的source/reference双流LoRA、角色/pose消融和edited-view到AnySplat的分阶段预算。

- **2026-12-13**：补充[Sculpt4D](https://arxiv.org/html/2604.21592v1)的对应点采样、共享VAE噪声及block稀疏temporal attention，和[NeuROK](https://arxiv.org/html/2605.30347v1)的形变CVAE、Active Subspace与latent动力学；对齐视频观测/静态形状条件、全网/attention FLOPs及8对象/105用户的评测单位。

- **2026-12-13**：补充[HiFi-BRep](https://arxiv.org/abs/2608.16485)的拓扑掩码、双峰邻接监督与STEP/kernel分层评测，和[BrickNet](https://arxiv.org/abs/2604.22984)的connector图程序、65536序列有效前缀测试及碰撞检测版本条件；区分作者论文配置与当前源码发布配置。

- **2026-12-13**：加入[BrepARG](https://arxiv.org/abs/2601.16771)的geometry/position/face-index统一序列、DFS/MAX-IDX-A拓扑排序和kernel恢复协议；对齐3000生成/1000参考/2000点、10次运行与top-p覆盖—有效率取舍，并列token采样、CAD实体和文件写出端点。

- **2026-12-13**：补充[VLM3D](https://proceedings.mlr.press/v306/bai26d.html)固定源码的logit/概率critic梯度与图像预处理条件，以及[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)的8192点归一化CD口径和各分支成功样本分母；将偏好梯度、条件几何误差与执行覆盖分别比较。

- **2026-12-13**：加入[Lyra](https://arxiv.org/abs/2509.19296)作者v1的显式Gaussian自蒸馏与[LucidLyra](https://arxiv.org/abs/2610.40495)几何/语义/实例联合解码；区分726视图融合、decoder/render时长、三个25场景评测和tube-IoU TrackPR协议，保留ADE20K条件生成及动态RGB的端点取舍。

- **2026-12-13**：加入[PixWorld](https://arxiv.org/abs/2607.05373) v1的渲染域flow matching、clean/noisy联合attention和π³结构监督；对齐1/2-view生成与4/8-view重建、10K序列受控消融和100 NFE/15秒基座配置，并列当前作者5B release的初始化与loss条件。

- **2026-12-13**：补充[FlashWorld](https://arxiv.org/abs/2510.13678) v1的双模式预训练、MV→Gaussian四步蒸馏及CMC消融；区分600提示评测、WorldScore随机帧协议、训练轨迹交集与H20/H100时间条件。会议身份按ICLR2026正式记录列示，方法和表值保留v1日期。

- **2026-12-13**：加入[Sat3DGen](https://arxiv.org/abs/2605.14984)的卫星条件tri-plane场、相对深度与密度先验，补充Seattle跨城市图像/米制DSM协议、单tile配准和透视监督消融；图像对、有效DSM样本与源码许可分别记录。

- **2026-12-13**：加入[LumiTex](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html)的共享照明条件、albedo/MR分支和几何引导LVSM补全；对齐133物体重光照协议、分阶段训练/推理成本及FID与LPIPS的取舍。

- **2026-12-13**：加入[Hunyuan3D-Buffalo 1.0](https://arxiv.org/abs/2608.02711)的理解—生成—编辑接口，区分8700万训练记录与资产数，拆开四选一人评、三选一规模消融及CLIP/VLM编辑条件比较。

- **2026-12-13**：加入[ScenDi](https://arxiv.org/abs/2601.15221)的原生Gaussian场景与2D视频级联，核对正式表中的Met3R、相机端点、RGB/depth等预算消融和重叠子体积计量。

- **2026-12-13**：加入作者确认CVPR2026录用的[3DrawAgent](https://arxiv.org/abs/2604.08042)，整理三维曲线控制点、对比经验库、按epoch比较的CLIP/AES结果，以及经验提取和单例推理的分项预算。

- **2026-12-13**：补充[Stroke3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html)的关节图条件、TextuRig与SKA-DPO，区分二维投影/完整mesh输入、108样本多种子评测及偏好分差的实例/类别取舍。

- **2026-12-13**：补充[3DEditFormer](https://proceedings.mlr.press/v306/xia26h.html)的双时刻源特征、3DEditVerse完整/可用mask子集及表面指标尺度，以及[DreamCS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)的mesh偏好分布学习、110prompt评测与mesh化预算。

- **2026-12-13**：补充[Easy3E](https://arxiv.org/abs/2602.21499)的体素流编辑、3D mask与46人偏好协议，以及[SceneTok/SceneGen](https://arxiv.org/abs/2602.18882)的共享场景token生成、200场景评测和生成/渲染分项预算。

- **2026-12-13**：补充经典[DreamFusion](https://arxiv.org/abs/2209.14988)的SDS/光照几何接口及[Magic3D](https://arxiv.org/abs/2211.10440)的coarse-to-fine表示切换；区分153与397条prompt总体、1191次偏好判断及跨硬件计时条件。

- **2026-12-13**：在既有8个Research Insights主题内补充[UniLat3D](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)条件encoder/FD evaluator、[NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html)相机配置、[BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html)geometry/patch匹配，以及[MatSpray](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html)材料融合与有效评价总体的比较条件。

- **2026-12-13**：补充[MatSpray](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html)材料通道融合、[Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)关节树与采样协议、[UniLat3D](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)正式Findings版本/条件encoder、[OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html)UV结构引导、[C3G](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html)空间注意力/容量预算及[FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html)视图形变/mesh导出比较。

- **2026-12-13**：细化[GIFSplat](https://arxiv.org/abs/2602.22571)可见性加权残差/迭代预算、[BrepGaussian](https://arxiv.org/abs/2602.21105)geometry/patch阶段与directional匹配、[TeHOR](https://hygenie1228.github.io/TeHOR/)接触激活/mesh端点及[ELITE](https://kim-youwang.github.io/elite)真实与生成监督/身份评价。

- **2026-12-12**：细化[Instruct-Particulate](https://arxiv.org/abs/2606.14699v1)query/part条件与joint fitting、[FreeScale](https://mvp-ai-lab.github.io/FreeScale)图选择的reference/覆盖目标、[NAS3R](https://ranrhuang.github.io/nas3r/)内参配置与Gaussian lifting，以及[RnG](https://npucvr.github.io/RnG/)source KV/target query/fusion预算。

- **2026-12-12**：细化[SARe++](https://arxiv.org/abs/2612.05199v1)几何/纹理分支训练属性与query预算、[CADMAGEDDON](https://arxiv.org/abs/2611.22563v2)surface gate/输出选择、[Nexus](https://doi.org/10.1145/3811344)edge/face评价端点，以及[CADFit](https://proceedings.mlr.press/v306/nehme26a.html)残差拟合与filter/search配置。

- **2026-12-12**：细化[IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020v2)的状态/STOP与计时端点、[Seed3D 2.0](https://arxiv.org/abs/2605.13862v1)的部件条件/分阶段预算与偏好总体，以及[LATO.2](https://arxiv.org/abs/2607.10623v2)的顶点条件/拓扑对照。

- **2026-12-12**：细化[Wayfarer](https://arxiv.org/abs/2612.04915v1)历史world保持/人评总体、[ContiStyle3D](https://arxiv.org/abs/2612.05511v1)双线性latent端点与定量覆盖、[Twinkle3D](https://arxiv.org/abs/2610.11685v2)OCR/过滤分母及[SAM3D-Part](https://arxiv.org/abs/2609.15639v1)mesh anchors与对应拟合/Stage1预算。

- **2026-12-12**：细化[DuetCrafter](https://arxiv.org/abs/2612.06105v1)接触配准/形变和阶段预算、[Workflow-CAD](https://arxiv.org/abs/2611.38444)工作流接口与运动评价、[BrickWright](https://arxiv.org/abs/2610.31651)验证分母/人工复核及[ArtiCAD](https://arxiv.org/abs/2604.10992)连接契约与记忆/回退比较。

- **2026-12-12**：补充[Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659)几何/规格与编辑双交付物评分、[CADWorld](https://arxiv.org/abs/2609.16251)持久原生状态和Finish口径、[SightCAD](https://arxiv.org/abs/2610.11954)选视图/生成器适配比较及[RA-CAD](https://arxiv.org/abs/2608.05714)轨迹级code/critique奖励与训练预算。

- **2026-12-12**：细化[TOPFlow](https://arxiv.org/abs/2611.37005)占据后验与[Rattan](https://arxiv.org/abs/2611.36991)离散插入的采样条件，补充[TopoRefine](https://arxiv.org/abs/2612.05606v1)候选支持、[Spe3DUp](https://arxiv.org/abs/2611.34141v1)分阶段加速、[Meshy T2](https://arxiv.org/abs/2607.28675)成功率及[BLIP-3D](https://arxiv.org/abs/2612.04855v1)编码器与材质评价协议。

- **2026-12-12**：补充[TRELLIS](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)双阶段flow的容量与采样条件、[MS3D](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)生成视图/GT视图协议及[L²-VSD](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)局部更新比较，细化法线、Gaussian和score蒸馏路线的评价单位。

- **2026-12-12**：细化[Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html)的投票、候选预算与跨视特征配对条件；区分[Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)的原始/调整后FID、采样步数和基础/人作类别集合，补充block分布指标。

- **2026-12-12**：补充[AnchorFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html)作者潜空间编辑实现入口与运行算子条件；细化[AR3D-R1/Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)的单阶段梯度、token权重、reward失败和同源评测单位。

- **2026-12-12**：补充[Seek-CAD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html)作者SSR资源入口、论文与发布数据的单位对应，以及修订轮次的编译覆盖/条件几何比较；细化[CAD-Tokenizer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html)的两类mask、任务间IR和人工rank比较条件。

- **2026-12-12**：细化[Mesh Silksong](https://arxiv.org/html/2507.02477v3)的边界/Euler压缩条件、词表与bits-per-face比较、量化前后数据单位，以及raw/fixed face、normal和截断输出的评价设置。

- **2026-12-12**：补充[Interp3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)的作者推理实现入口、Gaussian/GLB输出与导出条件；细化[LATO](https://proceedings.mlr.press/v306/zhao26bw.html)的边概率阈值、开放face恢复及训练目标比较条件。

- **2026-12-12**：补充[SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)的域间权衡、输入上界与运行配置，以及[WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)的alpha合成条件、层级样本单位和生成/渲染预算。

- **2026-12-12**：补充[Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)的候选排序归一化、pair再编码与margin权重，以及[Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)的评估器梯度聚合、语义家族划分和扩写成本对照。

- **2026-12-12**：补充[Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)的visibility筛选、时间颜色和逐asset动作评价，以及[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)的mask阈值、几何修复量测与noise控制对照。

- **2026-12-12**：补充[Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)的有限候选扩展、city内序列统计和局部约束评价，并校正[MajutsuCity](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)的SVC表列，明确point-control、可选VLM review与完整生成预算。

- **2026-12-12**：补充[Photo3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)的作者Code入口与正式单向patch/release greedy配对协议，并明确[ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)的visibility prior、progressive训练step成本和固定camera/best-view评价。

- **2026-12-12**：补充[MeshRipple](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html)的root有向边约束、offset与face独立采样、正式/release配置比较及context/window资源表与完整生成预算。

- **2026-12-12**：补充[M3DLayout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)的layout/room版本单位、共享augmentation及CLIP有效pair协议，并拆解[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)的depth-parent划分、shadow/mesh对照和实机检测与抓取条件。

- **2026-12-12**：补充[Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)的skeleton-to-SLAT权重传递、16³/64³插值消融、style编辑与decoded mesh检查，以及分阶段失败率/完整调用预算的比较条件。

- **2026-12-12**：补充[Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)的active-view backend、分阶段采样与object/query协议，以及[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)的UV support、camera/crop接口和版本题名；完善观测面、完整形状与功能预测比较。

- **2026-12-12**：补充[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)的层级draft/HF、共享顶点修正与验证步骤，细分draft yield、表级TPS分母、模型容量及完整mesh预算。

- **2026-12-12**：补充[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)的同latent双分支融合、条件与sampler配置，以及[PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)的分阶段训练、平方距离F1约定与object/scene输入条件；完善模型条件、指标和oracle比较协议。

- **2026-12-12**：补充[O-Voxel/SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)的稀疏残差、runtime硬件与透明材质导出条件，以及[TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)的局部平面距离、训练拓扑与原始mesh/转换目标分段比较。

- **2026-12-12**：补充[HOG-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)的deadlock/尺寸与retrieval协议、[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)的patch预算和geometry/texture消融、[Pano3DComposer](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)的camera/depth变换、固定scale refinement和paper/release配置对照；加入已核Extend3D作者实现入口。

- **2026-12-12**：补充[SceneSmith](https://proceedings.mlr.press/v306/pfaff26a.html)的物性/投影/对象保留与成本协议、[ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html)的训练schedule和SCALE分阶段计数、[MANSION](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)的core验证/多层任务端点、[SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)的scene与policy测试单位；加入已核SAGE作者实现入口。

- **2026-12-12**：补充[SAMT](https://proceedings.mlr.press/v306/wang26bf.html)的联合域适配/轮廓对齐消融、[GIFT](https://proceedings.mlr.press/v306/giannone26a.html)的采样分层与训练预算、[HiCAD](https://proceedings.mlr.press/v306/zhang26de.html)的冻结视觉编码器/输入构造及baseline设置、[SPADA](https://proceedings.mlr.press/v306/zheng26q.html)的固定测试协议、语言/约束难度分组和迭代预算。

- **2026-12-12**：补充[DoSs](https://proceedings.mlr.press/v306/liu26eo.html)的primitive预算/联合类别实验、[HIVE-3D](https://proceedings.mlr.press/v306/zang26c.html)的adapter训练/配准和运行预算、[CG-MLLM](https://proceedings.mlr.press/v306/huang26be.html)的训练样本与token预算、[3D MeanFlow](https://proceedings.mlr.press/v306/zhong26b.html)的匹配硬件计时/排列测试与detector gate条件；加入已核HIVE-3D和CG-MLLM作者实现入口。

- **2026-12-12**：补充[XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html)的采样树开销与拓扑指标、[FutureCAD](https://proceedings.mlr.press/v306/li26jd.html)的reward/评测分母、[TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html)的Jacobian正则与独立CT4D比较、[TIMI](https://proceedings.mlr.press/v306/cai26n.html)的ISG/SGU消融及多指标折中；对应首稿和版本沿革同步到逐篇分析。

- **2026-12-12**：补充[PhysForge](https://proceedings.mlr.press/v306/yang26cf.html)的KineVoxel序列接口与关节消融、[CRAG](https://proceedings.mlr.press/v306/jiang26ab.html)的双分支配置和数据分组、[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)的编码器训练/无歧义对照、[VLM3D](https://proceedings.mlr.press/v306/bai26d.html)的critic符号及native参考图/引导预算。

- **2026-12-12**：补充[IterCAD](https://aclanthology.org/2026.emnlp-main.1466/)的reward/observation接口、pass@2说明、完整分母与困难集协议，以及[SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html)的Dirichlet边界、深度补洞和模块级Replica2K评估；加入两篇已核作者实现入口。

- **2026-12-12**：补充[Split-and-scale](https://neurips.cc/virtual/2026/poster/153852)的occupancy与分块cross-attention、[StructParts](https://neurips.cc/virtual/2026/poster/153133)的优化器/MoE和同预算checkpoint、[MoCA](https://neurips.cc/virtual/2026/poster/153055)的flow时间方向与part批次单位、[Mesh BDF](https://neurips.cc/virtual/2026/poster/154136)的有向传播及分阶段推理预算。

- **2026-12-12**：补充[UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)的条件编码与逐表blending协议、[几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)的对称目标及作者代码、[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)的CHS系数与初始化复用、[Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)的随机冻结和一次性调参预算。

- **2026-12-12**：补充[WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)的navmesh归一化/对象条件序列、[NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html)的光照一致性损失、[NI-Tex](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html)的switchable损失与IQA视图设置、[DirectUV](https://neurips.cc/virtual/2026/poster/153147)的优化器、通道和去噪预算；分列输入条件及完整输出阶段。

- **2026-12-12**：补充[Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html)的相同步数分配与已观测区域评测、[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)的量化/归一化接口和作者代码、[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)的纯几何条件与材质比较设置、[Diff4Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html)的损失预算及CFG公式端点。

- **2026-12-12**：补充[BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)的优化器/损失预算与作者代码、[ActionMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html)的参考query/三种对齐协议与作者代码、[Nestwork](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)的关系场/学习率设置；[LaviGen](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html)补充累积场景和逐对象教师的梯度比较条件。

- **2026-12-12**：补充[LATTICE](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html)的query-jitter/标量预算、[LoG3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html)的优化器与局部/全局消融、[SILSA](https://neurips.cc/virtual/2026/poster/149726)的训练/50步采样设置和[SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html)的缝合分支与完整时间；区分token、通道、拓扑采样和测量batch。

- **2026-12-11**：细化[CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html)的实例输出mask与双学习率、[MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html)的20%增强/冲突条件、[CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html)的13L路由与MV-MSE分母，以及[Fast3Dcache](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html)的刷新配置、结构阶段预算和纠正消融。

- **2026-12-11**：补充分任务CAD训练预算和expert-level提示条件、LabBuilder场景联合成功界、MatLat的20视角分层与残差参数映射，以及TEXTRIX优化器/查询条件；新增[UniPart作者项目页](https://xfanhe.github.io/projects/unipart/)入口，区分方法示意与源码资源。

- **2026-12-11**：细化[MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html)、[FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html)、[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html)与[PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html)的输入几何、优化器、token/采样预算及指标单位；保留有符号法线、IoU反向结果和减步质量取舍，分开预印本修订日与正式PDF版本日。

- **2026-12-11**：新增[Twinkle3D](https://arxiv.org/abs/2610.11685v2)对象细节/normal/OCR评价与[SAM3D-Part](https://arxiv.org/abs/2609.15639v1)选中部件生成、dense XYZ对齐和token融合；区分平局偏好、筛选分母、oracle基线与Stage1成本。

- **2026-12-11**：新增[LATO.2](https://arxiv.org/abs/2607.10623v2)，比较分离的vertex/topology flow、sub-voxel offset、partwise容量与全顶点对连接成本。补充输入顶点来源、两张结果表的协议差异、顶点预算与实际输出计数，并保留v1/v2作者变化。

- **2026-12-11**：新增[Interp3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)的语义条件、SLAT结构对应与纹理token融合，补充57对三维变形协议、适配基线、hard子集反例及人评聚合条件。方法与数值以1月v1为所读版本，正式会议身份单独核验。

- **2026-12-11**：新增[Seed3D 2.0](https://arxiv.org/abs/2605.13862v1)，补充locality-aware几何VAE/两阶段DiT、统一PBR与VLM语义，以及part补全/可动suite。区分shape-only与textured偏好分母、真实测量与VLM物理先验，保留团队署名和贡献者层次。

- **2026-12-11**：新增ICLR 2026正式论文[Seek-CAD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html)与[CAD-Tokenizer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html)，补充SSR检索/逐步视觉反馈、编译覆盖与条件几何质量，以及primitive token/FSA和编辑意图评估。

- **2026-12-11**：更新[Instruct-Particulate](https://arxiv.org/abs/2606.14699v1)给定mesh的分部/关节恢复、kinematic输入预算、异质监督和密集query/几何拟合协议。区分image模式的外部几何生成、当前模块的结构恢复，以及关键姿态几何与连续运动/物理准备。

- **2026-12-11**：更新[RA-CAD](https://arxiv.org/abs/2608.05714)同policy执行后批评/改写、终局奖励与单轮消融条件，以及[ArtiCAD](https://arxiv.org/abs/2604.10992)connector先行装配、局部回滚/经验检索和judge/运动协议。按代码、几何、编译、关节和预算分别比较。

- **2026-12-11**：更新[CADWorld](https://arxiv.org/abs/2609.16251)原生文档/特征历史检查、Finish字段与GUI/terminal预算，以及[IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020)修订/停止监督、阶段消融和终局code回溯。将观测状态、几何、执行和原生流程成功分开比较。

- **2026-12-11**：更新[BrickWright](https://arxiv.org/abs/2610.31651)的typed connector、碰撞/支撑验证和逐次修订，以及[SightCAD](https://arxiv.org/abs/2610.11954)的候选子集选择、分阶段训练和真实/canon协议。明确有限512提示最终有效率、valid@k、36候选图的获取预算，以及共同适配与policy-neutral收益。

- **2026-12-11**：更新[CADMAGEDDON](https://arxiv.org/abs/2611.22563)的目标mesh命名测量、残差选择与GT最佳预算曲线，以及[Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659)的几何/规格门控、连续奖励与固定快照比较。区分既有形状恢复与生成评估、均值奖励与Pass@1、零奖励与执行异常。

- **2026-12-11**：更新[Workflow-CAD](https://arxiv.org/abs/2611.38444)的工程动作、闭环消融与机制运动评估，以及[Spe3DUp](https://arxiv.org/abs/2611.34141v1)的条件轨迹蒸馏和解码/QEM加速。分列一次性计划与闭环、采样运动与连续碰撞、单阶段倍速与匹配后处理的全链倍速。

- **2026-12-11**：更新[TOPFlow](https://arxiv.org/abs/2611.37005)的完整占据后验、分因子温度与独立报告集，以及[Rattan](https://arxiv.org/abs/2611.36991)的跨深度CTMC/稀疏边插入。明确开发128/报告256对象、DenseMesh库存222/共同评测195，以及顶点/连接/完整mesh成本和指标。

- **2026-12-11**：更新[DuetCrafter](https://arxiv.org/abs/2612.06105v1)的接触区对齐、ARAP与全流程计时，以及[ContiStyle3D](https://arxiv.org/abs/2612.05511v1)的载体相关调色和双线性控制。明确16资产/4视图、120生成三元组/10量化三元组/1内容，以及内部网格与角点恢复的不同比较条件。

- **2026-12-11**：扩充[TopoRefine](https://arxiv.org/abs/2612.05606v1)的顶点数量/坐标修正与参考连接评估，以及[SARe++](https://arxiv.org/abs/2612.05199v1)的query对齐纹理和装配奖励后训练。对照Euler/T-F1/NME、GT-count/预测count、不同纹理控制与完整装配协议。

- **2026-12-11**：扩充[UniLat3D](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)联合latent/稀疏解码及[Wayfarer](https://arxiv.org/abs/2612.04915v1)世界条件/检查修复比较；区分Findings版mesh计时、FlashAttention-3、同相机/同距离协议与重复人评单位。

- **2026-12-11**：扩充[ProlificDreamer](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html)的粒子/LoRA与分阶段蒸馏、[L²-VSD](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)的一阶lookahead比较。区分teacher图像FID、有效CFG系数、提示/视图/粒子单位和单步/全流程预算。

- **2026-12-11**：扩充[DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)的RGB扩散/共享Gaussian与[MS3D](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)的层次SDF重建比较；区分累积消融、GT/生成视图、外部前端成本及后续作者重实现。

- **2026-12-11**：更新[Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)的静态mesh关节结构恢复及[Hi3DGen](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html)的法线桥接。比较条件来源、匹配惩罚、运动端点、法线数据配方和实际几何证据。

- **2026-12-11**：扩充[HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101)的训练bank/VAE结构条件及[Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)的原生block扩散比较。明确1-NNA距50%的方向、chunk计数来源、render FID与人评的统计单位及完整采样成本。

- **2026-12-11**：更新[MoCA](https://neurips.cc/virtual/2026/poster/153055)的组件全token/压缩上下文路由及[CADFit](https://proceedings.mlr.press/v306/nehme26a.html)的残差程序拟合；区分实例mask、单forward时延、目标几何恢复与候选筛选/搜索配置。

- **2026-12-11**：更新[StructParts](https://neurips.cc/virtual/2026/poster/153133)的局部/全局坐标交替及[Mesh BDF](https://neurips.cc/virtual/2026/poster/154136)的连续连接场。分别比较GT布局、预测scaffold和生成dense参考，给出匹配预算、扰动与顶点重建条件。

- **2026-12-11**：扩充[TRELLIS/SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)的双语方法、指标与发展脉络，比较稀疏结构/局部两阶段生成、三种decoder、空间/通道消融和表示条件；CVPR2025作为经典单列。

- **2026-12-11**：更新[TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)的DMC监督和图像条件生成；将[RnG](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html)在相关重建专题比较源KV复用、新视图RGBD及观察身份补全，分别记录锐边、全表面和完整融合预算。

- **2026-12-11**：更新[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)的分层推测/顶点修正和[MeshFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html)的连续连接生成；按接受产量、真实参数、批量计时、阈值方向及补洞开关比较。

- **2026-12-11**：更新[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)的匹配图文条件桥接消融及[O-Voxel/SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)的原生材质、空间压缩和预算控制；按唯一资产、表面范围、硬件与实际输出分辨率比较。

- **2026-12-11**：加入[FullPart](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html)的逐部件64³网格与全局中心/角点编码；区分局部几何容量、布局条件、30大部件训练选择和完整生成成本。

- **2026-12-11**：更新[OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html)的规范UV/landmark引导与[FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html)的view-index形变/共享UV；两篇在相关重建专题比较，明确观察身份、几何输入、渲染协议和完整成本。

- **2026-12-11**：更新[PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)的城市地面/对象联合latent与[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)的深度模板对齐资产流水线；区分重建/生成、参照分布、模板兄弟与仿真/实机分母。

- **2026-12-11**：更新[Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)骨架到SLAT组合与[M3DLayout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)文本到OBB生成；分开模块失败、渲染分布、对象密度和资产/划分版本。

- **2026-12-11**：增加[LATO](https://proceedings.mlr.press/v306/zhao26bw.html)的VDF/T-Voxel及[Mesh Silksong](https://arxiv.org/html/2507.02477v3)的分层矩阵压缩与AR生成；比较结构条件、三角恢复、修复开关和实际输出预算。

- **2026-12-11**：扩充[Meshy T2](https://arxiv.org/abs/2607.28675)的连续顶点/半边后继与预算条件，以及[Nexus](https://doi.org/10.1145/3811344)的八叉树/拓扑分解；按图生/retopology、AE/生成、前沿预印本/TOG期刊分别比较。

- **2026-12-11**：扩充[Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)的RGBD形状/功能补全与主动view预算，以及[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)的物体/相机联合生成；将完整形状、可见面、功能热图和scene配准按协议分开。

- **2026-12-11**：扩充[ShapeR](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html)的度量点/图像/caption形状生成与178对象参考协议，以及[GIFSplat](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html)的共享head与DIFIX残差；区分完整对象生成、既有scene重建及论文/release评估单位。

- **2026-12-11**：扩充[WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)的新尺度surfel和生成/渲染预算，以及[FreeScale](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html)的viewgraph数据增广；将已有scene的NVS训练数据与新3D内容生成分开，保留LPIPS与时长取舍。

- **2026-12-11**：扩充[MajutsuCity](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)的layout–height/资产/材质分解，及[Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)的并行街区和关系扩展；新增城市生成比较洞见，区分2D分布、视觉排序、有限扩展稳定性和几何/功能端点。

- **2026-12-11**：扩充[Pano3DComposer](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)的局部/世界坐标对齐与伪几何监督，及[SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)的去遮挡/pose解耦；区分GT几何消融、开放域收益/室内代价、发布版模型配置及按物体计时。

- **2026-12-10**：扩充[GaussianZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html)的深度对齐SR与分层高斯，及[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)的patch耦合、under-noising和向量场优化；区分4倍参考/高倍无参考、几何/外观取舍及冻结模型的逐输入成本。

- **2026-12-10**：扩充[Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html)的几何/外观联合latent与teacher监督，及[HOG-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)的支撑层级和分轴力优化；分开点云精度/覆盖、净力残差/单项约束、生成/编辑延迟。

- **2026-12-10**：扩充[MANSION](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)的跨层core/邻接约束与任务场景编辑，以及[SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)的视觉–物理反馈和策略数据协议；新增作者SAGE-10k资源入口，区分建筑/房间/演示单位、静态稳定与任务成功。

- **2026-12-10**：扩充[MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html)的局部采点/量化与边界拼缝，及[PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)的逐实例pose–mesh生成；分开点预算、oracle感知、对象/场景端点及源码变换约定。

- **2026-12-10**：补充[Photo3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)的合成四视图/单向patch监督与[ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)的训练可见分组，区分纹理观感、推断可见先验、最佳视角指标与收敛步数。

- **2026-12-10**：扩充[Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)的词梯度增强监督与[Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html)的生成时规划/修正比较，加入教师成本、语义族隔离及图生几何端点。

- **2026-12-10**：扩充[Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)与[Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)的分阶段奖励/偏好回传比较，保留同源困难集、离线一轮回路和末阶段单独优化可退步的条件。

- **2026-12-10**：加入[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)的体积先验/3D加噪精修与[AnchorFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html)的近似噪声锚编辑；补充2,232图体积指标与100任务编辑协议，区分形状紧实度、目标图相似度和未编辑区几何保持。

- **2026-12-10**：加入[Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)的域bias、分阶段适配和纹理/重投影协议；比较拟真训练池、筛选照片参照与几何一致性的不同指标。

- **2026-12-10**：扩充[TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html)与[ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html)的相关重建专题：比较观察实例、生成先验与测试时适配，新增接触/碰撞/身份端点和每图、每身份成本。

- **2026-12-10**：扩充[几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)和[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)：对照Jacobian/cage与MANO/骨架/轮廓三条几何约束，补充局部编辑、人评单位、SDS消融及完整优化成本。

- **2026-12-10**：扩充[DirectUV](https://neurips.cc/virtual/2026/poster/153147)与[UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)的完整中英方法、实验与数据比较；新增同条件坐标注入、GT参照接缝指标、软粗纹理条件和补全融合协议，分别记录训练及去噪成本。

- **2026-12-10**：加入[Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)的特征级轨迹监督与逐对象4D优化；补充NaTex原生颜色场和NI-Tex跨帧PBR/UQ的完整中英分析，区分材质真值、点/视图和运动强度单位。

- **2026-12-10**：加入[Diff4Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html)的显式动态场、尺度锚点及分组相机评测，以及[WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)的navmesh条件、枢纽分解和逐物体增强；补充动态/布局协议与数据入口。

- **2026-12-10**：加入[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)的关节蓝图、条件部件生成与范围修整比较，以及[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)的连续颜色场、点采样预算与独立重建/生成评测；补充部件和材质协议。

- **2026-12-10**：新增[重建监督与结构化几何恢复](docs/reconstruction-supervision-geometry-recovery.md)，对齐相机/权重/人工面片条件、方向匹配和表面/曲线指标，并整理邻近重建专题。

- **2026-12-10**：新增[观测点、绘制顺序与条件保真](docs/observed-points-stroke-order-protocols.md)，区分GT派生点/单图估计、参考吸附/自由草图和采样/对齐预算。

- **2026-12-10**：新增[布局状态、图条件与可行性指标](docs/layout-state-feasibility-protocols.md)，对齐给定资产/图拓扑条件、碰撞分母和walkability，区分展示修整与原始评测。

- **2026-12-10**：新增[装配、时间对应与运动评测](docs/assembly-temporal-motion-protocols.md)，区分缝装配/固定连接/运动对应、逐帧与全局对齐，保留全链成本和对象级失败。

- **2026-12-10**：新增[Latent容量、拓扑监督与评测总体](docs/latent-capacity-evaluation-contracts.md)，区分局部扩容/跨轴监督/统一条件；补充200几何与199材质、交换对和人评单位。

- **2026-12-10**：新增[几何支撑、分辨率与缓存预算](docs/geometry-support-cache-budgets.md)，对齐粗支撑、重建/生成总体、局部块与阶段吞吐；852条件按71对象分组。

- **2026-12-10**：新增[纹理参考路由与评测条件](docs/texture-reference-routing-protocols.md)，对齐实例分配、生成/rendered条件、attention阶段和完整预算。

- **2026-12-10**：新增[材质通道、对应与属性查询](docs/material-correspondence-field-protocols.md)，对齐PBR通道、分布/一致性指标和生成/逆渲染接口。

- **2026-12-10**：新增[几何监督与可检查状态](docs/geometric-supervision-checked-state.md)，对齐目标条件损失、组件消融、布局接受规则与导航分母。

- **2026-12-10**：新增[部件几何、对应与关节协议](docs/part-structure-kinematic-protocols.md)，对齐整体/部件指标、未匹配惩罚、去噪预算及静态/运动端点。

- **2026-12-10**：新增[网格解码、上下文与预算](docs/mesh-decoding-context-budgets.md)，对齐顶点/面token、占据条件、距离总体与稀疏attention交叉点。

- **2026-12-10**：新增[场景可行性与装配契约](docs/scene-feasibility-and-contracts.md)，明确物理阈值、对象比例/体积单位和自测/基准测试的区别。

- **2026-12-10**：新增[CAD意图、基元定位与评测人群](docs/cad-intent-and-grounding.md)，对齐澄清条件、操作数执行、距离约定和指标有效分母。

- **2026-12-10**：新增[反馈、实例引导与CAD验证数据](docs/feedback-and-guidance.md)，比较mask/critic梯度、离线验证监督及分母和预算。

- **2026-12-10**：新增[采样、适配与形变预算](docs/sampling-adaptation-deformation.md)，明确采样接受/拓扑指标、联合适配和几何正则机制。

- **2026-12-10**：新增[交互资产与场景证据比较](docs/interactive-scene-evidence.md)，对齐属性/关节监督、部件耦合消融、覆盖与全链成本。

- **2026-12-10**：新增[几何块、一步输运与逆向CAD比较](docs/modeling-and-inverse-protocols.md)，对齐token/batch、proposal与绝对尺寸验收；补充对应科学分析。

- **2026-12-09**：新增[可编辑控制与完整评测人群](docs/controls-validity-populations.md)，明确无效CAD分母、基元状态字节和局部细化的IoU/时间代价。

- **2026-12-09**：新增[拓扑目标与多模态条件比较](docs/topology-targets-conditioning.md)，对齐GT/生成参照、表面/锐边指标及同信息量桥接消融。

- **2026-12-09**：补充[紧凑状态与预算](docs/compact-state-budgets.md)，对齐稀疏压缩单位、源KV缓存、前馈/TTO和渲染/全链边界。

- **2026-12-09**：补充[网格拓扑与速度比较](docs/mesh-topology-speed.md)，区分邻接阈值约定、压缩连通性、草稿预算和batch平均耗时。

- **2026-12-09**：补充[部件生成比较](docs/compositional-generation.md)，区分完整/压缩组件通信、GT布局与预测脚手架、单次前向与全链预算。

- **2026-12-08**：整理原生表示、部件交互、CAD验收、材质与场景生成的分类索引及实验对照。

## Research Insights

### 1. 表示与几何监督

- **压缩单位与最终表面**

  [O-Voxel/SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)直接监督几何与材质并以稀疏残差压缩，[TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)用DMC目标建立mesh-level对应。固定原始资产和体素尺度，分别量化转换目标误差、预测拓扑误差、内部/外部表面、锐边和透明材质导出；同时记录实际token、退档分辨率及预处理/生成/导出耗时。这样可区分监督对齐、容量压缩与最终可用性带来的收益。

  [LATTICE](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html)的8192×64为524288 latent标量，[SILSA](https://neurips.cc/virtual/2026/poster/149726)的384×512为196608；前者带粗结构支撑，后者用多轴slice和体积decoder。[LoG3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html)按激活UBlocks改变序列长度。比较表示效率时同时固定输入证据、latent通道、表面提取分辨率与采样步；报告token数、latent标量、峰值内存、拓扑/几何误差及完整输出时间，让序列长度与全链预算各有对应量测。

  [SC-VAE](https://arxiv.org/abs/2512.14692v1)分别量测内部与可见表面，保留MD/CD的10^6显示尺度，并区分空间压缩和token压缩单位。 16倍空间下采样和9.6K token的306K维latent各有单位；512 Sketchfab全表面F1 0.613与1024 SparseFlex 0.684按分辨率比较。Table1 decoder0.301秒、A100完整1024³约20秒与H100源码说明17秒分开；cascade触发49152-token预算后需汇报实际分辨率。 其前身[TRELLIS/SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)从150视图聚合学习64³稀疏格的8维局部latent，先用Gaussian训encoder再独立训练RF/mesh decoder；与原生O-Voxel比较时固定表示监督、结构/局部两阶段和实际decoder。Toys4K图生FD9.35/2.03来自Large，XL对应列为空；latent64³×8与32³×64的比较同时对齐空间、通道与token预算。

- **集合顺序与条件来源**

  [DoSs](https://proceedings.mlr.press/v306/liu26eo.html)把primitive按体积规范排序，[CG-MLLM](https://proceedings.mlr.press/v306/huang26be.html)给block内geometry token共享position index，[3D MeanFlow](https://proceedings.mlr.press/v306/zhong26b.html)用invariant shape prior和equivariant pointwise velocity。比较时固定输入、noise和decoder，对primitive/point/token分别置换，检查输出几何及条件信息是否相应保持或同步置换；先做集合匹配再比较token参数误差，可把表示顺序敏感性、拟合多解性和真实几何退化分开。

  [HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101)把局部Hilbert质量序列与全局广义维数分别送入瓶颈attention和AdaLN；推理train-bank与VAE条件分开。Chair VAE的1-NNA50.25/48.42更近50，但COV54.32/54.83低于TopoDiT56.67/57.12，bank覆盖率57.62/57.98另有优势。固定条件来源、归一化、参考split和EMD分组后，再比较空间序列、质量统计与瓶颈各自贡献；点云分布、显式孔洞和mesh拓扑分别评价。


[![把平均速度训练与一步采样分别计量](assets/figures/meanflow3d-fig-03.png)](assets/figures/meanflow3d-fig-03.png)

**把平均速度训练与一步采样分别计量。** 3D MeanFlow图3完整保留训练与一步采样两个面板。训练结合速度MSE和形状Chamfer约束，采样从噪声状态执行一步更新；条件补全再接入局部输入。比较采样步数、训练目标成本、点数和完整生成时延，检测应用另计选择与后端预算。

图3 · Haowen Zhong et al. · [Paper](https://proceedings.mlr.press/v306/zhong26b.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **联合生成状态**

  [UniLat3D](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)将空位补零后压成联合dense latent，单flow后仍执行占据剪枝与GS/mesh解码。分离dense VAE的FD52.98对联合47.68，PSNR34.67/34.80近似；TRELLIS扩至1.81B仅到52.20，宜同时固定表示、容量与监督。正式GS普通attention8/5秒、FA3同3秒，mesh32/21秒；首面Findings版和早期19页mesh36秒各用其版本条件。

  [UniLat3D](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)的conditioning encoder与FD-DINOv2 evaluator各有配置接口。reference pipeline按pretrained image_cond_model选择DINOv2/v3，入口50steps/CFG5可作配置参照；比较正式Findings表的latency时，同时固定condition encoder、sampling、attention实现和GS/mesh输出。

  [PixWorld](https://arxiv.org/abs/2607.05373)将flow matching直接作用于Gaussian渲染RGB，clean/noisy流在合并token上共同attention，以冻结π³特征为结构监督。论文1.044B从零训练，10K序列、30K步同设置消融的完整/移除geometry项PSNR为19.12/17.99、AUC@5为0.642/0.562，I2V subject为0.972/0.973；保留各端点取舍。1-view生成与4/8-view重建分开；π³同时参与训练critic与相机评估，加入独立估计器和几何真值可量清结构收益。A100基座配置15秒、8关键帧、100 NFE，与FlashWorld的10秒、24帧、4 NFE按分辨率与视图预算比较。当前作者5B Wan转换release另按初始化、geometry开关、数据和NFE对齐，官方7指标WorldScore与作者随机帧6指标协议分别记录。

  [Lyra](https://arxiv.org/abs/2509.19296)冻结视频teacher，以6×121视图共同蒸馏显式Gaussian decoder；同一Lyra OOD设置的完整/移除联合融合PSNR为24.77/17.73，decoder为3213 ms，剪枝后render为18 ms，各阶段预算分别量。[LucidLyra](https://arxiv.org/abs/2610.40495)进一步写入128维语义、12维对象和4维部件特征，在三个各25场景的生成视图评测中联合测外观与分组。静态SDG的mIoU为64.1，输入图语义锚定后67.9；ADE20K条件生成的TrackPR25由29.7到28.5，保留语义与实例端点取舍。TrackPR按标注thing区域的tube IoU作一对一匹配，再乘precision与recall，11阈值均值体现跨观察分组。teacher预处理1580 A100 GPU-days与投影16、decoder80 GPU-days分项列出，生成完成视图、实拍三维真值与仿真碰撞契约分别检验。

  [BrepARG](https://arxiv.org/abs/2601.16771)把geometry、bbox位置和face邻接合为序列，face/edge block各11/12 token，总长度11F＋12E＋3；用共享VQ codebook与2048级坐标量化保留各类信息。固定edge排序时，RAND→DFS face排序使DeepCAD Valid由67.92到87.60；实体仍经端点聚类与CAD kernel sew恢复。top-p从0.95到0.6时，COV76.10→63.50、Valid82.85→90.25，覆盖与有效率按相同3000生成、1000参考、每模型2000点和10次运行比较。另报token终止率、kernel实体通过率与STEP/STL保存率，并按真实生成尝试数核分母，可量清序列先验、几何恢复和导出过程各自的收益。

  局部关系约束与全局几何有效率可分层比较。[HiFi-BRep](https://arxiv.org/abs/2608.16485)以Topo-Mask和每edge双峰邻接监督联合解码geometry/topology；DeepCAD STEP可导出率90.38%、严格有效率72.20%，相差18.18个百分点，端点合并、loop和kernel trimming各有独立作用。[BrickNet](https://arxiv.org/abs/2604.22984)将connector关系写成可执行装配图；8B nucleus采样的graph连接有效前缀均长97.0步，collision均长18.7步，pose表示对应20.1步。统一65536序列、每序列100部件与checker版本后，分别比较连接、碰撞、可解析率和重采成本，可定位关系先验的收益与几何检验的成本。

  [DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)每步在RGB噪声与共享Gaussian渲染之间耦合，多视角一致性来自共同3D状态。GSO累积消融PSNR17.63→20.57→20.94→21.73→22.07依次加入扩散、分布损失、混训与RPPC，按相同既有模块比较增量。单位射线的RPPC/Plücker可相互换算，固定射线、归一化和相机范围后测学习偏置；同时补测隐藏面和mesh，5.8秒另加文本前端，后续重实现单独计时。

- **多尺度与法线接口**

  [MS3D](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)让多尺度图像特征与逐层占据/SDF细化对齐，以全局Transformer和局部稀疏卷积处理粗布局与细节。GSO主单图流程PSNR20.54、F-score0.979；GT有位姿视图消融完整模型34.08、DINO32.10、单尺度SAM30.16。将前端生成误差、真实多视图重建、表示/监督消融分组，可以定位几何收益来自输入还是后端；低于5秒重建和低于1秒纹理分别计量。

  [Hi3DGen](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html)将RGB→法线→几何拆成可比较接口，合成域只微调加噪流，再在线解码clean latent渲染法线。NE/SNE21.837/26.628对去DetailVerse22.209/28.324，测法线估计增益；最终3D几何证据另看22视角与用户研究。固定法线条件、合成数据和在线正则逐项消融，同时报采样/解码成本、伪细节及可见/隐藏表面准确率。


### 2. 原生网格、拓扑与生成效率

- **连接恢复与提取**

  [MeshRipple](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html)用BFS frontier决定root，再以反向共享边限制新face，NSCA通过compressed、selected和local三路历史提供context。固定量化、root sampling、干预开关和cache路径，分别测edge attachment、面积大于零、边界/自交以及完整生成耗时；对相同context/window比较显存与kernel时间，可识别稀疏注意力的长度转折点和局部几何约束各自的收益。

  [MeshFlow](https://github.com/facebookresearch/meshflow)以显式阈值和提取阶段把连续邻接转成mesh；用已知正负边核对分数方向。 [Meshy T2](https://arxiv.org/abs/2607.28675)用NULL后继表达开放fan，以existence槽预算控制顶点；闭合genus0的F=2V−4与一般F=2V−2χ−B分开，语义part另测。[Nexus](https://doi.org/10.1145/3811344)先按9bit八叉树生成顶点，再以边约束三环face候选；比较连续/量化顶点、半边定向/面积indicator及后处理。6s图生、3s高模retopology和约60s各自模型预算分组，AE连接F1与生成有效性各自量测。 点云条件主表CD2.45/HD6.40/1.2秒与FastMeshV4K4.05/10.22/6.60秒采用batch均值，输出顶点710.8对1040.6。精确连接先校准Eq2的d≤τ与loss/源码d>τ；主文k<5补洞和固定release默认关闭修复分别量测，另报edge F1、孔洞与翻面。 [Mesh BDF](https://neurips.cc/virtual/2026/poster/154136)另训连接场VAE/flow并复用冻结形状/材质先验；0–40K组CD0.123对MeshRipple15.584参照同一TRELLIS.2 dense表面，AR点云与BDF额外shape latent的信息接口分开。结合输出face预算、顶点F1和原始物体参照，可区分几何保持、连接恢复与图生准确率。

- **顶点与连接的生成分工**

  [LATO](https://proceedings.mlr.press/v306/zhao26bw.html)把表面三顶点位移送入latent，再由vertex/edge解码；[Mesh Silksong](https://arxiv.org/html/2507.02477v3)以层内/层间矩阵组织AR token。固定几何条件后，分别比较顶点量化、边到face的表达、raw/fixed输出与全链成本。三环恢复需额外区分开放face，manifold修复会删除/补入face；约.22 token压缩和几何误差、语义part可编辑性各有端点。

  [TOPFlow](https://arxiv.org/abs/2611.37005)以255占据后验的精确均值驱动连续flow，数量/粗分配/细布局温度在同后验上分别变换。独立256对象中，000对111的DCD差−0.05853、95%区间[−0.06577,−0.05118]；联合调温J对000差−0.000274、区间[−0.002533,0.002061]跨零，J仍有较低mesh CD2.29对3.01。将顶点布局、最终连接和调参泛化分别测量，保留固定后验性质与轨迹终点的区别。

  [Rattan](https://arxiv.org/abs/2611.36991)以剩余子树规模学习跨深度增长强度，再以两端强度×pointer插边。Uniform/breadth-first的顶点5.15/3.49秒和CD1.46/1.75刻画预算权衡；GT连接F1与预测顶点mesh质量各设端点。DenseMesh222例中BPT失败27例，Table1共同195例，成功率和条件质量分列；tau-leap均值准则舍去方差，3-clique还需面筛选/朝向与流形评估。

- **拓扑细化与保真参照**

  [TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)通过DMC目标对齐建立显式几何监督；同时保留重网格失真和GT拓扑训练条件。 [MeshMosaic](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html)通过每patch512³量化和16,384点输入扩展原生三角生成，边界GRU与整体点云提供局部/全局条件。匹配整物体与每patch的采样预算，分别测接缝、远距离对称与GT几何；ShapeNet F1改善同时HD/ECD可退步，artist拓扑与可动语义部件保持独立端点。 Table2的TopoBench锐边F1 0.932提高时CD1.882仍差于1.840；DMC重网格目标、GT topology/pruning和单形状过拟合消融分层。图像条件FID42.48/KID4.63是独立生成端点，局部attention74GB→3.8MB按模块计量，全模型峰值单列。

  [Mesh BDF](https://arxiv.org/abs/2606.31777)对生成稠密参照测量保真；结合原始资产精度和条件信息量判断整链质量。

  [TopoRefine](https://arxiv.org/abs/2612.05606v1)共享全局latent预测局部数量与坐标，再从修正顶点生成连接。TaoFlowForge CD从3.368经固定数量修正3.287到完整3.138；MeshFix Euler0.860伴随CD31.590，故将几何、T-F1、数量和NME联合测量。MeshFlow T-F1@0.01为5.622→5.700、NME11.220→12.070，参考连接与流形各有端点。固定输入占据单元、GT-count训练/预测count推理及配对参考后，再检验数量修正的泛化。

- **草稿验证与有效产量**

  [FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)的face/point/coordinate草稿通过多层级与KV交互，共享顶点修正后再验证。同H20下，1B骨干设置的98.6→180.4 TPS伴随总参数1.1→1.6B；0.5B设置的CD为0.137→0.140。27/27草稿得到114.4 TPS，18/15得到180.4 TPS，体现草稿长度、接受产量与验证开销的共同作用。

  [XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html)同样把接受token产量与验证成本连起来。固定backbone容量、坐标量化、reference条件和目标mesh大小，记录proposal、局部verified yield、连续接受前缀及最终new tokens/pass；按各表原始TPS计算同分母速度比。将共享顶点修正、验证和cache计入完整对象时延，并联合报告表面误差、封闭/流形比率，可量清长草稿的计算利用率与小模型的几何代价。


[![沿骨干、草稿头与验证链解释生成加速](assets/figures/xspecmesh-fig-02.png)](assets/figures/xspecmesh-fig-02.png)

**沿骨干、草稿头与验证链解释生成加速。** XSpecMesh完整框架展示LoRA骨干、D个cross-attention解码头及最终detokenization。第d头预测第d+1个后续token；草稿接受和重采样由骨干验证。以相同条件、mesh长度和质量门槛比较接受率、有效产量、总时延与训练开销。

图2 · Dian Chen et al. · [Paper](https://proceedings.mlr.press/v306/chen26dn.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **逐阶段计算预算**

  [Spe3DUp](https://arxiv.org/abs/2611.34141v1)在相同图像、粗几何与起点下拟合teacher区间终点。DMD改用teacher粗形后CD29.1→15.9揭示上游误差，固定粗形FTD15.4再检验refiner。采样阶段10.0/19.9倍加速仅产生2.7倍全链；解码/QEM共同优化后，对原teacher7.7倍、匹配处理5.9倍。以分阶段同硬件计时、同目标面数和训练GPUh报告轨迹保持与交付成本。

  [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html)用表面占据支架限制顶点支持域，[FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html)缩短主Transformer面序列但面内仍有9坐标预测；[PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html)每部件重复去噪，[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html)在整体后逐part生成双坐标latent。固定输入mesh/点/法向/占据条件，再分别报主AR步、面内步、每块去噪和全链时间；整体CD也需配部件对应/边界与固定姿态评价。


### 3. 部件组合、编辑与动态几何

- **局部坐标与整体装配**

  [StructParts](https://arxiv.org/abs/2610.21850)以局部坐标生成小部件、共享坐标组织装配，分别评估对应部件和组装形状。 其局部128³/全局512³坐标与21层交替attention微调整体先验；GT-layout part CD0.107对同预算X-Part0.169，但预测scaffold整形状CD0.045对发布版0.043。比较时同时固定scaffold来源、part归一化和训练预算，再用保留表面位移及接缝评价latent编辑。 脚手架评测同时纳入GT布局、预测布局和自然失败案例。

  [FullPart](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html)给每个部件独立64³网格，以中心和8角点编码真实尺度，2048³用于全局坐标地址。固定布局比较Part-CD，再独立测预测布局与组装误差；训练取30个最大框，需把小部件覆盖和多轮重复率连同精度汇报。8 A100的96/144/144小时阶段预算与编辑冻结latent的表面/接口漂移分别比较。

  [Pano3DComposer](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)把生成物的局部形状与全景的世界坐标分开，用GT mesh/depth离线拟合生成物的伪变换，再学前向对齐；C2F用估计深度残差固定尺度细化。[SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)让rotation看canonical条件、translation/size看scene条件，去遮挡后调用物体生成器。比较先固定生成器/GT或预测几何：开放数据使开放CD0.1538→0.0285，但室内0.0381→0.0470；bbox IoU与表面CD可呈相反变化，姿态准确还需独立碰撞/任务端点。

  [ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)先用离散关节蓝图固定部件关系，再让XPart合成几何；比较时固定上游mesh，分别测布局、关节轴和范围修整。主表按7类别宏平均，77对象的主测试与144对象消融保持各自总体。 [Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)在已有mesh上恢复运动树，与新part几何生成分开；完整mesh可访问隐藏内部面。Lightwheel连通细化提高mIoU0.576/gIoU0.332，但最大展开OC0.009对原始配置0.008，分部、运动几何和全路径碰撞分别测量，记录特权提示/范围、采样密度及树导出profile。

- **交互路由与采样约定**

  [MoCA](https://arxiv.org/abs/2512.07628)把细粒度交互与压缩全局上下文结合，以固定预算消融分别检查两个通道。 32组件global attention为79ms对142ms，但单forward总1894ms对2018ms，routing另36ms；4组件总180ms对146ms。保持每part1024token及H20条件，分别核全采样与decoder成本。场景7通道含实例mask，融合CD与part语义对应分开；[CADFit](https://proceedings.mlr.press/v306/nehme26a.html)则以给定mesh/残差为目标恢复程序，Hard IoU0.662与image链0.380分别评价，先验开关和搜索策略固定后再比运行时。

  [StructParts](https://neurips.cc/virtual/2026/poster/153133)的Zt=tZ0+(1−t)noise、速度Z0−noise，与[MoCA](https://neurips.cc/virtual/2026/poster/153055)的Zt=(1−t)Z0+t noise、速度noise−Z0统一到同一时间坐标。两者通过t→1−t和速度取负对应；同时核初末状态、scheduler步长符号和CFG组合。再固定scaffold/part mask与噪声种子，比较局部细节、整形布局和保留区域位移，能区分采样约定错误与条件接口的影响。

- **骨架、工具与接触**

  [Muses](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)先将骨架/skinning区域经近邻权重转成SLAT，在16³紧凑空间补接，再按编辑图像重生细节和外观。固定source资产、骨架、decoder和保留区域，分别测support坐标、latent变化、world-coordinate mesh误差、部件对应、接缝、重生表面与多view外观。3档各100骨架的分类/LLM边际失败与60人对10例的偏好分别统计；按同一case保存各stage成功/失败flag及调用成本，以联合失败交叉表计算pipeline失败率，联合分析几何漂移、上游失败传播、remote编辑预算与局部可编辑性对端到端成功的影响。

  [Stroke3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html)以用户给定的二维关节图E和文本生成三维骨架，再经骨架条件多视图生成、mesh重建与外部Blender自动蒙皮。固定图连接与投影扰动，分别比较深度补全、生成表面和蒙皮形变；108个mesh测试样本各4种子、每候选4视图。SKA同时筛选偏好与测评，组合配置的实例/类别均值为87.83/84.36；分差0.15为87.84/84.21，配合独立几何、关节范围与碰撞端点，可检查偏好优化如何转化成可动画资产。

  [DuetCrafter](https://arxiv.org/abs/2612.06105v1)将四视图计划接到真实mesh的接触标记与ARAP控制柄，关系树规定部件装配依赖。Sol完整/contact消融/ARAP消融的Geo0.785/0.674/0.770，与ARAP消融 Sem0.867对完整0.859共同刻画接触修正与轮廓保持。4步仅覆盖单部件学生；Astra总时1小时06分55秒，装配37分07秒，比较时固定案例、推理器、图像接口和总调用预算。

- **选择、插值与连续编辑**

  [Hunyuan3D-Buffalo 1.0](https://arxiv.org/abs/2608.02711)以VLM hidden states经MLP连接DiT，编辑时再接入源对象latent；共享omni阶段后按任务继续训练，能分别比较语义理解、生成先验和局部保留。约8700万是2500万理解、5000万text–asset pairs与1200万编辑相关记录，6层caption及200万part记录各按所属总体计量。100条prompt的四选一总体偏好56.6%以25%为随机基准；300万/1500万/5000万数据的三选一总体偏好8.4%/28.6%/57.5%以33.3%为基准。CLIP→3D-VLM的平均CD0.0158→0.0091、F1 0.6336→0.6515与Add F1 0.5657→0.5610一起保留；固定源资产、区域和预算，再测box内外保留与边界质量，可分清数据生产的硬约束和最终编辑器学到的保留能力。

  [3DEditFormer](https://proceedings.mlr.press/v306/xia26h.html)把t≈0的源结构特征与t≈1的目标条件语义特征接入冻结TRELLIS，再用时间门控调节局部编辑。推理采用源asset+目标图像；训练对的构建先经70视图mask投票和repainting。与[Easy3E](https://arxiv.org/abs/2602.21499)比较时，分别固定输入mask组与可用mask子集；Full1500对的CD13.84和子集7.04各保留总体，按保留表面、编辑达成和全链预算评价学到的控制。

  [Easy3E](https://arxiv.org/abs/2602.21499)在TRELLIS体素结构中以目标减源速度沿1→0积分，轮廓梯度和轨迹残差共同引导；SLAT repainting以羽化mask连接编辑区与源状态。固定源资产、3D mask和目标图，分别测编辑达成、过渡带和保留表面位移。100资产的图像指标与46人、10案例组的偏好各设总体，联合开关消融刻画两项校正的组合效果。

  [SAM3D-Part](https://arxiv.org/abs/2609.15639v1)以mesh anchors和dense XYZ对应补足单视角mask约束，闭式scale/translation依赖学习到的轴一致性；patch融合把condition tokens12314降到6836，Stage1延迟13416.1降到10450.7ms，评估完整交互还要计两阶段及编码。

  [LATO.2](https://arxiv.org/abs/2607.10623v2)把连续顶点精度与连接分布分开：去offset使CD(L1)0.0003→0.0011，F1仍0.9735，说明坐标改善和voxel分类是独立端点。part各占满latent体积再由T-Flow连接可提高细节容量，比较时要计逐part生成和O(N²)pair decode；请求预算0.2K/4K的示例实际231/4235，也应报告实际输出数。

  [Interp3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)先匹配语义patch，再用端点SLAT重排结构KV，纹理token双端检索并保留自身范数，适合source–target概念间的带纹理造型。平均FID78.97优于AID-O81.03，hard FID82.54与81.81却反向；按难度、相机/状态采样和端点保持联合比较，将邻帧变化与完整几何质量各设端点。

  [ContiStyle3D](https://arxiv.org/abs/2612.05511v1)分别相对原载体与纹理载体拟合颜色，再用混合差K连接四角。120生成三元组含480端点，量化仅10三元组、1内容物体。fireplace联合角偏差0.00来自代数恢复，25内部点13.07±7.35是变体输出差；用相同目标达成度检验共享残差/固定几何调色、跨轴漂移和多视图保持，才能比较连续编辑能力。


[![把交互选区与三维条件保持在同一坐标系](assets/figures/sam3d-part-fig-02.png)](assets/figures/sam3d-part-fig-02.png)

**把交互选区与三维条件保持在同一坐标系。** SAM3D-Part图2将渲染RGB、图像提示、part mask、point map与源mesh几何编码为二维/三维条件。两阶段生成先预测占据及源坐标对应，再细化结构latent。固定输入mesh、点击/掩码和坐标变换，联报部件完整性、源对象保持与交互预算。

图2 · Jiahao Chang et al. · [Paper](https://arxiv.org/abs/2609.15639v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **时间形变与编辑保持**

  时序生成可沿“已观察运动的几何恢复”与“给定作用条件的新轨迹”分别比较。[Sculpt4D](https://arxiv.org/html/2604.21592v1)通过rest-pose barycentric对应与共享VAE epsilon稳定latent，再以首帧anchor和距离相关stride稀疏连接保留跨帧对应；16帧消融的全网计算量为dense的43.8%，attention层为35.2%，对应CD0.0972对0.0958，能同时量清几何精度与预算。[NeuROK](https://arxiv.org/html/2605.30347v1)则学习对象特定的形变空间，把decoder Jacobian构成的JᵀJ纳入Euler–Lagrange动力学；8对象、105用户的alignment81.43%与realism83.33%是偏好份额。统一对象、输入条件及积分/采样预算后，再分别测几何对应、能量残差、碰撞与用户偏好，可比较时序先验和动力学接口各自的贡献。

  [Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)以单view轨迹监督diffusion feature，再将可见投影与Hex-plane结合；时间颜色和几何head提供独立的外观与运动自由度。[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)通过image-specific inflation与noise level控制体积先验保留程度，量测时的fill/closing又会改变空洞和连通域。比较时保存同一asset/input、camera/mask、原始几何与量测几何，联合报告动作幅度、局部结构、语义和失败率，按完整stage预算解释收益。

  动态mesh可先按“拓扑合同、时间锚点、观测反馈”组织。[Helix4D](https://arxiv.org/abs/2605.26109)用逐帧O-Voxel与材质stage表达新生结构，以局部window和首帧anchor传播形状；ActionBench逐帧ICP的CD0.051、首帧固定ICP的序列CD0.093，对ActionMesh0.053/0.081体现形状与时间端点的取舍。[Anchor4D](https://arxiv.org/abs/2612.01125)保持参考mesh及顶点对应，以测地attention区分贴近的表面部位；Euclidean→geodesic使VAE EPE0.803→0.405，generation EPE5.61→5.00。固定初始mesh、camera和video来源，再比较分量覆盖、平均/最坏轨迹误差、边长变化和长序列漂移；将上游首帧重建、4步采样及纹理/配准成本分别计入，可识别表示先验和反馈各自的贡献。

  [BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)用固定mesh的样条控制轨迹提供连续时间采样，[ActionMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html)先生成独立shape，再预测参考mesh顶点变形。比较动画生成时固定初始mesh、可见部件、文本/视频条件和输出时刻；同时报告逐帧ICP的表面CD、首帧固定ICP的序列CD、跟踪对应距离、碰撞及完整时间。表面误差相近时，对应关系仍可能变化；位移场距离的平滑性与实际接触/边长变化分别测量。

  [Diff4Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html)把视频latent解码成规范Gaussian和时间形变，30步去噪与前馈重建分开计成本。按32场景分组160轨迹条件，同时测相机执行保真与几何代理；真实数据的尺度锚点保留人工定标条件。

  [TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html)用几何Jacobian偏移与ARAP稳定视频先验形变，连接性、运动外观与物理有效性分别验收。 [几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)用部件cage引导粗结构、逐面Jacobian细化；[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)用MANO初始化、骨架条件和轮廓修正约束手形。固定教师与初始化后，分别检查外部顶点位移、侧面几何和文字对齐，能分辨表示正则、条件与持续修正的作用；保留LoRA适配、逐资产优化和rig预算。 [REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)将膨胀轮廓/部件送入3D加噪精修；t0从0.6到0.8时C0.4296→0.2691而Uni3D0.3043→0.3382，体积代理与语义对齐存在取舍。[AnchorFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html)用逐时近似噪声锚对齐编辑latent，其下界损失省略跨时中点方差。固定VAE与条件，联合比较源区域对应、锚漂移与目标图CLIP，保留删除类别0.7167/0.4735低于基线0.7293/0.4884的结果。



[![连接规范网格、Jacobian形变与视频先验](assets/figures/textmesh4d-fig-02.png)](assets/figures/textmesh4d-fig-02.png)

**连接规范网格、Jacobian形变与视频先验。** TextMesh4D图2完整两阶段分别生成规范三维网格和Jacobian Deformation Field。逐面Jacobian与刚体变换参数驱动时序形变，视频扩散和局部/全局正则约束动态与形状。固定规范mesh、相机、时间采样和先验调用，分列时间一致性、几何与纹理质量及显存预算。

图2 · Sisi Dai et al. · [Paper](https://proceedings.mlr.press/v306/dai26h.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 条件输入、观测与补全

- **观测增量与相机对应**

  局部几何先验与跨帧对应关系可按“条件来源、表面锚点、评测总体”组织比较。[TouchDream](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)在粗形状上生成触觉chart，PCN CD由对称先验6.28变为触觉6.05、组合6.02；GT skeleton6.04和GT touch5.93分别标明额外几何信息。固定粗补全与输入稀疏度，再比较局部凹陷、有效触摸数和全流程成本。[ShapeGen4D](https://arxiv.org/abs/2510.06208)沿动画表面追踪latent query，以共享噪声和全token时空attention稳定mesh序列；8帧消融中全模型CD0.1096、去对齐query0.1348、1D时间attention0.2118。将16帧主表、53个几何样本和20个渲染视频分别聚合，同时报告GT配准规则、原始pose误差及纹理后处理预算，可量清形状、运动与外观的贡献。

  [Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)把RGBD融入voxel后生成遮挡面并预测功能，active camera再获得新观测；[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)生成canonical对象与UV对应，再按恢复相机注入图像特征。固定起始view、输入mask/depth/camera来源及对象/query IDs，分别测可见面误差、隐藏面completion、functional localization和新view后的收益。以相同camera/heatmap比较mesh与voxel visibility，保存crop/de-crop及solver退化状态，并把每次观察编码、重建、grounding、候选view评分和场景配准计入预算。

  [CRAG](https://proceedings.mlr.press/v306/jiang26ab.html)让碎片和整体形状flow互通证据，固定参考图条件后量测耦合增益。 [ShapeR](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html)以带尺度SLAM点和多视图生成完整对象，归一化CD2.375/F1.722与点云条件消融4.514/.486支持几何条件收益；7scene/178对象参考由生成后人工修正。论文归一化ℓ2/F1@1%与release L1、bounds缩放及阈值约定分开后再比较绝对尺寸与形状。 [CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)把canonical形状与UV相机对应联合采样，再用pose对齐DINO/浅层特征补细节。比较已知/生成pose下的可见面、输入重渲与4view CLIP，并单列场景MoGe/Umeyama配准；Toys CDmean2.534高于MoGe1.284而median.236低于.581，平均和典型误差各有含义。

- **图文条件与上游输入**

  [TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)在相同图文输入下比较bridge与fine-tuning：逐层桥接将FD66.78改善至61.59，自适应权重为60.90。低信息视图和冲突text分别设组，同时列明额外输入、桥接与双底座调用成本，以区分跨模态信息增益和架构作用。UniLat1K中500个Toys4K子集按唯一资产去重，随报告保存front/top/bottom视图采样与聚合条件。

  [PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)以depth/mask/layout的GT替换定位上游瓶颈。固定对象与视图，明确每项输入来源，分别报告普通输入、单项GT替换和全GT结果；对齐指标的距离平方、归一化及配准自由度，分开信息增量、架构改进和评测配准的贡献。完整预算联报双分支调用与逐对象AR成本。

- **部分观测、身份与材质**

  [Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html)从部分点云占据支撑开始，后续全局refinement同时作用于可见与遮挡区域；[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)与[Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)则以完整mesh支撑关节蓝图和纹理条件。比较条件生成时固定可见范围、点云误差和完整度，并分列观测区域误差、隐藏区域生成质量、关节/部件对应和材质通道；同时统计结构采样、部件合成和UV烘焙的完整预算。输入几何提供的信息量会直接改变任务难度。

  [Twinkle3D](https://arxiv.org/abs/2610.11685v2)用normal bandpass与OCR区分轮廓相近、细部身份各异的生成物；normal参照单目估计器且限高置信pose，0.3782与Meshy7的0.3694应配样本筛选和估计误差看。人评same-or-better含平局。

  [Seed3D 2.0](https://arxiv.org/abs/2605.13862v1)以coarse latent和voxel位置约束细化几何，统一albedo/MR并在SFT加入VLM材质语义，分开结构、细节与光照歧义。shape-only对Hunyuan3D3.1 win55.2%，textured为69.0%，两类端点分别看；VLM估质量/摩擦、视频先验拟合joint range和URDF导出需配实测物理/任务成功验证。

- **重建状态与几何评价**

  [RnG](https://arxiv.org/abs/2603.01194v1)让源query只访问源key，目标query访问源和目标key；逐层缓存源状态后重复查询目标RGBD。固定源状态构建、相机/尺度和查询次数，再比较单目标213→85ms与全部点云融合。4源/10目标的同身份GT重建、隐藏面推断与独立资产分布生成各有端点。

  [NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html)的相机条件可按pose/focal估计开关组织；estimating_focal=false配置下，lifting读取context intrinsics。以对应experiment配置和相机来源对齐camera-unknown、predicted与known三组。[BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html)在Stage2固定geometry后学习16D patch features，directional mean-nearest距离以0.08阈值计precision/recall，允许多对一；把碎分/合并、50views和约3min手工mask预算一起记录，再比较surface/curve和闭合拓扑。

  [C3G](https://cvlab-kaist.github.io/C3G)区分紧凑前馈重建与增密测试时优化，随质量和存储一起记录最终Gaussian数量。 [TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html)以SDS和接触调整重建输入人—物关系，[ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html)以生成图适配观察身份。按目标实例、GT对齐和最终输出分别比较重建与新资产生成；碰撞0.047相对优化前0.040，以及头像20倍/增强图60倍的各自成本比率，保留各自实验边界。 [GIFSplat](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html)将观测与DIFIX残差按alpha权重聚合到Gaussian，3次共享head只前向修正同scene；参数共享与重复渲染/增强成本分别计。3→4步PSNR26.559→26.561同时SSIM.867→.865，比较时固定步数、view和指标。 [FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html)将多视图指导差异放入view-index offset，再在各形变表面拟合同一UV；最终导出front-view mesh。比较canonical、view特定与导出表面，并单列5min视频/2min几何/10s纹理成本，能区分跨模态指导、拟合自由度和身份恢复收益。

  [HIVE-3D](https://proceedings.mlr.press/v306/zang26c.html)细化局部细节时同时检查体积IoU和配准，分辨率提升与场景占据准确性使用独立验收指标。 [ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)在训练前以GT可见点查询token，推断用前1/3的固定可见先验。比较时区分预处理与训练步数，并同时报告固定输入相机和512视点取优的法线对齐，将姿态搜索收益与几何保持分别量测。



[![沿层级场景树核对局部细化与全局场景](assets/figures/hive3d-fig-02.png)](assets/figures/hive3d-fig-02.png)

**沿层级场景树核对局部细化与全局场景。** HIVE-3D图2完整展示初始粗场景、2D到3D场景树、组件增强和层级场景生成。图像分割与注意力检索确定对应，细粒度组件再由局部超分和裁块恢复。比较时保留粗场景质量、递归深度、组件选择和重组预算，分别验收局部细节与全局布局。

图2 · Bin Zang et al. · [Paper](https://proceedings.mlr.press/v306/zang26c.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. CAD程序、约束与执行反馈

- **规划与可执行测试**

  [GIFT](https://proceedings.mlr.press/v306/giannone26a.html)用训练STEP筛选替代程序并把near miss重渲染为去噪监督，[HiCAD](https://proceedings.mlr.press/v306/zhang26de.html)在训练时用GT面邻接与体积计算序列reward，[SPADA](https://proceedings.mlr.press/v306/zheng26q.html)在推理时把spec中的尺寸/装配约束编译为可执行测试。固定base model、source designs与预算后，分别测single-shot geometry、基于可观测规格的约束通过率和总kernel调用；明确agent自测、固定benchmark suite及oracle选样各自使用的信息，可检验反馈收益是否能转移到真实交互设计。

  [VLM3D](https://proceedings.mlr.press/v306/bai26d.html)的固定源码同时提供logit差与二元概率差critic。设Yes/No logit gap为Δ，负log-odds损失对Δ的导数为−1，概率差损失为−2σ(Δ)(1−σ(Δ))；偏好顺序一致，梯度幅度随置信度变化。对齐critic开关、最终loss权重、token选择和tensor预处理后比较收敛与几何端点。[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)以8192点计算GT/生成mesh分别归一化后的双向均方距离半和，按相同UID、k与配置配对，再分别报总数、跳过数、执行成功数和成功样本CD，可同时观察澄清带来的形状改进与覆盖变化。归一化形状、实际尺寸约束和提问质量各自设端点。

  [PhysForge](https://proceedings.mlr.press/v306/yang26cf.html)先规划joint type并以embedding条件化连续轴/原点生成；[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)把欠约束文本变成可编码规格；[VLM3D](https://proceedings.mlr.press/v306/bai26d.html)把联合语义/几何query变成可反传标量。固定图像、mask和reference条件，再分别消融type embedding、clarifier和critic query；同时报告joint误差、有效执行/几何误差、独立几何与视图指标，并计入规划、提问及每步decode/render成本，可定位改善来自新增信息还是生成过程。


[![把可微视觉语言反馈放回生成回路](assets/figures/language-constrain-fig-02.png)](assets/figures/language-constrain-fig-02.png)

**把可微视觉语言反馈放回生成回路。** VLM3D图2完整保留优化式与前馈式两条3D生成路径、可微渲染及双查询评价器。语义与空间问题经Yes/No log-odds形成反馈，分别约束内容和几何关系。匹配视图、提示、渲染与优化步数，联合量测几何、语义及评价器调用成本。

图2 · Weimin Bai et al. · [Paper](https://proceedings.mlr.press/v306/bai26d.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **修订反馈与成功覆盖**

  [Seek-CAD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html)用SSR/CapType让逐步图与设计推理对齐。修订0/1/2轮CD0.2275/0.1979/0.1966改善时Pass@2从0.77降至0.72/0.55，成功子集的质量与覆盖率需同时报告。固定检索库、top3、渲染和Gemini调用预算，再比较反馈策略；Novel是对检索库的渲染距离指标。

  [RA-CAD](https://arxiv.org/abs/2608.05714)把执行结果放入state，终局几何/序列奖励共同更新code与critique token。固定G&R只学批评时IR4.42优于只学G&R的7.05，但CD36.97劣于32.72，反馈学习和几何提案的作用可按端点拆开。去critique同时退为单轮，固定轮数/执行预算后再测试批评文本质量；Repeat-5首个可执行与几何最佳选择分别定义。

  [IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020)用可执行几何扰动训练修订/停止，并以轨迹GRPO协调局部能力。Q3VL S1+S2多轮IoU28.30低于S1单轮37.37，full单轮/多轮83.17/85.10显示训练协调与推理修订分别贡献收益。对比原图+历史状态、外部执行/渲染观测和终局code回溯规则；Exec97.31低于CME98.25时，几何改善与可执行比例各自报告。


[![把CAD生成、执行观察与修订串成闭环](assets/figures/itercad-emnlp-fig-02.png)](assets/figures/itercad-emnlp-fig-02.png)

**把CAD生成、执行观察与修订串成闭环。** IterCAD图2完整保留多轮CAD agent、沙箱执行/视觉观察、结构化动作及SFT到GRPO训练链。每轮以当前工程图和执行反馈更新程序。匹配交互轮数、错误重试和渲染预算，分别统计程序有效性、几何误差、成功覆盖及端到端成本。

图2 · Tao Hu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **表示接口与工程动作**

  [CAD-Tokenizer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html)以primitive pooling和adapter降低CAD序列碎片化，FSA约束解码。编辑CD13.5优于CAD-Editor40.7，但IR8.38劣1.50，语法、几何与任务成功分开；复制原始模型也可能有好分布量，应配指令/局部修改保留检验。5人50例rank与全量测试指标分母各自保留。

  [Workflow-CAD](https://arxiv.org/abs/2611.38444)以语义reference、共享坐标和事务式验证/rollback组织工程动作。三视图完整/frame消融/semantic-reference消融的pass0.84/0.64/0.70支持具体接口比较；Atomic一次性计划与闭环的0.21/0.78同时改变观察/恢复。固定loop的专家目录与挖掘目录为0.60/0.78，需继续控制操作覆盖；33驱动/17多pose和13帧穿插检查的有限覆盖分别记录。


[![将每个CAD参数token连接到几何监督](assets/figures/cad-bridge-fig-02.png)](assets/figures/cad-bridge-fig-02.png)

**将每个CAD参数token连接到几何监督。** A3PL完整图2将Sketch和Extrusion序列分开，经Point Lifting Module映射到二维或三维点，再计算逐参数损失。坐标、挤出距离、平移、旋转与尺度各有对应几何作用；比较token误差、几何误差和可执行率时保留语法约束与训练输入条件。

图2 · Yijia Guan et al. · [Paper](https://proceedings.mlr.press/v306/guan26g.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **装配工具与几何恢复**

  [ArtiCAD](https://arxiv.org/abs/2604.10992)先约定connector局部frame/关节树，再生成部件并确定性对齐，CODE/DESIGN路由保存通过验证的部件。去经验平均迭代3.1→4.4而Detail2.94略高full2.92，检索收益需配任务顺序/初始库和多端点评估。Success100%表示有限任务全部parts编译，运动关键帧judge、joint类型、连续碰撞和真实载荷分别设检验，去rollback与去视觉检查的组合消融保留。

  [BrickWright](https://arxiv.org/abs/2610.31651)以typed connector减少绝对摆位错误，固定碰撞/悬空检查和自测共同驱动修订。Luna最终有效1.000，但valid@1/5为0.268/0.814，保留验证次数与预算才能解释闭环收益。0.1mm碰撞容差、向上支撑和组件策略界定几何可行；实际静力稳定和装配顺序分别设端点。去validator也去render，VQA0.6975对full0.6945显示物理和视觉指标需联合比较。

  [CADMAGEDDON](https://arxiv.org/abs/2611.22563)让VLM选目标mesh的命名实体，拟合工具给数值，再以体积/表面残差检查并回退。MCB IoU/GMS0.933/0.818说明给定完整几何下的恢复能力；单GPU可放与主实验4GPU长context分开。Fig3按GT选预算内最佳版本，其前10命令0.980/0.966是上界，实际交付按输入mesh残差选择。跨图像/mesh和公开/私有子集比较须固定输入证据、尝试数和选择器。

- **原生交付、选图与评测分母**

  [CADWorld](https://arxiv.org/abs/2609.16251)按持久原生特征、几何与工艺状态验收，能定位视觉相似但构建历史存在偏差的产物。GPT5.4 success17.5%与Finish62.5%按Appendix E分别解释为全检查通过和执行完成，成功例包含在Finish中；100 model steps可含多个动作。固定任务/原生检查、接口权限和分母，再看all-run与success-only成本。

  [Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659)用几何/规格及编辑两交付的harmonic mean门控原生CAD质量。393/1300零奖励中326含几何0、33仅规格0，另有23异常/7缺输出/4scorer崩溃；零分与执行失败分别计量。最高61.03%是均值奖励，同模型两agent差3.08点的95%区间[−1.15,7.31]跨零。固定任务/validator/scorer版本，分列g/s/perfect率与后续编辑依赖后，再比较完整系统。

  [IterCAD](https://aclanthology.org/2026.emnlp-main.1466/)用全样本CD-TR连接代码有效率与几何容差；与只统计成功样本的MeanCD一起报告，保留失败分母。

  [SightCAD](https://arxiv.org/abs/2610.11954)把36候选图编码后选择K张给CAD decoder，预算K描述信息筛选。K4共同适配learned/SA为60.52/55.16，固定generator为47.81/46.30，区分选图与generator适配。原真实T-LESS8.26与canon32.48使用各自像素协议；再固定align-net、格点吸附、GT相机注释和尺度归一化，检验遮挡条件下的几何推断与现实采集成本。



[![用完整CD—阈值曲线检查几何成功覆盖](assets/figures/itercad-emnlp-fig-04.png)](assets/figures/itercad-emnlp-fig-04.png)

**用完整CD—阈值曲线检查几何成功覆盖。** IterCAD图4保留IterCAD-Draw bench上的CD—TR曲线与全部图例，横轴为−log10(CD tolerance)，纵轴为Recall@CD tolerance。沿相同测试人群和几何归一化比较各阈值的覆盖，再与条件几何误差、程序执行率及训练数据规模联读，单阈值结果、成功子集与全体结果分别登记。

图4 · Tao Hu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. 场景、城市与可交互世界

- **层级状态与尺度扩展**

  场景生成与编辑可按“观测锚点、生成范围、最终几何端点”组织比较。[3D-Fixer](https://arxiv.org/abs/2604.04406)以可见fragment固定scene坐标，再用4倍可见最大边的loose box估完整边界；所读v2的12层无AL消融中C2F使scene CD0.276→0.266、object CD0.271→0.329，显示边界完整性与归一形状端点各有作用。MIDI评测入口对pred/GT逐轴独立归一，CD为双向平方距离均值之和；ARSG测试入口共同使用GT位姿/尺度的逆变换和缩放，CD为两个方向欧氏最近邻距离均值的平均。两者都在对象变换前计算bbox IoU，按各入口的有效对象/场景分别汇总指标；对照所读v2表值时，同时对齐测试集、归一化、距离定义与分母。[Omni-3DEdit](https://arxiv.org/abs/2603.17841)通过source/reference角色分流和Plücker pose传播编辑，去pose使PSNR17.72→14.54、LPIPS0.395→0.565；50步denoising与AnySplat重建分别计时。固定输入view、参考编辑、对象分母与源码版本后，同时测保留区域、scene布局、bbox IoU及重建表面，可量清图像编辑收益向3D资产的传递。

  [Sat3DGen](https://arxiv.org/abs/2605.14984)用卫星图生成tri-plane密度/颜色场，零填充扩展边界，相对深度与带松弛的向上密度先验约束几何，再用透视裁剪补充全景监督。三城市78188图像对训练、Seattle11875对图像评估；同DINO-v3的canonical、去透视base和完整模型FID/RMSE依次35.6/6.21m、21.6/5.23m、19.2/5.20m，便于分开几何约束与视图监督收益。DSM取2021 LiDAR的单tile最大有效覆盖，重投影并将feet转meter，NaN≤5%筛选后的分母单独记录。以base比较去密度正则时FID25.9、RMSE5.21m，7.5m内比例88.94%；同时报告图像分布和高度误差，在固定随机训练光照条件下测网格闭合、支撑与跨源泛化。

  [ScenDi](https://arxiv.org/abs/2601.15221)先从噪声生成有色Gaussian场景，以渲染RGB引导2D视频扩散；粗3D体积和远景细化分别提供场景状态与像素细节。KITTI-360的SVD/WAN版FID/FVD为36.9/400.3与22.9/262.6，Met3R为0.2141与0.1247，而RotErr为0.13与0.23。固定SVD和训练步数后，RGB/depth条件的FID为36.9/78.6，能比较粗外观条件的贡献；再按相同布局、volume与轨迹测Gaussian几何、循环访问和估计器成功率，把生成状态、图像细化与相机代理各自的收益量清。

  [SceneTok/SceneGen](https://arxiv.org/abs/2602.18882)先把视图压缩成共享scene token，再冻结编码/解码器，用图像与anchor位姿生成新state；渲染器将该state接到目标射线。200场景各192目标视图、12个anchor的生成实验，与32.76K float32的RE10K宽视角重建分开。匹配数据、相机和硬件后，分别计token采样、视图解码、跨轨迹姿态及高频细节；共享latent、导出表面和物理任务各设端点。

  [SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)将遮挡补全的canonical资产与场景pose分开；[WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)把新细节加入native-scale surfel层。比较时保留输入支持的几何、生成的新内容和最终可见层，分别检查位姿/支撑、跨scale漂移与render透射。层级状态和多view按原始scene/source聚合，生成、优化与浏览各自计时。

  [SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html)通过图位移求解对齐新深度，覆盖与几何/路径有效性并列，构建预算包含求解阶段。 [GaussianZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html)把多视SR新细节存入独立LoD高斯，低清降采样约束维持观测一致；4倍PSNR与64倍MUSIQ感知评分分别回应各自问题。[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)横向扩展TRELLIS latent并平均重叠patch速度，MoGe-2/under-noising和全图梯度维持场景。SLAT使PSNR13.8→20.4但F-score0.708→0.694，扩表示、细节质量和真实几何须分别比较；计入SR/VLM、逐步Adam与新高斯/patch数量。 [WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)追加含新语义的surfel，冻结旧层但微调depth/优化新层；新尺度62.1s与渲染97.2FPS分别计时。相邻log权重互补和最终alpha像素恒定分别检查。[FreeScale](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html)从重建GS挑选/修复虚拟view以增强原scene的NVS，certainty是opacity/体积启发式。先区分数据扩增和新几何内容，再固定pose/split与新增view预算；随机FV可使PSNR19.18→19.20同时LPIPS0.233→0.240变差。


[![沿球面模块、成对融合和世界装配检查一致性](assets/figures/sphericaldreamer-fig-02.png)](assets/figures/sphericaldreamer-fig-02.png)

**沿球面模块、成对融合和世界装配检查一致性。** SphericalDreamer图2完整三阶段从文本构造球面模块，经空心/融合capsule及深度调和混合连接相邻区域，再装配长程世界。比较全向覆盖、相机移动范围、重叠区域一致性和生成费用，分别登记模块准备、成对融合与新区域扩展成本。

图2 · Antoine Schnepf et al. · [Paper](https://proceedings.mlr.press/v306/schnepf26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **城市布局与语义原语**

  [Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)以city–district–grid规划和并行生成组织街区，在有限BFS grid候选上最小化signed-distance/neighbor语义目标后合成新tile；[MajutsuCity](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)将语义layout/height转成instance建筑资产和material layers，支持逐实例修改。固定prompt、grid尺度、footprint/height、geometry backend、资产生成器、review开关和评审视图，联报新增指令、路网连通、边界/碰撞、功能邻接与render偏好，并追踪同一city原有资产变化。layout FID22.7与场景AQS/TrueSkill各有统计对象，5城4步VQA变异3.34%测有限序列波动；AQS、TrueSkill与CV保留各自分母和量纲。按每步计入图像编辑、转3D、重试、调用和扩展成本，比较规划、形状条件、视觉反馈与增长的贡献。

  [DoSs](https://proceedings.mlr.press/v306/liu26eo.html)以显式基元换取参数级编辑，分别计状态字节、拟合误差和去噪/采样预算。 [M3DLayout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)以结构文本生成类别/中心/尺寸/yaw的OBB集合，再检索资产填充。固定1500提示，按来源和物体数量分别比较：Inf FID70.85相对102.12改善，3D-FRONT57.64相对29.47变差；渲染分布、密度控制与碰撞/支撑有效性有独立端点。 [PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)将地面和物体原语分通道后联合去噪，可固定地面编辑对象；原生2.52MB是表示存储。训练参照的语义BEV FID73.952与体素重建mIoU70.27分别比较；固定植被条件分布、参考选样与250步预算，再检查道路/碰撞和外扩接缝。


[![以紧凑几何原语连接生成、编辑与约束设计](assets/figures/superquadrics-fig-01.png)](assets/figures/superquadrics-fig-01.png)

**以紧凑几何原语连接生成、编辑与约束设计。** DoSs图1从噪声逐步去噪一组超二次曲面，再按需要采样点云、编辑部件或约束参数。原图三个应用面板与完整生成链整体保留。分别记录primitive数、参数标量、解码点数和约束可行率，结合最终表面误差比较紧凑状态的作用。

图1 · Zhiyang Liu et al. · [Paper](https://proceedings.mlr.press/v306/liu26eo.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **约束、保留覆盖与任务执行**

  [HOG-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)按净force/torque停止，但opposing constraints可相互抵消；[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)的输入camera LPIPS改善同时可能降低GT geometry；[Pano3DComposer](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)用estimated-depth CD决定fixed-scale C2F是否继续。固定object IDs、coordinate conventions与原始尺寸，同时记录每项约束violation、visible/occluded geometry、held-out views和各阶段最终pose/scale，可判定优化减少的是可观察残差还是任务误差；所有projection、depth estimation、生成与refinement调用合并计预算。

  [SceneSmith](https://proceedings.mlr.press/v306/pfaff26a.html)对对象做投影、重力settling与fallen-object removal，[MANSION](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)按reachability剪枝并用跨层skills执行任务，[SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)对编辑和augmentation做simulation checks后筛选planner demonstrations，[ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html)以voxel奖励和占据网格评layout。固定请求inventory、asset families和仿真配置，联合报告保留覆盖率、连续几何误差、约束通过率及held-out task success，再加入失败/重试/solver成本，可检验高stability或reachability来自几何改进还是输出筛选。

  [LabBuilder](https://proceedings.mlr.press/v306/cao26ad.html)把资产齐备与整条protocol可达分别统计。若它们基于同一场景总体，0.833与0.867只把联合通过率限制在约0.700–0.833，乘积需独立性假设；step加权的0.966使用另一个分母。保存逐场景资产指示、每条transition和整protocol结果，才能直接计算可执行布局成功率，并比较导航修复对几何、化学约束和任务端点的影响。

  [WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)将可走区域作为显式navmesh输入整体生成，再先抽取高连接度枢纽、以残余连通分量分解对象。归一化和ICP后的navmesh距离、部件匹配及最终导航任务各有端点，逐对象增强后重新检查碰撞和连通性。 [PixARMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html)把观察图像的前景实例pose角点和mesh放入同一AR序列；逐实例生成后组装。将生成式场景设计与输入场景补全分开比较，保留对象几何/场景覆盖取舍，并把GTmask的F1 46.15与估计感知33.55分开记录。 [Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html)让几何token经adapter压缩、与RGB latent联合去噪：Co3Dv2单视图CD1.1047优VGGT2.3561，但Accuracy0.8284差0.3291，比较应并列精度/覆盖并固定Umeyama对齐。

  [MANSION](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)把固定竖向core从楼层多边形扣除，再用bubble graph与层级切分保留跨层连接；场景编辑器还需补齐任务对象。其100% floor-object可达来自剪枝后的对象集合，4层任务仍为0/10，比较应同时报告对象覆盖、跨层导航与任务成功。 [SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)把视觉critic的完整性/布局反馈和短时物理critic交替放在工具编辑环中；15-scene消融双critic的53.7对象/0.8%碰撞/100%稳定，与独立30-scene主比较及3 held-out scene的策略成功分开。

  [HOG-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)按支撑parent分层，再将水平/垂直/旋转约束变成可迭代的力；净力收敛与每项约束完成分开，COLscene16%和OOB2.45%按各自残差记录。生成70.44s与复杂add23.93s也各有计时端点。


[![在同一去噪链中协调实例分离与空间布局](assets/figures/timi-fig-02.png)](assets/figures/timi-fig-02.png)

**在同一去噪链中协调实例分离与空间布局。** TIMI图2完整展示冻结Image-to-3D去噪链中的实例感知分离引导和空间稳定几何自适应更新。图像与实例mask作为共同条件；两个模块分别控制实例交互与整体结构。匹配骨干、mask来源、采样步数和额外引导费用，联报实例完整性、布局与整体几何。

图2 · Xiao Cai et al. · [Paper](https://proceedings.mlr.press/v306/cai26n.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **世界扩展与原生方块**

  [Wayfarer](https://arxiv.org/abs/2612.04915v1)以累积3DGS作为生成条件与检查参照，保留像素、自由空间剪枝和检查驱动步长分别控制历史一致性与扩展。累积消融PSNR33.27加修复后32.73、平均IQA0.498到0.515，显示保持与外观的权衡。两全景用同相机，长路线用各自路径的归一距离，近/远和覆盖配对比较；27人、每对手648维度判断分开，额外生成/优化调用并入成本，物理交互另测。

  [Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)以原生block类别省去学习式几何codec，MD4固定已知block并逐窗扩展。patch2下MD4/DDPM原始FID59.26/59.29、Figure2调整后均值13.36/13.38、人评49.4%近似；Village的patch2/4 FID61.65/78.27提示token预算与结构条件的权衡。分别测渲染、内部/地下、可达与交互：同512模型trial的FID偏好一致性54.3%，19参与者重复trial按人聚类，5×5世界H100超过1小时，保持条件可控性与规划/效率端点清楚。

- **数据扩容与物理接口**

  [M3DLayout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)增加small-object布局密度时，固定source、house/room、object-count和retrieval/rendering，并给CLIP与FID/KID各自的有效样本数；[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)从同一depth parent扩展纹理时，将兄弟样本整组划分，再分别改变mesh、shadow和texture域。这样可以比较新增几何/布局多样性、视觉域变化与任务收益，实机再按category分列detection和grasp的分母。

  [PhysForge](https://proceedings.mlr.press/v306/yang26cf.html)分别使用语义物性注释与数值关节监督，按各自数据来源比较参数误差及下游交互成功。 [Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)在生成完整对象上预测文字功能热图；单RGBD全对象aIoU9.26与GT完整形状19.1分列。主动第二view9.2优随机6.2，到第八13.3/13.2接近；固定相机预算并用真实操作成功核验功能，能区分补全、定位和观察策略收益。 [GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)以100深度父模板扩10纹理再转mesh，适合按父模板分组测独立几何泛化。固定资产和渲染后分别比100K图pose消融、600mesh抓取训练及36对象实机；native→random仿真.8264略低于.8271，laptop检测100%仍抓取0，规范朝向、视觉质量与可操作性各有端点。

  [Instruct-Particulate](https://arxiv.org/abs/2606.14699v1)以显式part/tree/type条件对齐多种标注粒度，让117000普通part资产和27000伪运动分部支撑恢复；10000 agent资产另供joint真值。加伪标使PC0.032→0.009而AE12.3→13.1，随后agent监督降AE至11.0，按分部/运动端点区分数据价值。固定mesh、GT/VLM condition和外部HY3D3.1预算；上限姿态OC与连续路径/物理属性分别验证。



[![把功能规划、部件几何和物理属性分层对齐](assets/figures/physforge-fig-02.png)](assets/figures/physforge-fig-02.png)

**把功能规划、部件几何和物理属性分层对齐。** PhysForge图2完整两阶段先由VLM生成Hierarchical Physical Blueprint，再以几何编码器、属性token和KineVoxel条件生成最终部件。部件层级、材料/运动属性与几何输出分别核对，关联可动关节、部件关系和仿真接口；完整预算包含规划、生成与后续适配。

图2 · Yunhan Yang et al. · [Paper](https://proceedings.mlr.press/v306/yang26cf.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 7. 纹理材质与二维先验

- **可见对应与跨域纹理**

  [Photo3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)从增强四视图图像学习外观，用同位置CLIP crop和单向DINO最大patch匹配迁移合成细节。匹配可多对一，实扫KID0.002→0.002按表精度持平；固定同一geometry、mesh和输入，分别比较texture、input/novel views、新光照材质与表面对应，并标明patch matching目标和独立几何端点。 [ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)用GT-visible查询组织training tokens，生成时采用统计分组。将visible/hidden误差、camera对齐、原始components与模型感知分数并列，训练效率再按token阶段、batch和实际step time核算，可比较外观先验、可见对应和遮挡区域几何各自的收益。

  [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html)的mask指定实例参考归属，[MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html)用坐标/法向特征学习跨UV岛关系，[CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html)以20个模型parts约束跨视图交互。比较时固定mesh与观察证据，分别构造参考错配、背视图冲突和重叠part边界；同时报告参考忠实度、投影对应误差、UV接缝和完整运行预算，才能判断改善来自更强条件、学习到的几何偏置还是显式交互范围。

  [LumiTex](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html)先学多视照明特征，再以共享shaded keys/values分别引导albedo与MR分支；几何条件LVSM按UV覆盖选择新增视图，适合固定mesh下拆开材质分解与表面补全。133物体的新光照FID为99.6，对Hunyuan3D-2.1为103.7，LPIPS为0.0831与0.0808；两类误差一起呈现光照条件收益。每物体32视图按object分组，23名建模者的1–5分评分另计。固定参考图、环境图、UV和视图预算，测反照率漏光、MR误差与接缝，并把LVSM/test-time training计入完整成本；512/768单视图约1.5/3分钟、28/40GB与2048UV输出各保留单位。

  [Lafite](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html)用同一颜色encoder编码白色点云作为几何条件，将几何→albedo→roughness/metallic拆成层次生成。密集采样提升已知纹理重建，纹理生成另看unshaded分布与三选一人评；将点采样、缓存和UV烘焙计入预算。 [DirectUV](https://neurips.cc/virtual/2026/poster/153147)将对应写入UV attention的xyz相位，[UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)查询三维颜色场后融合投影纹理。固定参考图、粗纹理和几何，比较接缝GT跳变误差、覆盖外mask及完整系统成本，可区分位置编码、补全域和融合策略的作用。

- **真实感与固定几何比较**

  [SAMT](https://proceedings.mlr.press/v306/wang26bf.html)分开脸域几何适配与固定mesh纹理消融，在共享几何下比较对齐和多视先验。 [Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)以域标签的广播bias和按层/时间切域迁移几何控制；拟真训练池由base模型生成，ImageNet参照经类别与CLIP筛选。PSNR24.78相对合成基线25.76，FIDI200.24相对218.29，应同时保留纹理一致性与真实感的取舍。

  [OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html)用专用landmark能量约束脸图对应的canonical UV；固定共享FreeUV几何比较渲染分数，另测覆盖外区域与眉嘴编辑保持。推理输入免geometry与训练AvatarTex/NICP几何条件分别记录；能谱SNR和频率训练梯度强弱各有量纲。

  [MatSpray](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html)先对每个view的Gaussian footprint取median，再以独立material-channel softmax融合。输出位于各view预测的convex hull内，比较时同时改变相机覆盖、单view噪声和共同偏差；几何、basecolor、roughness、metallic与relighting各设端点。ARIA17objects每object100训练/200评价views，finite metallic PSNR27.202采用排除infinite cases后的有效object集合；复用结果时同时保存该集合与数量，并区分relighting和ablation子集。

- **共享准备与逐资产开销**

  [UniTEX](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html)的drop-training秒/步描述训练开销；[几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)需要区分每个style的LoRA与每个mesh的优化；[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)在相同pose条件下可复用初始化；[Realiz3D](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)在20个held-out对象上一次性选择cutoff。给定复用资产数N、pose/style兼容条件和硬件，再把投影、导出与rigging分别列入预算，可比较单资产延迟和批量总成本。

- **条件注入与系统预算**

  [WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)对象增强把coarse条件与噪声沿序列维拼接；[NaTex](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html)把几何/初始颜色沿通道拼接，[DirectUV](https://neurips.cc/virtual/2026/poster/153147)把noisy/coarse UV拼成128输入通道、输出64通道。比较条件注入的效率时同时记录序列长度、通道、attention预算和projection开销；固定序列长度仍会增加通道计算。再把navmesh/多视图生成、对象增强、颜色查询和烘焙纳入完整耗时，区分结构条件与最终纹理/可通行端点。


### 8. 反馈学习与可比较的优化

- **阶段接口与评估器反馈**

  [DreamCS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)以分数回归和CS散度分离mesh偏好分布，再把DMTet/mesh reward接入SDS，α从10升至20。110prompt、12视图下，DreamFusion加RewardCS的VR为−2.11、GA2.96；双奖励为−2.77/3.22，图像评价与同族几何reward形成两个端点。15prompt单L40S预算表列8.5→11.0小时；同时改变isosurface分辨率和reward频率，能比较几何反馈、mesh化与额外计算各自的作用。

  [3DrawAgent](https://arxiv.org/abs/2604.08042)让冻结LLM直接输出三维Bézier控制点，按16视图CLIP排序生成对，再将几何/格式比较写入外部经验库。K=5时CLIP从0.5735升至epoch2的0.6643，之后为0.6428/0.6416；按相同测试prompt比较空库、随机配对和各epoch，能定位经验迁移与规则累积的取舍。100prompt、3epochs的提取约11USD，单例推理约2分钟/0.09USD分别计预算；同时记录解析有效率、深度分布与曲线退化，可把上下文反馈收益与实际三维结构连接起来。

  [Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)以低层reward反馈高层文字规划，通过在线组内归一传递优化信号；[Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)把最终资产偏好重新编码为前阶段结构训练pair，经离线偏好过滤跨越阶段接口。固定基座、数据、原始prompt家族、有效pair和完整生成/编码预算，分别比较在线归一、离线筛选与阶段反馈。Hi-GRPO移除KL后Toys4K CLIP26.3→25.9；Circular-DPO在TRELLIS上仅做GL DPO时IR−0.4596→−0.5512。结合独立judge、最差视角、部件关系和几何有效率，检查反馈转移及优化信号与终测judge的一致性。

  [SARe++](https://arxiv.org/abs/2612.05199v1)在同query位置融合几何与纹理，以完整装配的GT质量奖励作forward-process后训练。Omni同分支geometry-only/随机/对齐纹理PA95.14/95.02/97.72；完整Tex+RRF为98.82，几何证据、纹理对齐和后训练贡献分别比较。硬例5120/10240 query的PA88.72/89.53、CD1.60/1.56与0.90/2.34秒说明预算权衡；给定碎片的位姿恢复、缺失几何生成和真实粘合强度分别设任务。

  [Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)以评估器词梯度选择扩写语义，用CFD生成、HPS筛选的教师样本微调学生，将反馈经数据接口传递；[Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html)则在生成时规划提示，以修图/投票反馈三维优化。固定提示族与评估器，分别核查训练隔离、最差视角、几何对应和总成本：25h学生的四组分数低于20h直接教师，16视图CLIP均值与50对象图生几何结果保留各自证据端点。

- **分布校正与局部响应**

  [FlashWorld](https://arxiv.org/abs/2510.13678)的v1把高质量MV模式作为冻结real-score教师，以动态fake-score和DMD2蒸馏四步Gaussian学生；每步渲染再编码当前三维状态，CMC将共享DiT的MV分支连到3D分支。600提示按3组各200计量，WorldScore随机帧六项均值68.72对LucidDreamer66.32；3D consistency为85.87对90.37，风格一致性81.52对66.41，分别呈现各端点。去CMC时DL3DV IQA/CLIP为4.02/27.90，完整模型3.96/27.63，结合漂浮/重复观察比较感知代理与局部几何。固定相机、随机种子、分辨率及帧采样，记录训练中WorldScore轨迹与测试ID交集；9秒/H20与基线H100按设备分组，共享Gaussian渲染、表面准确和物理支撑各设测试。

  [DreamFusion](https://arxiv.org/abs/2209.14988)把冻结image score经renderer作用于NeRF；[Magic3D](https://arxiv.org/abs/2211.10440)再用hash-grid coarse state和mesh/LDM细化扩展图像监督。固定teacher、相机、初始化及CFG的实际系数，分别比较表示切换、score校正和完整优化预算；prompt检索、偏好判断与隐藏几何各设端点。

  [ProlificDreamer](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html)用相机条件LoRA估计当前渲染分布的score，即使只有1粒子也保留参数化分布模型。100提示的teacher渲染FID107.02对SDS118.92；25提示随机选1粒子时n1/n4为186.87/185.88，完整多样性应另测全部粒子覆盖。固定512²、退火和有效CFG系数后比较score校正；NeRF/几何/纹理分别使用VSD/SDS/VSD，按阶段计量时间与表面收益。

  [L²-VSD](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)沿当前LoRA梯度方向线性化预测，使score适应3D状态变化。20提示CLIP角0.285对VSD0.324、FID284.06对301.54；完整lookahead为0.337/496，说明更新顺序与局部响应需共同比较。增加LoRA步数时，去噪loss下降，最终3D评分按对应步数联合报告；最后层近似需配对floaters与总预算，额外1次forward只量化迭代增量。

- **约束与mask的作用位置**

  [XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html)在候选token接受时筛选，[FutureCAD](https://proceedings.mlr.press/v306/li26jd.html)在当前B-Rep上选择可执行操作数，[TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html)用Poisson积分与局部/全局正则约束变形，[TIMI](https://proceedings.mlr.press/v306/cai26n.html)在采样时平滑attention loss梯度。固定输入与骨干，分别记录候选接受率、完整操作成功、Jacobian残差/碰撞和实例数量/位置/形状，再计入验证、求解及反传总时长，可区分“更容易通过筛选”与目标几何质量的改善。

  [IterCAD](https://aclanthology.org/2026.emnlp-main.1466/)的GVPM作用于训练轨迹token，截断后缀梯度并对被截断轨迹保留prefix作单侧advantage处理；[SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html)的空间mask固定已知Dr区域和交界位移，仅为补洞区域添加点。前者比较IR、全分母AUC-TR、turn及候选预算，后者测已知深度改变量、transition score、窄带GT误差及图内形变。这样能把学习过程的梯度选择与输出空间的几何保留逐项检验。

## Contents

- [经典与前期代表](#经典与前期代表)
- [原生三维表示与生成](#原生三维表示与生成)
- [直接网格与部件结构](#直接网格与部件结构)
- [纹理材质与可重光照](#纹理材质与可重光照)
- [条件控制与几何补全](#条件控制与几何补全)
- [场景生成与三维状态](#场景生成与三维状态)
- [分数蒸馏与偏好对齐](#分数蒸馏与偏好对齐)

- [相关重建与语义提升](#相关重建与语义提升)

## 数据与指标

[任务、数据与指标](docs/benchmarks.md) · [有效性与评价人群](docs/controls-validity-populations.md) · [部件与运动协议](docs/part-structure-kinematic-protocols.md) · [文献 JSON](data/papers.json) · [文献 CSV](data/papers.csv)

按输入条件、资产/轨迹/视图单位、划分、可执行性、几何误差与完整系统预算联读协议和结果。


[![按CAD配对、专家轨迹与训练阶段登记数据单位](assets/figures/itercad-emnlp-fig-03.png)](assets/figures/itercad-emnlp-fig-03.png)

**按CAD配对、专家轨迹与训练阶段登记数据单位。** IterCAD图3完整保留操作序列、Text-to-Code、Edit-Code三类CAD配对及专家轨迹合成。经过几何重渲染、质量过滤与修订得到cold-start数据。区分CAD资产、配对样本、轨迹、交互轮和SFT/GRPO阶段，按形状或任务划分核验泄漏控制与训练预算。

图3 · Tao Hu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与资源

[作者实现](docs/implementation.md) · [逐篇分析与入口](docs/paper-notes.md) · [实现链接 JSON](data/papers.json) · [图源与许可](docs/figure-credits.md)

## Papers

论文与预印本按内容混排，类内按年月倒序；经典按时间正序。优先列首次公开月，仅有会议或出版社月份时明确标注。首次公开、正式发表与正文版本分别保留。

### 经典与前期代表

- **[2022-09][DreamFusion / SDS] DreamFusion: Text-to-3D using 2D Diffusion** [ICLR 2023] [Paper](https://arxiv.org/abs/2209.14988) · [PDF](https://arxiv.org/pdf/2209.14988v1)
  SDS将冻结Imagen的噪声残差经renderer反传至NeRF；density/albedo、随机光照与textureless视图共同约束形状。

- **[2022-11][Magic3D] Magic3D: High-Resolution Text-to-3D Content Creation** [CVPR 2023] [Paper](https://arxiv.org/abs/2211.10440) · [PDF](https://arxiv.org/pdf/2211.10440v2)
  低分辨率eDiff-I监督hash-grid coarse field，再以LDM细化可变形tetrahedral SDF提取的mesh；latent encoder梯度进入高分辨率renderer。

- **[2023-05][ProlificDreamer / VSD] ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation** [NeurIPS 2023] [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1a87980b9853e84dfb295855b425c262-Paper-Conference.pdf) · [Code](https://github.com/thu-ml/prolificdreamer)
  将3D参数视作分布，用可训练render-score减去预训练图像score，推广单点SDS。

- **[2024-11][DiffusionGS] Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.pdf) · [Code · 重实现](https://github.com/caiyuanhao1998/Open-DiffusionGS)
  把Gaussian预测与可微渲染放进每个图像去噪步，共同学习物体和场景先验。

- **[2024-12][TRELLIS / SLAT] Structured 3D Latents for Scalable and Versatile 3D Generation** [CVPR 2025] [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS)
  用稀疏体素上的局部latent联合承载几何/外观，并以专用decoder输出Gaussian、RF或mesh。

- **[2025-03][Hi3DGen / Normal Bridging] Hi3DGen: High-fidelity 3D Geometry Generation from Images via Normal Bridging** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.pdf)
  用法线作为RGB到三维几何的中间接口，并把法线监督加入latent生成训练。

- **[2025-07][L²-VSD / Linearized Lookahead] Advancing Text-to-3D Generation with Linearized Lookahead Variational Score Distillation** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.pdf)
  诊断VSD两网络更新错位，只保留LoRA一步lookahead的一阶修正以减轻过拟合。

- **[2025-10 · 发表][MS3D / Multi-scale Latents] MS3D: High-Quality 3D Generation via Multi-Scale Representation Modeling** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.pdf)
  以多尺度图像特征逐层注入结构化latent，解码连续SDF后单独补纹理。

### 原生三维表示与生成

- **[2026-12 · 会议月] Split-and-scale Latent 3D Representations** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/153852) · [PDF](https://arxiv.org/pdf/2611.16126)
  同一tokenizer分别处理归一化子区域，在可训练显存下提高表示容量；生成另需占据模型与分块自回归。

- **[2026-12 · 会议月] SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/149726) · [PDF](https://arxiv.org/pdf/2610.02201)
  384个重叠轴切片latent结合共享三维anchor，拓扑监督降低平均Betti误差；切片匹配不构成全形状拓扑保证。

- **[2026-12 · 会议月] Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/154136) · [PDF](https://arxiv.org/pdf/2606.31777v2) · [Code](https://github.com/gaochao-s/MeshBDF)
  Mesh BDF在每个三角面定义最大重心坐标场，值域[1/3,1]，共享边上连续；有限非退化曲面上的连续/Lipschitz性质与离散codec精度分开。沿dual-contouring网格相交边采样3通道BDF，以NMS找顶点，BDF引导flood-fill前沿相遇恢复边，再由3/4边环组face。单独训练BDF VAE及图像/形状latent条件flow，冻结已有形状/材质VAE和flow；新连接结合继承几何/PBR材质形成资产。

- **[2026-12 · 会议月] HilbertGen-3D:Hilbert--Multifractal Conditioning for Topology-Aware 3D Generation** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/152101) · [PDF](https://arxiv.org/pdf/2610.22720v1) · [Code](https://github.com/shixuanli01/HMC-DiT3D)
  HilbertGen-3D将归一化体素质量沿Hilbert曲线重排，分窗Transformer编码多尺度序列；q=1/2/3广义维数经MLP形成全局条件。几何patch与HMC序列通过128个Perceiver瓶颈latent融合，全局描述调制AdaLN，DiT-3D预测点云噪声。训练从干净形状提取条件；生成分别使用训练集bank抽样或独立条件VAE生成原始条件，经过相同encoder。Hilbert序列提供空间排序，广义维数描述质量跨尺度统计。

- **[2026-12 · 首次预印本] BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation** · arXiv · [Paper](https://arxiv.org/abs/2612.04855v1) · [PDF](https://arxiv.org/pdf/2612.04855v1) · [Code](https://github.com/SalesforceAIResearch/BLIP-3D)
  用共享条件接口和分阶段三维latent生成统一文本、单图、多图与PBR纹理任务，并给出去泄漏参考资产评测。

- **[2026-11 · 首次预印本] Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation** · arXiv · [Paper](https://arxiv.org/abs/2611.34141v1) · [PDF](https://arxiv.org/pdf/2611.34141v1)
  Spe3DUp分别加速粗几何与细化：先把teacher CFG速度回归到单条件分支，再让同起点、图像和粗几何的student一步匹配teacher多Euler步区间终点。细化null-image分支仍保留粗几何voxel anchors。解码复用低分辨标量场，仅在近表面/符号不一致区域重算，并在预算未收敛时回退更多查询。mesh按空间分区做保护边界QEM，再拼接与全局简化，联合减少采样、解码和交付处理瓶颈。

- **[2026-10 · 首次预印本] HI3D 3.0 (Twinkle3D): Object-specific 3D Asset Generation with High Resolution** · arXiv · [Paper](https://arxiv.org/abs/2610.11685v2) · [PDF](https://arxiv.org/pdf/2610.11685v2)
  Twinkle3D是Hi3D3.0的几何模型，目标是单图对象的铭文、标记、重复薄结构等object-specific fidelity。报告沿O-Voxel/FaithC的每cell多surface-sheet表示改进AE与watertight提取，保留2048³级细节；重设DiT及分布训练以处理至300K几何token，并强化初始生成和细粒度image–3D对应。具体网络/损失和watertight构造未充分展开，按技术报告的机制描述理解。单stage属于生成阶段数，不能推单个denoising step或原生artist topology。

- **[2026-07 · 会议月] Rethinking 3D Shape Generation: Diffusion over Superquadrics** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/liu26eo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26eo/liu26eo.pdf)
  直接在显式超二次曲面参数集上扩散，以紧凑几何基元提供部件编辑与参数约束。

- **[2026-07 · 会议月] CG-MLLM: Captioning and Generating 3D content via Multi-modal Large Language Models** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/huang26be.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26be/huang26be.pdf) · [Code](https://github.com/dreaming-huang/CG-MLLM)
  联合文本顺序建模和三维latent块生成，把物体理解与几何合成接入双Transformer框架。

- **[2026-06 · 会议月] UniLat3D: Geometry-Appearance Unified Latents for Single-Stage 3D Generation** · CVPR 2026 Findings · [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.pdf) · [Code](https://github.com/UniLat3D/UniLat3D)
  UniLat3D将多视图视觉特征投影到表面体素，稀疏编码后在空位置补零，再压缩为低分辨率稠密几何/外观联合latent。单一flow Transformer生成UniLat，上采样同时预测占据并剪枝，再用稀疏Gaussian或mesh decoder输出资产。Mesh采用逐层八分细化，从64³提升到512³；先训到256³，再冻结旧路径单训256→512分支。局部放大深度/法线监督补细节，解码后移除退化面并填小孔。

- **[2026-06 · 会议月] TopoMesh: High-Fidelity Mesh Autoencoding via Topological Unification** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.pdf)
  Topo-Remesh将输入转为统一DMC网格，Topo-VAE直接监督连接、顶点和法线，再接图像条件生成；保留重网格失真、GT拓扑训练与锐边/整体表面差异。

- **[2026-06 · 会议月] Native and Compact Structured Latents for 3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS.2)
  O-Voxel直接存边相交、dual顶点及PBR属性；SC-VAE以16倍空间下采样压缩，再用结构、几何、材质三个flow模型生成。比较时保留表面范围、token维数和实际分辨率。

- **[2026-06 · 会议月] LoG3D: Ultra-High-Resolution 3D Shape Modeling via Local-to-Global Partitioning** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.pdf)
  把高分辨UDF切成重叠局部块，用卷积保细节、稀疏Transformer传播全局上下文。

- **[2026-06 · 会议月] LATTICE: Democratize High-Fidelity 3D Generation at Scale** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.pdf)
  用粗几何可获得的体素中心作为query，让连续latent同时具备全局紧凑性与位置结构。

- **[2026-06 · 会议月] Fast3Dcache: Training-free 3D Geometry Synthesis Acceleration** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.pdf) · [Code](https://github.com/Westlake-AGI-Lab/Fast3Dcache)
  按占据变化预测缓存配额，再用速度与相邻速度差选择稳定token，比较稀疏结构阶段的质量、FLOPs和实测吞吐。

- **[2026-04 · 首次预印本] Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation** · arXiv · [Paper](https://arxiv.org/abs/2605.13862v1) · [PDF](https://arxiv.org/pdf/2605.13862v1)
  Seed3D2.0以locality-aware VecSet VAE压缩几何并稀疏路由SDF query，image条件rectified-flow DiT先生成粗结构，再用部分加噪coarse latent和voxel位置先验细化。统一PBR模型以双stream MMDiT联合生成albedo与metallic/roughness，MoE扩容量、VLM语义在SFT阶段加入。PartSeg分部再由PartDiT补全part几何，场景layout和训练外articulation另组成suite；后者结合几何轴候选、VLM选择、生成视频运动先验和可微render拟合范围。

- **[2025-10 · 会议月] MS3D: High-Quality 3D Generation via Multi-Scale Representation Modeling** · ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.pdf)
  MS3D以有位姿的多视角RGB和法线重建mesh。层次结构latent从粗到细，Transformer处理全局关系，稀疏卷积注入局部信息；占据预测筛选体素并分裂为8子节点。跨尺度插值特征拼接后由MLP解码连续SDF，SAMv2多尺度图像特征通过视图感知局部cross-attention注入相应层。几何后轻量纹理autoencoder融合RGB、几何位置与法线，并补全未见区域。层次占据、TSDF及多尺度颜色/法线渲染共同监督。

- **[2025-10 · 会议月] Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction** · ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.pdf) · [Code](https://github.com/caiyuanhao1998/Open-DiffusionGS)
  DiffusionGS在多视角RGB图像上加噪，每个去噪步将干净条件视图、带噪视图和相机射线映射为逐像素3D Gaussian，再联合渲染干净视图作为x0预测。共享Gaussian使多视角通过同一3D表示交互，30步DDIM后直接输出Gaussian。混合训练以视点位置/朝向角约束保持重叠，物体与场景使用不同深度范围的双解码器。RPPC以射线到世界原点的最近点和方向编码相机，为网络提供几何参数化偏置。

- **[2025-06 · 会议月] Structured 3D Latents for Scalable and Versatile 3D Generation** · CVPR 2025 · [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS)
  SLAT在稀疏体素上联合承载局部几何与外观，通过两阶段flow和不同decoder输出Gaussian、RF或mesh；按latent尺度、输出表示和全链成本比较。


### 直接网格与部件结构

- **[2026-12 · 首次预印本] TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation** · arXiv · [Paper](https://arxiv.org/abs/2612.05606v1) · [PDF](https://arxiv.org/pdf/2612.05606v1)
  TopoRefine针对生成mesh的顶点偏移和局部数量错误，以全局latent同时支持计数与坐标恢复。输入占据的粗网格定义候选单元；slot logits的前缀和在0到K间选数量，再以单元中心、固定rank编码及count构造坐标query。先用GT-count teacher forcing学习重建映射，再冻结两个decoder，以参考teacher latent和重建损失只适配坏顶点encoder。修正顶点后，latent flow预测对称边分数，三边过阈值成三角，并按预测法线定向。

- **[2026-12 · 会议月] MoCA: Mixture-of-Components Attention for Scalable Compositional 3D Generation** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/153055) · [PDF](https://arxiv.org/pdf/2512.07628v1)
  MoCA以rectified flow联合生成各组件vecset latent，由冻结decoder分别解码。局部块中形状token仅自注意，压缩token可读形状及压缩token，anchor可读全部本组件token。全局块逐head以anchor sigmoid分数路由25%相关组件的全token，其余组件保留8倍压缩上下文；分数乘key。训练按归一化分数随机选择，测试确定性top-k；随机ID embedding区分组件。

- **[2026-12 · 会议月] Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/153133) · [PDF](https://arxiv.org/pdf/2610.21850v1) · [Code](https://github.com/zhao-yiqun/structparts-code)
  StructParts先用Hunyuan3D生成粗mesh、P3-SAM标注part，给每个part的latent同时定义归一化局部128³和共享全局512³坐标；21层DiT交替局部part内和全局part间attention，各层保留DINOv2图像条件。以flow matching微调整体形状先验，继承几何细节和整体布局。合并/拆分scaffold标签后重采样选定part latent，未选token保持固定。

- **[2026-12 · 首次预印本] DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation** · arXiv · [Paper](https://arxiv.org/abs/2612.06105v2) · [PDF](https://arxiv.org/pdf/2612.06105v2)
  DuetCrafter用整物体四视图作为共享空间计划，生成同相机的部件视图，再由Step1X-3D生成复杂自由曲面；规则部件以程序构造。VLM在渲染像素上标记接触区，反投影到mesh后以最小二乘估计刚体对齐；局部穿插则由控制柄、固定锚点和ARAP传播形变。slot/fit/hang关系组成装配树与邻接边，自顶向下装配并用渲染反馈修订，重复部件可共享mesh。

- **[2026-12 · 首次预印本] Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation** · arXiv · [Paper](https://arxiv.org/abs/2612.01125) · [HTML](https://arxiv.org/html/2612.01125v1) · [Code](https://github.com/Tianhang-Cheng/Anchor4D/blob/e1667e249da7a30fae88633e8bf9bf4b2d92da87/pipeline.py)
  Anchor4D把mesh边长最短路距离加入attention logits，以component-aware FPS选surface anchors；同一连通分量使用可学习bandwidth的负测地距离，跨分量使用欧氏距离加可学习penalty。Motion VAE的encoder/decoder共同接收参考mesh，512个anchor×32channels编码运动，decoder混合anchor局部仿射运动生成逐顶点轨迹。Video-conditioned flow transformer读取冻结Wan2.2特征、camera投影与AllTracker相关反馈，4步Euler采样；第一步用video，后续步用当前轨迹投影的tracker反馈。输出保持输入mesh拓扑及顶点对应关系。

- **[2026-11 · 首次预印本] TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation** · arXiv · [Paper](https://arxiv.org/abs/2611.37005) · [PDF](https://arxiv.org/pdf/2611.37005v1)
  TOPFlow将每个父体素的8子占据建模为255种非空模式的联合后验。空间条件树保留完整先前决策，分支logits加合法完成数log-offset，使零logits对应模式均匀先验；完整模式似然训练。共享DiT特征上批量评估127树状态，枚举后验均值驱动连续flow，逐层细化后以Nexus连接模型成mesh。数量K、粗分配L和细布局三个温度分别变换同一后验的条件因子，固定后验下保留相应边缘分布。

- **[2026-11 · 首次预印本] Rattan: Growing Meshes with Structured Discrete Flows** · arXiv · [Paper](https://arxiv.org/abs/2611.36991) · [PDF](https://arxiv.org/pdf/2611.36991v1)
  Rattan把顶点和连接分为两种连续时间马尔可夫链。Octree Flow在255非空子模式间展开八叉树，目标剩余子树规模决定事件强度，均匀拓扑顺序允许跨深度推进；Generator Matching学习强度λ和模式Q。Edge Flow从空图仅插入边，每无向边速率为两端λ×邻居pointer之和，稀疏状态配合候选softmax竞争。训练时GT事件可直接采样，推理用冻结速率tau-leap；边温度调整条件信念，最后以3-clique提取面。

- **[2026-10 · 首次预印本] BrickWright: Agentic Creation of Physically Feasible Brick Builds** · arXiv · [Paper](https://arxiv.org/abs/2610.31651) · [PDF](https://arxiv.org/pdf/2610.31651v1) · [Code](https://github.com/AvaLovelace1/brickwright/tree/cea7e4cf66948ebf37ff231a5c91a07270353d6a)
  BrickWright让预训练编码agent用BrickLayer从固定库件生成新组合。检索覆盖17000+ LDraw部件，BrickNet注释提供typed connector；相对摆位、连接和层级子构建替代逐件绝对矩阵。agent写create_build与自测，固定碰撞/悬空检查和自定义测试组成反馈，render供视觉修订再finalize。碰撞mesh内缩0.1mm容纳紧配合，悬空以接地连接或向上支撑可达性判断；关节树支持指定参数pose，连通组件策略由任务/自测决定。

- **[2026-09 · 首次预印本] SAM3D-Part: Interactive Part Selection and Generation from 3D Objects** · arXiv · [Paper](https://arxiv.org/abs/2609.15639v1) · [PDF](https://arxiv.org/pdf/2609.15639v1)
  SAM3D-Part按输入mesh和点击生成的2D part mask，直接生成完整选中part几何。RGB/mask的DINOv2特征与point-map按同patch channel融合，再与Hunyuan ShapeVAE mesh anchors串接，减少重复2D token。两阶段先生成occupancy及source-frame dense XYZ，再细化几何；对应voxel的局部/全局坐标闭式拟合等比scale和translation，训练只center/scale而不旋转canonicalize，方向一致由学习承担。已提取part的二值voxel cache附到anchor以约束后续查询，适合交互拆分/部件复用。

- **[2026-08 · 首次预印本] HiFi-BRep: High-Fidelity Latent Representation for Robust B-Rep Generation** · CVPR 2026 · [Paper](https://arxiv.org/abs/2608.16485) · [PDF](https://arxiv.org/pdf/2608.16485v2) · [Code](https://github.com/1nnoh/HiFi-BRep)
  以Bezier face/edge参数与edge-face邻接矩阵共同表示B-rep。face/edge双流在Topo-Mask下仅对邻接元素做cross-attention，再由48个learnable queries池化固定长度latent。decoder先预测face/edge数量形成hard padding mask，再并行预测几何与邻接；row-wise softmax对两个关联face分配等质量target，推理每edge选top-2。先训练VAE，再在latent上训练DiT，最后单次VAE解码；“单阶段”指几何/拓扑decoder。

- **[2026-07 · 会议月] XSpecMesh: Quality-Preserving Auto-Regressive Mesh Generation Acceleration via Multi-Head Speculative Decoding** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/chen26dn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dn/chen26dn.pdf)
  以条件cross-attention多头提出后续mesh token，再经骨干阈值验证减少串行解码。

- **[2026-07 · 会议月] SPADA: A Verifiable Test-Driven Agent for Controllable Parametric CAD Assembly Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zheng26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26q/zheng26q.pdf)
  围绕可编辑多文件CAD工作区，以规范、编译观察与确定性测试反复修复。

- **[2026-07 · 会议月] PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yang26cf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26cf/yang26cf.pdf)
  把部件物理蓝图与连续关节参数分开预测，并在生成latent内联合实现。

- **[2026-07 · 期刊出版月] Nexus: Native Mesh Generation with Diffusion** · ACM TOG 2026 · [Paper](https://doi.org/10.1145/3811344) · [PDF](https://arxiv.org/pdf/2607.13563)
  用9bit八叉树逐层生成顶点，再以spacetime拓扑latent生成边和三环候选面；区分50K点几何、AE连接重建与图条件语义，保留法向定向后处理。

- **[2026-07 · 首次预印本] Meshy T2: Fast Native Mesh Generation with Flow Matching** · arXiv · [Paper](https://arxiv.org/abs/2607.28675) · [PDF](https://arxiv.org/pdf/2607.28675)
  每顶点连续latent联合预测边与半边后继面，voxel/mesh双flow图生网格；115个生成参考资产的retopology与image-only协议、顶点预算与拓扑条件分别比较。

- **[2026-07 · 首次预印本] LATO.2: Factorized 3D Mesh Generation with Vertex and Topology Flow** · arXiv · [Paper](https://arxiv.org/abs/2607.10623v2) · [PDF](https://arxiv.org/pdf/2607.10623v2)
  LATO.2将顶点与连接拆成V-VAE/V-Flow和T-VAE/T-Flow，两支共享粗voxel scaffold。VDF的position/normal/到面顶点位移先高分辨率聚合，稀疏细分/剪枝后用sub-voxel offset恢复连续顶点。T-VAE在训练encoder以GT adjacency mask注入边关系，decoder从per-vertex latent对双向顶点对打分；推理T-Flow只按已实现顶点及粗结构采样拓扑latent，再loop detection恢复面。控制顶点预算、先变形顶点再重采样连接，以及各part归一化占满latent容量后拼回统一坐标，提供造型、局部加密和拓扑适配接口。

- **[2026-07 · 会议月] LATO: 3D Mesh Flow Matching with Structured TOpology Preserving LAtents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhao26bw.html) · [PDF](https://tianhaozhao668.github.io/LATO/static/paper/2603.06357v1.pdf) · [Code](https://github.com/TianhaoZhao668/LATO)
  表面点到所在三角形三顶点的位移编码到T-Voxel，再逐层剪枝顶点、预测边；区分AE/生成、GT结构/图生和三环面恢复条件。

- **[2026-07 · 会议月] Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhang26de.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26de/zhang26de.pdf) · [Code](https://github.com/zqwlearning/HiCAD-Code)
  用草图和完整/部分说明的四任务联合训练，再以执行后的体积与面邻接图奖励优化。

- **[2026-07 · 会议月] GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf)
  将CAD几何验证的成功与近错采样转为离线SFT数据，减少部署时采样依赖。

- **[2026-07 · 会议月] CRAG: Can 3D Generative Models Help 3D Assembly?** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf) · [Code](https://github.com/ai4ce/CRAG)
  以双向耦合flow同时恢复碎片位姿和补全整体形状，让生成先验与部件证据相互约束。

- **[2026-07 · 会议月] Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yuan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26p/yuan26p.pdf) · [Code](https://github.com/BoYuanVisionary/Pro-CAD)
  先确认遗漏或矛盾的尺寸，再把规范交给CAD编码器，比较澄清质量与最终几何。

- **[2026-07 · 会议月] Bridging Tokens and Geometry: Token-wise 3D Supervision for CAD Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/guan26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26g/guan26g.pdf)
  给CAD自回归参数token加入可微三维点监督，并用语法规则补齐结构token。

- **[2026-07 · 会议月] Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf) · [Code](https://github.com/JohanStackk/FutureCAD)
  将自然语言操作数查询落到当前B-Rep边/面，连接程序生成与高级CAD操作。

- **[2026-06 · 会议月] UniPart: Part-Level 3D Generation with Unified 3D Geom-Seg Latents** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.pdf)
  在整体latent中联合生成几何与部件分割，再以双坐标空间细化每个部件。

- **[2026-06 · 会议月] SwiftTailor: Efficient 3D Garment Generation with Geometry Image Representation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/Qualcomm-AI-research/garment-gen)
  VLM纸样预测接语义/缝合几何图，前馈构造衣物网格；0.02秒构造与14.78秒完整管线分别记录。

- **[2026-06 · 会议月] PartDiffuser: Part-wise 3D Mesh Generation via Discrete Diffusion** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.pdf)
  部件间自回归、部件内离散扩散，分别提供全局和局部点云条件。

- **[2026-06 · 会议月] Muses: Designing, Composing, Generating Nonexistent Fantasy 3D Creatures without Training** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.pdf)
  以骨架规划组合源生物的SLAT，在紧凑voxel空间补接，再以渲染图编辑重生外观；分别检查部件对应、解码几何与模块失败分母。

- **[2026-06 · 会议月] MeshWeaver: Sparse-Voxel-Guided Surface Weaving for Autoregressive Mesh Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.pdf)
  以表面稀疏体素作顶点嵌入、局部预测条件和生成支架，逐顶点编织mesh。

- **[2026-06 · 会议月] MeshRipple: Structured Autoregressive Generation of Artist-Meshes** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/MayMhappy/MeshRipple)
  BFS frontier约束面增长，结合稀疏历史attention与下一root指针减少截断AR的破面。

- **[2026-06 · 会议月] MeshMosaic: Scaling Artist Mesh Generation via Local-to-Global Assembly** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.pdf) · [Code](https://github.com/Xrvitd/MeshMosaic)
  以参考形状分patch、局部量化与边界/全局点云条件生成原生三角序列，比较细节、接缝与每patch增加的采样预算。

- **[2026-06 · 会议月] MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/meshflow)
  MeshVAE把连续顶点、法线与连接嵌入压至约顶点数1/4，再以rectified flow并行生成；显式区分邻接阈值、三环恢复、补洞开关与批量计时。

- **[2026-06 · 会议月] FlashMesh: Faster and Better Autoregressive Mesh Synthesis via Structured Speculation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.pdf)
  在hourglass的面/点/坐标层并行起草，经顶点共享修正和骨干验证提高token吞吐；按草稿长度、接受产量、参数增长和几何误差比较。

- **[2026-06 · 会议月] FACE: A Face-based Autoregressive Representation for High-Fidelity and Efficient Mesh Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.pdf)
  把一张三角面压为主Transformer的单token，再以轻量CausalMLP逐坐标解码。

- **[2026-06 · 会议月] BiMotion: B-spline Motion for Text-guided Dynamic 3D Character Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/wangmiaowei/BiMotion)
  固定mesh顶点轨迹压成B-spline控制点再生成motion latent，可重采样帧率，但不生成任意长新语义动作。

- **[2026-05 · 首次预印本] Helix4D: Complex 4D Mesh Generation** · NeurIPS 2026 · [Paper](https://arxiv.org/abs/2605.26109) · [HTML](https://arxiv.org/html/2605.26109v1)
  Helix4D把Trellis2的O-Voxel、Sparse Compression VAE及稀疏结构/几何/材质三阶段flow模型扩展为视频条件mesh序列。O-Voxel保存局部几何、连接及材质，支持开放表面、薄结构与内部表面。每帧token通过局部时间window和全局首帧anchor交换信息；训练用GT首帧latent、仅对后续帧算flow loss，采样用冻结Trellis2生成clean首帧条件。4D RoPE把空间低频bands分配给时间，保持attention维度与参数量，空间保留比例0.75、时间0.25；该设计与在空间RoPE上叠加时间相位分别比较。

- **[2026-04 · 首次预印本] ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation** · arXiv · [Paper](https://arxiv.org/abs/2604.10992) · [PDF](https://arxiv.org/pdf/2604.10992v2)
  ArtiCAD由Design先指定connector局部frame、语义和关节树，Generation分别生成带connector的FreeCAD部件，再以确定性solver对齐装配。connector在局部几何生成时细调实际位置，重复/镜像部件经刚体变换派生。Review从多视图和运动关键帧评判，CODE/DESIGN路由只回滚受影响部件或上游计划。FAISS Good/Issue经验供Design正反检索，Generation只取Good案例，API文档另库；经验更新发生在任务间，模型权重保持固定。

- **[2026-04 · 会议月] Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3a4e2c6a07ede771fbe53201d31df1e9-Paper-Conference.pdf) · [Code](https://github.com/Whalesong-zrs/Stroke3D)
  将画布点击的二维关节点、连边E与文本转成三维骨架，再以骨架条件的多视图生成与mesh重建得到带纹理资产，最后调用外部Blender自动蒙皮。Sk-VAE用GCN/TransformerConv编码关节图并重建XYZ；Sk-DiT在邻接图上去噪，拼接二维坐标条件并对CLIP文本做cross-attention。输入E同时给定目标骨架的连接关系。

- **[2026-04 · 首次预印本] BrickNet: Graph-Backed Generative Brick Assembly** · CVPR 2026 · [Paper](https://arxiv.org/abs/2604.22984) · [PDF](https://arxiv.org/pdf/2604.22984v1) · [Code](https://github.com/kulits/BrickNet) · [Dataset](https://kulits.github.io/BrickNet/)
  将LDraw部件标注为stud、hinge、axle、ball、fixed五类connector，边以连接位置、flip、旋转/slide参数确定局部SE(3)。图采spanning tree，每步增加part并连接到已有结构，执行build program恢复全局6DoF pose。旋转量化到1度，slide到1 LDU；1 LDU约0.4 mm。图连接参数减少直接累积绝对pose时的数值压力，碰撞约束另检。

- **[2026-03 · 所读版本月] Topology-Preserved Auto-regressive Mesh Generation in the Manner of Weaving Silk** · ICLR 2026 · [Paper](https://arxiv.org/html/2507.02477v3) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b739d7ae14c0dd4c7619476f3f80ec98-Paper-Conference.pdf) · [Code](https://github.com/gaochao-s/Mesh-Silksong)
  按BFS层与半边顺序编码顶点，以层内/层间矩阵及C/U/E token组织连通分量；点条件AR生成，显式区分量化、分层解码与可选manifold修复。

- **[2026-03 · 首次预印本] ArtLLM: Generating Articulated Assets via 3D LLM** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.pdf) · [Code](https://github.com/AuthorityWang/ArtLLM)
  用点云条件3D语言模型生成部件框和关节蓝图，以XPart生成部件几何，再按碰撞体积变化修整关节范围。

- **[2026-01 · 首次预印本] AutoRegressive Generation with B-rep Holistic Token Sequence Representation** · CVPR 2026 · [Paper](https://arxiv.org/abs/2601.16771) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_AutoRegressive_Generation_with_B-rep_Holistic_Token_Sequence_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/123qiang06/BrepARG)
  以统一VQ-VAE把face的32×32 UV采样点和edge的32点广播网格编码为各4个geometry token；bbox六坐标独立均匀量化为6个position token，face index token表达edge两侧face邻接。face block为6＋4＋1 token，edge block为2＋6＋4 token。先列全部face再列edge，以START/SEP/END分隔；最高度face起始、优先低度邻居的DFS与MAX-IDX-A edge排序收紧拓扑关联。随机face index循环偏移增加重编号变化。

- **[2025-10 · 首次预印本] FullPart: Generating each 3D Part at Full Resolution** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.26140v1)
  先生成部件box布局，再让各部件独享64³ grid；用全局中心/角点编码协调不同尺度，分开比较局部细节、布局条件、部件覆盖与完整成本。


### 纹理材质与可重光照

- **[2026-12 · 会议月] DirectUV: Image-Conditioned UV Texture Generation with Surface-Aware Positional Encoding** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/153147) · [PDF](https://arxiv.org/pdf/2609.34651v4)
  把UV到三维表面的坐标用于DiT多层RoPE；以软条件重生成UV，分别检查接缝、遮挡区域和去噪阶段成本。

- **[2026-12 · 首次预印本] ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control** · arXiv · [Paper](https://arxiv.org/abs/2612.05511v1) · [PDF](https://arxiv.org/pdf/2612.05511v1)
  ContiStyle3D在同稀疏支撑上建立F00/F10/F01/F11四端点：高通亮度/色残差参考与分组attention生成纹理载体F10，再分别相对原载体和纹理载体拟合调色板，得到F01/F11。分组描述符用于路由，attention的key/value仍来自原始token。K=(F11−F10)−(F01−F00)记录载体相关颜色方向差，双线性面F00+αΔT+βΔCs+αβK恢复四角，缓存端点后直接解码中间状态。

- **[2026-07 · 会议月] SAMT: Generating Structured Avatar Meshes and Textures from a Single Image** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26bf/wang26bf.pdf)
  先以脸域三维先验生成显式头部mesh，再用六视人脸先验完成纹理。

- **[2026-06 · 会议月] UniTEX: Universal High Fidelity Generative Texturing for 3D Shapes** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.pdf) · [Code](https://github.com/HKUST-SAIL/UniTEX)
  将二维多视图纹理投影后，在triplane-cube颜色函数中补全遮挡；用同一粗纹理分别比较全UV、不可见区域和纯场查询。

- **[2026-06 · 会议月] TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.pdf)
  在表面邻域存原生属性grid，以同空间稀疏参考条件学习纹理与分部标签。

- **[2026-06 · 会议月] Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.13852v1)
  把域身份编码为逐层广播的低秩bias，用分阶段训练和按层/时间切域平衡mesh纹理真实感与投影一致性。

- **[2026-06 · 会议月] Photo3D: Advancing Photorealistic 3D Generation through Structure-Aligned Detail Enhancement** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.pdf) · [Code](https://github.com/Liangsanzhu/Photo3D)
  以GPT-4o增强的四视图监督迁移真实感，通过同位置CLIP crop和单向DINO patch匹配，适配耦合生成与两类独立纹理模型。

- **[2026-06 · 会议月] NI-Tex: Non-isometric Image-based Garment Texture Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SII-Hui/NI-Tex)
  跨姿态/拓扑衣物参考图生成PBR视图并迭代烘焙，区分真实材料恢复与合成MR监督。

- **[2026-06 · 会议月] NaTex: Seamless Texture Generation as Latent Color Diffusion** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.pdf)
  联合几何与颜色VAE，使逐点配对条件约束原生三维颜色latent。

- **[2026-06 · 会议月] MV2UV: Generating High-quality UV Texture Maps with Multiview Prompts** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.pdf)
  把生成多视图作为UV扩散的语义参考，直接补全遮挡纹理而非只做回投影。

- **[2026-06 · 会议月] MatLat: Material Latent Space for PBR Texture Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/KAIST-Visual-AI-Group/MatLat)
  以与RGB先验相容的单一PBR latent代替分开编码，并同时约束token到像素的局部对应。

- **[2026-06 · 会议月] CustomTex: High-fidelity Indoor Scene Texturing via Multi-Reference Customization** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.pdf)
  多参考实例mask引导UV纹理的VSD与超分梯度，保留48小时逐场景优化预算及RGB纹理能力边界。

- **[2026-06 · 会议月] CaliTex: Geometry-Calibrated Attention for View-Coherent 3D Texture Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.pdf)
  让参考外观经几何条件路由，并按3D部件限制跨视attention，减少错贴与接缝。

- **[2026-04 · 会议月] LumiTex: Towards High-Fidelity PBR Texture Generation with Illumination Context** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/9067f9e64c6868279e9af14c796aef25-Paper-Conference.pdf) · [Code](https://github.com/LumiTexPBR/LumiTex) · [Dataset](https://objaverse.allenai.org/)
  输入mesh和参考图，以VAE/DINOv2图像特征、normal/XYZ几何token和material embedding融合条件；multi-view DiT连接各视图latent。先训练shaded illumination分支，再冻结它，以共享shaded keys/values分别引导albedo与metallic–roughness分支。geometry-guided LVSM从稀疏材质视图合成补充视图，反投影、角度加权和UV烘焙输出带PBR材质资产。

- **[2025-12 · 首次预印本] Lafite: A Generative Latent Field for 3D Native Texturing** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.pdf)
  将带色表面点编码为稀疏连续颜色场latent，复用白色点云编码几何条件，以rectified flow依次生成albedo与roughness/metallic。


### 条件控制与几何补全

- **[2026-11 · 首次预印本] Mining and Simulating Engineer Workflows for Agentic CAD Modeling** · arXiv · [Paper](https://arxiv.org/abs/2611.38444) · [PDF](https://arxiv.org/pdf/2611.38444v1) · [Code](https://github.com/workflowcad/Workflow-CAD/tree/042fda41a171add7d7237bf849123dc22c4b7399)
  Workflow-CAD从原生feature tree与assembly关系提取工程意图级动作：约8500部件归并25建模workflow，配8种profile与1视觉工具；约97800装配提取20动作及pose/view共22工具。共享坐标、语义reference、profile预检把动作映射到SolidWorks原生操作，执行后验证体积/连通性/实体数并rollback。装配以接地、joint、闭环和耦合策略组织，finish需保存状态并通过采样运动或指定pose/自由度检查。

- **[2026-11 · 首次预印本] Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings** · arXiv · [Paper](https://arxiv.org/abs/2611.02659) · [PDF](https://arxiv.org/pdf/2611.02659v1) · [Code](https://github.com/gNucleus-AI/freecad-validator/tree/e4c421239759826a40f361bd8319ed366a48a65d)
  Parametric CAD Bench v3研究原生参数CAD生成的交付评估：文本创建30、同agent先建base再编辑30、工程图40，要求FCStd实体和feature结构。隔离verifier分别测几何与规格；几何由表面类型面积、体积、总面积、惯量与face-center ICP组合，OBB/实体/feature完整性先gate。规格按失败/不可测参数预算扣分，几何与规格用harmonic mean，编辑任务再对base/target两奖励取harmonic mean。

- **[2026-10 · 首次预印本] Look Where You Can: Active View Selection for CAD Reconstruction under Occlusion** · arXiv · [Paper](https://arxiv.org/abs/2610.11954) · [PDF](https://arxiv.org/pdf/2610.11954v1)
  SightCAD从已取得的36张已校准候选图中选择K张供CadQuery生成。冻结DINOv2逐图编码，跨view transformer结合pose预测logits，训练无放回采样、推理top-K。先SA-max蒸馏selector和混合视图SFT，再以组相对奖励训练selector、对组内最佳subset作generator SFT，最后冻selector做generator GRPO。奖励为执行后solid IoU，无效代码−0.5；梯度不穿过离散选图和CAD内核，模块分阶段分配信用。

- **[2026-10 · 会议月] IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [PDF](https://aclanthology.org/2026.emnlp-main.1466.pdf) · [Code](https://github.com/KnowledgeXLab/IterCAD)
  工程图/编辑的原生CAD闭环，用有效率和包含失败的CD-TR衡量；与同名program-repair预印本区分。

- **[2026-09 · 首次预印本] CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design** · arXiv · [Paper](https://arxiv.org/abs/2609.16251) · [PDF](https://arxiv.org/pdf/2609.16251v2) · [Code](https://github.com/Zdong104/CADWORLD/tree/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a)
  CADWorld把设计指令、可选原生初始文档、参考图和任务专用检查封装为FreeCAD交互任务。agent观察截图/近期轨迹并发鼠标键盘序列，结束后host解析保存的FCStd及辅助输出，逐项检查实体、尺寸、约束、特征历史、装配joint及工艺/仿真结果。全required checks通过才成功，连续几何误差只供诊断；11类first-applicable失败归因区分未保存、结构、几何和过程，保留中途UI原因不可识别的边界。

- **[2026-08 · 首次预印本] RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation** · arXiv · [Paper](https://arxiv.org/abs/2608.05714) · [PDF](https://arxiv.org/pdf/2608.05714v5)
  RA-CAD以同一policy生成参数序列、读取执行结果、产生post-execution critique再改写。状态明确含文字目标、当前code、执行状态/错误和critique；执行器属于环境，生成/批评是policy动作。先CCB监督冷启，再FAO对完整Generate–Execute–Critique–Rewrite轨迹做GRPO，终局reward给全部policy code与critique token同一组优势。critique可接受结果并停止或引导下一轮，不需要独立critic/value模型；终局目标优化批评的任务效用，内容事实正确性需另外评价。

- **[2026-08 · 首次预印本] IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views** · arXiv · [Paper](https://arxiv.org/abs/2608.24020) · [PDF](https://arxiv.org/pdf/2608.24020v2)
  IterCAD由Wu等把带尺寸正交图到CadQuery建模为REVISE/STOP程序修复，与Hu等EMNLP同名方法分别识别。状态为原始图及此前think/decision/code历史，先生成初稿，再学修订和正确停止，最后优化完整轨迹。ShapeSpec在workplane、profile、extrude、cut、hole和edge finish上注入一或两处语义扰动，过滤退化/不变情况，生成仍可执行的错误几何；正确或等价状态监督STOP。主文状态未列外部执行反馈或新增render观察，机制描述保持该信息边界。

- **[2026-08 · 首次预印本] Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing** · arXiv 2026 · [Paper](https://arxiv.org/abs/2608.02711) · [PDF](https://arxiv.org/pdf/2608.02711v3)
  Hunyuan3D-VLM把几何XYZ/normal与RGB语义经VecSet、Q-Former压成512个3D token；MLP connector把VLM hidden states送入由Hunyuan3D-2.1初始化的DiT。文本生成采用flow matching；编辑及语义part提取再把源对象表示与noisy latent拼接到self-attention。三维理解、原生几何生成和source-conditioned编辑共享接口，最终继续预训练分成三个任务分支。

- **[2026-07 · 会议月] 3D MeanFlow: One-Step Point Cloud Completion and Generation via Average-Velocity Transport** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhong26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26b/zhong26b.pdf)
  将平均速度输运用于点集一步补全/生成，并单独量测接入检测器后的收益。

- **[2026-07 · 会议月] Towards Scalable and Consistent 3D Editing** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xia26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xia26h/xia26h.pdf) · [Code](https://github.com/LVLab-SMU/3DEditFormer) · [Dataset](https://huggingface.co/datasets/XiaRho/3DEditVerse/tree/main)
  冻结TRELLIS，在各层加入两个source cross-attention分支：t≈0的空图像条件提取结构特征，t≈1的目标图像条件提取语义转移特征，由时间MLP门控融合后生成编辑资产。

- **[2026-06 · 会议月] Order Matters: 3D Shape Generation from Sequential VR Sketches** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.pdf) · [Code](https://github.com/chenyizi086/VRSketch2Shape)
  保留三维草图的笔画与点序，合成预训练后少量真实微调；自由手绘与贴参考表面采集分开。

- **[2026-06 · 会议月] ViLearn: Accelerating Training Convergence of Image-to-3D Generation via Visibility Learning** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.pdf)
  在训练预处理中按GT可见点的decoder attention分组VecSet token，为可见图像对应与隐藏形状先验赋予不同位置编码，改善指标收敛步数。

- **[2026-06 · 会议月] Text-Image Conditioned 3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/Jumpat/tigon)
  以共享latent中的图像/文本双DiT和逐层零初始化桥接联合生成mesh或3DGS；固定图文条件比较桥接贡献，并单列低信息视角、双底座成本和冲突提示。

- **[2026-06 · 会议月] ShapeR: Robust Conditional 3D Shape Generation from Casual Captures** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/ShapeR)
  以稀疏度量SLAM点、带pose图像和caption条件化VecSet flow，生成完整对象mesh；178对象/7实景和不同输入条件的偏好实验分开。

- **[2026-06 · 会议月] REVIVE 3D: Refinement via Encoded Voluminous Inflated prior for Volume Enhancement** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.27504v1)
  将轮廓与局部mask膨胀成显式体积先验，再经3D latent加噪精修；体积、法向熵和语义相似度联合比较平面插图的mesh生成。

- **[2026-06 · 会议月] Points-to-3D: Structure-Aware 3D Generation with Point Cloud Priors** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.pdf)
  把可见点云编码为结构latent与mask，在补全缺失几何时显式使用观测区域。

- **[2026-06 · 会议月] Image-Guided Geometric Stylization of 3D Meshes** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/changwoonchoi/GeoStyle)
  风格LoRA引导逐面Jacobian与全局Poisson重建；部件cage先调大结构，再细化表面，并独立评价选区外位移和形变有效性。

- **[2026-06 · 会议月] Breaking the 3D Dataset Bottleneck: Fast Scalable Generation of Aligned 3D Assets from Scratch for Category 6D Pose Estimation and Robotic Grasping** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf)
  以人工筛选的深度父模板扩展纹理并生成规范朝向mesh，再分别评测位姿迁移与仿真/实机抓取，保留模板相关性、训练协议和失败类别。

- **[2026-06 · 会议月] CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.pdf) · [Code](https://github.com/cupid3d/Cupid)
  两阶段flow联合生成完整canonical物体与UV相机对应场，以pose对齐特征细化SLAT；可见面、输入重渲、四新view语义与场景配准分开评测。

- **[2026-06 · 会议月] AnchorFlow: Training-Free 3D Editing via Latent Anchor-Aligned Flows** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.22357v1) · [Code](https://github.com/ZhenglinZhou/AnchorFlow)
  以单步近似噪声锚差更新3D latent，免训练免mask编辑；100个均衡编辑样本展示类别相关的语义修改与目标图相似度取舍。

- **[2026-06 · 会议月] Affostruction: 3D Affordance Grounding with Generative Reconstruction** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/chrockey/Affostruction)
  RGBD与相机把DINO特征融合到稀疏voxel，flow生成完整形状并预测文字affordance；按部分输入、GT完整形状和主动view协议分别比较。

- **[2026-04 · 会议月] Seek-CAD: A Self-refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf)
  Seek-CAD用本地DeepSeek-R1生成SSR参数化CAD，Gemini对逐步渲染与生成推理的对齐给反馈，再修订code。SSR把sketch、extrude/revolve及可选fillet/chamfer/shell组合，CapType按START/SWEPT/END追踪被引用实体。混合向量/全文RAG提供检索示例，schema/功能/示例构成system约束。逐步图突出当前操作并弱化前序实体，最终图保留整体，便于区分构建步骤；外部VLM反馈和本地语言模型分工，不称整个pipeline完全离线。

- **[2026-04 · 会议月] Interp3D: Correspondence-aware Interpolation for Generative Textured 3D Morphing** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2601.14103v1) · [Code](https://github.com/xiaolul2/Interp3D)
  Interp3D从source/target图像生成带纹理的中间三维状态。以预训练TRELLIS为先验，DINOv2条件patch先做语义对应；再将端点SLAT特征投到结构阶段KV网格，按去噪进度从粗patch缩小，重排target KV，与中间状态自己的KV做双端outer-attention融合。纹理阶段对每个中间token分别检索最相似的source/target token，加入自身特征后按原范数归一化，K/V同样更新，容纳不同active voxel数。输出解码为3D Gaussians，适合概念造型和连续外观变换。

- **[2026-04 · 会议月] CAD-Tokenizer: Towards Text-Based CAD Prototyping via Modality-Specific Tokenization** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf)
  CAD-Tokenizer把sketch-extrusion序列编码成primitive级VQ token，mask pooling保留局部原语和全序列上下文，双向adapter对齐冻结LLM的embedding/logit空间。随后同一LLaMA学习文本生成和带原CAD的编辑，FSA在解码时限制curve/数值/结束标记及extrusion状态。VQ预训、adapter对齐和LLM LoRA分阶段训练；语法约束减少无效序列，几何拓扑、编辑意图和原对象保留需独立验证。

- **[2026-02 · 首次预印本] Easy3E: Feed-Forward 3D Asset Editing via Rectified Voxel Flow** · CVPR 2026（作者项目注明录用） · [Paper](https://arxiv.org/abs/2602.21499) · [PDF](https://arxiv.org/pdf/2602.21499v2) · [Code](https://github.com/linchanyi/Easy3E)
  Voxel FlowEdit在TRELLIS稀疏体素中以目标减源速度编辑结构；轮廓梯度与轨迹残差共同校正，SLAT repainting保留源区域，法线引导的多视图模块细化纹理。

- **[2026 · 会议年] TouchDream: 3D Object Completion through Imagined Touch** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)
  TouchDream从局部点云出发，先用SymmCompletion的预训练LSTNet生成粗完整形状；沿该形状周围的球面采样50个候选方向，以射线与凸包交点形成有效触摸位姿。训练时把GT网格渲染的触觉图像编码为一维latent，解码为含25个顶点、固定三角连接的局部chart，并学习旋转/平移对齐。推理时条件扩散以粗点云和位姿预测clean触觉latent，将生成chart合并并采样256个触点，再用点云特征、cross/self-attention与point-shuffle上采样细化几何。想象触摸提供形状先验，GT触觉图像用于训练监督。

- **[2025-10 · 会议月] Hi3DGen: High-fidelity 3D Geometry Generation from Images via Normal Bridging** · ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.pdf)
  Hi3DGen以法线图桥接RGB到几何：干净/加噪双流回归估计法线，先真实域训练，再以合成域只微调加噪流，保持干净流。几何latent生成训练中在线解码预测clean latent，从多视角渲染法线并加监督正则。DetailVerse通过文本整理、FLUX图像、TRELLIS生成和清洗提供高细节几何；法线条件、在线几何监督和合成数据是可分别比较的三个组件。

- **[2025-10 · 首次预印本] ShapeGen4D: Towards High Quality 4D Shape Generation from Videos** · ICLR 2026 · [Paper](https://arxiv.org/abs/2510.06208) · [PDF](https://arxiv.org/pdf/2510.06208v1)
  ShapeGen4D以Step1X-3D/3DShape2VecSet的3D latent VAE与预训练3D DiT为基础。首帧FPS query沿原始动画网格变形追踪到后续帧，使每个latent对应连续物理表面区域；表面点及normal用于编码，TSDF解码后逐帧marching cubes提取mesh。冻结原有单帧DiT块，在全部shape/image hidden states间加入零初始化spatiotemporal attention与帧索引1D RoPE，只训练新增层。训练和推理在各帧共享同一高斯扩散噪声，并调整denoising时间分配。纹理输出另经全局姿态配准、逐帧网格配准与首帧纹理传播。




### 场景生成与三维状态

- **[2026-12 · 首次预印本] Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation** · arXiv · [Paper](https://arxiv.org/abs/2612.04915v1) · [PDF](https://arxiv.org/pdf/2612.04915v1)
  Wayfarer用累积3DGS世界的重投影颜色、深度与法线作为全景生成条件；按放大率0.8/2将区域分成保留、补细节和新生成。深度相符时回贴保留像素，SAM3实例与VLM对象/全景检查驱动局部修复。深度对齐后融合新Gaussian，并以历史自由空间剪枝避免遮挡旧观察。世界检查结合旧位置远场PSNR及路线VLM复核，失败则修复或缩短步长；生成场景支持全向观看与相机路线扩展。

- **[2026-12 · 会议月] Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes** · NeurIPS 2026（已录用） · [Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1) · [Code](https://github.com/SakanaAI/DreamCubed)
  Dream-Cubed直接生成32³ Minecraft类别block ID。共用约280M参数、25层/宽768/8 head DiT，以AdaLN注入biome及时间；比较MD4 masked类别扩散和固定16维block名称embedding上的v-prediction DDPM。MD4每步仅更新mask位置，未mask块保持，支持用户block硬条件；论文通过逐窗生成并固定重叠block扩展世界。原生block同时表示几何、外观和游戏功能，省去学习式几何codec接口。

- **[2026-10 · 首次预印本] LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation** · arXiv 2026 · [Paper](https://arxiv.org/abs/2610.40495) · [PDF](https://arxiv.org/pdf/2610.40495v1)
  冻结视频模型生成多视latent，以RGB、RADSeg语义与SAM/SAM2实例共同蒸馏Gaussian decoder。输入图C-RADIOv3特征注入共享trunk；重建与理解分支各用7层Mamba2＋1层Transformer。每Gaussian含128维语义、12维对象、4维部件特征；共享首帧mask沿轨迹传播，跨帧track pooling形成语义质心。直接Gaussian语义损失与渲染特征损失配合，HDBSCAN在预测语义类内聚类。

- **[2026-07 · 会议月] Orchestrating Spatial Semantics via a Zone-Graph Paradigm for Intricate Indoor Scene Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf)
  用功能区图连接局部物件、区域关系与不规则房间边界，再交替训练语义和几何。

- **[2026-07 · 会议月] TIMI: Training-Free Image-to-3D Multi-Instance Generation with Spatial Fidelity** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cai26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26n/cai26n.pdf)
  在冻结图生三维模型中，用实例mask对应的attention约束和稳定梯度更新改善多实例分离。

- **[2026-07 · 会议月] TextMesh4D: Zero-shot Text-to-4D Mesh Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/dai26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/dai26h/dai26h.pdf)
  把动态显式mesh表示为逐面Jacobian场，经视频先验优化局部形变和全局运动。

- **[2026-07 · 会议月] SphericalDreamer: Generating Navigable Immersive 3D Worlds with Panorama Fusion** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/schnepf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/schnepf26a/schnepf26a.pdf) · [Code](https://github.com/AntoineSchnepf/SphericalDreamer)
  将多层全景生成的点云拼成相连空间，以图像补全和深度调和融合支持多位置全向浏览。

- **[2026-07 · 会议月] SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pfaff26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pfaff26a/pfaff26a.pdf) · [Code](https://github.com/nepfaff/scenesmith)
  分层合成高密度场景，并将物理后处理、资产路由与人类偏好独立评价。

- **[2026-07 · 会议月] LabBuilder: Protocol-Grounded 3D Layout Generation for Interactable and Safe Laboratory** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cao26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26ad/cao26ad.pdf) · [Code](https://github.com/che-0212/LabBuilder)
  以实验流程约束布局，再分别检查资产、导航与模型内安全条件。

- **[2026-07 · 会议月] HIVE-3D: Hierarchical Voxel Enhancement for High-Quality 3D Scene Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zang26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zang26c/zang26c.pdf) · [Code](https://github.com/xbdff/HIVE-3D-Code)
  从整体粗场景递归细化局部实例，以体素条件和配准保留跨尺度结构。

- **[2026-07 · 首次预印本] PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space** · arXiv 2026 · [Paper](https://arxiv.org/abs/2607.05373) · [PDF](https://arxiv.org/pdf/2607.05373v1) · [Code](https://github.com/SensenGao/PixWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)
  将给定位姿的视图分为clean/noisy两组，以pixel-space flow matching监督Gaussian渲染图。两流各自拥有QKV/MLP/adaLN投影，在合并token上计算joint attention，共享文本cross-attention与时间embedding。预测深度后反投影pixel-aligned Gaussian中心，并预测其余属性。至少1个clean view作条件；全部clean时退化为重建。冻结π³的多视特征余弦匹配为geometry perception loss，参考分支stop-gradient，渲染分支反传。

- **[2026-06 · 会议月] Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.pdf)
  按city–district–grid分层规划，并行生成等距图和3D街区，以有限候选集上的距离/语义目标控制新增格；渲染偏好与扩展稳定性分开评。

- **[2026-06 · 会议月] WonderZoom: Multi-Scale 3D World Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/jin-cao-tma/WonderZoom)
  按native scale追加带新语义的Gaussian surfel，用log尺度opacity控制层级显示；拆分新内容生成、深度/新surfel优化和交互渲染成本。

- **[2026-06 · 会议月] SceneMaker: Open-set 3D Scene Generation with Decoupled De-occlusion and Pose Estimation Model** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf) · [Code](https://github.com/IDEA-Research/SceneMaker)
  先生成去遮挡图再生成独立3D物体，以局部/全局attention联合估计pose和size；按室内/开放集、GT几何消融和最终单图输出区分收益。

- **[2026-06 · 会议月] SAGE: Scalable Agentic 3D Scene Generation for Embodied AI** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.pdf) · [Code](https://github.com/NVlabs/sage)
  用视觉评论和Isaac物理反馈驱动场景工具编辑，再从对象/布局增强与过滤轨迹训练策略，将静态有效性与任务泛化分别量测。

- **[2026-06 · 会议月] PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.pdf)
  联合生成地面高度/占据栅格与可编辑3D原语；分通道latent支持布局编辑，分别比较重建、语义分布、表示字节和下游街景。

- **[2026-06 · 会议月] PixARMesh: Autoregressive Mesh-Native Single-View Scene Reconstruction** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/mlpc-ucsd/PixARMesh)
  以像素对齐点云和场景上下文条件，逐实例在同一AR序列生成框角点pose与原生mesh，比较前景场景组装及感知误差。

- **[2026-06 · 会议月] Pano3DComposer: Feed-Forward Compositional 3D Scene Generation from Single Panoramic Image** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf) · [Code](https://github.com/qiuzidian/Pano3DComposer)
  把全景对象转为透视裁剪，独立生成资产后用多视渲染/相机预测局部到世界变换，结合伪几何监督与固定尺度的迭代重渲染对齐。

- **[2026-06 · 会议月] Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.pdf) · [Code](https://github.com/shuhanmomo/Nestwork)
  在房屋—房间—家具异构图潜空间共同生成整屋布局，并区分可视化修整与未经修整的评测。

- **[2026-06 · 会议月] MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf) · [Code](https://github.com/AgibotGeneral/MANSION)
  以跨层垂直核心、语义拓扑和受约束几何搜索生成多层场景，再按任务前置条件编辑；可达布局、物件覆盖与跨楼任务分开验收。

- **[2026-06 · 会议月] MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.pdf) · [Code](https://github.com/LongHZ140516/MajutsuCity)
  把文本城市需求拆成语义布局/高度、新3D资产与材质，按建筑实例组装和编辑；分开布局分布指标、渲染评分与真实几何/规划验证。

- **[2026-06 · 会议月] M3DLayout: A Multi-Source Dataset of 3D Indoor Layouts and Structured Descriptions for 3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.pdf) · [Code](https://github.com/Graphic-Kiliani/M3DLayout-code)
  以三来源结构文本—OBB数据训练扩散/AR布局生成；比较固定1500提示在不同来源参照下的渲染分布，并单列物体数量、资产检索与碰撞。

- **[2026-06 · 会议月] HOG-Layout: Hierarchical 3D Scene Generation, Optimization and Editing via Vision-Language Models** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.pdf)
  以支撑父子层级分解布局，VLM逐组生成、检索资产后用水平/垂直/旋转约束力优化；同时量测语义、碰撞、越界、导航和编辑延迟。

- **[2026-06 · 会议月] Gen3R: 3D Scene Generation Meets Feed-Forward Reconstruction** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/JaceyHuang/Gen3R)
  把VGGT中间token压成与Wan外观同形的几何latent，沿宽度联合去噪，再解码相机/深度并反投影场景点云；分开生成完整性与已见几何精度。

- **[2026-06 · 会议月] GaussianZoom: Progressive Zoom-in Generative 3D Gaussian Splatting with Geometric and Semantic Guidance** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.pdf)
  用重建深度对齐多视SR特征、VLM生成尺度细节，再把新内容拟合到分层高斯；分开4倍真值重建、高倍感知质量和跨视一致性。

- **[2026-06 · 会议月] Extend3D: Town-Scale 3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SNU-VGILab/Extend3D)
  把TRELLIS的结构/SLAT横向扩展并重叠耦合，结合单图深度先验、under-noising与逐步向量场优化生成宽场景；保留几何与外观取舍。

- **[2026-06 · 会议月] Repurposing 3D Generative Model for Autoregressive Layout Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/fenghora/LaviGen)
  把逐物件布局写成累积三维占据状态，用整体与逐步教师共同纠正自回归误差。

- **[2026-06 · 会议月] ActionMesh: Animated 3D Mesh Generation with Temporal 3D Diffusion** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/actionmesh)
  先用时序三维扩散预测独立shape，再以时序AE把它们变成固定拓扑参考mesh的变形。

- **[2026-06 · 会议月] ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation** · CVPR 2026 · [Paper](https://arxiv.org/abs/2601.15221) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.pdf) · [Project](https://xdimlab.github.io/ScenDi_website/) · [Dataset](https://www.cvlibs.net/datasets/kitti-360/)
  先用metric单目深度、相机位姿和跨视图过滤构建RGB体素，再以occupancy/feature双分支VQ-VAE输出每占据体素的3D Gaussian。三维latent diffusion从噪声生成场景，可输入3D框、道路语义volume或文本。渲染的粗RGB作为视频扩散条件，补充高频外观和体积范围外的远景；粗3D资产与细化视频是两个输出层。

- **[2026-05 · 首次预印本] NeuROK: Generative 4D Neural Object Kinematics** · CVPR 2026 (author-reported) · [Paper](https://arxiv.org/html/2605.30347v1)
  给定静态mesh与作用力/初速度等条件，学习对象实例特定的kinematic state space，再在latent空间解Euler–Lagrange动力学。conditional VAE联合训练prior encoder、deformation posterior encoder和decoder，以deformation L2 reconstruction＋KL学习可行形变分布，lambda0.01。prior均值由K个token预测，covariance为单位阵；decoder以query点与latent attention预测形变，再用近邻形变驱动mesh。Active Subspace按输出形变范数的敏感方向降维。动力学使用decoder Jacobian形成G＝JᵀJ的pullback metric，并保留Christoffel速度项与势能梯度。

- **[2026-04 · 会议月] Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image** · ICLR 2026 · [Paper](https://arxiv.org/abs/2605.14984) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7edc4f114647cea088db4e27ff330d03-Paper-Conference.pdf) · [Code](https://github.com/qianmingduowan/Sat3DGen/tree/70763aff4d9fc5508e67685c906f84d3cebb34fe) · [Dataset](https://github.com/Jeff-Zilence/VIGOR)
  单张卫星图经冻结DINO-v3与decoder生成tri-plane NeRF，密度/颜色MLP支持街景渲染、Marching Cubes网格与DSM导出，天空另用球面特征。16×16×1024网格四边零填充2格后成为20×20×1024，再上采样16倍为320×320×32×3 tri-plane。相对深度的逐图scale/shift对齐、带epsilon松弛的向上密度正则及全景/透视联合训练约束三维场。

- **[2026-04 · 会议月] FlashWorld: High-quality 3D Scene Generation within Seconds** · ICLR 2026 · [Paper](https://arxiv.org/abs/2510.13678) · [PDF](https://arxiv.org/pdf/2510.13678v1) · [Code](https://github.com/imlixinyang/FlashWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)
  以WAN2.2-5B-IT2V初始化双模式DiT：MV模式预测多视latent，3D模式从1024通道辅助特征解码depth/quaternion/scale/opacity/SH，再以camera ray生成pixel-aligned Gaussians。3D去噪循环中渲染并重新编码当前Gaussian状态。DMD2以冻结MV real-score教师和动态fake-score网络蒸馏四步3D学生，另用权重0.1的cross-mode consistency连接共享DiT的MV学生，抑制漂浮/重复的局部失稳。

- **[2026-04 · 首次预印本] Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers** · CVPR 2026 (author-reported) · [Paper](https://arxiv.org/html/2604.21592v1) · [Code](https://github.com/TencentARC/Sculpt4D)
  从Hunyuan3D 2.1的vector-set VAE与3D DiT扩展到视频条件4D mesh。训练点采样先保存rest mesh的face索引/barycentric坐标，再传播到共享拓扑的原始动态mesh并投影到逐帧watertight表面；首帧FPS query索引跨帧复用。VAE重参数化共享epsilon，使latent变化来自各帧mu/sigma。每个4D block依次做空间self-attention、图像cross-attention与temporal attention；首帧是全局anchor，其余frame pair按时间距离使用stride schedule[1,1,2,4,8,16]，仅允许u mod s＝v mod s的block连接，保持v＝u对应。稀疏化对象是连接，token序列完整保留。

- **[2026-04 · 首次预印本] 3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image** · CVPR 2026 · [Paper](https://arxiv.org/abs/2604.04406) · [PDF](https://arxiv.org/pdf/2604.04406v2) · [Code](https://github.com/HorizonRobotics/3D-Fixer)
  以单图几何估计和instance mask提取场景坐标中的fragmented point clouds，分别在原位置补全对象。TRELLIS的生成先验接dual-branch conditioning：trainable场景分支融合部分几何、depth-ratio embedding及MoGe全局特征；GAFP把图像特征投到voxel以约束外观。Coarse阶段以可见AABB最大边4倍的立方体估计完整边界，Fine阶段在预测边界内生成细几何，第三个texturer补纹理。ORFA用同noise level/同noised latent的clean-view frozen teacher，对occluded-input student各层特征施加similarity alignment。

- **[2026-03 · 首次预印本] Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass** · CVPR 2026 · [Paper](https://arxiv.org/abs/2603.17841) · [PDF](https://arxiv.org/pdf/2603.17841v1) · [Code](https://github.com/mt-cly/Omni3DEdit)
  面向source multi-view images与编辑instruction，先用VGGT估相对camera poses、Qwen-Image编辑一个reference view，再由SEVA改造的OmniNet生成edited views。source、reference、noisy target latents沿sequence拼接，角色indicator分别-1/1/0，camera转Plücker embedding。geometry LoRA编码source几何上下文，guidance LoRA编码reference的编辑信号，在shared multi-view attention交换信息；只对target latents计算重建目标。AnySplat可把edited views转成3DGS，multi-view生成与下游3D重建分别评价。

- **[2026-02 · 首次预印本] SceneTok: A Compressed, Diffusable Token Space for 3D Scenes** · CVPR 2026（作者项目注明录用） · [Paper](https://arxiv.org/abs/2602.18882) · [PDF](https://arxiv.org/pdf/2602.18882v2) · [Code](https://github.com/mohammadasim98/scenetok)
  SceneTok把多视图压缩为共享场景token，再由带射线条件的rectified-flow渲染器解码；SceneGen冻结该编码/解码器，以图像和anchor位姿生成新的场景token。



- **[2025-12 · 首次预印本] Tracking-Guided 4D Generation: Foundation-Tracker Motion Priors for 3D Model Animation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2512.06158v1)
  用基础点tracker监督多视视频diffusion中间特征，再将这些特征与Hex-plane结合，优化可随时间形变和变色的4D Gaussians。

- **[2025-11 · 首次预印本] WorldGen: From Text to Traversable and Interactive 3D Worlds** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.16825v1)
  用程序块布局、参考图和显式navmesh约束场景latent生成，再以四个枢纽部件加残余几何解耦场景并逐物体增强网格和纹理。

- **[2025-11 · 首次预印本] Diff4Splat: Repurposing Video Diffusion Models for Dynamic Scene Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.00503v2)
  从单图、相机轨迹和可选文本生成视频latent，再由LDRM预测规范Gaussians及随时间的位置/旋转/尺度偏移，直接得到动态3D场。- **[2025-09 · 首次预印本] Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation** · ICLR 2026 · [Paper](https://arxiv.org/abs/2509.19296)
  冻结GEN3C视频生成器与RGB decoder，只训练3DGS decoder，把生成多视图的RGB作为渲染监督；latent与Plücker ray embedding分别patchify后相加。两个重建block各含1层Transformer＋7层Mamba2，隐宽512，预测位置、尺度、四元数、opacity与RGB共14通道。ViPE伪深度提供尺度不变几何约束，opacity正则与剪枝保留最高20%的Gaussian。原始正文：[作者v1 HTML](https://arxiv.org/html/2509.19296v1)。




### 分数蒸馏与偏好对齐

- **[2026-07 · 会议月] Let Language Constrain Geometry: Vision–Language Models as Semantic and Spatial Critics for 3D Generation** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/bai26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bai26d/bai26d.pdf) · [Code](https://github.com/AI4ImagingLab/VLM3D)
  用多视渲染下Yes/No log-odds作可微语义与几何反馈，连接SDS优化和三维采样引导。

- **[2026-06 · 会议月] Think-Then-Generate: Structural Chain-of-Thought Reasoning for Consistent 3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.pdf)
  外部MLLM规划分阶段提示并反思多视图，借负prompt修图和候选投票回传3D优化，再按文本关联U-Net特征施加跨视约束。

- **[2026-06 · 会议月] Multimodal Semantic Bias Mitigation for Diverse Text-To-3D Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.pdf)
  用质量评估器的词嵌入梯度选择高/低敏感词，约束提示扩写与CFD资产筛选，再将合成文本–3D监督迁移给TRELLIS-text。

- **[2026-06 · 会议月] Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.pdf) · [Code](https://github.com/Ivan-Tang-3D/3DGen-R1)
  在ShapeLLM-Omni上分离奖励、组相对更新和语义/视觉规划；以同源Toys4K随机与困难子集比较多视图偏好和三维生成。

- **[2026-06 · 会议月] HandDreamer: Zero-Shot Text to 3D Hand Model Generation using Corrective Hand Shape Guidance** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.pdf) · [Code](https://github.com/SamsungLabs/HandDreamer)
  MANO形状初始化、同视角骨架ControlNet与渐退轮廓修正分别约束NeRF；把文字对齐、几何先验和mesh导出后的rig分开评价。

- **[2026-06 · 会议月] Circular-DPO: Aligning Multi-Stage 3D Generative Models via Preference Feedback Loop** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.pdf)
  先优化末阶段3D latent，再把筛选加权的正负资产体素化/编码为前阶段训练对，通过数据回路跨越离散结构接口。

- **[2026-06 · 会议月] 3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience** · CVPR 2026 (author-confirmed acceptance) · [Paper](https://arxiv.org/abs/2604.08042) · [PDF](https://arxiv.org/pdf/2604.08042v1) · [Code](https://github.com/Qi-CVLab/3DrawAgent)
  冻结LLM以文本或参考图生成三次Bézier曲线，每条含4个三维控制点。多视图CLIP为候选排序，LLM把好/差配对转成几何和格式经验，以Add/Delete/Modify/Keep编辑外部经验库，再将经验放入生成上下文。方法使用少量正确格式示例，CKE的GT=False表示比较反馈阶段使用生成结果与CLIP。

- **[2026-04 · 会议月] DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a951f595184aec1bb885ce165b47209a-Paper-Conference.pdf)
  RewardCS将mesh与文本融合，以标量分数回归加负CS散度分离优/劣分布；DreamCS用DMTet和mesh适配接入几何reward，并以SDS−α(t)reward优化已有三维生成器。

- **[2025-10 · 会议月] Advancing Text-to-3D Generation with Linearized Lookahead Variational Score Distillation** · ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.pdf)
  L²-VSD针对当前3D渲染分布与滞后LoRA更新之间的错位，先计算当前样本上的LoRA去噪梯度，再沿该参数方向线性化噪声预测。预训练预测减去原LoRA预测与一阶lookahead校正，更新3D粒子。完整一步非线性lookahead的高阶变化在诊断中范数较大且不稳；线性化保留局部响应，并可只近似LoRA最后层以减少开销。forward-mode自动微分计算沿梯度方向的预测变化；该校正适配VSD、ESD与HiFA流程。

- **[2023-12 · 会议月] ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation** · NeurIPS 2023 · [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1a87980b9853e84dfb295855b425c262-Paper-Conference.pdf) · [Code](https://github.com/thu-ml/prolificdreamer)
  ProlificDreamer的VSD在3D参数分布上优化渲染图像与2D扩散先验的KL目标，以NeRF/mesh粒子近似该分布。预训练噪声预测减去当前渲染分布的相机条件LoRA预测，形成几何/外观梯度；LoRA在加噪渲染上交替适配。单粒子仍学习参数化render-score，Dirac经验分布替代得到SDS。512²渲染、两段噪声时间退火与空心场景密度初始化构成额外设计轴。NeRF先VSD，DMTet几何精化采用SDS，纹理再用VSD。


### 相关重建与语义提升

- **[2026-12 · 首次预印本] SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement** · arXiv · [Paper](https://arxiv.org/abs/2612.05199v1) · [PDF](https://arxiv.org/pdf/2612.05199v1)
  SARe++从给定碎片集合生成装配后的query位置，再对各碎片刚体配准，恢复原物体的SE(3)位姿。几何与纹理encoder在同一表面query抽取token，分别LN后融合，加入坐标/法线与碎片身份条件。合成纹理在训练GT装配上生成并烘焙，保留原几何、位姿和接触标签。RRF用EMA旧生成器采完整候选，组内奖励映射到[0,1]，通过隐式正/负velocity分支的clean重建误差与冻结reference正则作forward-process后训练。

- **[2026-11 · 首次预印本] CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference** · arXiv · [Paper](https://arxiv.org/abs/2611.22563) · [PDF](https://arxiv.org/pdf/2611.22563v2) · [Code](https://github.com/kulibinai/cadmageddon/tree/368fb87d5ff4c773c0c9ba79a4743c1ade50e813)
  CADMAGEDDON从完整目标mesh恢复可执行CAD。几何工具先修网格、对齐主平面，并拟合命名截面、线弧、层高、解析面和孔组；VLM选实体名字、操作和布尔关系，拟合值提供数值。每次构造一个feature，执行后以missing/extra体积和局部表面偏差校验，可undo/drop/replace；driver按目标mesh的最小残差选择保存版本。CadQuery与FreeCAD后端共享测量接口，生成可编辑构造序列。

- **[2026-07 · 会议月] CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/nehme26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/nehme26a/nehme26a.pdf) · [Code](https://github.com/ghadinehme/CADFit)
  CADFit恢复给定mesh的可执行CadQuery程序：从平面簇/轴向切片形成草图，拟合line/arc/circle，DINO加3层MLP估计草图兼容性。对extrude/revolve参数作有界扫描，以单侧CD约束候选，再按体积IoU贪心添加和反向剪枝。欠拟合残差UNION、过拟合残差CUT，结合fillet/chamfer细化；CAD内核拒绝执行失败操作。学习先验负责筛选候选，几何优化负责恢复目标程序。

- **[2026-06 · 会议月] TeHOR: Text-Guided 3D Human and Object Reconstruction with Textures** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.pdf) · [Code](https://github.com/hygenie1228/TeHOR_RELEASE)
  以单图重建为目标，将文本SDS、局部接触和碰撞约束用于人—物Gaussian联合优化，分开解释mesh后处理与接触端点。

- **[2026-06 · 会议月] RnG: A Unified Transformer for Complete 3D Modeling from Partial Observations** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.pdf) · [Code](https://github.com/XiangMochu/RnG)
  以观察物体的源图构建逐层KV状态，查询目标相机生成RGBD并融合补全；源query隔离目标key使缓存可复用，身份重建、新视图与完整融合成本分别比较。

- **[2026-06 · 会议月] Particulate: Feed-Forward 3D Object Articulation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.pdf) · [Code](https://github.com/RuiningLi/particulate)
  Particulate从给定静态mesh推断部件分割、运动树及关节类型/轴/范围。坐标、法向和PartField特征组成点token，PAT交替part-query自注意与query-to-point交叉注意，避免密集点间自注意。监督头联合预测结构，以Hungarian匹配训练；旋转轴位置取逐点投票的逐坐标median。预测点标签映回原mesh face，最大生成树和可选连通组件细化形成可关节化资产；图像到几何来自独立上游生成器。

- **[2026-06 · 会议月] OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.pdf) · [Code](https://github.com/XZT24/OMGTex)
  由观察脸图恢复同一身份的规范UV纹理，以专用landmark能量修正结构；把训练几何、推理输入、渲染几何和后续局部编辑分开比较。

- **[2026-06 · 会议月] From None to All: Self-Supervised 3D Reconstruction via Novel View Synthesis** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.pdf) · [Code](https://github.com/ranrhuang/NAS3R)
  多视图自监督恢复Gaussian、相机和深度，以预测相机NVS损失学习几何；作为生成表示与监督的邻近重建路线。

- **[2026-06 · 会议月] MatSpray: Fusing 2D Material World Knowledge on 3D Geometry** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.pdf) · [Code](https://github.com/cgtuebingen/MatSpray)
  从多观测图逐对象逆渲染重建可重光照材质，以受限融合统一二维材质预测。

- **[2026-06 · 首次预印本] Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control** · arXiv · [Paper](https://arxiv.org/abs/2606.14699v1) · [PDF](https://arxiv.org/pdf/2606.14699v1)
  Instruct-Particulate对给定mesh及kinematic condition预测表面part标签和joint轴/限位。condition包含part文字、已指定树/类型和可选点，消除异质标注的粒度歧义。表面点/法线/PartField编码为shape token，part token结合CLIP与点，query依次cross-attend shape/part而不做query自注意力。逐query预测轴方向、最近轴点和上下限位置，先聚合轴再拟合运动范围。image模式先由外部HY3D3.1重建mesh；本文学习模块提供静态资产的可动结构恢复。

- **[2026-06 · 会议月] GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.pdf) · [Code](https://github.com/terencepp/GIFSplat)
  以共享权重head迭代修正稀疏实景Gaussian，将观测残差与冻结DIFIX增强差聚合到3D；按已有scene重建单列，区分参数共享、网络调用和总预算。

- **[2026-06 · 会议月] FreeScale: Scaling 3D Scenes via Certainty-Aware Free-View Generation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/mvp-ai-lab/FreeScale)
  以重建3DGS的启发式certainty选择并修复虚拟视图，增强NVS训练和同场景重建；输出视图数据与新场景/资产生成分开。

- **[2026-06 · 会议月] FISHuman: Fine-grained Single-image 3D Human Reconstruction via Multi-view 4D Remeshing** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.pdf)
  以双流RGB/normal视频先验提供观察人体的补充视图，通过canonical表面与view-index形变拟合不一致指导，再优化共享UV并导出front-view mesh。

- **[2026-06 · 会议月] ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.pdf) · [Code](https://github.com/kaist-ami/ELITE)
  以视频身份重建为目标，学习Mesh2Gaussian初始化，再用真实帧与单步增强视图两阶段适配，区分每图增强和每身份头像成本。

- **[2026-06 · 会议月] Learning Compact 3D Representations from Feed-Forward Novel View Synthesis** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.pdf) · [Code](https://github.com/cvlab-kaist/C3G)
  邻近的前馈重建与语义提升研究：固定2048个Gaussian查询聚合多视角场景，测试时优化后的Gaussian数另计。

- **[2026-06 · 会议月] BrepGaussian: CAD reconstruction from Multi-View Images with Gaussian Splatting** · CVPR 2026 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.pdf) · [Code](https://github.com/yjx2851/BrepGaussian)
  用多视图监督逐对象重建带面片/边缘标签的Gaussian点，再拟合B-Rep；主结果含每对象人工修正面片。


## Contributing

欢迎补充论文、作者实现和内容更正。格式与来源要求见[CONTRIBUTING](CONTRIBUTING.md)。
