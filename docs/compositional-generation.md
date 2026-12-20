# 部件生成的通信、坐标与评测比较

## 组件通信

[MoCA](https://arxiv.org/abs/2512.07628)让重要部件保留完整token交互，其余部件用压缩token传递全局上下文。Trellis-500K消融中，去掉完整特征路由的CD为0.1969，去掉压缩上下文为0.1523，完整模型为0.1180。比较时固定部件数、token预算与训练数据，分别检验局部细节交互和全局粗上下文的作用。

## 坐标复用与脚手架质量

[StructParts](https://arxiv.org/abs/2610.21850)交替使用归一化部件坐标与共享物体坐标。GT布局条件下，部件CD为0.107，同预算X-Part为0.169；预测脚手架条件下，整体CD为0.045，发布版X-Part为0.043。两种条件分别考察布局条件生成和包含上游误差的图像到部件生成。GT布局消融中的整体CD为0.008，引用时需保留其输入条件。

## 指标与样本群体

MoCA缺少预测部件与真值的对应关系，因此在融合表面点上评估。StructParts在GT布局下评价对应部件，在预测布局下评价整体形状。共同评测可分别报告整体几何、部件语义对应、缺失部件、相交和编辑局部性。ABO子集也不同：MoCA为100物体，StructParts为200物体，跨方法排名需先固定同一子集。

## 预算与鲁棒性

MoCA的32部件单次前向为1894ms，对照2018ms；4部件为180ms，对照146ms。将部件数与延迟一起报告，再计入全部去噪步、表面提取及上游条件成本。StructParts微调分配为768 H200-hours，预训练先验的建立成本另计；5%脚手架几何噪声下整体F@0.05从0.63变为0.51。实际部署评测同时纳入自然失败脚手架、部件标签诊断与可执行性检查。

## 发展脉络

MoCA首挂2025-12-08，通过路由扩展组件交互；StructParts首挂2026-10-15，通过双坐标复用几何先验。两篇在本目录保留2026会议录用记录。首挂日期、12月会议月份和所读PDF版本分别记录。

## 骨架、OBB、表面与渲染的生成端点

[Muses / Skeleton-to-SLAT Composition](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)

TRELLIS先生成源资产，Puppeteer给骨架/skinning。图清理后按根节点、方向、对称和分支规则分躯干/头/翼/腿/尾；Qwen-Plus输出旋转、平移、缩放和复制计划。skinning区域权重经近邻反距离归一转移到SLAT；先在16³结构空间插值，再融合64³稀疏latent的重叠权重和特征。粗资产渲染图经FLUX.1 Kontext改风格，固定粗voxel位置重生细节latent。骨架图、局部latent与最终decoder表面分别有保持条件。

主表CLIP.2878/VQA.9254，对OmniPart.2690/.8151；视觉偏好66.67%、文字85.40%。去LLM CLIP.2573/VQA1 .6967，去skinning.2664/.7090，64³直接插值.2695/.7326，full VQA2 .8496。分类失败easy/medium/hard为5/5/8%，LLM为4/7/11%；各为每档100例模块结果，整体约10%不能由这些边际表唯一确定。单A6000低于1分钟为报告条件，未给固定源资产/服务延迟下的逐阶段表。

适合已有可用源资产和骨架的创造性组合；抽象无骨架对象、源模型失败和骨架初始化失败限制覆盖。固定SLAT坐标后重生特征仍经过decoder，需独立检查顶点/接缝保持与真实可动性。人评10例和自动30例支持有限比较，OmniPart人工装配与其他基线的输入/人工成本需分别计入；训练免适配与预训练模型调用、源资产生成和远程编辑预算分开。

[M3DLayout / Text-to-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)

输出是语义类别、中心、尺寸及yaw的3D OBB集合。3D-FRONT用规则模板描述，Matterport3D/Infinigen以全局/局部多视渲染交给GPT-4o，再抽样人工复核。扩散联合去噪对象属性，AR按已有对象与文本顺序预测；布局经资产检索填充再渲染。模型直接生成3D结构状态，新的纹理物体几何属于后续资产阶段，数据集贡献与生成基线分别陈述。

Inf参照FID：DIFF70.85、AR57.90，对DiffuScene102.12；Matterport为87.89/107.58对98.03；3D-FRONT为57.64/87.98对29.47。Inf KID50.94/41.04对75.49，均保留×0.001尺度。CLIP DIFF.2001/AR.2026对.1982。8/26/41 boxes密度是单组定性例，不是全测试计数准确率。正文称3D-FRONT多数5–12对象、生成多数>12，固定数量和检索策略有助解释FID取舍。

适合结构文本条件的室内OBB布局与小物体分布建模；渲染FID改善、IoU损失开关与真实物理可行性分别验收。原始划分ID、跨来源重复和测试统计未完整公开于主表，完整预算未知。release全局增强设置传入train/val loader，含随机小物过滤和描述抽样；固定评测开关、seed及有效pair数，再比较密度和CLIP。论文规模与仓库scene/room/house清单不互换，源码MIT不扩展成全部数据/权重许可。


## 逐部件分辨率与全局组装

[FullPart](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html)

三阶段均用conditional flow matching：TripoSG vecset先把box写成8顶点/12三角面的mesh latent；TRELLIS式显式voxel生成各部件结构，再细化纹理mesh。各part归一到[-1,1]³并独享64³ grid；global branch与part ID维持整体语义，块间交替intra/inter-part attention。将voxel中心和8角点映到2048³全局地址，合计9个位置编码与part ID相加，表达各局部voxel的真实空间跨度。该2048是位置寻址尺度，局部几何grid仍为64³。

100对象主表FullPart F-score.81/CD.11/Part-CD.36/ULIP.24，对OmniPart.77/.15/.42/.22；TRELLIS全对象.71/.16/ULIP.21，Part-CD不适用。center-only编码、原始metadata分部和共享global grid消融为同预算定性比较，未附对应数值表。增删/伸缩box编辑固定未编辑part的clean/noised latent，图示局部细节保持；没有从少量图示推总体零漂移或物理部件成功率。

适合图像/文本条件的原生可分部件3D资产生成。每part固定grid改善小部件表达，但训练只保留最大30 boxes，部件覆盖和细节精度需同时报告；多轮扩展还需检查重复部件/布局稳定。100人工选测样本和共享boxes的Part-CD限制总体泛化结论。未编辑latent固定与最终世界坐标mesh/接口不变分别验证，纹理mesh与真实关节/物理可用性独立。上述方法与实验数值对应15页arXiv2510.26140v1（2025-10-30）；ICLR2026论文集记录为45856–45876页，共21页，会议身份按该正式记录标注。两个版本的内容对应按各自正文逐项核对。


## 部件布局、连接场和几何参照的比较条件

[StructParts](https://neurips.cc/virtual/2026/poster/153133)

StructParts先用Hunyuan3D生成粗mesh、P3-SAM标注part，给每个part的latent同时定义归一化局部128³和共享全局512³坐标；21层DiT交替局部part内和全局part间attention，各层保留DINOv2图像条件。以flow matching微调整体形状先验，继承几何细节和整体布局。合并/拆分scaffold标签后重采样选定part latent，未选token保持固定。

GT-layout主表part CD为0.107，同预算X-Part为0.169，发布版为0.114；F@0.05/0.10分别0.67/0.77、0.55/0.69、0.63/0.75。预测scaffold整形状CD为0.045对发布X-Part 0.043，F@0.05为0.63对0.65，F@0.10均0.83。GT-layout消融组装CD为0.008，对仅local RoPE的0.054；该表与预测scaffold的0.045分开解释。5%几何噪声使整形状F@0.05从0.63降至0.51；20%边界标签扰动使part F@0.05从0.67降至0.58。

输出依赖上游mesh与分割质量；局部噪声和边界标签扰动覆盖特定错误分布，自然缺部件/拓扑错配需另测。固定未选latent的编辑协议应配合未编辑表面位移、接缝和碰撞测量，才能判断资产层保持程度。GT-layout部件、GT-layout组装与预测scaffold整形状分别评价。分配训练预算不含上游先验预训练，实际系统时延需累计粗生成、分割、采样与解码。

[Mesh BDF](https://neurips.cc/virtual/2026/poster/154136)

Mesh BDF在每个三角面定义最大重心坐标场，值域[1/3,1]，共享边上连续；有限非退化曲面上的连续/Lipschitz性质与离散codec精度分开。沿dual-contouring网格相交边采样3通道BDF，以NMS找顶点，BDF引导flood-fill前沿相遇恢复边，再由3/4边环组face。单独训练BDF VAE及图像/形状latent条件flow，冻结已有形状/材质VAE和flow；新连接结合继承几何/PBR材质形成资产。

0–40K-face组主表显示CD 0.123对MeshRipple 15.584，HD 0.051对0.299，normal consistency 0.884对0.818。同face数QEM比较中1024-cascade CD 0.075对Open3D 0.112，512设置0.082，dense自比较0.052。0.5-voxel顶点F1为解耦BCE 0.599、解耦MSE 0.493、联合VAE 0.368，对应CD 0.006/0.008/0.032。以上分别测生成dense几何保持、复杂度配平和自编码顶点重建，保留各表显示倍率及阈值。

主几何参照为TRELLIS.2生成dense表面，数值量化其几何保持；原始物体准确率需要独立参照。AR表面点与BDF额外shape latent的信息接口应分别控制。没有网格边相交的小face可丢失，自交可破坏flood传播，有限分辨率影响连接恢复。总成本包含冻结形状/材质模块及新BDF模型；公开实现入口为codec，生成VAE/flow训练与完整推理分别有其资源需求。解码manifold检查开关需与输出拓扑统计共同报告。

