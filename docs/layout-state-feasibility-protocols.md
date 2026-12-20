# 布局状态、图条件与可行性指标

## Contents

- [两种状态接口](#两种状态接口)
- [条件信息分别保留](#条件信息分别保留)
- [可行性需要不同分母](#可行性需要不同分母)
- [训练与资源预算](#训练与资源预算)
- [可执行的比较协议](#可执行的比较协议)

## 两种状态接口

[LaviGen](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html)在三维占据中累积scene，每步读当前场景、一个给定家具和指令，预测更新状态。identity位置编码区分object局部坐标与scene/noise坐标。相邻状态差定位新增区，再配准给定mesh；占据质量、物体拟合与最终mesh分别测。

学生self-rollout在训练中接触自身旧scene；论文holistic教师监督终局，step-wise教师监督中间物体。消融中identity-aware的CF/耗时89.1/144.1，经holistic变79.5/24.5，完整97.3/24.3。采样加速与中间摆放精度分别贡献；实现比较应保存实际启用目标、学生/教师checkpoint和配准阶段。

[Nestwork](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)在给定house/room/furniture图上生成节点属性，以类型相关消息传递连接尺度。slot关系场由latent恢复edge feature，GT几何边用于encoder，测试decoder不读取GT几何边。shape code检索现有家具；图结构是显式控制接口，box、类别、朝向与检索形状决定输出几何。

## 条件信息分别保留

Nestwork单denoiser以50%随机类别mask训练，按FullGraph/RoomGraph/Topology/RandMask评测。各模式保留节点/边类型及连接，Topology仍给数量与结构。可选BERT条件是序列化masked图摘要；自由文本先解析成图，应将解析误差与条件几何生成分测。

| 协议 | 实际条件 | 训练与评测总体 | 输出与资源范围 |
| --- | --- | --- | --- |
| LaviGen | 初始scene、给定家具、顺序和指令 |约500K base资产/15K训练场景；8–10对象布局benchmark | 累积占据与已配准资产；作者layout模型/pipeline/逐物训练实现 |
| Nestwork | typed house图、部分类别、house box及可选图摘要 |6813源房屋过滤为3111图，70/15/15，3seed | 节点几何/类别与检索家具；作者图预处理和边界审计实现 |

对象ID、scene家族、源许可、训练重叠和划分成员随总体保存。Nestwork每布局8view、每输入10样本、3训练seed是不同重复单位；LaviGen43人430回答是人评，主文未列精确测试布局数。

## 可行性需要不同分母

LaviGen CF97.3/IB98.6/PSA78.8，对LayoutVLM81.8/94.9/58.8；位置76.9/旋转77.1，对LayoutGPT80.8/78.0。物理与语义排行随端点变化；跨论文比较先固定碰撞阈值及对象、对象对、布局分母。

Nestwork碰撞是家具对非零3D IoU比例；RoomGraph10.91±0.21%高于两阶段9.84±0.08%，但FID7.26±0.43优于41.90±0.40、图约束91.91±1.01%优于78.60±0.56%。这些碰撞值与LaviGen CF需要共同几何判定与分母后才能转换。

walk为房间收缩和家具扩0.3m后，最大连通自由区/总自由区。去cross-attention碰撞69.28%而walk91.13%，完整为11.21/88.58；家具重叠可留下大片连通空区。walk应和碰撞、家具数、占用面积、图约束并列，局部box坐标另附实际包含测试。

类色FID/KID评布局分布，保留表中KID×100约定；材质真实感另测。Nestwork边界修整及补门窗只影响展示，指标使用未改预测，应保留展示与评测两个几何版本。

## 训练与资源预算

LaviGen复用结构VAE，论文3B生成器从头训练：base20epoch、teacher20K、distill5K，Qwen2.5-VL-7B冻结。24.3秒对LayoutVLM75.5秒的新比较应对齐对象数、硬件和配准边界。

Nestwork单A10040GB、AE400epoch、diffusion2000epoch/200denoise步；两阶段基线HouseDiffusion重训250K再接DiffuScene。SLN-Box64维而另两AE128维，结构与容量一起列。[LaviGen作者仓库](https://github.com/fenghora/LaviGen)对应模型/pipeline配置，[Nestwork作者仓库](https://github.com/shuhanmomo/Nestwork)对应预处理。前者Apache-2.0；后者根MIT和ATISS派生文件NVIDIA条款各管相应文件，数据条件另列。

## 可执行的比较协议

1. 固定scene/来源家族、给定资产、房间program与初始条件，匹配文本、图、mesh接口的信息。
2. 保存物件顺序、graph-mask调度、启用损失、checkpoint沿革和后处理；原始评测几何与展示几何分开。
3. 碰撞用共同对象对/对象/布局分母，并列包含、相邻、占用和连通自由区，逐scene失败与对象数随结果记录。
4. 几何约束、语义评分、类色分布指标分测，不确定性按scene聚合，view与seed保留各自单位。
5. 计完整编码、采样、资产检索/配准和修整成本，教师训练与来源预处理另记。

## Navmesh条件与枢纽分解

[WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)从程序块布局提取navmesh，以点token cross-attention条件生成整个scene。四个高连接度pivot和一个remainder减少自回归步，残余再按连通分量拆解；之后逐物体增强与纹理生成可能改变边界，需重提navmesh并测可走连通性。

50个程序scene各10–30物体，归一到[-1,1]³并ICP后navmeshCD0.022对baseline0.042/同scene数据适配0.038；该设置排除了部分绝对位姿误差。分解GT→最近预测匹配可多对一，CD0.061与F@0.01=.322/F@0.05=.853不等实例precision。1分钟仅分解，图像验收重试和最终10视图/UV补洞属于其他成本。这里采用2025-11 arxiv技术报告设置，会议与所读版本作者分别列示。

## 城市layout–asset分解与关系扩展

[MajutsuCity / Layout-Asset-Material](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)

LLM把需求结构化为Layout/Assets/Materials/Skymap，SD2.1+LongCLIP先生成语义layout，ControlNet以layout条件生成height。提取footprint实例并按height拉伸粗体；等距渲染经图像编辑和VLM校准，或可选点云+参考图条件生成独立3D资产。Qwen-Image微调材质/skybox；地面/道路/水/植被用4平面层，树木Poisson采样、路沿距离变换采样，建筑经相似变换入场景。MajutsuAgent设计edit/add/delete/move/replace共5原子操作，编辑能力与几何/交通约束独立评价。

layout FID22.7/KID0.013/IS3.14，对CityCraft28.4/0.016/3.11。消融短prompt35.7/0.025/3.08、细空间text28.0/0.023/3.07、加LongCLIP22.7/0.013/3.14，IS在前两项不单调。SVC AQS GPT8.56/用户8.35、RDR34.13/26.76；LA AQS6.67/7.67、RDR32.68/25.78，跨尺度不相除。GaussianCity与UrbanWorld的GPT SVC绝对分6.73对6.17，但RDR23.56低于25.31，说明排名依赖协议；本方法两协议分别领先。

语义layout/height与形状条件约束生成范围，VLM校准阈值/循环需与真实几何偏差区分；资产相似变换与平面路面不能直接保证复杂地形/交通拓扑。生成器、材质和API串联的总成本、长编辑序列稳定性与约束成功率仍需按条件测试。AQS/RDR主要反映渲染评价，排名反转保留，图像级重复与区域/资产泄漏控制需明确。公开作者源码的LongCLIP/ControlNet与pipeline包装范围、上游生成器和独立编辑代理接口应分别记录。

[Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)

Global Planner给city大小/功能district布局，Wikipedia城市结构RAG经GPT-4o-mini提炼；Local Designer联合细化各district的grid描述。各grid并行产生带公共平台的等距图，图像编辑去平台/修外观，VLM produce–refine–evaluate反馈后转Hunyuan3D资产，按grid拼装道路地面。扩展时VLM给新grid描述和定性远近scene graph，BFS得到有限可行位置X；在X上最小化有符号加权欧氏距离加负SentenceBERT邻格相似度。正权拉近、负权排远，λ权衡语义，不把有限argmin解释成任意空间全局最优。

城市VQA0.7151对SynCity0.6975；对SynCity人工整体真实感88.00%、GPT84.50%，各裁判分开。grid Alignment0.6927/Aesthetic5.52对0.6572/4.95。共用one-shot的分层规划VQA0.7151对单阶段0.7034，GPT布局胜73.00%/整体75.50%。5城各4步扩展VQA变异系数3.34%，只在此样本/协议下报告，保留城市分组和最坏步骤分析需求。

有限BFS候选集使有符号距离目标可求argmin，候选边界/格距/关系权重和λ会改变选择；语义相似度只提供上下文代理，不能保证功能邻接/污染隔离等约束。VLM反馈是渲染检查，生成资产还需独立几何/碰撞/通行验证。100prompt/5城4步规模、API版本与重复裁判的相关性限定泛化；持续扩展需要逐步累计漂移、局部失败率/资源增长和全链预算。并行grid生成与后续串行扩展、图像编辑/转3D调用应分别计时。

