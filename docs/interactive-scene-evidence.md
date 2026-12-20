# 交互资产与可浏览场景的证据

## 按下游目标分配证据

[PhysForge](https://proceedings.mlr.press/v306/yang26cf.html)把语义物理规划与连续关节预测结合；[CRAG](https://proceedings.mlr.press/v306/jiang26ab.html)联合碎片对齐与整体补全；[SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html)通过全景融合扩展有色点云场景。物性参数、部件放置、渲染覆盖和交互成功分别验收。

## 数据单位与输入条件

| 方法 | 数据/评测单位 | 输入条件 | 指标与控制 |
| --- | --- | --- | --- |
| PhysForge | 150K属性注释对象；精确关节另用Mobility；四测试集200/1000/1000/340对象或case | 图像、初始voxel、可选mask；部分基线给GT部件数 | 几何、属性和关节误差，保留五类/全类人群与cm/m单位 |
| CRAG | PartNeXt训练15563/组装评3903形状；生成评4626 | 碎片加可选参考图；补全基线给GT预对齐 | 位姿/部件精度、生成形状和解码失败率，任务人群分别记录 |
| SphericalDreamer | prompt场景、每world N全景、每场景60相机位姿 | 生成图像与深度先验，世界尺度对齐 | 三轨迹BRISQUE与投影像素覆盖，唯一scene数区别于view数 |

复用数据时需补全资产级交叠、访问许可和具体划分记录；所读设置对这些字段披露不齐。

## 语义物性与物理性能

PhysDB的150K对象为人工筛核的模型注释，连续数值关节来自另一监督源。PhysForge的PhysXNet尺度MAE11.04cm与PhysDB0.37m对应不同人群和单位。功能文本CLIP与合理属性量测语义一致；下游比较需加实测关节运动、接触/碰撞和固定模拟器/控制器预算下的任务成功。

## 耦合作用与额外信息

CRAG固定有图条件，组装支路PA/CD62.29/2.69变为联合模型65.89/2.40，有助量测生成支路的增益。与纯图像TripoSG相比，CRAG还获得碎片信息。4626生成形状与3903组装形状分开，解码失败率和几何均值各需明确分母。有效mesh及低CD仍需配合语义部件对应和物理接触评测。

## 覆盖与构建预算

SphericalDreamer的Coverage0.999统计采样位姿下非背景投影像素；正确几何、可行走地面与无碰撞路径另测。调和融合在固定边界位移下最小化图位移差，依赖可靠边界深度和受约束图，平滑不保证变形单射。

Table10的N3总39m19s使用单A100，包含2m36s视频渲染；调和融合14m41s，占所报总时长37.3%。比较图像模型加速或全景数量时保留这些预算边界。独立组件消融的LDP+HB覆盖0.9993，插值为0.9835，外观、覆盖与求解成本并列。

## 发展线索

分层全景提升可见场景覆盖，图对齐连接局部构造；碎片/整体双flow把观测几何接入生成先验；物理蓝图把属性及数值关节作为显式输出。共同方向是暴露可独立检查的中间状态：边界深度、碎片位姿、关节轴及下游交互分别建立协议。

## 局部到世界对齐与去遮挡条件

[Pano3DComposer / Alignment-VGGT](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)

全景mask经透视投影消除ERP局部畸变，默认TRELLIS生成canonical物体、强遮挡可选Amodal3R。Alignment-VGGT输入目标crop与生成物多视渲染、已知K/local camera，回归rotation/translation和各向异性scale，通过相对pose链合成object-to-world。离线优化生成形状到GT mesh的双向CD，或GT RGBD部分点的单向CD+mask，作为伪几何参数监督；训练含sign-aligned quaternion L1/平移/尺度与mask/CD。背景LaMa/DiT360修补后Flash3D式GS重建+Depth-Anywhere，再融合独立物体。C2F固定scale，逐步重渲染/预测刚体增量。

3D-FRONT主配CD-S0.0787/CD-O0.0765/FS-S0.6923/IoU-B0.5679、20s；C2F0.0784/0.0762/0.6930/0.5699、24s。GT伪几何oracle CD-S0.0119/IoU0.8141，不能作为普通推断。背景修补0.02s/GS0.16s、物体生成约4s/对齐0.36s每object、refine0.18s每step。表3自身消融CD-S仅CD0.8688→加PGD0.1266→加mask0.1120；去camera0.1850，不混成主表0.0787同一次run。

伪几何训练依赖GT mesh/depth与离线拟合，需把监督/生成资产及预训练重叠隔离；单向partial-CD对未见背面约束弱。C2F使用估计depth监控，改善该残差与真实pose/尺寸正确性分别测。20s随物体数量、生成器与背景支路变化；真实全景/文本任务主要图示，缺完整碰撞、动力学或机器人任务协议。发布版多全景、默认Amodal3R/OmniVGGT/DepthAnything3、upright等接口与论文单全景默认TRELLIS/Alignment-VGGT/Depth-Anywhere应按版本分别对比。

[SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)

Grounded-SAM取mask，MoGe回投影scene/对象点；以10K去遮挡三元组微调Flux Kontext，生成完整物体图后接Step1X-3D生成器。pose flow matching从高斯噪声去噪R/T/S：rotation用6D，分别编码rotation/translation/size并拼geometry成每object4 token。局部self-attention约束单物体、global self-attention连接多物体；rotation cross-attend canonical crop/normalized点，translation/size attend scene图/点。冻结3D VAE、DINOv2、点encoder，训练pose MLP与DiT。

去遮挡PSNR15.03/SSIM0.7566对Flux Kontext13.91/0.7309；物体CD0.0409/FS0.7454对Amodal3R0.0443/0.7124。MIDI scene CD0.051/FS0.5642/IoU0.671对MIDI0.080/0.5019/0.518。加开放数据使开放CD0.1538→0.0285，但室内CD0.0381→0.0470/FS0.6840→0.6312。GT-mesh pose消融完整CD0.0242/IoU0.7555；去LSA CD0.0293差但IoU0.7733更高，去LCA0.0274/0.7882同有取舍；Complete points CD0.0064/IoU0.8550为额外信息。

去遮挡与单图3D补全学习合理先验，隐藏真几何需独立观测；混合开放数据的室内代价与开放收益一起报告。pose归一、估计depth和mask误差向布局传播；2–5物体训练之外的泛化仍需定量密集场景测试。GT mesh/完整点上界与最终pipeline拆分，局部attention的IoU例外保留。作者发布版声明Flux Kontext+Step1X-3D上游配置，所附pose YAML为16层/50step/sep_both；正文架构图24层与实验生成器配置按版本分别记录，端到端时间/显存/模型调用成本仍需补全。


## FlashWorld

[FlashWorld: High-quality 3D Scene Generation within Seconds](https://arxiv.org/abs/2510.13678)

以WAN2.2-5B-IT2V初始化双模式DiT：MV模式预测多视latent，3D模式从1024通道辅助特征解码depth/quaternion/scale/opacity/SH，再以camera ray生成pixel-aligned Gaussians。3D去噪循环中渲染并重新编码当前Gaussian状态。DMD2以冻结MV real-score教师和动态fake-score网络蒸馏四步3D学生，另用权重0.1的cross-mode consistency连接共享DiT的MV学生，抑制漂浮/重复的局部失稳。

文本任务用Q-Align IQA/IAA、CLIP IQA+、CLIP Aesthetic与CLIP Score。WorldScore六项分别测3D/photometric consistency、object control、content alignment、style consistency和subjective quality；作者将anchor-only改成区间内随机帧重评，移除camera-control项，六项算术均值与原官方协议分开。IQA与VLM分数是感知/代理端点，几何真值、遮挡面、物理可行性另设测试。

v1 Table1的T3Bench/DL3DV/WorldScore三个200提示组，Q-Align IQA为4.12/3.96/3.76，CLIP Score27.68/27.63/29.13；T3Bench Director3D CLIP Score27.84与本方法CLIP Aesthetic4.49对4.70保留取舍。Table2 WorldScore六项为85.87/86.72/49.61/53.96/81.52/54.63，平均68.72；LucidDreamer为90.37/90.20/43.48/59.41/66.41/48.02，平均66.32。本方法9秒用1张H20，Table2基线用1张H100；Table1文本时间组按单H20报告。

适合检验高质量MV教师如何经render/re-encode约束传给少步Gaussian学生。Table3去CMC与完整模型的DL3DV Q-Align IQA为4.02/3.96、CLIP Score27.90/27.63，保留感知分数与定性漂浮/重复观察的取舍；以同输入、轨迹、分辨率和随机种子测漂浮比例、遮挡面及局部几何。图生对照使用作者项目视频并以ViPE估相机，只作该协议下的定性比较。共享Gaussian状态保证同一表示的渲染联系，深度/支撑/镜面/关节正确性仍需独立测量。公开源码采用Apache-2.0，训练源码经作者表单访问，源码、依赖、数据和权重的许可条件分别适用。

## PixWorld

[PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space](https://arxiv.org/abs/2607.05373)

将给定位姿的视图分为clean/noisy两组，以pixel-space flow matching监督Gaussian渲染图。两流各自拥有QKV/MLP/adaLN投影，在合并token上计算joint attention，共享文本cross-attention与时间embedding。预测深度后反投影pixel-aligned Gaussian中心，并预测其余属性。至少1个clean view作条件；全部clean时退化为重建。冻结π³的多视特征余弦匹配为geometry perception loss，参考分支stop-gradient，渲染分支反传。

NVS用PSNR/SSIM/LPIPS，VBench组测I2V subject/background与image/aesthetic quality，相机误差用π³恢复pose后算AUC@30/15/5度；训练critic与pose评估器共享π³，应另加独立估计器和几何真值端点。WorldScore的7项官方均值与FlashWorld作者v1随机帧6指标均值使用各自协议。输入GT poses与可选文本固定比较，LVSM为无文本条件组；插值、外推、首帧和双向各自报告。

Table2单图生成RealEstate10K的PSNR/SSIM/LPIPS为18.88/0.702/0.325、AUC@5为0.614，DL3DV为16.50/0.527/0.449、0.485。Table1的4-view重建PSNR为26.21/23.18，区别生成设置。受控geometry消融完整/移除项PSNR19.12/17.99、LPIPS0.310/0.332、AUC@5为0.642/0.562，I2V subject0.972/0.973保留取舍。WorldScore七项均值71.04，FlashWorld官方同协议70.85；各项优势分别呈现。

适合分开比较渲染域目标、深度伪标签和3D特征监督。v1 Table9未蒸馏模型在1张A100-SXM4-80G用8关键帧、100 NFE、15秒；FlashWorld为24帧、4 NFE、10秒，分辨率与视图预算各记。当前作者release为5B Wan转换模型，公开launcher的geometry loss默认关闭，论文为1.044B从零训练；初始化、loss开关、训练数据和分辨率需按实际配置对齐。像素误差与共享3D表示仍需配合遮挡面、碰撞、反射/关节和外推几何测试；源码、数据和权重的许可分别适用。

## Lyra

[Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation](https://arxiv.org/abs/2509.19296)

冻结GEN3C视频生成器与RGB decoder，只训练3DGS decoder，把生成多视图的RGB作为渲染监督；latent与Plücker ray embedding分别patchify后相加。两个重建block各含1层Transformer＋7层Mamba2，隐宽512，预测位置、尺度、四元数、opacity与RGB共14通道。ViPE伪深度提供尺度不变几何约束，opacity正则与剪枝保留最高20%的Gaussian。原始正文：[作者v1 HTML](https://arxiv.org/html/2509.19296v1)。

静态与动态视图用PSNR/SSIM/LPIPS；合成teacher一致性与实拍目标保真分组。真实数据Table1多项基线引用原论文报告，BTimer比较同GEN3C生成序列但只采12帧，视图预算单列。6×121×704×1280输入下decoder forward与render-only各自计时，区别含GEN3C的完整生成链。Gaussian数量按原逐像素654213120→8×8空间压缩10222080→20%剪枝2044416逐级记。

RealEstate10K的PSNR/SSIM/LPIPS为21.79/0.752/0.219，DL3DV为20.09/0.583/0.313，Tanks and Temples为19.24/0.570/0.336。Lyra OOD完整24.77/0.837/0.224，去joint-view融合17.73/0.632/0.446，去depth为24.31/0.811/0.247。完整decoder3213 ms、Transformer-only20922 ms；剪枝render18 ms、未剪枝30 ms。动态100视频为23.07/0.779/0.231，BTimer为20.29/0.687/0.315。

适合比较视频先验如何进入可显式渲染三维状态、跨视图融合和几何伪标签。self-distill＋real消融24.74/0.823/0.236，比较范围为该合成teacher分布。BTimer的12帧和本文726帧分别记；18 ms为渲染阶段。机器人示例经3DGUT转USDZ并进入Isaac Sim 5，碰撞/接触与任务成功率需独立测量。正式ICLR 2026成员身份与所读2025-09-23作者v1 HTML分开；正式PDF版本等同性未核，正式年月日留空。作者仓库当前同时含Lyra-1/2，代码固定版本、许可、模型条件继续分项核验。

## LucidLyra

[LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation](https://arxiv.org/abs/2610.40495)

冻结视频模型生成多视latent，以RGB、RADSeg语义与SAM/SAM2实例共同蒸馏Gaussian decoder。输入图C-RADIOv3特征注入共享trunk；重建与理解分支各用7层Mamba2＋1层Transformer。每Gaussian含128维语义、12维对象、4维部件特征；共享首帧mask沿轨迹传播，跨帧track pooling形成语义质心。直接Gaussian语义损失与渲染特征损失配合，HDBSCAN在预测语义类内聚类。

静态6轨迹每条取帧0/20/40/60/80/100/120，动态6轨迹取0/40/80/120。PSNR/LPIPS测RGB；mIoU/mAcc限各参考场景出现的ADE20K类别，实例预测和GT裁到标注thing区域。tube IoU按各观察交并求和；阈值0.25到0.75、间隔0.05，Hungarian最大化达阈值的一对一匹配数，跨场景汇总TP/FP/FN。TrackPR为precision×recall，mTrackPR取11阈值均值，零分母记0；该指标区别排序AP和IDF1。

静态SDG base的PSNR/LPIPS为25.02/0.186、mIoU64.1、mAcc79.2、mTrackPR21.5、TrackPR25为29.3；LucidLyra+维持RGB，语义67.9/81.7、实例22.0/31.1。ADE20K条件生成base为24.72/0.199、49.8/65.6、18.5/29.7，+为53.7/71.6、18.5/28.5，保留TrackPR25下降。动态base21.88/0.252、53.2/69.3、11.7/19.7，+语义62.6/79.3、实例12.3/20.4；Lyra RGB22.16/0.248。去C-RADIO的mIoU56.9、mTrack14.9。单张A100 80GB从video latents到最终RGB/语义/实例为2.1分钟，+为2.3分钟。

适合将生成几何、语义和对象分组统一评估。LucidLyra+用输入图RADSeg+语义锚定，只改变语义readout及派生聚类，几何/外观保持。128维投影的ImageNet top-1为76.61，原1152维83.50；256维训练在所测80GB预算OOM。共同首帧mask决定实例监督覆盖，晚显露对象另作覆盖测试。动态按query time独立解码GS，再以cosine阈值0.2 prototype匹配身份；固定拓扑和遮挡后identity需独立评估。2.1分钟含后处理且排除上游视频生成，基线由已有Lyra GS起步，起点各列。仿真碰撞代理、OmniPaint编辑补全、Pixal3D/ PARTICULATE资产链为外部模块，另核物理/拓扑契约。资源比较分别固定decoder、教师预处理与下游仿真、编辑和资产转换模块的版本。
