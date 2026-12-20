# 几何监督与可检查场景状态

## 先定位反馈进入生成的阶段

[Bridging Tokens and Geometry](https://proceedings.mlr.press/v306/guan26g.html)在CAD参数token训练时加入可微三维点损失；[LabBuilder](https://proceedings.mlr.press/v306/cao26ad.html)显式暴露协议和场景状态，再检查、修复生成布局。前者改变训练代理，后者改变生成结果状态。比较反馈时记录发生阶段、目标数据、可观察状态、接受规则和最终端点。

| 工作 | 暴露给反馈的状态 | 结果与评测单位 |
| --- | --- | --- |
| CAD A3PL/GCO | 与目标对齐的草图/拉伸参数、提升三维点、语法规定结构token | 五个DeepCAD衍生任务/模型设置；primitive/extrusion F1、对象CD均值/中位数和无效率。共享来源不等五个独立语料，模态/表示分别保留。 |
| LabBuilder | 注释资产、顺序流程、房间/桌面pose、硬违规和膨胀占据栅格 |30筛选实验、176注释实验室实体；布局违规数、资产齐全、导航转换/整协议与策略episode分别计量。 |

上述会议版提供数据处理与已报告协议。CAD衍生成员、实验室上游资产权利均按具体版本保留；同名来源/任务不能确定独立保留样本。新benchmark同时保存规范ID、重复生成次数、预处理与访问条件。

## 明确目标条件训练代理

A3PL的Point Lifting Module先拉伸草图点，再缩放、旋转、平移。Eq2使用v=p(target)·v(target)：例如目标值2、目标概率0.25时得到代理值0.5，其余概率如何分配不影响这个乘积；对全词表求数值期望则依赖其余概率。实现几何目标时保留论文实际定义。

草图分支使用目标拉伸，拉伸分支逐次替换一个目标参数而保留其余目标上下文；ESAug再采样合法拉伸上下文，均属于训练监督接口。推理时GCO确定性补结构token，模型仍预测操作语义和数值参数。配对目标数据、推理输入、实体执行有效性分别记录。

消融说明几何与语法需要分开测：完整方法使Text2CAD mean CD30.50→22.78、IR3.57→1.96。Table3的取整DeepCAD列，baseline mean CD7.1，A3PL单独8.9，GCO单独9.6，合用6.8；CADFusion的GCO单独21.4对baseline20.8。按各任务和预算比较组件，语法改善不能确定几何指标逐项单调改善。

## 保留接受规则及其预算

LabBuilder接受布局proposal的条件为硬违规数下降，或违规数相同且分数提高，即先违规、后分数的字典序决策。FastRepair处理几何冲突，LLM提出语义/流程调整；导航反馈移动工作台时同步移动桌面物体。逐次记录修改状态、诊断和repair/model调用数。

导航模型将场景投影到二维栅格，以0.3m机器人半径膨胀障碍；A*检验该离散空间的可达。NavDP/iPlanner策略评测加入感知与控制，以0.5m为目标阈值。栅格分辨率、净空、目标构造、迭代上限和策略预算随运行记录；可达、平台期和最大轮数等停止条件保持可见。

## 资产、转换与整流程分别保留分母

LabBuilder资产齐全0.833、步骤导航0.966、整协议导航0.867。前者每场景要求全部资产存在，步骤指标聚合顺序转换，整协议要求全部转换可达；各自平均值不能确定资产及导航联合成功率。需从同一场景结果计算联合事件，并保留失败分母。

化学分数为先乘资产齐全指示、再跨场景平均的满足度。附录在具体约束层还使用几何eligible门控，关键成对类别取最低三个满足度，储存/玻璃按实例平均。实现评测时保留这些聚合层级，分数变化可能来自缺资产、无效几何、最坏配对或一般实例满足度变化。

## 按细化目标解释效果

导航细化使步骤/协议0.870/0.533→0.966/0.867，OB/CN维持0.07/0.17；同组Flam/Glass为0.736/0.367→0.725/0.364。NavDP SR/SPL0.439/0.367→0.517/0.446。由此保留该设置下的可达/策略收益，以及伴随的约束取舍。

OB/CN是每布局违规数，与其他场景工作的对象碰撞比例分开。baseline标为不适用的导航格既非实测失败也非零分。实验室约束覆盖所建模的布局/风险关系，设备规格、操作和实体执行另有要求；布局质量、模型内可行与实际任务端点分列。

共同方向是暴露能检查的中间状态：参数提升点、结构token、协议到资产的对应及导航失败。固定输入/状态接口和任务预算，再比较训练信号或repair怎样改变几何、有效性与可用行为。

## 结构监督、观感匹配与可见对应

[Photo3D / Photo3D-MV](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)

DiffusionDB提示经LLaMA-3-8B转成对象描述，由Flux.1-Dev生成图、去背景后给TRELLIS产生mesh/SLAT/3DGS；四正交3DGS render拼图交GPT-4o-Image增强，构成Photo3D-MV。Ladapt取相同位置随机crop的CLIP cosine差；Lmatch对每个预测DINOv3 patch取全目标patch中的最大cosine，再平均。TRELLIS预测clean latent后解码render监督，θ与3D decoder共同优化；TexGaussian从给定mesh/文本出3DGS；Step1X-3D纹理模型以几何render条件预测四视图latent，冻结2D decoder后监督。三个接口分别保留几何/纹理与上游资产条件。

ImageNet TRELLIS CLIP0.672→0.679/KID0.045→0.044/MANIQA0.438→0.470/MUSIQ69.108→72.385；实扫池CLIP0.853→0.864，KID0.002→0.002持平。表2去Ladapt的MANIQA0.308低于原0.438，去Lmatch为0.409，完整0.470；L2监督CLIP0.598/KID0.195，对完整0.679/0.044。Step1X实扫KID0.004→0.004、TexGaussian0.039→0.039同样按表精度持平。人评TRELLIS ImageNet3.4→4.4、实扫3.9→4.8，解释限定在相同筛选与评分协议。

四视图合成增强提供有限可见监督，背面/遮挡、完整纹理和PBR真实参数需独立证据。DINO最大匹配可容忍结构漂移或多对一对应，CLIP crop也依赖teacher语义；用固定几何、源输入和可见mask比较收益。ImageNet审美筛选及Gemini前景补全、增强teacher偏好影响泛化，需单列原始照片/未见类别。保留不同训练范式、batch口径和decoder更新范围，KID按显示精度不变的结果不写成所有指标同增；训练、图API和纹理烘焙成本分别计量。

[ViLearn / Visibility Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)

按条件相机从GT表面渲染可见点，利用预训练VecSet decoder的点query/shape-token key attention，对每点取argmax再去重为VST，其余IST。VAPE仅改变MM-DiT的Q/K编码：VA-RoPE让图像token和VST用类别位置m=0，IST用n=50；VA-LPE分别加共享可学习ev/ei，values不加该编码。推断无GT可见性，按训练统计将前1/3 token设visible、后2/3 invisible；2048例为1–683/684–2048。这是分组先验而非推断时显式可见检测；同类共同旋转保留dot product，异类旋转的作用需结合实际Q/K测量。

0.39B小模型VA-RoPE约25K步达到baseline110K步的Floater/IS-AS水平，步数比4.4×；VA-LPE早期较慢但最终可比，普通RoPE无可见先验更差。1.1B表1 IS-AS0.702/Floater31.5/GP5.988/GD2.688，对baseline0.656/74.8/5.826/2.623，Hunyuan3D2.0为0.699/32.7/5.949/2.668。大模型Floater指标到达步数加速4.4×，IS-AS为2.4×，各指标门槛分开。训练同为32 GPU、8天/17天按模型规模；这些比较不直接给推断速度或所有系统成本倍率。

训练visibility由GT几何和相机提供，而推断固定比例不保证每个token对应真实可见表面；对遮挡重、截断、多物体与不同视角单列性能。RoPE同类dot product保持，跨类Q/K可增可减，经验attention减弱不当逐项数学保证。IS-AS在512视点取优可掩盖输入姿态误差，MoGe法线和learned GP/GD judge也各有偏好；另用固定相机与真实隐藏几何核验。对齐预处理、token进度、batch、单位步耗时后比较训练效率；公开表中的步数优势与相同墙钟训练预算分别保留。


## 输入几何与预测状态的测量

[Particulate / PAT](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)

Particulate从给定静态mesh推断部件分割、运动树及关节类型/轴/范围。坐标、法向和PartField特征组成点token，PAT交替part-query自注意与query-to-point交叉注意，避免密集点间自注意。监督头联合预测结构，以Hungarian匹配训练；旋转轴位置取逐点投票的逐坐标median。预测点标签映回原mesh face，最大生成树和可选连通组件细化形成可关节化资产；图像到几何来自独立上游生成器。

Lightwheel静态连通细化mIoU/gIoU为0.576/0.332，对Articulate AnyMesh0.452/0.172；但PartField PC0.106低于Particulate0.168。最大展开OC为细化0.009、原始0.008。Lightwheel子集消融中完整模型静态mIoU0.551，去轴过参数化0.411、去PartField0.491；运动gIoU0.259、0.236、0.174分别列示。子集消融、完整基准和生成mesh例图对应不同总体。

主任务在已有完整几何上恢复关节结构，原生新形状由上游提供。训练部件上限16及运动树分布限制泛化；几何或轴预测误差可保留部件穿插。论文最大树删节点表述与作者评测导出跳过不可用query并重连祖先/后代的profile分别解释。高密度点与PartField特征成本计入整体推理；URDF输出和最大展开几何需要配合实际模拟、全路径物理性及操作任务评估。

[Hi3DGen / Normal Bridging](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html)

Hi3DGen以法线图桥接RGB到几何：干净/加噪双流回归估计法线，先真实域训练，再以合成域只微调加噪流，保持干净流。几何latent生成训练中在线解码预测clean latent，从多视角渲染法线并加监督正则。DetailVerse通过文本整理、FLUX图像、TRELLIS生成和清洗提供高细节几何；法线条件、在线几何监督和合成数据是可分别比较的三个组件。

LUCES-MV上NE/SNE为21.837/26.628度，对Lotus-d26.386/31.232。去DetailVerse为22.209/28.324，去双流21.918/29.520，去域分段训练23.288/29.690。法线桥接及在线正则对最终几何的证据主要为对照图和上述用户研究；法线定量表不直接代替全3D精度或所有表面误差。DetailVerse sharp-edge mean/median为45773/14521，反映检测统计而非mesh合法性或无伪细节证明。

法线误差、噪声或伪高频会传给几何，输入细节的精确对齐需独立评价。频域SNR提供学习动机，监督梯度强弱由损失、噪声与网络共同决定。Eq4把条件score称作true velocity，比较时固定概率路径与目标转换。条件算例：给定自设路径x_t=(1−t)x_0+tε及标准高斯ε，在x_0=0、t=0.5、ε=1时，x_t=0.5，沿路径的速度为1，而条件score为−2；该算例只描述这条给定路径。作者模型目标需按实际路径、网络输出与score/velocity转换逐项对应。Dora项目例图、商业输出和不同预算分别比较。本文聚焦几何，完整纹理/PBR、制造与物理任务另设端点；全链成本累计法线、latent采样、解码和训练期在线渲染。

