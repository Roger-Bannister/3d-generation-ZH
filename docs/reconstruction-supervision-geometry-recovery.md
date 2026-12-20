# 重建监督与结构化几何恢复

## Contents

- [观测重建的研究用途](#观测重建的研究用途)
- [输入与监督](#输入与监督)
- [指标保留不同自由度](#指标保留不同自由度)
- [受控比较与资源入口](#受控比较与资源入口)

## 观测重建的研究用途

[NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html)以预测相机渲染目标view，从图像学习相机和Gaussian几何。它是生成表示/监督的邻近重建路线，可研究图像一致性怎样训练可迁移表示、相机不确定性怎样影响几何；推断恢复已有scene，与文本采样全新scene分布的任务不同。

[BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html)以feature-aware Gaussian和解析原语拟合恢复观测CAD。patch/edge监督形成带标签点云，再装配面、曲线与拓扑，适合研究观测几何怎样转成可编辑表示，并保留输入标注成本和原语族限制。

## 输入与监督

NAS3R context token只读context，使Gaussian分支与target信息分开；target可读全部来估目标相机。训练用目标图估目标pose，与把目标特征传入context Gaussian是不同路径；推断只需context。预测target pose的NVS同时测试相机与表示，GT相机渲染隔离另一部分误差。

随机初始化路线复用VGGT/MASt3R架构，预训练路线则加载其权重；再与已知内参-I、监督深度finetune分开。RGB/LPIPS是训练信号，无3D初始化/标签与完全没有学习式感知特征是不同条件。

BrepGaussian主ABC-NEF协议每对象50view、约3分钟人工SAM面片修正。自动mask消融F1 0.8621，人工0.8941，原SAM0.8259；Table6与主patch表0.9040分别保留。GT点云baseline与重建densified点baseline也提供不同输入质量。

| 方法 | 输入与实际任务 | 监督/条件 | 总体与资源记录 |
| --- | --- | --- | --- |
| NAS3R | context图→Gaussian/相机/深度、观测scene NVS | RGB/LPIPS；随机/预训练3D初始化、已知内参分开 | RE10K/DL3DV训练及跨域测试，context/target数、videoID与相机假设 |
| BrepGaussian | 多视CAD图→标签点→拟合B-Rep | 主50view/人工mask，自动mask变体另列 | ABC-NEF ID、每view mask、20000GT点及观测/标注预算 |

源许可、scene/对象家族、训练重叠、相机与mask版本随总体保存。NVS、ScanNet++pose、BlendedMVS深度/finetune为不同任务。ABO/手机B-Rep示例为定性，不增补合成主表样本数。

## 指标保留不同自由度

NAS3R随机两图RE10K PSNR23.130，对SelfSplat19.152；VGGT初始化25.888，两到10context的view消融为27.093。初始化与增加观测解释不同变化。数据来源消融中ScanNet++poseAUC10为RE10K19.2、DL3DV19.1、合并24.5，应按指标保留结果。

BrepGaussian patch用单向均值最近距0.08阈值，多个预测碎片可匹配一个GT。过分割/合并影响P/R方式不同，一对一分配与逐对象valid-B-Rep率可补充其他属性。surface/curve CD按表×10^-2、HD×10^-1分别报。

同标签Point2CAD的curveCD5.42对本文5.01，surfaceCD3.38对本文4.90；去edge项surface4.63更好而curve5.83更差。曲线、表面距离与连贯拓扑是互补端点；可编辑资产应另测闭合、裁切有效、自交和原语覆盖。

## 受控比较与资源入口

1. 固定任务是恢复已观测对象、从图像学习表示或生成新资产；保留有用邻近比较及真实输入输出。
2. 随机初始化、预训练权重、内参metadata、人工标注分开，匹配view数、相机假设、mask帮助与原语族。
3. 相机、渲染、深度/表面距离、结构模型有效性独立测，保留匹配方向、阈值、坐标单位及一对一/多对一关系。
4. 记录逐对象拟合与人工准备时间；真实定性和合成量化分开，不确定性按scene/对象聚合。

[NAS3R作者仓库](https://github.com/ranrhuang/NAS3R)提供MIT encoder/decoder/wrapper，[BrepGaussian作者仓库](https://github.com/yjx2851/BrepGaussian)提供Gaussian训练与原语拟合入口。backbone、rasterizer和源资产分别配置及遵守访问条件，连接图像监督、结构恢复与可编辑生成研究。

## 观察实例的先验适配与新资产生成

[ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html)首稿2026-01-15，通过三真实帧和增强图恢复观察身份的可驱动Gaussian头像；[TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html)首稿2026-02-23，用观察图提取的交互描述联合重建同一人—物实例。两者都利用二维生成模型，输出验收按原实例重建、身份或接触设定，适合与生成器的观测保真和测试时适配模块比较。

TeHOR先人体root对齐，mesh接触F1需SMPL-X拓扑与5cm阈值；†Gaussian中心无同一接触F1端点。Open3DHOI object CD16.701/接触0.412伴碰撞0.047，优化前碰撞0.040、PHOSA0.044，接触收益需与穿透同时报告。固定源码后处理筛点阈值0.2并将整个人/物mesh分别平移，论文5cm局部顶点调整有独立版本语义，比较前统一坐标与后处理。

ELITE每身份3真实帧另加生成监督，末600帧供self re-enactment；按身份而非连续帧定义独立单位。最终头像CSIM0.7396与增强图0.9725属不同评测；20分钟对400分钟是20倍，0.3秒对18秒是每图60倍。将FLAME追踪、先验训练、增强图预算及两阶段适配列入全链。

## 形状、功能、相机与配准的分层端点

[Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)

将多视RGBD的DINOv2特征按深度/相机融合到同一稀疏voxel，重合坐标均值加3D位置编码，条件化TRELLIS结构flow生成未观测表面，再经既有SLAT/mesh decoder输出完整对象。另一从头训练的CLIP文字条件sparse flow预测affordance logits，冻结结构模型/文本encoder，以BCE+Dice监督ε−velocity恢复目标。按热图可见性从40个半球相机中选下一观测；完整形状生成与后续功能grounding有各自端点。

Toys重建IoU32.67/CD.2427/F.0997，对TRELLIS19.49/.3694/.0496和RGBD MCC21.11/.3299/.0648；RGB与RGBD条件分组。GT形状aIoU19.1优Espresso13.6，但AUC72.0低79.0、MAE.217高.111，保留取舍。Partial9.26/.1044对MCC+Espresso4.74/.1354。主动第二view aIoU9.2对随机6.2、第四12.4对11.0、第八13.3对13.2，预算增加后优势缩小。A6000重建4.74s+affordance2.46s=7.20s、峰值16.35GB，对MCC pipeline35.37s/4.36GB；更快同时用更多显存。

适用于已知相机和RGBD的对象中心补全及功能区域预测；多对象演示依赖SAM3D拆分，并未联合验证多视主动捕获。固定voxel域约束条件token上界，逐view DINO编码和投影仍随观测增加。论文用mesh渲染热图选view，release默认voxel raycast、mesh为opt-in；有限采样射线与mesh表面差异需固定后比较。release README另报重建36.27和partial11.56，与论文32.67/9.26分列。遮挡几何误差会传播到功能热图，错误初始热图也会把后续观察导偏；机器人抓取成功需独立评测。

[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)

在TRELLIS级联flow中联合采样occupancy和UV cube，UV为每个3D voxel锚定输入像素的2D坐标；由对应解camera matrix再分解K/R/t。第二阶段把估计pose投影位置的DINO特征经SLAT encoder压缩，并补浅层卷积细节，和当前噪声latent拼接条件化形状/外观flow，输出完整canonical mesh/Gaussian。单对象完整形状的概率生成与相机对应联合建模构成条件生成端点；场景则先分割逐对象生成，用MoGe pointmap和Umeyama相似变换合成。

Toys输入PSNR30.05对OpenLRM26.41，GSO28.68对25.79；GSO可见CDmean1.823对OpenLRM3.741，但MoGe1.743和VGGT1.396更低。Toys CDmean2.534对MoGe1.284，median.236低于MoGe.581，尾部误差与典型样本取舍保留。完整3D CLIP ViT-B/16为.9501对TRELLIS.9465，ViT-L/14为.9291对.9210，均为4view语义端点。PAC以GT粗几何/pose得PSNR34.86，采样为30.05；同采样baseline27.47，不能把GT结果当完整pipeline分数。

适用于具对象mask的单图完整形状生成与相机联合估计，mask边界、偏中心synthetic训练及外观烘焙光照影响真实输入。场景组合仍依赖MoGe全局pointmap和逐对象相似配准；主文occlusion-aware训练与固定release README仅支持non-occluded assets的接口限制分别保留。release默认pose_solver=dlt，可选epnp；selected文件仅核dispatch，数值solver/RQ helper未包含。4view CLIP和可见点对齐给出语义/可见面证据，隐藏面真值与材质解耦需独立协议。


## 身份恢复、视角形变与生成指导

[OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html)

FLUX.1.DEV的条件LoRA以flow matching学习脸图到对应UV纹理；专用纹理landmark detector与规范位置的平方L2能量在推理中提供迭代梯度修正。CANVAS先用AvatarTex的3D几何/NICP配准、投影/补全和StyleGAN优化制备配对，再经FLUX.Kontext增强与艺术家修订。编辑通过single/double stream特征替换及分组中间层监督分离身份、风格和局部区域，主任务为对应脸纹理重建。

CANVAS PSNR27.22/SSIM.77/LPIPS.26/FID43.55，对FreeUV24.46/.75/.31/50.89。去gradient为25.16/.73/.30/50.19、landmark L2为2.98，对full1.35；ControlNet25.93/.75/.29/48.64、L2为2.64。FFHQ full29.75/.82/.18/28.12低于优化AvatarTex30.03/.85/.16/22.15；LPFF full28.92/.80/.23/36.78。风格/眉嘴编辑以定性为主，有限图示未给整套局部保持成功率。

适合由观察身份恢复canonical脸UV，以及该身份的风格/区域编辑。规范UV、专用landmark和训练数据几何构造是结构先验；渲染提升不直接证明新物体几何、PBR分解或任意拓扑迁移。主评测为同身份重建，编辑分布和局部保真另行验证；固定训练/测试身份家族和共同渲染几何，再比较风格泛化与遮挡恢复。保留7s报告条件，采样步数/硬件未知时不据one-stage断言1NFE。

[FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html)

Wan2.1双流LoRA先学习RGB/normal各自分布，再每4个共享DiT块替换1个cross-modal模块；第二阶段训练以30%概率关闭跨模态attention。输入观察图、估计normal和DWPose，A-pose可先用独立repose模型。canonical mesh以normal/轮廓可微渲染优化并split/collapse/flip；独立view-index MLP预测offset，坐标输入detach。Laplacian与边长差ARAP限制形变，在各view形变表面上学习同一UV；最终用front-view形变mesh。

2K2K CD.817/P2S.778cm、NC.858、PSNR24.49/SSIM.917/LPIPS.086，对PSHuman1.133/1.062、.828、23.03/.906/.105。Sizer CD1.243/P2S1.161、NC.768、PSNR20.38，对PSHuman1.570/1.462、.753、19.61。去CMA PSNR23.14/SSIM.9064/LPIPS.1015，去4DR23.87/.9142/.0970，full24.49/.9173/.0858。视频/几何/UV阶段5min/2min/10s分别计，不概括为一次前馈。

适合单图人体身份的高保真逆恢复与遮挡面补全；视频先验提供生成指导，3D阶段以当前case的渲染/normal拟合为目标。view形变吸收指导差异，真实人体动作与canonical唯一性需独立约束。front-view mesh导出、A-pose外部转换和标准rig预算分别报告；主表任意姿态误差与动画/换装定性属于不同总体。保留约7min10s流程及训练/测试重叠条件，真实动作重建和新身份分布覆盖未由该主表直接评测。


## 表示监督、状态查询与完整输出

[TopoMesh / Topo-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)

Topo-Remesh用最近点相邻三角平面距离的最大值膨胀，结合GPU voxelization/flood-fill/ODC提面转成DMC。局部voxel-point cross-attention以共享query聚合格内点，稀疏VAE将occupancy拓扑与几何幅值/位移参数分开；mesh-level位置、连接与法线监督在统一目标上建立对应。训练使用GT occupancy teacher forcing与GT带状pruning；推断依赖预测拓扑。图像生成采用两阶段latent flow，以VecSet结构生成器替换TRELLIS第一阶段。

TopoBench F1-Sharp0.932对SparseFlex0.873，但CD1.882差于1.840、F1 0.917低于0.920；Dora F1-Sharp0.915对0.844。Table2 latent56006×8对SparseFlex244691×8，分辨率条件保留。Toys4K生成FID42.48/KID4.63，对Direct3D-S2的45.33/5.47。单形状render-loss/mesh-loss CD1.731/0.150，不能当总体AE增益；重网格均18.5秒与单例14.6秒分开。

适合把mesh-level监督用于锐边保留和原生3D latent生成。统一DMC是对重网格目标的对应，并需单独测原始资产转换误差；有限体素难以保留亚体素薄结构。GT拓扑和pruning训练、训练4三角/推断2三角的quad拆分与预测拓扑推断有条件差异。锐边提升、全表面误差、孔洞/连接性及生成质量分别报告；高分辨稀疏体素数量和两生成阶段影响完整成本。

[RnG / KV-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html)

VGGT初始化的24层frame/global attention处理DINO源图token与Plucker目标ray token；camera head估源相机，两个DPT head输出目标RGB/point map。源query只访问源key，目标query访问源和目标key；缓存每层源KV后，后续只计算目标分支。该方向性让重建状态不随目标变化，支持观察对象的隐藏面补全。主文Eq3按乘法写mask，作者固定源码bool SDPA mask才提供实际屏蔽，二者字面运算需分开。

GSO PSNR26.276/CD0.0067，对VGGT+LVSM19.394/0.0260；GT已知相机LVSM PSNR27.522更高，条件分列。缓存使单目标213→85ms、8.12→7.10GB，FLOPs12.26→2.29T。15K full-attention PSNR24.861略高masked24.856，mask的主要收益是方向性与复用。VGGT初始化15K为24.856，对scratch20.784；该差异与主模型113.5K/40K的规模效应各自分析。

适合静态物体无位姿视图的补全、新视图RGBD与可重复状态查询。主要定量针对同一观察身份的GT对齐重建，隐藏面推断与完整新资产分布生成有不同端点。光轴朝中心和尺度归一化约束真实场景外推；稀疏点图累积仍可能噪声或分层。固定实现把目标token1029写死，新的分辨率需更新mask与位置协议；85ms只衡量单目标查询，不当全mesh融合时间。

