# 几何块、一步输运与逆向CAD

## 对齐输入与输出任务

[CG-MLLM](https://proceedings.mlr.press/v306/huang26be.html)把顺序文本与并行几何latent块接入统一框架；[3D MeanFlow](https://proceedings.mlr.press/v306/zhong26b.html)学习无序点集的平均速度输运；[CADFit](https://proceedings.mlr.press/v306/nehme26a.html)从给定mesh恢复可执行构造程序。按下游需求分别验收表面及材质、补全点集和可编辑CAD操作，并记录创作、补全与程序恢复的输入条件。

## Token预算与材质阶段

CG-MLLM冻结Hunyuan3D-2.1 SpatialVAE，几何后接独立材质生成器。512→4096 token消融同时改变表示容量与固定token预算下的batch大小。比较显存及全链延迟时，记录每物体token、batch、采样步及材质阶段。p-FID12.55与TRELLIS7.36的差距保留；caption比较区分图像和三维latent输入。

## 补全质量与检测链预算

3D MeanFlow从200个观测点输出2048点。同一测试shape的20个partial相互关联，需同时报告唯一shape数与partial数。Airplane单步CD0.639与五步0.369使用不同计算预算。PointPlug最多补全两个Car proposal，更新框与分数，整场点云保持原状。分别量测proposal召回、官方0–50m汇总和诊断性50m+结果。FSHNet每帧123→129ms；K3时mAP回退67.9，增加补全数量须重新检查质量与延迟。

## 拟合精度与程序可用性

CADFit结合平面/切片草图、内核有效性和残差UNION/CUT。DINO草图先验改变候选搜索预算，无先验设置随机采100个loop。ABC Hard拟合时长903.7→311.8s，Easy IoU变化-0.0033。几何误差与程序长度、内核有效率、时长并列。CD/IoU前的刚体及全局尺度对齐评估形状拟合；工程尺寸和绝对位姿另行验收。图生CAD总预算包含上游图生mesh与封闭预处理。

## 日期与资源条件

三篇PMLR记录均给出2026-09-29出版日和7月6–11日会期，目录分字段保留；未知首稿日期留空。CADFit固定源码版本使用CC-BY-NC-4.0。selected文件覆盖几何拟合和调度，学习先验与上游模型分别配置。

## 组件生成与目标程序拟合的协议

[MoCA](https://neurips.cc/virtual/2026/poster/153055)

MoCA以rectified flow联合生成各组件vecset latent，由冻结decoder分别解码。局部块中形状token仅自注意，压缩token可读形状及压缩token，anchor可读全部本组件token。全局块逐head以anchor sigmoid分数路由25%相关组件的全token，其余组件保留8倍压缩上下文；分数乘key。训练按归一化分数随机选择，测试确定性top-k；随机ID embedding区分组件。

PartObjaverse CD 0.1010对PartPacker 0.1105，但Self-IoU 0.0125对0.0120；ABO CD 0.1027对0.1094、Self-IoU 0.0116对0.0119。场景CD 0.1201对MIDI 0.1548，object CD 0.1163对0.1442。32组件单forward 1894ms对2018，global attention 79ms对142，routing 36ms；4组件180ms对146。Trellis-500K消融CD：去全token路由0.1969、去压缩上下文0.1523、key改value门控0.1519、完整0.1180；单forward与整个生成预算分开。

融合几何与部件交叠分别评价；语义对应、关节和物理交互需额外标注及端点。场景额外实例mask、对象front/random视角及专业训练素材影响可比性。sigmoid乘key会改变有符号logit；负内积下缩小key可增大softmax概率，注意分配按实际分数和上下文测量。冻结VAE可能限制小组件细节，超过16实例的定性展示与定量测试分开。全流程时延需累计多次forward、路由、解码和条件处理。

[CADFit / Residual Program Fitting](https://proceedings.mlr.press/v306/nehme26a.html)

CADFit恢复给定mesh的可执行CadQuery程序：从平面簇/轴向切片形成草图，拟合line/arc/circle，DINO加3层MLP估计草图兼容性。对extrude/revolve参数作有界扫描，以单侧CD约束候选，再按体积IoU贪心添加和反向剪枝。欠拟合残差UNION、过拟合残差CUT，结合fillet/chamfer细化；CAD内核拒绝执行失败操作。学习先验负责筛选候选，几何优化负责恢复目标程序。

ABC Hard mesh-to-CAD IoU 0.662对Cadrille 0.438、CD 0.032对0.040，IR 0.000对0.013。image-to-CAD Hard IoU 0.380对CAD-Recode 0.237、CD 0.041对0.074。先验使Hard时间903.7→311.8s、IoU变化+0.2285，Easy时间303.0→213.3s、IoU变化-0.0033。复杂DeepCAD表3中同时赢IoU和长度69.8%，只赢IoU 25.3%，只赢长度3.9%，均未赢1.1%；这些汇总按表中四舍五入百分比保留。

输入目标几何决定优化目标与残差，支持可编辑程序恢复及逆向建模；图像任务的形状先验来自上游生成器。有限操作集、草图可提取性和水密布尔条件限制恢复范围，设计意图、全局最短程序及制造约束需独立检验。论文概率筛选、表格ranked描述与具体release筛选/搜索配置应分别记录；运行时需固定候选量、先验开关与搜索策略。对齐分数与上游生成时延分别报告。

