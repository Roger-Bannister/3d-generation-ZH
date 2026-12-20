# 装配、时间对应与运动评测

## Contents

- [三种一致性目标](#三种一致性目标)
- [消融分别测什么](#消融分别测什么)
- [总体与单位随数值保留](#总体与单位随数值保留)
- [比较完整成本](#比较完整成本)
- [可执行的评测流程](#可执行的评测流程)
- [发展脉络与资源入口](#发展脉络与资源入口)

## 三种一致性目标

[SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html)先编码panel语义/缝关系，再构造服装mesh。PatternMaker预测离散纸样与连续参数，GarmentSewer预测坐标图，经remesh和显式stitch装配。连接关系可直接检查，体碰撞与真实布料响应另测。

[BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)保留输入mesh面连接，生成顶点位移轨迹。三次B-spline将变长运动压成16控制点，latent模型按形状/文本生成控制。增加时间采样使同一轨迹更密；新增动作、长程语义规划与拓扑变化各自需要证据。

[ActionMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html)先按video生成同步但独立mesh的shape，再预测同一reference的变形，使序列有共同连接/顶点接口。reference可见部件和输入/生成video是实际条件，参考帧缺失几何可能传入整段动画。

## 消融分别测什么

SwiftTailor用binary panel mask替换panel类型颜色，仍保留panel布局。加入缝边损失使给定纸样构造MMD7.38→3.36、COV0.58→0.88；Table4协议与全生成Table2的5.31/0.68不同。同一PatternMaker接GarmentCode或GarmentSewer的首次成功采样数均2.98，网格质量和成本则有变化。

BiMotion的重建L1按轨迹/实例平均，表显×10^-2；完整1.078，保留normal和辅助损失但去样条行2.674。逐项去normal、控制编码、对应损失、相对位移距离项为1.328、1.648、1.303、1.349，归因时保留每行其余模块。Eq11把邻点距离定义于预测位移，其时间变化与实际顶点之间边长不同；若目标是物理刚性，应另测真实位置应变与接触。

ActionMesh的32场景消融中，有/无stageII的CD3D/CD4D都为0.050/0.069，仅完整模型报告CDM0.137。第二阶段在表面距离持平时仍提供对应与固定mesh接口。去掉两阶段CD3D仍0.050、CD4D变0.187，说明逐帧自由对齐会掩盖时间不一致。

## 总体与单位随数值保留

| 协议 | 输入输出及总体 | 指标条件 | 数据与访问记录 |
| --- | --- | --- | --- |
| SwiftTailor | 图像/文本→纸样→服装mesh；GCD-MM官方划分 | 纸样结构/参数；全生成与给定纸样MMD/COV；成功重试 | 保存对象ID、身体配置、纸样族和许可，论文精确测试数未列 |
| BiMotion | 初始mesh+文本→固定连接动画；20对象无GT运动 |16帧固定视图VBench；20评者各10例；400重建验证另列 | BIMO38944序列/3682790帧，每序列三caption；来源许可逐资产保留 |
| ActionMesh | video/reference→动画mesh；128场景、32消融 | 逐帧ICP、首帧全局ICP、对应跟踪分开 | Objaverse动画ID；Consistent4D/DAVIS定性及前景mask另列 |

BiMotion的SC0.948对AnimateAnyMesh0.951，DD0.800对0.100。近静止动画也可能有高外观一致性，SC应与运动量、文本匹配、伪影率一起读。渲染指标和人评之外，力、接触、GT轨迹误差分别测。

ActionMesh CD3D逐帧独立ICP；CD4D首mesh估全局变换后固定用于序列；CDM全局对齐后首帧近邻建立对应，再跟踪距离。每分数保留对齐自由度与对应初始化，固定顶点索引与正确语义对应分别核对。

## 比较完整成本

SwiftTailor14.78秒由纸样9.93、构造0.02、后处理4.83组成；同PatternMaker+GarmentCode49.56秒，计算总比约3.35倍。构造网络与完整装配链计时边界不同。源码在缝合异常时可保留未缝合输出，应分别计文件生成成功和装配成功。

BiMotion单A100为4.383秒/1.246GB，对AnimateAnyMesh16.847秒/3.102GB；video baseline还有额外视频模型。ActionMesh单H100约两分钟覆盖video到动画核心，文本链另加图像/视频生成。高效attention kernel改善实现与内存，跨帧全attention的算术量仍随frame-token总数平方增长。

## 可执行的评测流程

1. 固定留出对象/动画ID，保留来源家族重叠、输入mesh质量、身体配置和reference可见性。
2. 纸样有效、缝装配、固定face连接、语义对应分别统计；缺失输出、未缝合fallback与异常纳入分母。
3. 分测逐帧对齐表面和全局对齐轨迹；按任务增加自交、接触、实际边长/应变、高频运动。
4. 匹配时间跨度与采样密度，先验证样条加密的同一运动，再测新增语义内容。
5. 在指定硬件逐阶段计时，纳入前置图像/video、remesh、stitch和提面。训练资源与推断成本分开，不确定性按服装/对象/序列聚合。

## 发展脉络与资源入口

纸样语义显式表达装配关系，连续控制压缩时间表示，同步shape生成接变形解码使整段动画共享mesh接口。这些设计针对不同一致性目标，可用对象级失败统计与完整成本比较。[SwiftTailor作者仓库](https://github.com/Qualcomm-AI-research/garment-gen)提供纸样/几何图实现，使用BSD-3-Clause-Clear；作者H100复测MMD5.49/COV0.68与论文5.31/0.68分开保留版本。

## 显式Gaussian形变与视频采样预算

[Diff4Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html)由视频latent生成规范Gaussian及10维时间形变，保留30步去噪和后续LDRM前馈两个预算。与ActionMesh固定面连接的mesh序列相比，Gaussian身份/形变、渲染代理和语义对应各自检验。真实训练尺度使用SfM与已知相机高度或物体尺寸人工标定的稀疏锚点，再拟合relative-depth scale/shift；监督来源及覆盖不能省略。

32scene各5轨迹产生160条件，按scene分组统计。FVD210.153优于Mosca235.961，但KVD2.316劣2.012、背景89.89劣90.43。主表30秒与45分钟和另一处0.5小时分别保留；相机RPE0.012/0.008衡量渲染控制，不直接测真实隐藏表面或物理运动。

## Tracker监督与时间外观

[Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html)在每视图8条轨迹上约束中间特征和位置，再将可见投影特征与Hex-plane结合。时间SH可改变颜色，运动几何和外观一致性需独立检查。去对应loss时动态分数1.505而full1.356，I2V却从0.844到0.933；保留运动强度和一致性取舍。Stage2需每对象A100约40分钟，不能与前馈解码混用；batch1024是16动画组×4视×16帧，而非1024对象。

## Sculpt4D

[Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers](https://arxiv.org/html/2604.21592v1)

从Hunyuan3D 2.1的vector-set VAE与3D DiT扩展到视频条件4D mesh。训练点采样先保存rest mesh的face索引/barycentric坐标，再传播到共享拓扑的原始动态mesh并投影到逐帧watertight表面；首帧FPS query索引跨帧复用。VAE重参数化共享epsilon，使latent变化来自各帧mu/sigma。每个4D block依次做空间self-attention、图像cross-attention与temporal attention；首帧是全局anchor，其余frame pair按时间距离使用stride schedule[1,1,2,4,8,16]，仅允许u mod s＝v mod s的block连接，保持v＝u对应。稀疏化对象是连接，token序列完整保留。

几何CD、F-Score及voxel IoU先按ShapeGen4D协议做pose registration，再统计。L4GM/GVFD的Gaussian输出缺IoU结果，采用各方法共同可比端点；F-Score阈值、采样点数与逐资产汇总需对齐。Table1主比较与Table2消融数列分别保存。PFLOPs为计算量，attention层与全网络分开；视频LPIPS/CLIP/FVD及序列时间为独立端点。纹理ARAP后处理与geometry-only生成分别计预算。

主表CD/IoU/F-Score为0.1052/0.3381/0.3137，Hunyuan3D为0.1220/0.3125/0.2820，V2M4为0.1268/0.3071/0.2909。独立消融full-attention为0.0958/0.3466/0.3402、425.7 PFLOPs，sparse为0.0972/0.3451/0.3383、186.3 PFLOPs，保留质量/计算量取舍。去consistent sampling和去shared noise的CD分别0.1128/0.1051。16帧全网sparse/full为43.8%，temporal attention为35.2%；8/32帧全网为68.6%/26.8%。附表LPIPS/CLIP/FVD/time：sparse0.098/0.916/483.1/7分钟，full0.094/0.919/477.8/16分钟；该表推理硬件与完整计时范围需独立对齐。

适用于视频条件几何重建生成、latent一致性与稀疏attention比较。输入视频已包含运动观测；将可见动态匹配与受力后的新轨迹生成分别评价。训练rest映射依赖原始序列共享拓扑，生成的逐帧SDF mesh及纹理对齐各有拓扑条件。16帧训练外推到64帧时，附表CD0.102→0.114、F-Score0.315→0.310，保留长度带来的变化。论文56%计算节省对应16帧全网FLOPs比例；端到端wall time、显存、VAE编码/解码和texture后处理各自报告。作者提供实际推理实现；Minghao Yin为独立完整姓名。

## NeuROK

[NeuROK: Generative 4D Neural Object Kinematics](https://arxiv.org/html/2605.30347v1)

给定静态mesh与作用力/初速度等条件，学习对象实例特定的kinematic state space，再在latent空间解Euler–Lagrange动力学。conditional VAE联合训练prior encoder、deformation posterior encoder和decoder，以deformation L2 reconstruction＋KL学习可行形变分布，lambda0.01。prior均值由K个token预测，covariance为单位阵；decoder以query点与latent attention预测形变，再用近邻形变驱动mesh。Active Subspace按输出形变范数的敏感方向降维。动力学使用decoder Jacobian形成G＝JᵀJ的pullback metric，并保留Christoffel速度项与势能梯度。

逆运动学Table1采用Chamfer(L1)、Chamfer(L2)与IoU；给定目标姿态优化latent后的重建精度，与开放条件轨迹生成分开。Table2用户action alignment/realism为五方法选择份额；VBench的AQ/DD/IQ及WorldScore的CLIP/MM评视觉与运动。MM增大反映运动幅度，物理误差与能量残差另测。Fig8为所示轨迹近似能量守恒分析；稳定时长、数值步长、接触/碰撞和外力做功条件需随轨迹记录。

逆运动学L1/L2/IoU为0.028/0.028/0.764，KPD为0.067/0.067/0.570。移除model reduction、data augmentation、dual quaternion后的IoU分别0.711/0.724/0.728。8对象/105用户生成研究中alignment81.43%、realism83.33%；AQ0.483、DD0.750、IQ51.100、CLIP0.761、MM2.343。AnimateAnyMesh对应用户5.83%/6.67%，AQ0.450/DD0.625/IQ48.370/CLIP0.730/MM0.889。偏好百分比保留各自总体，逆运动学消融与生成视觉结果分别解释。

适合比较learned形变先验、降维坐标与条件动力学接口。目标是与一种可行物理配置相容的合理轨迹；单静态形状对应的材料/关节/阻尼和精确真实轨迹仍有歧义。训练几何来自动态序列与simulation，省去物理/action标签的输入条件与数据来源分开。拓扑F在mesh序列中固定；对象接触、碰撞、材料参数辨识与真实任务成功各设独立端点。能量守恒针对所选势能/数值求解条件；采用带外力或耗散的实验时同时核功与损耗。作者项目提供论文与交互说明，网站模板源码和研究模型实现分开。
