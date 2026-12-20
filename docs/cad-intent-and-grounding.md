# CAD意图、基元定位与评测人群

## 三类信息瓶颈

[ProCAD](https://proceedings.mlr.press/v306/yuan26p.html)在编码前询问缺失规格；[FutureCAD](https://proceedings.mlr.press/v306/li26jd.html)在操作执行时对当前B-Rep解析边/面查询；[HiCAD](https://proceedings.mlr.press/v306/zhang26de.html)对齐草图/文本组合并优化可执行几何。澄清、操作数定位和程序正确性分别建立端点。

## 回答模型下的澄清

ProCAD假设清楚问题能获得正确尺寸，至多一次批量询问。Efficiency量测问题匹配/冗余，用户时间、token、轮次及放弃率另测。合成扰动按对固定coder至少10倍损害筛选；人测标注者持原尺寸和参考图。meanCD2.69→0.63或9.72→1.28随这些信息预算报告，人测IR两组均12.2%；100case抽样以外的有效IR分母/重复平均未明。

## 定位与执行操作

FutureCAD在先前操作产生的当前B-Rep里选边/面，正确操作数依赖程序状态和查询语言。grounding F150.23%与完整程序的几何/有效性并列。高级操作主评允许部分primitive执行失败，完整操作数成功需额外端点。IR1.01%和refinement F185.35量测不同目标，SFT refinement F191.44的比较保留。

## 距离约定与分母

FutureCAD正文CD为双向平方最近邻均值之和，ProCAD所选函数再除2；相同点云和归一化下前者为后者两倍。已发表分数还涉及不同采样/归一化，不能直接翻倍统一。平方/非平方、方向平均、点数、居中/尺度和有效样本mask一起记录。FutureCAD用2048表面点与单位球归一化，其所选评测代码CD只计valid、命令均值只计正的组F1，每指标要有eligible数。

## 输入完整度与奖励端点

HiCAD草图+部分文字的IoU72.39→76.03、IR1.07%→0.42%，比较固定输入任务。真人草图IoU43.27%与加完整说明73.37%同时改变了信息量。面邻接GED和IoU量测结构/形状相似，尺寸、约束、可编辑性与机械功能独立验证。同一单文本消融medianCD0.29→0.30的回退与其他收益一并保留。

## 数据与资源条件

| 方法 | 单位和划分 | 信息及去泄漏控制 | 实现范围 |
| --- | --- | --- | --- |
| ProCAD |10K记录；coder1600/1000；clarifier6063/2469；人测setup100case | DeepCAD去重、漏码/完整性检查；按coder影响筛模糊 | 澄清pipeline、评测、SFT配置 |
| FutureCAD |约140K CAD，90/5/5；约28K高级操作 | ABC/Onshape复用、图像相似去重、明确DeepCAD交叠 | query/selector、reward包装、fusion、评测和grounding配置 |
| HiCAD |82075/4536/4015记录；100真人手绘测试对象 | DINOv3草图相似>.99去重、程序派生完整文字 | 推理/数据加载、描述与草图工具 |

case、设计、query、primitive和程序数分别计量。复用时保留精确split IDs、各指标eligible数、来源版本、访问许可及依赖条件。合成描述和已知目标手绘之外，自由人类设计需求需单列评测。

## CAD原始意图、编译覆盖与mask条件



### Seek-CAD：设置与条件

10000模型检索库，bge-m3与全文分数权重0.3/0.7、top3；DeepSeek-R1 32B Q4在1张RTX3090，context15000、temperature0.7/top-p0.8，Gemini2.0判断反馈。正文实现和Table2采用1轮修订，并比较0/1/2轮；方法段另写上限2，图中也有k2标注，需按实验具体轮数/调用预算比较。2000点几何采样，500例主测、200例消融，外部DeepCAD4000检索/300测试；版本/成本、检索与渲染耗时分别计量。 Table2的0/1/2轮在500个输入上分别给Pass@2 .77/.72/.55，几何指标只在编译成功的输出上算。比较轮次时同时报告初始/最终成功集合、全部尝试和失败，另在相同成功ID交集上做配对几何比较。Pass@2涉及两次生成，不能作为单次输出质量的直接权重；反馈、语法修复、render和检索调用数分别计。

几何与G-Score按编译成功子集评估，更多修订会改变被测子集，需同时报告失败覆盖。CapType无法引用部分布尔交集实体，数据处理会删这些引用/忽略unsupported操作；复杂度和真实工程公差外推受限。LLM本地部署仍依赖Gemini API视觉反馈，schema/RAG语料准备和检索泄漏影响效果。方法文字与图示的轮数不一致，采用明确实现/Table2的一轮设置并保留变体；VLM与CoT一致不保证原需求完整满足。

### CAD-Tokenizer：设置与条件

VQ encoder/decoder各5层、codebook2048/dim512，lr3e-4、最多250epoch/early-stop25；对齐只训练2adapter。LLaMA3-8B context1024/dim4096、LoRA r/alpha32、20epoch/lr1e-4。VQ在1张A10080GB、LLM在4张A600048GB；训练约100000pairs，测试1000，编辑/生成采样5:1。primitive上限12=9loop+3extrusion，约900/90000序列被过滤。Algorithm1写mask乘logits后argmax，二元乘法对负logit不能实现硬屏蔽，复现需明确invalid置负无穷等语义。 分别核对FSA的候选token集合和VQ primitive的masked max pooling。B.1文字描述零掩码相乘后max，Figure8标注对选中token作max；若允许feature为负数并在完整张量上直接max，零填充可能胜过选中值。应明确选中索引、padding值和编码器值域，再对相同primitive比较pooling结果。

FSA提供有限语法与0–63离散值等候选范围；闭合几何、公差、编辑意图和未编辑结构保留各有评价端点。分别固定Algorithm1的候选token选择、数值mask语义和primitive pooling的索引/轴。条件算例：值[-2,-1]与二元mask[1,0]相乘得到[-2,0]；作logit argmax时选择被排除的第二项，限定候选集合则选择第一项；作完整feature max时结果为0，选中token的max为−2。索引筛选、padding排除与编码器值域决定这些算子的实际行为，应与作者实现逐项对应。两个同源派生任务按内容差异直接合并，家族/测试关系按源ID核对。分布指标可能偏好保留原物体，VLM与50例人工rank按各自人群和任务解释；单一sketch-extrude数据的复杂CAD迁移、curve/loop变体及其具体设置分别评价。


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


## BrepARG

[AutoRegressive Generation with B-rep Holistic Token Sequence Representation](https://arxiv.org/abs/2601.16771)

以统一VQ-VAE把face的32×32 UV采样点和edge的32点广播网格编码为各4个geometry token；bbox六坐标独立均匀量化为6个position token，face index token表达edge两侧face邻接。face block为6＋4＋1 token，edge block为2＋6＋4 token。先列全部face再列edge，以START/SEP/END分隔；最高度face起始、优先低度邻居的DFS与MAX-IDX-A edge排序收紧拓扑关联。随机face index循环偏移增加重编号变化。

COV为以Chamfer最近邻匹配的参考覆盖率，MMD为每个参考到最近生成点集的平均距离，JSD为点云直方图分布差；表中MMD/JSD乘100展示，COV/Novel/Unique/Valid为百分数。Novel按训练集hash表判新颖，Unique在生成集合内去重，Valid由CAD kernel检验watertight/拓扑一致/非退化。Hash去重与设计家族泛化分别检查；CAD实体有效、几何保真、尺寸和工业约束各自设端点。

DeepCAD在top-p0.9时COV75.45、MMD0.89、JSD1.02、Novel99.82、Unique99.80、Valid87.60；DTGBrepGen Valid79.80。ABC在top-p0.8时COV70.10、MMD1.405、JSD1.337、Valid67.54。固定edge顺序的face排序消融，RAND/DFS的Valid67.92/87.60、MMD0.9473/0.8869；固定face顺序的edge RAND/MAX-IDX-A为Valid85.43/87.60。top-p0.95→0.6时COV76.10→63.50、Valid82.85→90.25，保留覆盖与有效率取舍。DeepCAD总训练约1.2天×4H20，生成1.5秒/1张RTX4090，Table2的BrepGen为7.5天/8.4秒。

适合比较geometry/位置/邻接token如何支持原生CAD生成，以及排序、量化与kernel恢复各自的贡献。通过seam拆分使每条edge关联两个面，vertex由端点聚类恢复；生成token、CAD重建成功和最终STEP/STL写出分别报告。作者当前generate_brep.py批量循环到成功保存数量，并记录total_attempts；写出失败/超时另列，这个导出工具与论文3000个生成实体的Validity分母按各自定义比较。model.py默认FFN512，生成器显式1024并可由checkpoint覆盖，实际实验配置以生成器和checkpoint参数为准。比较时一并保存模型、生成器、checkpoint配置与CAD kernel版本，以及全部尝试和成功写出的记录。

## HiFi-BRep

[HiFi-BRep: High-Fidelity Latent Representation for Robust B-Rep Generation](https://arxiv.org/abs/2608.16485)

以Bezier face/edge参数与edge-face邻接矩阵共同表示B-rep。face/edge双流在Topo-Mask下仅对邻接元素做cross-attention，再由48个learnable queries池化固定长度latent。decoder先预测face/edge数量形成hard padding mask，再并行预测几何与邻接；row-wise softmax对两个关联face分配等质量target，推理每edge选top-2。先训练VAE，再在latent上训练DiT，最后单次VAE解码；“单阶段”指几何/拓扑decoder。

COV/MMD-CD/JSD测分布，主表MMD-CD/JSD乘100；Novel/Unique与STEP Compilability、严格kernel Valid分开。Compilability为可导出STEP，Valid另需watertight与manifold一致；差值用百分点报告，非条件通过率。邻接top-2仅编码每edge两个face，loop、endpoint consolidation、曲面修剪和kernel stitching仍单列。Table2是重建的数量/邻接准确率与Valid；Table1是生成。

DeepCAD生成COV70.40/MMD-CD1.05/JSD1.72、Compilability90.38、Valid72.20；DTGBrepGen为73.50/1.06/0.98、92.48/43.20。ABC为57.93/1.45/1.81、35.61/32.66；DTG为70.63/1.30/1.55、50.55/24.88，保留分布与有效率取舍。重建full/去Topo-Mask/去two-peak/geom→adj串联的Valid95.2/89.5/87.2/69.3。1000次非并行生成计时总3.83秒、post0.53秒；BRepGen8.09/0.32，硬件与完整评测实现仍需逐配置对齐。

适合把邻接学习、STEP可写出与严格实体有效性分别评估。训练用GT数量mask，推理用预测数量，需记录count误差及全样本kernel通过率；闭合实体、固定预算与开放边界/大型assembly分组。精确曲面求交/修剪仍交给CAD kernel，Table2的95.2%重建Valid与生成72.20%分别使用。当前作者demo配置latent48×32、decoder8 heads与use_softplus=false，采样sample/400步；论文的默认12 heads与bbox softplus描述按版本单列。比较作者demo与论文配置时，分别核decoder heads、latent维度与bbox参数化。

## BrickNet

[BrickNet: Graph-Backed Generative Brick Assembly](https://arxiv.org/abs/2604.22984)

将LDraw部件标注为stud、hinge、axle、ball、fixed五类connector，边以连接位置、flip、旋转/slide参数确定局部SE(3)。图采spanning tree，每步增加part并连接到已有结构，执行build program恢复全局6DoF pose。旋转量化到1度，slide到1 LDU；1 LDU约0.4 mm。图连接参数减少直接累积绝对pose时的数值压力，碰撞约束另检。

Connectivity与collision按有效placement prefix的平均步数及survival curve报告，区别100步完整成功率。文本条件Pinv为无效placement比例；VQAScore(Qwen2.5-VL7B)、PE、SigLIP2在render上测图文相似。SFT相似性以parse后/重采后样本评估，重采率与原始成功率另列。Perplexity在固定representation内部比较，图与pose参数化的PPL分开。

8B在NS下graph/pose平均connectivity为97.0/44.9步，collision为18.7/20.1步；14B为96.9/49.9与19.1/22.4，连接提升与碰撞端点取舍同时保留。512 caption评测8B Pinv0.233/VQAScore0.608/PE0.284/SigLIP2为0.647；14B为0.231/0.602/0.283/0.625，BrickGPT为0.063/0.050/0.157/0.052，部件词表与任务复杂度各记。14B PPL在PT/PT+SFT/仅SFT为1.300/1.266/1.298；更低PPL与各感知端点分开解释。

适合研究连接先验、语言序列与碰撞之间的差距。论文将mesh inset0.25 LDU(0.1 mm)后做triangle collision；作者2026-10-01 release改为convex decomposition＋Bullet penetration、允许1 LDU overlap，并指向v0.1.0复核原数值。两种几何算子和版本分别记录，当前API不等于paper checker。作者提供生成脚本与数据申请入口；评估512 prompt的重采策略、parse通过率及真实生成成本需同时报告。自由part库生成、有限库存、真实受力与闭环装配各设实验。
