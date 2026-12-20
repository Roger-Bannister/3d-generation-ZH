# 拓扑目标与多模态条件

## 匹配几何参照

[TopoMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)先将训练几何统一为DMC格式，建立占据、顶点与法线的显式对应。[Mesh BDF](https://arxiv.org/abs/2606.31777)复用稠密几何先验并增加表面拓扑场。TopoMesh重建、BDF顶点恢复和图像到资产精度使用不同目标。BDF主评价以TRELLIS.2生成的稠密mesh为参照；原始艺术资产精度需另行测量。

## 表面与特征指标

TopoMesh在TopoBench的锐边F1为0.932，对SparseFlex为0.873；整体F1为0.917对0.920，CD显示值1.882对1.840。其CD列乘10^5。BDF的CD列标为x10^-3，顶点F1以voxel长度为容差：0.5voxel时分离BCE为0.599，MSE为0.493。共同评测分别报告表面距离、锐边、顶点匹配、面连接、连通分量和非流形诊断。

## 训练对应与部署输入

TopoMesh训练使用GT拓扑和GT表面窄带；部署时测预测占据/剪枝，并同时报告丢失区域和匹配顶点。直接监督对渲染监督的巨大差值来自单形状过拟合。BDF额外访问冻结shape latent，而AR对照看到稠密mesh采样点；比较应固定信息量，新增模块训练预算与先验建立成本分开。

## 多模态信息与桥接消融

[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)联合图像样例与文本。Toys4K的Gaussian输出下，简单融合联合输入的DINOv2距离为66.78，无桥联合微调为66.04，带桥联合微调为61.59。这组同信息量比较能更直接检验桥接作用。可学末端权重为60.90，保留其与平均61.59的差值；mesh与Gaussian指标分行比较。

## 资产、视图与重叠

TIGON的UniLat1K包含500个Toys4K和500个Sketchfab资产；与Toys4K汇总前按唯一资产去重。参考视角条件增加观测，不增加独立物体。BDF的0-10K与0-40K面数组未给交集ID时也不假设互斥。比较表示时同时记录原资产ID、预处理版本、参考视角、渲染输出及指标实际参照几何，分别检验条件鲁棒性、表示保真与独立泛化。

## 顶点分配、参考连接与装配后训练

[TopoRefine / Vertex Correction](https://arxiv.org/abs/2612.05606v1)

TopoRefine针对生成mesh的顶点偏移和局部数量错误，以全局latent同时支持计数与坐标恢复。输入占据的粗网格定义候选单元；slot logits的前缀和在0到K间选数量，再以单元中心、固定rank编码及count构造坐标query。先用GT-count teacher forcing学习重建映射，再冻结两个decoder，以参考teacher latent和重建损失只适配坏顶点encoder。修正顶点后，latent flow预测对称边分数，三边过阈值成三角，并按预测法线定向。

TaoFlowForge原始→TopoRefine：CD3.368→3.138、HD2.481→2.018、Euler7.035→4.974；MeshFix Euler0.860但CD31.590。拓扑独改CD3.368、固定数量坐标修正3.287、完整3.138。混合数据冻结decoder的顶点F1为91.6/29.4，对更新decoder91.7/28.9。TaoFlowForge T-F1@0.01为18.949→19.185；MeshFlow为5.622→5.700，但NME11.220→12.070。几何恢复、参考连接和非流形改善各自解释。

候选粗单元来自输入占据，模型不主动提出新单元，因此整块缺失部件与大幅形状失真需要额外机制。GT-count训练与预测count推理的差异、单元容量过滤和生成器域偏移需分别校准。三边clique和法线定向没有显式流形/无自交约束；低Euler差与参考连接恢复是独立端点。LATO.2严重失真时Euler下降仍伴随低T-F1与大几何误差。私有预训数据、完整训练预算及输入顶点/面数分布限制跨系统公平比较。

[SARe++](https://arxiv.org/abs/2612.05199v1)

SARe++从给定碎片集合生成装配后的query位置，再对各碎片刚体配准，恢复原物体的SE(3)位姿。几何与纹理encoder在同一表面query抽取token，分别LN后融合，加入坐标/法线与碎片身份条件。合成纹理在训练GT装配上生成并烘焙，保留原几何、位姿和接触标签。RRF用EMA旧生成器采完整候选，组内奖励映射到[0,1]，通过隐式正/负velocity分支的clean重建误差与冻结reference正则作forward-process后训练。

Omni表1 SARe-Gen→SARe-Tex的PA95.22→97.72、CD0.40→0.23；表3同分支无/随机/对齐纹理PA95.14/95.02/97.72、CD0.40/0.41/0.23。RePAIR几何基线24.68/22.36，对纹理66.89/6.85；同分支无纹理为26.70/22.85，协议分列。Omni完整Tex+RRF为98.82/0.21，对Gen+RRF97.30/0.26。硬例5120/10240 query的PA88.72/89.53、CD1.60/1.56、时间0.90/2.34秒，精度与预算配对。

方法依赖已给碎片的几何和表面关系，评价目标是既有物体装配恢复；新资产形状分布、缺失几何生成与物理粘合另设任务。纹理合成/烘焙的不一致、侵蚀、缺片和额外碎片会削弱局部对应。奖励细节与完整划分需要配套记录，才能逐项重建后训练设置；奖励加权与forward-process目标不直接给出物理可行保证。完整训练成本、推理硬件和真实装配操作需与query预算表分开，生成式位姿采样的收益按固定输入碎片和原生/合成纹理条件解释。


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

