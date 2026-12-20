# 反馈、实例引导与CAD验证数据

## 选择干预位置与验收目标

[TIMI](https://proceedings.mlr.press/v306/cai26n.html)固定生成器权重，以实例attention约束更新latent；[VLM3D](https://proceedings.mlr.press/v306/bai26d.html)把多视语言模型判断经渲染反传；[GIFT](https://proceedings.mlr.press/v306/giannone26a.html)将验证程序离线转为监督样本。推理引导、逐资产优化和模型训练按各自成本与监督来源比较。

## 数量一致与几何精度

TIMI的SSR=min(Npred,Ngt)/max(Npred,Ngt)，等于1表示数量一致；质心布局、形状与身份对应另测。30场景SSR0.809 vs0.697伴59.2 vs54.2s。500例0.705±0.020 vs0.695±0.019是边际95%CI；配对差需配对不确定性，边际区间重叠不能单独决定显著性或等价。保留场景/物体CD及场景CD0.0424 vs MIDI0.0409的差异。

## 保留critic梯度路径

VLM3D的二元log-odds化简为zYes-zNo。内容与几何标准位于同一prompt，所得为联合信号，独立标定的两项奖励需另设计。所选MVDream源码冻结VLM权重，把渲染tensor经resize/归一化/patch传入，默认最小化zNo-zYes。可用已知图像/几何扰动检查reward方向，再解释任务收益。

优化评测110 prompts，native为24展示案例且Hunyuan2.0/2.1版本桥接未明。每次比较都保留这些人群和骨干条件。学得critic的Elo/视觉合理性与隐藏几何、物理性能分别验收。

## 验证样本与目标语义

GIFT将IoU∈[0.9,0.99)程序作为替代目标，把[0.5,0.9)近错渲染输入配回原始目标程序。后一条路线学习向原设计恢复，渲染输入和目标几何不要求完全相同。训练样本163K扩到约370K，另8K测试对和400 OOD图像；源设计数与增广pair数分开。

IoU-best按惯性居中/缩放、搜索主轴排列。工程尺寸、绝对位姿和程序可用性需额外端点。best-of-k评测有GT oracle，部署选择规则另定。Table2单次0.698/0.779、Table3 GIFT0.777、Table4 SFT/GIFT0.691/0.782各保留来源值，原因未明确的差异不擅自归为已知协议。

## 在同一阶段比较预算

| 方法 | 更新状态 | 监督/条件 | 预算和评测单位 |
| --- | --- | --- | --- |
| TIMI | 早期去噪latent | 图像实例mask和attention约束 | 逐scene引导/反传，30/500例分开 |
| VLM3D | 逐资产3D参数或采样latent | 多视渲染和冻结VLM | 优化2.2h或50步约60s，110/24prompt分开 |
| GIFT | 离线程序模型权重 | GT CAD及几何内核 | 候选生成/验证和SFT，部署采样另算 |

Training-free对应干预期生成器权重不更新，分割、渲染、critic调用、梯度及内核执行仍在预算中。复用数据时补足所读描述未列的划分、设计族交叠、访问许可和具体版本记录。

## 初始化、骨架条件与持续轮廓修正

[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html)首稿2026-04-06，以MANO指定姿态初始化、骨架ControlNet条件和CHS轮廓约束分别作用于初态、二维教师和整个SDS优化。45模型的5400渲染为每模型120视图；以模型为单位比较文字/几何结果。骨架条件CLIP26.67→加入初始化28.48→完整28.63是嵌套路径，CHS的0.15文字增益与侧面形变图共同解释，不拆成独立可相加贡献。

正文Eq5把CHS权重放进项内、Eq7又写在项外，固定源码以单个cur_mano_wt×MSE实现，并用global_step的平方根退火。正文2000步轮廓初始化+8000步SDS，与源码24000总步/RGB warmup是各自版本设置。A6000约15+45分钟及mesh导出/rig的成本分列；FID扩散参考、HPSv2代理和50人/30prompt/8方法人评分别解释。

与[几何风格化](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)比较时保持教师和源姿态，区分固定几何先验、条件路由、表示正则和持续纠偏，补充指骨/关节、遮挡侧面、非选区位移等几何指标。改善SDS初始化的score动机与一般多模态优化的全局保证有不同证明需求。

## 在线组相对更新与离线偏好回路

[AR3D-R1 / Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)

ShapeLLM-Omni以文本语义计划引导3D token生成；Hi-GRPO先生成高层语义与粗形状，再以原prompt和高层计划生成低层视觉描述与精细对象。两阶段各自计算组内优势与损失，以Rhigh←Rhigh+λRlow把最终质量反馈到高层，L=Lhigh+Llow。HPS与UnifiedReward使用6视图最大值；第一阶段Qwen2.5-VL判类别，第二阶段判颜色/材质/纹理一致性，并由ShapeLLM对mesh采样点云判部件存在/完整性。第二阶段的明确衔接条件是文本计划，几何保持需独立检查。

表1 CLIP22.7基座→24.0 HPS→24.6 HPS+Unified→25.2再加LMM3D；相应KDincep0.249/0.241/0.235/0.228。表2动态采样25.8，另加token聚合26.3，移除KL降25.9，保留约束并decoupled clip为26.5。表4 AR3D-R1在MME-3DR CLIP28.5/FD25.9，对ShapeLLM19.8/34.1与Trellis23.4/27.5；Toys4K29.3/20.4，对ShapeLLM22.7/27.7与Trellis26.8/23.1。三倍迭代出现退化，增强训练数据和更久训练的效果分开。

最大视图奖励可能掩盖坏侧面；多个learned judge仍可能共享偏差，需要独立几何/部件任务与未见来源验证。MME-3DR是同源困难集，CLIP改善的适用范围是渲染语义和特征分布；高低层文字规划没有自动保证局部顶点保持。单阶段policy-gradient源码的reward汇总、token损失和KL约定需与论文GRPO/DAPO及两阶段配置逐项对应，比较时固定实际实现和资源预算。权重/基座/辅助模块许可与全链渲染、judge和训练成本分计。

[Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)

TRELLIS先生成稀疏体素索引，再生成SLAT；离散索引使末阶段DPO梯度无法直接更新结构flow。Circular-DPO先用人类排序资产训练GL，再将优化GL与原GL按相同prompt生成资产配对，解码后体素化/编码到稀疏域，给GS做DPO。外部reward的候选全对比较win count转为P=2C/[N(N−1)]、G=2^P−1，质量差w1>0才保留；w2=sigmoid(rw−rl)/数据均值，放在DPO的logsigmoid内部缩放margin。接口传递的是重新构造的资产偏好数据；图中回路不等可微穿过离散化。

表1 TRELLIS IR−0.4596/HPS0.1991/R3D−0.7137/CLIP0.3183，完整方法−0.3146/0.2024/−0.5607/0.3290。表2无bridge IR−0.3663，仅GS DPO−0.3748，仅GL DPO−0.5512；后者低于原−0.4596。去w1为−0.3246，去w2为−0.4908，过滤/可靠性权重各自作用有区分。MVDream分支R3D−0.1047虽优原−0.4292，仍低DreamReward0.2733。图7报告69%偏好本法/31%基线；分母和参与者/试次聚类未列全，不把比例改写成确定人数。

优化模型的样本仍要经过外部reward筛选，正负质量差不能由模型身份直接保证。w1保留率、w2所用归一化数据域、视角/渲染和训练预算影响可比性；固定离线一轮的结果不能外推无限循环收益。测试扩写来自全库，需核查语义重叠及judge偏好；69%人评的试次分母和评分依赖需保留。仅末阶段DPO可降IR，MVDream亦无全部指标领先；负reward的正文相对提升百分比与表值未桥接，比较保留表中原始值。


## 词梯度增强监督与生成时外部反馈

[Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)

先对同一prompt生成多个mesh，以3D质量评估器计算局部/全局平均分；分数对评估器文本token嵌入的绝对梯度沿维求和，并聚合为word importance。保留高importance词wh和低importance词wl，让GPT-4扩写上下文，再人工移除重复或不合适提示。CFD生成有纹理mesh，HPSv2排名筛优，将扩写语义与资产构成many-to-many训练对微调TRELLIS-text。梯度发生在评估器文本支路，衡量分数敏感性；未知理想质量ϕ没有独立真值，使用该代理比较词语覆盖与输出质量。

MATE表1 TRELLIS-text Basic7.39→8.19、Fantastic6.24→6.95、Imaginative5.57→6.25；T3多物体Quality39.2→46.7/Alignment17.8→28.3/Avg28.5→37.5。表3无梯度引导Basic4.15、仅wh7.68、完整8.19，扩写与保留核心词的影响需分开。表4完整25h的Basic/Refined/Spatial/Imaginative为8.19/7.83/6.92/6.25，而CFD教师20h为8.34/7.92/7.08/6.67；13h一扩写为8.07/7.81/6.63/6.22。10.5h梯度hard50%为7.92/7.67/6.57/6.19，对score hard50%7.87/7.63/6.44/6.15。

梯度代理依赖评估器和当前生成样本；ϕ未知时无法单靠平均质量或词梯度估计绝对统计偏差。提示扩写、人工筛选、CFD教师、HPS选样与微调共同改变训练分布，需固定样本量/预算作模块比较。评测与增强prompt的隔离和语义族交叠未核独立划分，评估器也与优化信号相关。25h学生在表列4组仍低于20h直接教师，适合考察偏好迁移/部署摊销而非整体成本支配；新增调用、资产编码与人力应计入全链成本。

[Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html)

3DBlueprint-CoT先将prompt拆为对象、可测属性与抽象概念，再规划通常3段逐渐复杂的子prompt，以过渡窗口平滑混合。3DRefine-CoT让MLLM描述并评分各render，将低于阈值的目标视图与高分参考视图对照，生成多轮负prompt；对目标图加噪/DDIM得到多个修正候选，多MLLM各投最高分候选，由最高票者提供MSE图像监督。另用U-Net image-query/text-key关联选择每个词的Top-K特征，添加跨视特征接近项，与SDS及修正监督组合。该接口在生成时调用外部推理、图像教师和renderer。

GaussianDreamer的CLIP B32/B16/L14从21.45/26.71/27.33到24.65/29.15/30.39；去Blueprint、Refine、featurealign后L14为27.56/29.11/29.42，对完整30.39。Wonder3D图生CD0.1335→0.1297、VolumeIoU0.4025→0.4343、PSNR16.050→16.353、LPIPS0.2047→0.1965；Zero123 CD0.1521→0.1398、IoU0.3203→0.3714。表中人评是独立主观端点，未给足够试次/区间支持按对象或参与者推断显著性；相同seed比较没有控制新增教师计算量。

规划、反思与投票由外部模型执行，所述改进适用于该推断/优化流程；生成器内部结构推理、CLIP语义与几何保持各有评价端点。prompt混合固定嵌入和时间约定：Eq2定义S_o/S_a/S_h，Eq6采用S_c，需明确S_c与已定义符号的对应。跨视特征比较分别标明B个视图、N个图像特征、M个文本特征和Top-K轴；正文Q为B×N×D、文本K为B×M×D、所选查询为B×K×M×D，而Eq13的配对求和上限写为N，数值算子需给出实际视图索引、词/特征顺序、对应与可见性。多judge可能共享偏差或平票，具体tie-break、阈值与候选预算影响输出。50对象的图生几何与100prompt文字分支分别解释，隐藏面正确性另设测量；全链计入MLLM、图修正、render和优化成本。


## 渲染分布、更新顺序与局部校正

[ProlificDreamer / VSD](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html)

ProlificDreamer的VSD在3D参数分布上优化渲染图像与2D扩散先验的KL目标，以NeRF/mesh粒子近似该分布。预训练噪声预测减去当前渲染分布的相机条件LoRA预测，形成几何/外观梯度；LoRA在加噪渲染上交替适配。单粒子仍学习参数化render-score，Dirac经验分布替代得到SDS。512²渲染、两段噪声时间退火与空心场景密度初始化构成额外设计轴。NeRF先VSD，DMTet几何精化采用SDS，纹理再用VSD。

100提示3D-FID为VSD107.02对SDS118.92；25提示为SDS191.82、VSD n1 186.87、n4 185.88，样本数与粒子选择方式保持。2D1000提示FID为SDS90.09、VSD n4 68.02、n8 66.68、DPM++47.91。消融顺序从64²/SDS升512²、加退火、再加VSD；场景初始化、CFG和纹理精化另列。几何阶段VSD与SDS整体细节相近，最终管线按效率选SDS精化几何，VSD用于NeRF和纹理。

Table3人评按原表并列记录“偏好基线/偏好本法”：DreamFusion为6.87%/94.13%，Magic3D为5.50%/94.50%，Fantasia3D为9.73%/90.27%。DreamFusion这一列的打印数合计101.00%，另外两列各100.00%；将其用作互斥成对偏好比例或汇总估计时，需配套原始票数与各列分母。

分布空间梯度流、精确render-score及收敛的理想条件，与有限粒子/有限LoRA更新分别评估；图像分布匹配还受多视相容性和相机采样约束。生成耗时为小时级，复杂提示与Janus仍会失败。teacher-FID反映底座外观偏好，原论文图的人评不构成同一重跑预算。作者代码提供LoRA、score接口、NeRF字段与main等组件，训练调度、依赖、数据及模型分别配置；整套生成的显存和时延按阶段核算。

[L²-VSD / Linearized Lookahead](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)

L²-VSD针对当前3D渲染分布与滞后LoRA更新之间的错位，先计算当前样本上的LoRA去噪梯度，再沿该参数方向线性化噪声预测。预训练预测减去原LoRA预测与一阶lookahead校正，更新3D粒子。完整一步非线性lookahead的高阶变化在诊断中范数较大且不稳；线性化保留局部响应，并可只近似LoRA最后层以减少开销。forward-mode自动微分计算沿梯度方向的预测变化；该校正适配VSD、ESD与HiFA流程。

CLIP角度L²-VSD0.285，对VSD0.324、HiFA0.313、L-VSD0.337；FID284.06，对301.54、292.88、496。增加LoRA更新次数降低去噪loss，输出改善未持续，完整L-VSD可出现过饱和/坍塌。最后层近似仍改善真实感但出现floaters；ESD组合以向日葵/推土机、HiFA组合以象头骨/南瓜僵尸图例说明兼容性。组合与η结果主要定性，主定量结论限20提示及既定输入/底座。

一阶lookahead为当前参数附近的局部近似，作者正文尚未给出指导此更新的完整分布目标；VSD理想梯度流的收敛条件需另行建立。主要优化诊断集中在少量提示，最后层投影省略其余层响应，复杂提示与隐藏几何需独立验证。沿LoRA方向的自动微分开销、基础score前向、渲染和全部优化轮次共同构成预算，单次额外forward不代表一次生成。复杂目标适用性按提示与视角分层，并报告随机种子敏感性和稀疏几何。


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


## DreamCS / RewardCS

[DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)

RewardCS将mesh与文本融合，以标量分数回归加负CS散度分离优/劣分布；DreamCS用DMTet和mesh适配接入几何reward，并以SDS−α(t)reward优化已有三维生成器。

CLIP/VR评价渲染图；GA由另一配置的RewardCS训练，属于同族评估器。MiniCPM-o、人工评分和Janus比例分别报告。正式正文及Table2(b)写60个人工评测prompts，而Table2总说明及Appendix E.3写30；评分参与者30人、Janus判断者60人各有独立单位。

DreamFusion的CP/VR/GA为0.22/−3.21/2.53，加RewardCS为0.25/−2.11/2.96；双奖励为0.25/−2.77/3.22。15prompt、单L40S、20000步的成本表列MVDream8.5h/21872MiB，加RewardCS11.0h/23784MiB；isosurface64/128/256对应0.59/0.50/0.38it/s。

适合在三维生成中加入可学习的几何与文本偏好信号。将回归、分布分离、mesh化、reward频率与完整预算分别消融；CS核均值渐近命题和同prompt排序作为不同比较目标。AMF的表面偏差测试与拓扑选择的梯度路由分别核验；人工prompt口径按对应表注保留。

## 3DrawAgent: 上下文经验与评估尺度

[3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience](https://arxiv.org/abs/2604.08042)

冻结LLM以文本或参考图生成三次Bézier曲线，每条含4个三维控制点。多视图CLIP为候选排序，LLM把好/差配对转成几何和格式经验，以Add/Delete/Modify/Keep编辑外部经验库，再将经验放入生成上下文。方法使用少量正确格式示例，CKE的GT=False表示比较反馈阶段使用生成结果与CLIP。

论文CLIP-S_T/I为16视图cosine均值；AES为CLIPViT-L/14与MLP、768维特征的视图均值。作者当前core.py的reward为(cosine+1)/2，数值表复核先统一尺度、文本模板、视角和无效输出计分。独立测控制点深度分布、曲线退化/重复和格式有效率，区分渲染偏好与三维结构。

Gemini的类别CLIP/AES为0.649/4.161，Dream3DVG为0.660/4.150；细粒度为0.669/4.175对0.670/4.174。图生CLIP/AES为0.873/4.255，3Doodle为0.869/4.264。K=5的CKE从0.5735→0.6461→0.6643→0.6428→0.6416；K=10的epoch2为0.5612，GT=True的epoch1为0.6648，各比较保留epoch与输入组。

适合生成可编辑的三维概念曲线。固定LLM、示例和完整经验提取预算，对比空经验、随机配对及CLIP排序的相同测试prompt；按epoch选库时另设验证集。作者Code提供解析、投影、渲染与reward示例；branch实现的像素风格、投影近似和尺度与论文表的版本桥接分别核对。独立人评汇总、精确相机FOV关系和全代码复现另设证据边界。
