# 网格生成：拓扑与速度比较

## 表示与解码

[MeshFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html)以连续嵌入表示邻接，并行生成紧凑latent；解码仍包含离散判边、三边闭环构面和短边界修补。正文Eq2用d≤τ判边，正边目标与固定解码器对应d>τ。τ=0.6、d取0与1时，两约定给出相反标签。应用时先用已知正负连接核对距离符号及阈值；该标量检查只说明算子约定差异。

## 压缩与连通性

MeshFlow四倍下采样的边F1为88.82%，两倍为92.65%；独立TokenMerge基线的99.78%需保留其配置。将边精确率/召回率、边界环、非流形边、面朝向和连通分量与CD/HD一起报告。重建CD1.29和压缩率0.014描述的权衡与生成CD2.45分别计量。

## 推测解码与模型容量

[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)以草稿头、缓存上下文融合和几何修正配合骨干验证。1B骨干配置TPS从98.6增至180.4，参数从1.1B增至1.6B；0.5B骨干配置CD从0.137变为0.140，bboxIoU从0.852变为0.843。每个加速配置同时列质量和新增参数。

## 草稿长度与分母

FlashMesh的27/27草稿为114.4TPS，18/15为180.4TPS。草稿长度同时影响并行度、接受率与验证开销，调参应联合比较有效接受token数和端到端延迟。Table3的9/9行139.9TPS与98.6基线之比约1.42，印出倍率为1.52；保留原TPS及具体分母。Table2的95.5基线归其自身消融。

## 系统预算

MeshFlow的1.2秒采用多物体batch平均，FlashMesh采用H20上的TPS；两者硬件、输出规模、条件输入和训练数据不同。共同协议固定条件集、顶点/面预算、硬件和batch，报告单物体中位及尾延迟、批吞吐、显存、解码修补开销和质量。flow模型计入全部去噪步，推测模型计入被拒草稿。两条机制分别处理latent序列长度与串行解码次数。

## 连续顶点、三环拓扑与Euler预算

[Meshy T2](https://arxiv.org/abs/2607.28675)

Mesh VAE每顶点保留一个32维连续token，位置不量化、重合顶点保持独立；256³稀疏voxel汇聚表面/法向上下文后，用graph/self-attention编码。decoder以time²−space²正logit判边，以root/prev/next三角色embedding、10次Sinkhorn和单fan线性分配恢复有向face；NULL扩展表示开放边界，非流形训练输入先拆边/点修复。生成先由64³ occupancy scaffold的flow确定粗形，再用DINOv3图像/scaffold/顶点槽预算条件的mesh flow产生latent，Sobol最优传输分配RoPE坐标，existence通道删除pad。

Retopology CD.020/HD.044/NC.860、非流形边均值.14、tri-to-quad70.1%、中位3s/100%成功；MeshAnythingV2 CD.037/HD.151、tri-to-quad75.0%，几何与四边化能力有取舍。Image-only中位6s/100%成功，TripoP1为12s；DINO FD2312.01优Tripo2442.27和MeshFlow2577.00，Inception255.77则略高Tripo255.76及MeshFlow254.06。SobolOT消融CD.0070对indexPE.0127、HD.0225对.0783、非流形比例.0043对.0102，均为VAE验证端点。

适合紧凑图生mesh和给定高模retopology；生成同厂GT会影响基准的几何偏好。连续坐标/无焊接和VAE表示能力，需与采样网格的拓扑有效性分别验证。闭合单连通genus0三角mesh才有F=2V−4；一般用F=2V−2χ−B（B为边界边数），多component/孔洞/开放边界会改变面预算。连接分量与可编辑语义part/装配接口分别定义。跨法速度比较需统一成功截止、计时范围及成功样本统计；保留T2自身3s/6s协议，不扩成所有输入/硬件的加速保证。

[Nexus](https://doi.org/10.1145/3811344)

按八叉树深度分解顶点分布，一个共享flow网络在每个已占据parent上预测8个child占据，以depth embedding/3D RoPE及点云VecSet或图像DINOv3作条件，叶中心为9bit量化顶点。拓扑VAE用vertex–face关联图和交替SAGEConv/Transformer编码，再分开edge/face embedding：edge判据space²−time²>0，face以空间/时间平方三角面积差>0验证。顶点条件的latent flow生成拓扑，先恢复边，再查闭合3-cycle并验face，避免全triplet枚举；face仅在已确认边上接受。

点条件Toys CD.027/HD.071，对BPT.037/.091；Objaverse.031/.104对BPT.043/.126。图条件CD.0681/HD.2309优TRELLIS.0802/.2503，ULIP.1438/Uni3D.2738对.1317/.2510。AE50K face F1.99994、edge1.00000属于重建；8K消融full face.99985对无split.98016及Euclidean.85948。密度512→16384点时CD.0355→.0231；noiseσ.003使.0233→.0256，标准化坐标下读取。人评Elo1440.4/偏好93.0%基于1221对比较，参与者人数未知。

适用于原生triangle mesh的点/图条件生成，顶点仍9bit量化，误判边会漏掉后续face候选，face-edge一致性与流形/封闭/法向正确分别验收。模型未预测face normals，定向修整计入后处理。NC的dot定义、方向和数值范围需校准，不能用1.5441作法向优越性判断。图生语义、点条件retopology及高F1 AE重建各有条件，不能相互替代。连接图候选稀疏会降低实际成本，但三环枚举最坏情形仍受图密度影响；60s不是所有预算的固定时延。


## 显式连接、语法与修复的预算

[LATO](https://proceedings.mlr.press/v306/zhao26bw.html)

VDF为每个表面点记录到其三角形3顶点的相对位移，加normal和坐标，经PointNet均值汇聚及sparse transformer压成128³、16通道T-Voxel。decoder逐层subdivide/prune定位顶点，对两方向拼接的vertex features作对称MLP连接预测；推理遍历全部顶点对。两阶段flow先采structure，再生成以log(vertex count)为条件的topology latent。作者release把预测边的3-clique作为triangle，并做可选补洞/长边过滤和normal修整；边信息与完整face集合分开验收。

几何条件生成dense/artistic CD-L2为.043/.044、HD.084/.081、绝对NC.832/.835，对DeepMesh.051/.046、.092/.089、.828/.827。AE CD-L2 .042/.040，与MeshGPT dense .042持平、artist .050比较，不能概括每项严格领先。VDF full消融CD.039/HD.075，对去位移.043/.092。H100列点包括5.031s/2702faces与9.873s/14809faces；FastMesh5.289s/4001faces等行有不同输出规模，不推全程统一加速倍数。

适用以显式vertex/edge结构为目标的条件生成。author release以输入mesh的128³占据为条件、512输出配置，图像→structure上游另计。打印ASL目标正样本项为log(p)，与最小化约定的符号桥接需结合实际训练实现；公开推理片段不补成训练证明。3-clique恢复在同一K4边图上会补齐4个triangle，而开放tetra只需3个face；开放面保持需额外判别。补洞、isolated-vertex rescue、长边过滤及normal修整均影响最终结构，单列输入/后处理条件。

[Mesh Silksong](https://arxiv.org/html/2507.02477v3)

先按坐标选起始半边，在每连通分量内BFS分层并用前层半边顺序排列顶点；层内对称矩阵以W=8窗口/COO补充编码，层间矩阵以run-length和stars-and-bars组合编码。每顶点通常4tokens：block/offset坐标及两类拓扑，C/U/E标分量、换层和结束。Michelangelo point encoder与cross/self-attention AR模型联合训练。源码逐层生成faces并去重复；manifix开关另调用非流形face剔除与边界补洞，区分语法输出和修复后mesh。

主表CD.025/HD.087/NC.792/绝对NC.924，对BPT.027/.094/.770/.909；bits-per-face26.652对28.478，压缩比.22对.26，而TreeMeshGPT同为.22。重采样使CD.032→.025、HD.103→.087、NC.700→.792。新数据微调中manifold+nonmanifold为CD.022/HD.080，对仅manifold.027/.090，属于不同训练量消融。m=200覆盖约99.3%层宽数据；7bit和10Ktoken仍限制细节/复杂对象，完整mesh时延未在该主表量化。

适用于点条件低多边形mesh生成和几何重拓扑。合法分层编码、量化后的几何保真、token预测有效性与修复后拓扑分别测；BFS相邻层边约束本身不替代完整manifold验证。源码manifix=true会返回原始/修复faces两份，修复含face删除和补洞，异常时回退原faces，评测需固定开关与失败处理。release README的100K lite checkpoint与原始训练/上游模型条件分开。连通分量token有助小结构表达，语义part可编辑性和真实关节/装配接口需独立验证。


## 网格推测、连接恢复和修复的完整成本

[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)

SP-Block并行预测未来token，HF-Block将上层草稿与低层KV cache融合。点标签区分历史、新点和批内共享点；只修正draft，复制邻近共享顶点后按z-y-x重排。骨干用causal mask验证后续token，再接收匹配段。coordinate/label交叉熵联合训练，label权重0.3。面/点/坐标草稿相关性可减少串行前向，网络共同训练、几何修正及验证规则的分布效应仍需单独检验。

Meshtron1B的98.6→180.4 TPS约1.83倍，CD0.121→0.120，参数1.1→1.6B；2B为67.3→136.6 TPS约2.03倍，参数2.3→3.4B。小模型CD0.137→0.140、bboxIoU0.852→0.843回退。Table2的SP/HF/Correction吞吐109.7/176.5/180.4，以95.5基线分列。Table3的27-27为114.4 TPS，低于18-15的180.4；9-9的139.9/98.6约1.42，印出1.52，统一分母排名用实际TPS。

适合兼容hourglass token层次的原生网格生成加速。参数增大和共同训练与草稿机制共同作用；小骨干质量回退及过长草稿降速提示应按容量调参。几何修正与causal验证有实际价值，精确保持原始骨干采样分布还需给出完整接受/拒绝与采样规则。bbox/CD/HD不能直接保证连通性、无翻面或语义可编辑性，固定输出规模后再测端到端成本。

[MeshFlow / MeshVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html)

每顶点连续位置/法线和邻接embedding表达三角mesh；TokenMerge/TokenSplit与cross-attention压缩约4倍，mask去除padding。基于embedding的space-time分数阈值恢复edge，三条边闭环生成face，平均顶点法线定朝向。条件RF联合去噪全部顶点与连接，点云和顶点数作条件；训练后段logit-normal采样参数1.0/0.5偏向细节。原生连接监督、表面几何和恢复拓扑分别验证。

Toys4K生成CD2.45/HD6.40/1.2秒，FastMeshV4K为4.05/10.22/6.60秒，平均输出顶点710.8对1040.6；表中两时间之比5.5是批量口径自身算术。VAE重建CD1.29略差EdgeRunner1.21，压缩率0.014对0.47。4倍压缩边F1为88.82%即0.8882，2倍为92.65%即0.9265；文中约0.89与实际值一致。TokenMerge/FPS/Q-former边F1为99.78/60.18/49.47，采样策略与压缩设置分开。

适合点云条件下的艺术家式三角mesh生成及连续AE。三个edge形成环时，需满足不存在非face三环的输入范围假设；洞补和normal定向改变最终输出。CD/HD与latent紧凑性不能替代完整拓扑评价。保留既有邻接方向定义差异；使用明确阈值和raw/repair开关后再比较。主表计时、Figure7逐对象展示和摘要倍数有不同端点，不能混作统一速度排名；权重/配置和私有数据限制独立复现。

