# 部件几何、对应关系与关节协议

## 先确定部件要表达的结构

[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html)由图像联合生成整体几何和latent部件，再细化组装；[PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html)通过已分部的点云/mesh接口生成离散网格块；[Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)从已有静态mesh推断刚性可动部件、运动树与关节参数。语义区域、连通组件和刚性运动link的边界可以不同，先定义目标结构，再分别评价几何、对应关系与行为。

| 工作 | 输入输出接口 | 数据与协议单位 |
| --- | --- | --- |
| UniPart | 图像→整体几何/部件latent→逐部件解码mesh |300K对象来自ABO/Objaverse/Objaverse-XL；连接性和爆炸图标注、winding修补与面标签转移。主评测合并部件后取四个直角旋转最好值，确切测试对象数未列。 |
| PartDiffuser | PartField分部几何/点云→逐部件块，块内离散扩散 | 约81K筛选样本，任一部件超1024token即排除该样本；Objaverse/HSSD/3DFront各300测试对象。mesh、part、block、去噪步分别计量。 |
| Particulate | 静态mesh/法向/PartField特征→面分配、树、关节类型/轴/范围 |3800训练对象/50类，至多16部件；PartNet-Mobility七类测试与Lightwheel243对象/14类分开。训练/推理点数2048/102400。 |

各会议论文提供筛选集合与上游资产定义。逐资产保留许可与访问条件；Lightwheel正文描述为CC-BY-NC但未列具体许可版本，软件许可与数据许可分别记录。重建划分时保留成员ID、跨来源重复和预处理对开口/薄层的改变，来源名称不能替代对象级去重。

## latent规模与完整成本分别计算

UniPart在整体VAE的L×d规模内增加分割信息，部件模型再联合预测L×2d的全局/规范空间latent；它还位于整体生成之后。全局几何给组装scale/shift，规范几何给每部件分配分辨率。完整预算包括整体生成、prompt/FPS/NMS、逐部件去噪、两种空间解码与组装；合并几何之外，再测边界连续性和小部件召回。

PartDiffuser在块内并行预测token，块间保持顺序。默认每块1024步对应每mesh63.8秒/CD17.813，512步为33.7秒/CD27.657，256步为17.1秒/CD44.720。固定部件数、eligible对象、分割和特征提取，再比较质量与时间曲线；“块内并行”仍需要明确总去噪调用数。

## 合并整体与匹配部件的分母分开

UniPart缺少可靠部件对应，因此合并后评价：CD0.72和F1@0.1的92.21优于XPart0.82/88.90，IoU21.99低于XPart31.95与OmniPart27.94。VAE表使用另一个缩放与阈值，CD1.30对Hunyuan3D-2.1的1.29，F1@0.01为80.89对80.85。姿态敏感任务同时保留固定姿态和最佳直角旋转分数；整体表面好与部件边界错可以共存。

PartDiffuser明确CD用平方距离、显示值乘10^3；Objaverse CD17.813优于MeshAnythingV2的24.402，HSSD CD5.364差于TreeMeshGPT的4.522，3DFront F1为0.453对0.462。各总体和正负端点都保留。去条件消融从完整模型继承权重后额外训练原步数30%，解释为该历史下的移除及适应实验。

Particulate对部件质心做Hungarian匹配，分别平均预测/目标部件集合，并显式罚未匹配：gIoU=-1、mIoU=0、PC为对象bbox对角线一半，小部件遗漏会进入分母。比较时同时列出baseline的GT部件数/点提示、SINGAPO的best-of-ten，以及给Articulate AnyMesh的GT运动范围。

## 最大展开端点与整条运动路径分别检验

Particulate连通细化后的Lightwheel mIoU/gIoU为0.576/0.332，但PartField的PC0.106低于其0.168。最大展开时whole-object CD，细化为0.009、未细化0.008，说明分组和运动几何对同一步后处理响应不同。论文端点测试之外，模拟器应用可增加中间状态碰撞、关节范围符合度和下游操作成功率。完整mesh提供的内部表面几何与外部单图是不同观测条件。

## 保留实现与评测版本接口

[Particulate作者实现](https://github.com/RuiningLi/particulate/tree/dee37a75c449f324d9989993461ee09eaccc1686)的评测导出路径会穿过被移除query节点，将可用祖先和可用后代重新连接。例树0→1→2仅保留0和2时，得到0→2；简单删除节点1及其邻边会产生不同结果。把导出树的构造方式与运动指标版本一起保存。

同一版本DATA.md的评测缓存示例为100K点，论文报告比较使用一百万点。标注实际运行缓存规模及对应论文设置，示例文字不能确定每一次评测的点数。仓库约10秒推断描述也需结合输入规模、特征准备和硬件后再作速度对照。

这条发展线暴露三个可比较接口：部件标签/latent、生成部件几何、关节状态。在匹配输入上逐项改变接口，评价保留未匹配部件，同时记录几何、对应关系、编辑能力与运动可行性。

## 从关节蓝图到生成部件

[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html)先把完整mesh的32768个点及法线接入3D语言模型，生成部件框与关节；框扩张吸收未覆盖点，再由XPart合成几何。该接口可与UniPart的几何/分割联合latent、Particulate的已有mesh关节推断作对照：固定同一个上游mesh，分别评布局、部件几何、运动关系和最终行为。GT布局是辅助训练任务的条件，端到端评测由预测布局驱动。

20673对象覆盖43合并类别，来源2168/7672/10833。主测试77对象/7类别，先分类计算再宏平均；消融144对象另计，完整划分与跨源重复需要对象ID。主mIoU0.6884、CD0.028，关节范围IoU0.7398低于ArtAny0.8653。重训Singapo类型准确率0.9065与ArtLLM0.9084接近，仍须同时查看轴、支点与图结构。

范围修整沿一个关节运动、把其余部件视作静态，采样碰撞体积变化后分层搜索接触角度。继续测中间状态、同时多关节运动与动力学属性；三条真实轨迹在仿真回放的成功展示具有明确任务条件。19秒计时与上游图像生成mesh、部件合成及修整预算分别保存，按相同硬件和边界量测完整延迟。

## Stroke3D: 给定关节图与生成接口

[Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html)

将画布点击的二维关节点、连边E与文本转成三维骨架，再以骨架条件的多视图生成与mesh重建得到带纹理资产，最后调用外部Blender自动蒙皮。Sk-VAE用GCN/TransformerConv编码关节图并重建XYZ；Sk-DiT在邻接图上去噪，拼接二维坐标条件并对CLIP文本做cross-attention。输入E同时给定目标骨架的连接关系。

骨架报告CD-J2J、CD-J2B、CD-B2B；mesh报告MeanInst/MeanClass SKA，SKA也用于偏好对筛选。完整mesh输入的rigging基线与二维投影输入分组比较，种子和视图作为同一实例的重复测量。独立几何误差、蒙皮形变、关节运动范围和碰撞另设端点。

Table1总体CD为0.048/0.039/0.034，MagicArticulate为0.052/0.041/0.034；Character J2J为0.039对0.032，类别结果单列。Table2的SKA MeanInst/MeanClass从SKDream80.43/74.38，经TextuRig82.37/76.84、SKA-DPO85.57/81.12，组合为87.83/84.36。Table3偏好分差0.10对应87.83/84.36，0.15对应87.84/84.21，实例与类别端点各有取舍。

适合拓扑由用户指定的草图引导角色/动物/植物资产生成。分别固定关节图、二维投影噪声、caption和随机种子，比较深度补全、mesh生成及外部自动蒙皮。偏好分差0.10与DPO权重β分开调参；少量关节点丢失实验和1/5样本过拟合收敛实验按各自任务解释。论文的动画展示用于定性检查，几何和物理端点可配合独立评估器测量。
