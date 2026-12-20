# 场景可行性与装配契约

## 按构建阶段解释结果

[SceneSmith](https://proceedings.mlr.press/v306/pfaff26a.html)结合分层放置、资产获取、碰撞投影与物理settling；[ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html)用SFT和几何奖励内化zone/graph布局；[SPADA](https://proceedings.mlr.press/v306/zheng26q.html)通过执行与测试修补参数化装配。原始状态、后处理几何、模拟器行为和任务/契约成功分别量测。

## 带阈值的物理分数

SceneSmith COL为对象碰撞形穿透超过1mm的比例；STB在重力5秒、1ms步长下测位移<1cm/旋转<0.1rad。墙顶物焊接固定，地毯排除，baseline补碰撞形和统一密度物性。房间COL1.2%/STB95.6%随这些补全/后处理条件报告。关节运动、接触精度和操作成功另测，机器人16% vs12%是不同端点。

## 同名指标与单位

SceneSmith OOB是越界对象比例，ZoneMaestro OOB是所报占据体积数值，按各自定义及尺度比较。0.05m占据网格的NAV量测自由空间连通，机器人具体体型和动力学下的可达路径另测。ZoneMaestro在SCALE平均23.35物体时NAV0.97/ACC0.43的可用性折中保留。

## 自测、基准测试与工程覆盖

SPADA agent针对当前规格生成自测，benchmark使用固定参考模板并经人工审查。PR是任务内断言平均，APR要求有效执行且所有benchmark断言通过。全装配APR41.9%、500任务消融39.7%、200任务verifier审计准确率98.5%对应不同人群和单位。审计发现并修正的公差/覆盖错误说明，确定性测试仍需覆盖审查。

SPADA CD使用2000表面点、ICP和非平方Euclidean双向半和；ProCAD所选函数为平方半和，FutureCAD正文为平方和。跨论文排序前对齐距离及配准约定。CADPrompt IoU95.4%与全装配APR分开。

## 密度与完整预算

SceneSmith的NoCritic偏好差异在研究功效下未显著，物体54.0 vs71.1、研究成本4.24 vs13.98美元，不据此推出统计等价。3h26m vs1h40m来自25scene并发/八L40S设置。ZoneMaestro的一次LLM调用使用另一预算边界，部署比较包含训练、检索和渲染。

## 数据控制与发展比较

| 资源 | 已知人群 | 主要控制 | 解释边界 |
| --- | --- | --- | --- |
| SceneSmith |179房间/31多房；205人/3051回答；100机器人scene/300标签 | 房/house分协议，baseline补物理属性 | 新生成资产和估计物性不证明训练数据完全不交叠 |
| Zone-Scene/SCALE |8500/500/1000；22050对筛824 | InternScenes来源不交叠，测试只给文字 | 逆推注释/生成平面图需真实世界独立验证 |
| SPADA |10000单件/1700装配；200任务verifier审计 | LSH去重、执行筛选和固定模板 | 描述改写之外，源码预训练交叠与未测试意图独立控制 |

发展线索是暴露更多可检查状态：zone与物体pose、碰撞形与模拟器状态、程序接口与装配断言。复用各阶段时保留具体版本、eligible数、资产访问许可和评测预算。

## 跨层几何、物理评论与任务端点

[MANSION / Verified Multi-Floor Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)

LangGraph分建筑规划、楼层bubble graph与切分seed节点；先从楼层轮廓扣除楼梯/电梯等垂直核心，再由MLLM按拓扑front逐房间给seed/目标面积。局部constrained growth生成候选，先过滤已实现拓扑关系，再按energy排序切分。实例化材料、门洞与物件时采用anchor组、matrix/paired关系和优先级放置，剔除不满足可达性/质量的对象。UseStairs/UseElevator封装楼层scene切换；task editor先查路径、表面/容器与目标物件再补前置条件，复用已生成楼体。

T2D Gemini本法micro/macro69.98/66.40，低于CHD76.34/72.24；MA本法81.67/80.66，对CHD82.81/79.04，两个IoU取舍保留。ResPlan-1K端到端63.56/61.65，无hierarchical splitting45.65/42.42，CHD zero-shot29.36/22.25。4房型本法保留对象reachability均100%，Classroom对象57.3低于Holodeck64.4，多样性偏好45.1低于51.0。BUMBLE加object type单/双层任务成功均60%，4层所有方法0/10；可达性不等长程策略成功。

垂直核心对齐与拓扑过滤约束的是生成几何/高层图，可达物件剪枝可能牺牲需求覆盖。MA与文字端到端、CHD重训/零样本条件应单列；RPLAN派生与ResPlan的域差异、房间数和近重复影响泛化解释。AI2-THOR跨层skill是scene过渡接口，未覆盖连续楼梯运动或完整现实建筑规范。控制楼体、任务、资产/API与模拟器版本后比较结构、对象覆盖和最终任务；完整墙钟/API与场景编辑成本需另计。

[SAGE / Simulation-in-the-Loop Scene Agent](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)

MCP agent调用房间初始化、Asset Placer/Mover/Remover：MatFuse生成墙地纹理，TRELLIS生成资产，VLM估计尺寸/质量/PBR，按floor/wall/on-top分类后DFS约束放置。视觉critic看top-down加4角视图提出增删移动；每次编辑后物理critic送Isaac Sim试运行，拒绝不稳定/碰撞候选并回传替代方案。之后分别增强对象pose、同类几何/纹理和背景layout，再经M2T2/Curobo抓取、RRT导航及执行过滤生成轨迹，用Diffusion Policy学习；mobile任务拆4个顺序policy并预测终止信号。

主scene平均对象48.2、collision1.9%/stability99.9%，对SceneWeaver24.4/32.8%/67.7%。15 scene消融无critic为35.3/7.8%/80.3%，visual-only50.1/3.7%/84.1%，physics-only36.8/1.9%/99.6%，双critic53.7/0.8%/100%。policy测试抓放50.0%对privileged57.7%，mobile46.0%对52.8%；训练抓放63.4%/mobile54.6%另列。cross-eval中SAGE训练策略在baseline1/2场景39.1%/24.7%，本场景46.0%；模拟与分布条件限定解释。

物性由VLM估计、稳定判据只覆盖指定短时刚体设置；应对长期动作、接触扰动与真实物性误差分别验证。轨迹过滤选择了规划/执行成功样本，数据数量与有效覆盖不同；3个held-out scene和90初态是分层单位，增强共享生成器先验。policy组件替代baseline和官方scene比较需分开，保持demonstration/scene预算。关节、可变形、户外及真实机器人闭环属于其他实验端点；全部critic/资产生成/仿真和动作规划成本都要纳入扩展性比较。


## 几何覆盖、支撑约束与交互成本

[Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html)

VGGT第4/11/17/23 block的2048维token经非对称causal adapter变成16通道几何latent；重建token及teacher相机/深度/点图，KL(qG∥qA)对齐Wan外观posterior。外观/几何沿width拼接并联合扩散，图像mask、text和可选camera控制输入；1-view、首尾2-view、all-view各1/3训练。分支decoder分别出RGB与VGGT几何，最终用生成深度/相机反投影为点云。几何latent参与去噪，支持未见区域补全与序列重建两种任务。

1-view RE10K PSNR20.51对Gen3C20.26；2-view27.05低于LVSM29.58。1-view Co3Dv2 CD1.1047优VGGT2.3561，Completeness1.3811优4.3830，Accuracy0.8284差0.3291。all-view WildRGB-D CD0.1260差VGGT0.1165，TartanAir1.5101优1.5957但Completeness1.0959差0.8985。1-view去KL的RE10K PSNR16.31/Co3D CD1.9620，2-Stage17.38/1.6223，完整20.51/1.1047；RE10K camera AUC0.7443对去KL0.4100，显示分布对齐与联合生成在这些设置下有效。

teacher监督可继承VGGT的漂浮/尺度偏差，adapter重建与生成纠错分别考察。生成未见区域可改善覆盖同时损失已见表面精度，按输入视角数与GT区域分组；Umeyama配准掩去绝对尺度误差。全图重建的几何指标存在数据集取舍；完整序列与camera辅助稀疏生成用不同信息。报告端到端采样步数、解码/反投影/过滤、内存和训练成本；多步扩散的feed-forward流水线不蕴含单步或实时。WVD重实现、数据混合/teacher重叠与场景拆分会影响可比性。

[HOG-Layout / Hierarchical Force Optimization](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)

Qwen3-Embedding-4B把规则块嵌入1024维FAISS库，检索top3规则给LLM规划对象/房型/尺度与功能group。VLM读带坐标网格的俯视图逐组放置，同组优化后供下一组；支撑面定义parent/level，先预测XY/yaw，再由parent和对象尺寸定Z。SBERT top60资产经CLIP和size重排。按同层水平/跨层垂直/旋转约束累积力，Euler更新pose；水平死锁加侧推、垂直死锁缩Z。净力残差小或到迭代上限停止；支持add/delete/move后的重新优化。

HOG的OOR43.09%/OAR75.74%，LayoutVLM38.09%/61.99%；COLob5.28%/COLsc16.00%对29.44%/55.00%，时间70.44s对321.47s。ATR60.01%低于LayoutVLM61.79%，OOB2.45%高于Holodeck0.34%，NAV97.15%低于LayoutGPT99.52%。去HierOpt碰撞36.46%/65.00%，换GradOpt11.64%/28.00%且147.93s，体现优化器取舍。人评合理5.33±0.88/语义5.75±0.87；复杂add23.93±6.15s，简单18.39±1.38s，编辑延迟随操作/对象量变化。

净力平衡与单项约束满足分开，碰撞场景16%保留为实际残余；父子支撑和AABB投影简化了形状接触/稳定性。垂直死锁缩Z可改变对象尺寸意图，应同时评几何保真/约束完成。固定对象列表给LayoutVLM影响检索与布局归因，ATR与导航/越界存在指标取舍。编辑仅10scene、15人主观评价需报告场景/人重复与误差含义；70.44s生成和23.93s复杂add不能换成帧率保证。需拆API、检索、渲染和优化成本，跨资产/房型/新规则测试泛化。


## ScenDi

[ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://arxiv.org/abs/2601.15221)

先用metric单目深度、相机位姿和跨视图过滤构建RGB体素，再以occupancy/feature双分支VQ-VAE输出每占据体素的3D Gaussian。三维latent diffusion从噪声生成场景，可输入3D框、道路语义volume或文本。渲染的粗RGB作为视频扩散条件，补充高频外观和体积范围外的远景；粗3D资产与细化视频是两个输出层。

图像FID/KID、视频FVD、Met3R与DUSt3R估计相机的TransErr/RotErr分开报告。保持3D框/roadmap、BEV语义、语义voxel及参考图输入组；I2V的观测图像支持与从噪声生成的3D场景支持不同。原生Gaussian几何、细化像素和相机估计器成功率各设端点，训练预算固定后再比较SVD/WAN或RGB/depth条件。

KITTI-360的SVD版FID/FVD/Met3R为36.9/400.3/0.2141，WAN版为22.9/262.6/0.1247；TransErr0.23→0.06，RotErr0.13→0.23。相同步数SVD条件消融，depth/RGB的FID在KITTI-360为78.6/36.9、Waymo为77.4/41.3。Waymo VQ-VAE的G=1/G=6均加BCE时PSNR21.56/21.53、LPIPS0.321/0.317，表面图像质量与表示预算分开。

适合显式道路场景状态与可控相机视频的级联流程。固定生成volume、输入layout、预训练backbone和总训练预算，分别检查coarse3D表面、循环访问外观、远景与姿态代理。2D细化的像素改善和远景合成按视频端点评价；核心3D质量来自前级Gaussian。论文的GaussianCity/UrbanArchitect只有定性比较；可把估计器失败和生成失败联合报告。

## Sat3DGen

[Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image](https://arxiv.org/abs/2605.14984)

单张卫星图经冻结DINO-v3与decoder生成tri-plane NeRF，密度/颜色MLP支持街景渲染、Marching Cubes网格与DSM导出，天空另用球面特征。16×16×1024网格四边零填充2格后成为20×20×1024，再上采样16倍为320×320×32×3 tri-plane。相对深度的逐图scale/shift对齐、带epsilon松弛的向上密度正则及全景/透视联合训练约束三维场。

图像报告FID、DINO相似度、SSIM、PSNR和LPIPS；DSM以meter报告MAE/RMSE及2.5m、7.5m阈值内比例。逐图尺度平移对齐属于相对深度训练，DSM米制误差属于独立评估端点。图像按城市分组，DSM按有效tile/像素分组，并检查影像与2021 LiDAR的时间偏移、遮挡和数据来源差异。

Table1完整模型FID19.2、DINO0.525、SSIM0.37、PSNR12.83、LPIPS Alex/Squeeze为0.38/0.30；同条件Sat2Density++为40.8/0.465/0.34/12.51/0.44/0.34。Table3完整模型DSM MAE/RMSE为3.47/5.20m，2.5m与7.5m内比例62.69%/88.68%，Sat2Density++为4.72/6.76m、49.69%/83.65%。同DINO-v3 canonical的FID/RMSE35.6/6.21m，启几何约束但去透视训练的base为21.6/5.23m，再加透视训练为19.2/5.20m。

适合把卫星到可渲染三维场的几何约束与视图监督分开比较。以去透视训练的base作消融基线：去深度FID/RMSE为23.7/5.75m，去padding为24.8/5.64m，去向上密度正则为25.9/5.21m；其7.5m内比例88.94%也保留，呈现图像分布与局部高度误差的取舍。正则是光学密度先验，物理支撑、网格闭合与时间一致性分别设测试；稀疏静态全景约束其适用范围。作者源码采用MIT许可，VIGOR影像与LiDAR遵循各自数据条件；运行比较记录backbone、checkpoint和依赖版本。
