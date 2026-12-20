# 几何支撑、分辨率与缓存预算

## Contents

- [三处计算预算](#三处计算预算)
- [条件与评测总体](#条件与评测总体)
- [消融具体隔离什么](#消融具体隔离什么)
- [可执行的比较](#可执行的比较)
- [方法脉络](#方法脉络)

## 三处计算预算

[LATTICE](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html)将细生成预算放在粗几何体素中心的latent上。训练时query jitter让VAE适应位置扰动，推断可使用体素中心query。外部粗生成器先给空间支撑，再由细flow工作；完整比较应一起测粗阶段时间与遗漏。增加细query可改善局部细节，粗支撑遗漏仍需单列检测。

[LoG3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html)把预算放在近表面UDF块：局部卷积编码细节，稀疏Transformer连接块，重叠输出取平均。图生3D先用Structure Flow预测支撑，再由Structured Latent Flow和解码器生成mesh。主要数值表评VAE重建，Fig5展示生成；表示的重建上限与生成器到达上限的能力分别测量。

[Fast3Dcache](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html)在TRELLIS/DSO稀疏结构采样中减少低运动、低变化token的更新。anchor测占据变化、预测缓存配额并定期刷新。它作用于初始结构阶段，后续细latent、纹理和提面各有预算；支撑预测和支撑缓存改变同一条链中不同的环节。

| 方法 | 实际输入输出 | 主要评测总体 | 预算与端点 |
| --- | --- | --- | --- |
| LATTICE | 图像与外部粗几何→细几何latent/SDF mesh | LATTICE-Bench(R)重建；生成相似与偏好另列 | token数与64通道，图像分辨率与粗阶段成本 |
| LoG3D | UDF→重建mesh；图像→稀疏支撑与生成latent mesh | Toys4K细节子集、私有iHome重建；生成定性 | 场分辨率、有效块、latent通道与MC时间 |
| Fast3Dcache | 图像条件稀疏结构采样、复用token |71对象×12视图，852单独输入条件 | 结构阶段iter/s、TFLOPs、CD与F@0.05 |

## 条件与评测总体

LATTICE重建归一化[-1,1]、点到面距离、F1阈值0.001，显示CD×10^4和F1×10^2。LoG3D显示CD×10^5、F1@0.001/0.01×100，并测渲染法线NMSE及锐利区域SNE。每个数值保留距离实现、坐标尺度、阈值和显示倍率；把显示CD直接排成统一榜单会丢失这些条件。

Fast3Dcache采用单位立方体归一化、ICP和F阈值0.05。852条件来自71对象各12相关视图，应同时列图像条件数与对象数，按对象分组给区间/重采样。LATTICE-Bench(R)和LoG3D细节/私有子集的精确成员、测试数量主文未列。构建可复用基准时保存对象ID、来源、预处理/标注、训练测试重叠控制、官方访问与许可；未知数量保持未知。

LATTICE的DINOv2-G1022²条件与常见518²对照图像预算不同。约2B生成模型64GPU不足24小时描述该训练阶段。LoG3D约500K过滤mesh、8H20/5天/batch1，baseline场分辨率也有差异。这些资源描述各自保留，并另列VAE、前置模型与提面成本。

## 消融具体隔离什么

LATTICE固定4096token，query-jitter分辨率128→256时CD5.32→5.36，F1均95.3；该受控行显示小幅非单调。8192×64latent重建CD/F1为2.909/98.53，20480token为1.893/99.59，后者同时增加token预算。生成ULIP-I0.130、Uni-I0.315均与Hunyuan持平，结论按指标描述。偏好图轴为胜率差、图注为胜率，数值定义和人数明确前采用定性比较。

LoG3D padding0/1/2/3的NMSE/SNE为0.58/1.90、0.40/1.24、0.34/1.13、0.33/1.13；2→3收益接近饱和，应连同新增显存比较。通用平方L2公式与实验明确替换的Huber处于不同设置层面，复核表中训练时采用后者。正1/N UDF等值面会形成偏移/厚度端点，开放表面和拓扑与渲染法线一起单独测。

Fast3Dcache仅速度、仅相邻差、二者组合的F为44.963、53.5394、54.0900；周期校正和斜率校准也是稳定性协议。DSO间隔8比5的TFLOPs115.4对126.0更低，吞吐却为0.4071对0.4114 iter/s。计算量和真实时间揭示不同瓶颈。TeaCache叠加达到结构阶段3.41倍，CD0.0701/F53.9420对baseline0.0686/54.8244，效率与几何变化并列。

## 可执行的比较

1. 固定对象ID、输入视图、坐标尺度和上游粗预测。训练资产与留出对象/来源家族分开，逐对象失败随汇总分数保存。
2. 分开测GT几何编码重建与图像条件生成，隔离表示容量、支撑预测和latent生成。
3. 分别扫描细token数、有效块分辨率/padding、缓存调度，记录条件图像分辨率、通道、参数、采样步、峰值显存与逐阶段时间。
4. 直接测全链时间。若被加速阶段占baseline耗时f、阶段倍速S_stage，理想总倍速为1/((1-f)+f/S_stage)；用实测f，并纳入支撑、细解码、提面与材质。
5. 距离/F-score附实现与尺度，另列法线误差、开放表面/拓扑、生成相似度、人评外观。按对象聚合不确定性，对照附等预算条件。

## 方法脉络

粗支撑接细latent在全局布局与细表面之间建立空间接口。LATTICE将接口设为query，并训练点到体素转换；LoG3D将接口设为局部场，并以重叠预测平滑边界；Fast3Dcache用粗结构演变决定重复计算的节省位置。可分别量测支撑质量、表示细节和时间更新复用，再在实测全链预算下组合。

## 细节层级与扩展latent的比较

[GaussianZoom / Geometry+Semantic LoD](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html)

从有pose的LR图像用RaDe-GS建立初始几何/深度，用深度重投影替换DLoRAL光流feature warp；粗视图+放大视图送VLM推断材料/纹理prompt，条件化多视SR。每级新建细高斯并冻结旧层，ψ=d/f记录创建尺度，Eq9以max(0,1−|log_s(ψ′/ψ)|)调opacity。HR生成监督、bicubic降回LR的观测约束和几何正则共同训练；持久3D高斯承载生成细节，分层切换与源场景几何真实性分别量测。

4倍Mip PSNR27.16/SSIM0.781/LPIPS0.261/FID19.38，对Sequence Matters26.95/0.771/0.276/26.64；Tanks23.40/0.812/0.265/14.91对23.39/0.806/0.270/15.92。64倍CLIPIQA0.436/MUSIQ42.21/NIQE5.53，对SRGS0.346/17.27/15.54。FVD完整Mip107.99/Tanks79.98，去depth warp为168.36/180.45。VLM和LoD消融以图展示语义/跨尺度变化；高倍无GT，1024倍仍有语义弱纹理。

低清几何误差会传给warp和生成监督；深度一致性、感知锐度与真实性分别评价。高倍细节受VLM/生成器先验驱动，外推区域由视锥交集限定。LoD比较固定创建/渲染camera和各层opacity组合：在距离d保持不变、渲染焦距变为创建时2倍的条件算例中，ψ′/ψ=1/2；s=4时Eq9给该primitive的权重为1/2。这个对称窗口的单primitive权重、正文尺度方向描述与实际跨层优先级分别对应，再检查相机轨迹、深度边界和遮挡。全链报告新层高斯数、旧层冻结、SR/VLM与各级重建成本，并保留SuperGaussian替代骨干的具体配置。

[Extend3D](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html)

将TRELLIS sparse-structure与SLAT在x/y扩展a/b倍，以N/d或M/d滑窗取重叠patch；局部velocity逆映射后逐点均值耦合，结构阶段另用dilated sampling。MoGe-2单图点云体素化作初始结构，t_noise<t_start的under-noised SDEdit反复补缺。每个ODE步用Adam优化预测velocity：结构损失只在先验点对应体素上用负log sigmoid保占据；SLAT经全场GS渲染用LPIPS−SSIM贴输入图，跨patch共享全图反馈。固定预训练模型参数，仍有逐输入迭代生成/优化。

主配LPIPS0.240/SSIM0.611/PSNR20.4、CD0.0086/F0.694；仅SS优化0.400/0.333/13.8、0.0078/0.708，SLAT改善图像同时几何退步。d=2/4/8的CD0.0088/0.0086/0.0079，F0.692/0.694/0.699，成本另计。under-noise0.6/0.8的CD0.0078/F0.680，对等噪0.6/0.6为0.0081/0.657。对TRELLIS几何偏好50.0%为平手，忠实66.4%/外观67.1%/完整62.1%；SynCity CLIP0.251→0.276/HPS3.254→3.519/IntraLPIPS0.631→0.571含上游图像条件差异。

先验结构损失只保观测正占据，负空间/厚度依赖生成器；单图深度尺度和投影对齐会影响patch对应。输入视图渲染约束可改善纹理并降低GT几何分数，分别报告可见/遮挡区域和未见视角。under-noising的补全是经验策略，遮挡仍可能不完整；街景vanishing point引起x/y尺度不平衡。SLAT优化显存高，预训练冻结仍需SDEdit/每步Adam和可能的ChatGPT图像生成；应按场景面积、patch/overlap与求解步数报告全链预算。


## 生成尺度层级与viewgraph数据预算

[WonderZoom](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html)

输入图先重建E0，用户给zoom camera/prompt；粗层渲染经Chain-of-Zoom细化，再编辑出新结构。MoGe在已有深度有效mask上微调、SAM分段注册/Grounded-SAM隔离新物体；Gen3C补邻近camera视图，GeometryCrafter估视频深度。新pixel-aligned surfel追加到旧层，native scale=d/√(fx fy)，按parent/native/child的log插值调opacity。旧surfel冻结，新层只优化opacity/rotation/scale，position/color/native scale固定；Adam photometric loss0.8L1+0.2D-SSIM。

CS0.3432/CIQA0.7035/QIQA3.926/NIQE3.695/QIAA2.986，WonderWorld0.2687/0.5064/1.081/21.74/1.339。生成新尺度62.1s慢于WonderWorld9.3s、快于Gen3C306.7s；各链成本比较保留。对Gen3C 2AFC zoom准确77.8%/视觉83.8%/prompt96.1%。移除opacity调制7.96GB/1.4FPS，完整3.40GB/97.2FPS；深度注册和辅助view消融为图示形状/缺洞改善，未给独立数值表。

新细节受生成先验驱动，粗深度误差可传播到fine-tune/分段注册；单图和生成辅助视图的背面真实几何需独立观测。原层不重优化仍有深度微调/新surfel优化，62.1s生成与97.2FPS渲染对应不同步骤。log opacity和为1不单独保证alpha合成颜色/透射严格不变，需测多层排序、细节跨边界和新层数量增长。8源图/4新尺度/32状态与相关view样本限制长期无界推断；记录全链模型/视图/步数和内存增长。

[FreeScale / Certainty-Aware View Graph](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html)

从真实多视图重建GS，在128³相对voxel中累积opacity/(Gaussian体积+ε)作certainty。10轨迹模式和anchor/jitter给>2000候选camera，用投影视锥内certainty加权min/max WIoU建viewgraph/去冗余；BRISQUE/black/depth过滤和向anchor插值纠正pose，DIFIX3D单步修图并由graph选参考。graph课程先高overlap后低overlap训练LVSM，或选互补视图为同场景GS提供质量衰减伪监督。核心任务是既有场景的view数据扩增与重建增强。

大motion DL3DV LVSM PSNR18.75→21.45、LPIPS0.352→0.247；OOD Mip13.88→17.27/Tanks13.89→14.67。逐scene DL3DV PSNR19.18→19.57、SSIM0.714→0.723、LPIPS0.233→0.219，时间35.19→37.22min；DIFIX variant LPIPS0.211更低但PSNR19.12。表5 8K训练LVSM baseline17.75→随机FV18.68→graph19.11，不能替主表21.45；逐scene随机FV PSNR19.20但LPIPS0.240差于0.233，graph0.219。

重建geometry和DIFIX生成伪标签可传播错误，选择高certainty/过滤低质视图会改变训练覆盖；视锥overlap与真正可见表面需分开。新camera数据不等新三维对象/世界内容；PSNR收益解释为同scene NVS/重建改进。frame距20可对应不同速度/视差，官方zero-shot与时间外推train/test不可混合。逐scene耗时增加及参考修复预算应与额外view数量匹配，概率校准、GT几何和鲁棒外推另测。


## 度量条件、生成prior与评估单位

[ShapeR / Metric Multimodal VecSet](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html)

Dora VecSet VAE将均匀/边缘采样编码成可变256–4096个64维latent，SDF decoder接marching cubes。FLUX型rectified-flow用稀疏3D ResNet点token、冻结DINOv2图像、Plücker rays、投影点mask及T5/CLIP caption联合条件化；先600K artist mesh组合噪声/背景遮挡增强预训，再以Aria Synthetic对象crop微调。逐对象生成完整形状并按输入点的尺度/位置还原，场景由独立对象组成；该latent形状生成端点保留在条件生成专题。

主表ShapeR CD2.375/NC.810/F1.722，对去SLAM点4.514/.765/.486；去点增强CD3.276、去图像增强3.397、去两阶段训练3.053，支持几何条件与噪声课程的互补。去point-mask时CD2.568/F1.701下降，但NC.813略高于full .810，改善按指标分开。对单图Hunyuan3D-2.0用户偏好81.11%，对TripoSG86.67%，4基线合计660 responses；这些是多视/度量点对人工选单图的条件差异实验，不能改写为同输入生成器排名。

适用于已有带尺度轨迹、对象检测和部分点观测的完整形状补全。SAM2仍用于预处理清理点，自动流程与无需分割输入的模型接口分别理解。人工修正的生成参考和归一化几何指标保留参考偏差与度量准确性边界；主表未独立量化绝对尺寸误差、材质、关节或真实物理交互。默认release以噪声起点沿0→1 midpoint积分，论文将噪声记z1、形状z0并用递减t加正步长，两种时间标号需显式换元再比较。源码只含选定推理/评估组件，上游MPS/检测、模型checkpoint、完整训练与预处理环境另计。

[GIFSplat](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html)

AnySplat initializer去voxelization并部分微调，预测相机与初始GS。每步渲染view，用front-to-back alpha权重将输入/渲染特征残差归一化聚合到Gaussian；冻结DIFIX增强渲染后的特征差提供另一prior cue。共享head以局部3D window attention预测位置、scale、颜色和opacity残差，主设置迭代3次，推理只前向更新。任务定义是从未校准观测恢复同一scene的photometric一致GS，生成prior服务重建，不作为新资产/世界内容生成配额。

RE average GIFSplat26.559/.867/.138（PSNR/SSIM/LPIPS）对无prior IFSplat26.291/.854/.145；small-overlap24.617/.827/.181。DL24.91/.824/.164，对AnySplat23.76/.762/.187；DTU20.214/.716/.251，对AnySplat18.122/.632/.276。消融无refinement24.901、无window25.327、无prior26.291、full26.559，按同表协议读取。3→4步GIF的PSNR26.559→26.561且LPIPS.138→.137，但SSIM.867→.865下降；IFSplat的LPIPS.145→.146变差，饱和与指标取舍明确分开。

适用稀疏观测下同scene重建和域外NVS，冻结DIFIX引入的合理细节仍需真实几何验证。推理无反传与一次网络调用分别计量，完整pipeline包含初始化、重复渲染/编码和增强器。Eq2的残差上标与Eq3使用不同，按Fig2和Eq5–6所示的当前状态→残差→下一状态理解，并保留原式；概念更新不提供单调收敛保证。正文列位置/scale/颜色/opacity残差；固定实现另含4维raw quaternion并在解码时归一化。论文结果表与源码配置分别记录，orientation效应按旋转开关与角距离消融比较。作者实现提供refinement与prior配置，实验比较按实际启用分支和checkpoint报告。


## 统一表示与检查驱动扩展

[UniLat3D / Geometry-Appearance UniLat](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html)

UniLat3D将多视图视觉特征投影到表面体素，稀疏编码后在空位置补零，再压缩为低分辨率稠密几何/外观联合latent。单一flow Transformer生成UniLat，上采样同时预测占据并剪枝，再用稀疏Gaussian或mesh decoder输出资产。Mesh采用逐层八分细化，从64³提升到512³；先训到256³，再冻结旧路径单训256→512分支。局部放大深度/法线监督补细节，解码后移除退化面并填小孔。

正式Findings表：Toys4K Gaussian FD47.68对TRELLIS52.54，普通attention时间8/5秒，FlashAttention-3两者3秒。Mesh FD71.81对79.52、时间32/21秒；早期19页预印本表为36秒，版本分别保留。GSO CD2.01对2.08、F-score0.30对0.29。TRELLIS扩至1.81B的FD52.20，UniLat1.55B为47.68；分离dense VAE PSNR34.67/FD52.98，联合34.80/47.68。用户选票UniLat38.6%、Hunyuan28.9%、TRELLIS22.7%、Step1X9.8%，为4选1比例。

几何/外观联合表示的收益随latent容量、训练源、decoder分辨率和修补策略变化；固定这些条件后检验统一接口的贡献。采用Findings正式13页版定义输出配置与比较条件。单flow与总延迟分开，正式Gaussian在FlashAttention-3下和TRELLIS同为3秒，mesh更高分辨率增加解码时间。参考代码的DINOv2/v3选择、16³归一化路径、稀疏依赖和模型配置各自核定；重建/渲染性能之外，材质、隐藏面与后处理敏感性需独立评估。

[Wayfarer / Consistency-driven Expansion](https://arxiv.org/abs/2612.04915v1)

Wayfarer用累积3DGS世界的重投影颜色、深度与法线作为全景生成条件；按放大率0.8/2将区域分成保留、补细节和新生成。深度相符时回贴保留像素，SAM3实例与VLM对象/全景检查驱动局部修复。深度对齐后融合新Gaussian，并以历史自由空间剪枝避免遮挡旧观察。世界检查结合旧位置远场PSNR及路线VLM复核，失败则修复或缩短步长；生成场景支持全向观看与相机路线扩展。

两全景start LPIPS0.110对HY-World2.0 0.120，PSNR29.87对30.61；无ArtiFixer时LPIPS0.101/PSNR30.05。长路线配对远段CLIP-IQA+0.452对HY0.342，对加修复HY0.416；近段修复HY0.498、Wayfarer0.490。累积消融PSNR27.37→31.87→33.27→33.09→32.73，avg IQA0.389→0.486→0.498→0.496→0.515。剪枝将最差旧远场下降1.66dB降至0.88dB；对HY的人评sharpness97.7%、overall85.2%，维度分别解释。

新区域主要由无参考外观和VLM判断评价，表面真值与动力学需另建测试；长路线距离匹配与同路径评估提供不同条件。修复提高外观时可能降低旧视保持，小步增加全景及优化调用，需同时比较覆盖、质量和总预算。遮挡/深度误差影响自由空间剪枝；固定PSNR阈值也依赖旧表示质量。复杂光照的跨位置阴影仍会不一致，外部生成器/检查器版本和人评聚类应固定，预印本结论按具体v1协议解释。


## 接触工具、载体拟合与连续控制

[DuetCrafter / Hybrid Agentic Modeling](https://arxiv.org/abs/2612.06105v1)

DuetCrafter用整物体四视图作为共享空间计划，生成同相机的部件视图，再由Step1X-3D生成复杂自由曲面；规则部件以程序构造。VLM在渲染像素上标记接触区，反投影到mesh后以最小二乘估计刚体对齐；局部穿插则由控制柄、固定锚点和ARAP传播形变。slot/fit/hang关系组成装配树与邻接边，自顶向下装配并用渲染反馈修订，重复部件可共享mesh。

同Astra比较，CLIP-I190.35、Geo0.822，对Procedura184.64/0.770。Sol消融完整/无接触/无ARAP的Geo为0.785/0.674/0.770；无ARAP Sem0.867对完整0.859，保持轮廓与接触修正存在权衡。平均全流程Astra为1小时06分55秒，Procedura2小时49分31秒；Astra装配37分07秒、生成19分04秒，阶段统计有舍入。小样本渲染评分与代理/提示配置共同限定比较范围，保留几何工具的收益及总成本。

整物体与部件图像的随机性会传播到接触标记、比例和形变，ARAP的局部刚性正则需与可见轮廓、薄部件和装配约束共同检查。Geo由渲染判断，物理稳定性、穿插体积和真实可制造性各需独立端点。16例缺少重复种子和统计不确定度，外部图像/推理接口版本影响可移植性。原生4步成本仅覆盖单个学生采样，装配仍占主要时延；复用部件、并行分支与总API调用预算应在相同案例下比较。

[ContiStyle3D / Bilinear Latent Surface](https://arxiv.org/abs/2612.05511v1)

ContiStyle3D在同稀疏支撑上建立F00/F10/F01/F11四端点：高通亮度/色残差参考与分组attention生成纹理载体F10，再分别相对原载体和纹理载体拟合调色板，得到F01/F11。分组描述符用于路由，attention的key/value仍来自原始token。K=(F11−F10)−(F01−F00)记录载体相关颜色方向差，双线性面F00+αΔT+βΔCs+αβK恢复四角，缓存端点后直接解码中间状态。

Table1原样记录CLIP-I0.778、MS-SWD17.50、LPIPS0.64；SSIM81.84即0.08184，对DiDE0.12519。附录将外部集合/实现未匹配的比较列为上下文，精确排序须同集合重评。自身几何联合CD×100为1.44，自比较1.03反映独立采样。单fireplace完整/去K的纹理步MAE8.52/8.77、颜色步8.67/8.99，联合角偏差0.00/36.40；25内部点变体差13.07±7.35是输出变化。角点零误差来自代数恢复，内部变化量需另配参考目标才能解释质量。

共享稀疏支撑固定坐标索引，解码几何仍受latent影响；软保持损失和投影仅约束所观测方向。四角双线性插值的混合导数K描述latent有限差，感知单调性、跨轴漂移和多视图深度/轮廓保持需实测。10三元组仅1内容，120生成三元组与另一bull定性网格不能扩大该量化样本。载体相关拟合需与共享残差、直接颜色赋值、固定几何Gaussian颜色优化在相同调色达成度下比较；PBR材质分解和物理光照变化另设任务，完整实现定义及重复种子/运行预算仍需补充。


## 后验温度、跨深度增长与边连接

[TOPFlow](https://arxiv.org/abs/2611.37005)

TOPFlow将每个父体素的8子占据建模为255种非空模式的联合后验。空间条件树保留完整先前决策，分支logits加合法完成数log-offset，使零logits对应模式均匀先验；完整模式似然训练。共享DiT特征上批量评估127树状态，枚举后验均值驱动连续flow，逐层细化后以Nexus连接模型成mesh。数量K、粗分配L和细布局三个温度分别变换同一后验的条件因子，固定后验下保留相应边缘分布。

Toys16K CD/HD1.66/4.35对Nexus2.67/8.47；40K DCD0.262对0.317，但Toys自身40K mesh CD2.07高于16K1.66。Flat MLP离散后验CD2.48，空间树111为2.14、000为2.07，分开检验监督/结构/温度。独立256对象报告000相对111的DCD差−0.05853，95%区间[−0.06577,−0.05118]；联合调温J对000差−0.000274，区间[−0.002533,0.002061]跨零。J仍有较低mesh CD2.29对3.01、HD5.35对6.49，顶点与mesh端点可分化。

有限255项求和对已学局部后验精确，真实后验估计、有限积分和连接仍近似；同后验因子温度的边缘保持性质在轨迹更新后不能直接当最终数量保证。零温依次选条件最大值，带并列时保留混合，不保证全模式MAP或最小几何误差。逐层同步阻止跨深度异步细化；点云含参考表面与法线，单图遮挡泛化需另设实验。独立报告支持低温DCD趋势，联合调温对顶点DCD的优势区间跨零；mesh质量与数量控制应分别验收，完整成本需包括连接和参考预处理。

[Rattan](https://arxiv.org/abs/2611.36991)

Rattan把顶点和连接分为两种连续时间马尔可夫链。Octree Flow在255非空子模式间展开八叉树，目标剩余子树规模决定事件强度，均匀拓扑顺序允许跨深度推进；Generator Matching学习强度λ和模式Q。Edge Flow从空图仅插入边，每无向边速率为两端λ×邻居pointer之和，稀疏状态配合候选softmax竞争。训练时GT事件可直接采样，推理用冻结速率tau-leap；边温度调整条件信念，最后以3-clique提取面。

Toys40K完整CD/HD1.46/3.88对Nexus2.24/7.32；GT顶点Edge F1为88.3对85.3。Nexus顶点接Edge Flow的CD2.37高于原2.24，HD6.45低于7.32，阶段交换有不同收益。Uniform跨层顶点136.6 NFE/5.15秒、breadth-first89.2/3.49秒；对应CD1.46/1.75，质量/预算成对。GT图像连接消融β0.5/0.3/0.1的F1为83.0/83.2/83.7，CD2.98/3.44/3.59；提升边F1伴随表面误差变化。不得将顶点5.15秒或更新数加速当完整端到端成本。

纯插入图不能撤回早期误边，3-clique可含非真实面环且未指定朝向；法线NC忽略绕序，流形性、法向、穿插和可编辑性需独立端点。稀疏状态规模不等候选pointer计算完全线性；跨深度tau-leap的均值准则舍去方差，不能作全局误差保证。多数定量来自参考表面条件，图像演示的遮挡推断需同输入基准。DenseMesh共同195例须与222例成功率分列；固定点数、顶点/连接组合、温度、基线重实现与全链预算后再比较，跨论文同名数据集也需核实际子集和归一化。


## 工程动作粒度、验证闭环与全链加速

[Workflow-CAD](https://arxiv.org/abs/2611.38444)

Workflow-CAD从原生feature tree与assembly关系提取工程意图级动作：约8500部件归并25建模workflow，配8种profile与1视觉工具；约97800装配提取20动作及pose/view共22工具。共享坐标、语义reference、profile预检把动作映射到SolidWorks原生操作，执行后验证体积/连通性/实体数并rollback。装配以接地、joint、闭环和耦合策略组织，finish需保存状态并通过采样运动或指定pose/自由度检查。

同主骨干装配pass0.50对CADDesigner0.28、motion68.3对36.3，平均tokens2691.0K对4373.2K；整体pass0.78对0.69。三视图完整/无canonical frame/无语义reference为0.84/0.64/0.70，postcheck+rollback移除为0.80。固定loop的专家设计/数据挖掘workflow整体0.60/0.78，但工具覆盖也改变。Text2CAD均200例成功，IoU0.186对0.185、CD44.2对43.1；高通过率与表面距离收益分别解释。原文oracle/负控检验评估器的缺陷敏感度，独立复现需匹配环境。

Atomic与闭环对照同时改变动作粒度、观察和恢复，单项贡献由同loop组件消融更清楚。采样运动与13帧穿插检查覆盖有限，动力学、载荷和连续碰撞另设验证。基准由同工作流可构造oracle保证覆盖，不等真实工程任务覆盖；专家设计与挖掘目录的操作集合也不同。系统限原生参数solid/机制，不覆盖完整曲面/钣金、CAM或仿真。用户协作和修改既有CAD未纳入基准；环境版本、商业软件、预算与案例ID需配套，重复运行不确定度和生产部署需独立评估。

[Spe3DUp / Faithful Trajectory Distillation](https://arxiv.org/abs/2611.34141v1)

Spe3DUp分别加速粗几何与细化：先把teacher CFG速度回归到单条件分支，再让同起点、图像和粗几何的student一步匹配teacher多Euler步区间终点。细化null-image分支仍保留粗几何voxel anchors。解码复用低分辨标量场，仅在近表面/符号不一致区域重算，并在预算未收敛时回退更多查询。mesh按空间分区做保护边界QEM，再拼接与全局简化，联合减少采样、解码和交付处理瓶颈。

全链teacher/FTD CD15.7/15.2、F0.575/0.583，IoU0.839/0.837；不称所有指标超teacher。DMD换同teacher粗形后CD29.1→15.9，定位粗形误差；FTD同粗形为15.4。单蒸馏端到端2.7倍，加解码/简化对原teacher7.7倍，匹配处理为5.9倍。A800 Field复用11.1秒/偏差6.59×10⁻⁴，重算12.3秒/1.52×10⁻⁴；16worker简化53.2→7.8秒。DMD延长570→1400 GPUh全链CD29.1→46.9，只解释该训练recipe。

匹配teacher区间终点是条件轨迹训练目标，有限步student与teacher全分布严格等价需额外证明。主文无完整样本数、划分和误差条，小幅teacher差值不能作显著质量超越。主DMD预算低于FTD，延长训练对该recipe的劣化不推广到所有分布匹配方法；重用teacher粗形显示级联上游错误。解码重算回退与分区QEM的实际预算、边界/拓扑质量应随相同目标面数共同报告；L20全链和A800 Field子实验不拼成同机时延，完整参数需匹配相应实验的附录配置。


## 目标几何恢复、原生文档门控与系统比较

[CADMAGEDDON](https://arxiv.org/abs/2611.22563)

CADMAGEDDON从完整目标mesh恢复可执行CAD。几何工具先修网格、对齐主平面，并拟合命名截面、线弧、层高、解析面和孔组；VLM选实体名字、操作和布尔关系，拟合值提供数值。每次构造一个feature，执行后以missing/extra体积和局部表面偏差校验，可undo/drop/replace；driver按目标mesh的最小残差选择保存版本。CadQuery与FreeCAD后端共享测量接口，生成可编辑构造序列。

MCB IoU/GMS0.933/0.818对CADFather0.862/0.705，IR0.67%；BenchCAD自有IoU0.999与官方STEP体素0.991分列。BenchCAD-2 CadQuery/FreeCAD分数0.933/0.925，均20/23≥0.9；各自最多5次与Qwen Code最多2次的0.790不当同预算消融。Fig3前10命令DeepCAD/BenchCAD的GT-best IoU0.980/0.966为上界；给定目标mesh的残差选择、参考surface质量和实际单次交付分别衡量。模型可本地放置不等主表在单GPU测得。

恢复对象的完整mesh已给定，目标为既有形状的参数构造恢复；新资产形状分布、遮挡补全与缺件生成另设任务。只在CAD导出干净单part验证，未覆盖扫描噪声/缺区域/assembly。数值以literal写入，圆角/倒角可由显式solid表达，原始设计意图和参数依赖恢复另验。初始截面步长、工具能命名的几何限制表达能力。跨榜图像/mesh、公开/私有子集与best-of预算不同，不能归因模型规模；多GPU长context的30–60交互成本需完整报告。

[Parametric CAD Bench v3](https://arxiv.org/abs/2611.02659)

Parametric CAD Bench v3研究原生参数CAD生成的交付评估：文本创建30、同agent先建base再编辑30、工程图40，要求FCStd实体和feature结构。隔离verifier分别测几何与规格；几何由表面类型面积、体积、总面积、惯量与face-center ICP组合，OBB/实体/feature完整性先gate。规格按失败/不可测参数预算扣分，几何与规格用harmonic mean，编辑任务再对base/target两奖励取harmonic mean。

快照最高均reward61.03%，drawing84.66、create-edit39.69%，均非Pass@1。同Opus5.5的两agent均差3.08点，配对95%区间[−1.15,7.31]跨0，版本/配置未完全控制。1300 final trials中393为0，其中326含几何0、33仅规格失败、23最终异常、7缺输出、4scorer崩溃；几何0的326内含50双轴0，不能重复加。五个全系统零分任务都属create-edit，零分不等全部执行失败，整体能力与任务家族分别解释。

几何gate依赖面拆分/feature构造，合法等价几何可能得不到g=1；规格检查覆盖编码维度，不能认证全部功能、未来编辑或制造性。两阶段构造不测试外部文档维护，也未证明base历史被复用。100精选单body任务不覆盖assembly mating/FEM/完整曲面，任务家族依赖限制泛化。未知训练语料/公开资产与provider实现变化限制污染判断；单次finaltrial不能估计run-to-run鲁棒性。同名CADBench/BenchCAD/CAD-bench是不同基准，原快照与后续榜单/验证器版本需分开。


## 连接验证、视图筛选与条件预算

[BrickWright](https://arxiv.org/abs/2610.31651)

BrickWright让预训练编码agent用BrickLayer从固定库件生成新组合。检索覆盖17000+ LDraw部件，BrickNet注释提供typed connector；相对摆位、连接和层级子构建替代逐件绝对矩阵。agent写create_build与自测，固定碰撞/悬空检查和自定义测试组成反馈，render供视觉修订再finalize。碰撞mesh内缩0.1mm容纳紧配合，悬空以接地连接或向上支撑可达性判断；关节树支持指定参数pose，连通组件策略由任务/自测决定。

Luna基线/full valid0.086/1.000、part21.1/27.4、VQA0.6504/0.6945；去validator VQA0.6975高于full，提示保真并非所有配置单调增。4 backend full最终valid均1.000，有限512提示和复查口径保留；Luna valid@1/5仅0.268/0.814，说明更多修订的贡献。Astra full时间267秒/1.28美元，对Codex244秒/1.21美元；part89.3对75.5。固定连接/验证闭环改善可行性，预算和质量端点各自报告。

有效率由库件、connector完整性、0.1mm内缩容差和接地/向上支撑规则定义，有限测试的100%不推出任意提示保证。单组件对单对象合理，多对象场景可有多个组件；连通性不是固定validator强制的通用一组件约束。关节树pose与闭环机构/连续路径不同，稳定性和实际搭建序列尚需力学/规划验证。去validator同时去视觉render，模块归因需匹配观察工具。图条件与约29000砖大场景仅定性，商业agent版本/价格/缓存和库版本影响可移植比较。

[SightCAD](https://arxiv.org/abs/2610.11954)

SightCAD从已取得的36张已校准候选图中选择K张供CadQuery生成。冻结DINOv2逐图编码，跨view transformer结合pose预测logits，训练无放回采样、推理top-K。先SA-max蒸馏selector和混合视图SFT，再以组相对奖励训练selector、对组内最佳subset作generator SFT，最后冻selector做generator GRPO。奖励为执行后solid IoU，无效代码−0.5；梯度不穿过离散选图和CAD内核，模块分阶段分配信用。

K4共同适配learned/SA-max mIoUeff60.52/55.16，policy-neutral47.81/46.30；后者差1.5点95%区间[0.7,2.3]，前者5.4[4.8,6.0]，不能把全部收益归选图。DeepCAD68.49对cadrille47.09。T-LESS原真实8.26低于CAD-Recode25.66；canon后32.48为不同输入协议。MP6D真实25.58、IR0.50%；后处理对齐/吸附和GT相机注释条件保留。低IR说明可执行代码比例，几何保真/绝对尺寸/现实主动采集分别评价。

方法学习的是既有候选集合的子集选择，所有36图已编码，不等只采K张的在线相机控制。训练/仿真可行性由GT几何场景构造，真实相机pose依赖注释，部署需替代这些观测和对齐假设。先selector RL+generator SFT再冻结selector做RL，没有端到端可微CAD路径。跨方法单位归一化不检验绝对尺寸，canon提升包含输入域改变。单物体sketch/extrude prior、合成房间与额外align-net限制真实遮挡/复杂曲面/装配推广；输入部分图像的隐藏几何推断应与完整目标mesh恢复分任务。


## 原生检查、修订状态与终止预算

[CADWorld](https://arxiv.org/abs/2609.16251)

CADWorld把设计指令、可选原生初始文档、参考图和任务专用检查封装为FreeCAD交互任务。agent观察截图/近期轨迹并发鼠标键盘序列，结束后host解析保存的FCStd及辅助输出，逐项检查实体、尺寸、约束、特征历史、装配joint及工艺/仿真结果。全required checks通过才成功，连续几何误差只供诊断；11类first-applicable失败归因区分未保存、结构、几何和过程，保留中途UI原因不可识别的边界。

GUI最高GPT5.4 success17.5%、Finish62.5%，Opus4.8 success16.0%；全部agent在CAM/FEM/TechDraw均0，专家参考87.0%。GPT平均动作104.6与success-only46.9，失败长轨迹拉高总均值，动作/step单位分开。terminal50子集Opus8/50、GPT7/50，总7模型30/350=8.6%，不能把该子集与GUI200直接解释为接口因果效应。较强模型保存后仍常失败于特征结构/几何/过程，评估原生参数和历史可区分视觉相近产物。

检查约束任务指定的原生特征、步骤和尺寸，几何等价但不同构建树可能被判失败；这适用于保留可编辑工程流程的比较。200任务中Sketch/Part较多，小类别和单专家参考限制总体推断。明确目标/提供资产覆盖的是封闭任务，开放需求澄清和设计权衡需另设。GUI与terminal权限/子集不同、模型接口和上下文非完全匹配；现有Harbor adapter包含verifier调度但依赖外部原生getters/metrics与任务VM，选中源码不代表完整运行或论文环境。

[IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020)

IterCAD由Wu等把带尺寸正交图到CadQuery建模为REVISE/STOP程序修复，与Hu等EMNLP同名方法分别识别。状态为原始图及此前think/decision/code历史，先生成初稿，再学修订和正确停止，最后优化完整轨迹。ShapeSpec在workplane、profile、extrude、cut、hole和edge finish上注入一或两处语义扰动，过滤退化/不变情况，生成仍可执行的错误几何；正确或等价状态监督STOP。主文状态未列外部执行反馈或新增render观察，机制描述保持该信息边界。

Q3.5 IoU91.61/MeanCD0.5387/MedianCD0.1038/Exec99.33，对CME80.71/1.00/0.11/98.25。Q3VL85.10/0.8564/0.1069/97.31，Exec低于CME98.25，几何和执行端点分开。full单轮/多轮Q3.5 IoU89.91/91.61，Q3VL83.17/85.10；S1+S2多轮Q3VL28.30低于S1单轮37.37，修订监督收益依赖后续轨迹训练。Q3.5累计STOP turn2/3为90.8/98.9%，Q3VL88.4/96.5%，说明多数轨迹提前终止；收益同时包含训练配方和推理修订。

单CADExpert及可执行ShapeSpec扰动限定任务分布，真实执行报错、多物体装配和跨域图纸另设测试。主文state为原始视图与自生成历史，执行评估和推理期工具观测分别解释；具体reward、决策阈值与观测接口按对应版本固定。相同backbone的阶段/多轮消融用于分析训练配方和推理修订的贡献，跨模型主表按各自配置比较。99.33%执行率、IoU91.61及原文局部时延各有独立含义；跨系统计时需匹配硬件、同步和范围。


## 批评学习、连接契约与局部重试

[RA-CAD](https://arxiv.org/abs/2608.05714)

RA-CAD以同一policy生成参数序列、读取执行结果、产生post-execution critique再改写。状态明确含文字目标、当前code、执行状态/错误和critique；执行器属于环境，生成/批评是policy动作。先CCB监督冷启，再FAO对完整Generate–Execute–Critique–Rewrite轨迹做GRPO，终局reward给全部policy code与critique token同一组优势。critique可接受结果并停止或引导下一轮，不需要独立critic/value模型；终局目标优化批评的任务效用，内容事实正确性需另外评价。

CADFusion RA-CAD AvgF1/CD/IR85.04/29.04/1.05，对CADFusion Repeat-5 84.35/40.43/3.15；Text2CAD76.57/33.35/0.89，对Hu等IterCAD77.16/37.81/1.49，F1未全优。固定G&R只学critique时CD36.97/IR4.42，固定critique只学G&R为32.72/7.05，几何和执行改善方向不同。去critique CD44.24/IR11.46同时退为单轮，不能纯归因批评文本。无CCB IR100说明冷启必要性；同一policy联合优化取得该任务下较好几何/执行组合。

输入是文字、参数序列及执行状态/诊断，未直接观察渲染视觉；有限sketch/extrude语法限制广域CAD代码推广。去critique连同多轮控制改变，需要固定轮数/预算来单独测试批评质量；通用模型8-shot与任务训练模型不是等训练条件。清理不可实例GT会改变样本分布，90/5/5比例不足以替代家族泄漏审计。缺逐轮收敛、语义批评准确率与作者实现核查，终局F1/CD反馈不能推出每步推理或工程意图正确。

[ArtiCAD](https://arxiv.org/abs/2604.10992)

ArtiCAD由Design先指定connector局部frame、语义和关节树，Generation分别生成带connector的FreeCAD部件，再以确定性solver对齐装配。connector在局部几何生成时细调实际位置，重复/镜像部件经刚体变换派生。Review从多视图和运动关键帧评判，CODE/DESIGN路由只回滚受影响部件或上游计划。FAISS Good/Issue经验供Design正反检索，Generation只取Good案例，API文档另库；经验更新发生在任务间，模型权重保持固定。

120任务Flash full/同模型single几何3.41/3.06、Detail2.92/2.58、Motion3.82/3.53、Success100/99.2%。去经验平均迭代3.1→4.4但Detail2.94略高full2.92，收益并非各端点单调。去rollback Success95.0%也同时去视觉验证，属于组合消融。CADPrompt meanPCD0.034对single0.044，IoGT0.897对0.873；ACD restingCD0.030对PAct0.036、movableF1 0.841对0.450。跨方法模型/表示和对齐条件保留，有限编译率不直接当真实装配成功。

关节树限制排除闭链，树拓扑与frame/尺寸一致、连续无碰撞、静力稳定及真实载荷各需检查，不能由无环直接推理全部约束可满足。文中connector使重试从指数转线性的说明依赖条件独立和重试分布假设，未据此采用通用复杂度保证。motion主要看有限关键帧，judge一致性不替代力学验证。去rollback同时去VLM验证、经验库随任务更新、不同backbone和归一化会影响归因；保留120有限测试与全部编译成功的实际口径。


## 给定几何、监督粒度与运动端点

[Instruct-Particulate](https://arxiv.org/abs/2606.14699v1)

Instruct-Particulate对给定mesh及kinematic condition预测表面part标签和joint轴/限位。condition包含part文字、已指定树/类型和可选点，消除异质标注的粒度歧义。表面点/法线/PartField编码为shape token，part token结合CLIP与点，query依次cross-attend shape/part而不做query自注意力。逐query预测轴方向、最近轴点和上下限位置，先聚合轴再拟合运动范围。image模式先由外部HY3D3.1重建mesh；本文学习模块提供静态资产的可动结构恢复。

mesh模式mIoU0.724/OC0.004对Particulate0.576/0.009、AE13.9对20.9；GT condition+点mIoU0.821但OC0.006，端点非全优。image LE0.139劣SINGAPO0.077，尽管mIoU0.405高于0.182。加27000伪标后PC0.032→0.009但AE12.3→13.1，再加10000 agent后AE11.0；分部监督与joint真值贡献不同。Table2/3 full mIoU0.825与Table1 GT模式0.821分别保留，按各自checkpoint/条件报告，不将最佳run选择当独立测试保证。

学习输入的mesh表面已给定，输出在其上分part并赋joint参数；image到新几何由外部生成器负责，模块效果适合与静态资产可动化/恢复比较。树/type条件不能当模型无条件发现真实关节的证据，局部mask错误会传播到轴投票。作者说明资产缺物理属性、mesh可不完整/面数过高，导出可动格式后仍需仿真准备和物理检查。大规模异质弱监督不等全joint监督；最佳checkpoint选择需独立验证，GT/自动条件、外部生成器/VLM版本和成本分别固定。


## 逐步反馈、token约束与成功分母

[Seek-CAD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html)

Seek-CAD用本地DeepSeek-R1生成SSR参数化CAD，Gemini对逐步渲染与生成推理的对齐给反馈，再修订code。SSR把sketch、extrude/revolve及可选fillet/chamfer/shell组合，CapType按START/SWEPT/END追踪被引用实体。混合向量/全文RAG提供检索示例，schema/功能/示例构成system约束。逐步图突出当前操作并弱化前序实体，最终图保留整体，便于区分构建步骤；外部VLM反馈和本地语言模型分工，不称整个pipeline完全离线。

500测试Seek CD0.1979/HD0.5566/IoGT0.7226/G3.5185，对同框架CADCodeVerify0.2164/0.5917/0.6562/3.3927；Novel64.04%低于CAD-Llama77.64%。修订0/1/2轮CD0.2275/0.1979/0.1966改善，但Pass@2为0.77/0.72/0.55，几何改善配编译退步。200消融full Pass@1/2为0.68/0.81，去CoT G3.6120对3.8409。500反馈67Yes/374No/59Unsure，88.2%被归helpful是该人工复核口径，不是普适正确率。

几何与G-Score按编译成功子集评估，更多修订会改变被测子集，需同时报告失败覆盖。CapType无法引用部分布尔交集实体，数据处理会删这些引用/忽略unsupported操作；复杂度和真实工程公差外推受限。LLM本地部署仍依赖Gemini API视觉反馈，schema/RAG语料准备和检索泄漏影响效果。方法文字与图示的轮数不一致，采用明确实现/Table2的一轮设置并保留变体；VLM与CoT一致不保证原需求完整满足，缺源码实现核验。

[CAD-Tokenizer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html)

CAD-Tokenizer把sketch-extrusion序列编码成primitive级VQ token，mask pooling保留局部原语和全序列上下文，双向adapter对齐冻结LLM的embedding/logit空间。随后同一LLaMA学习文本生成和带原CAD的编辑，FSA在解码时限制curve/数值/结束标记及extrusion状态。VQ预训、adapter对齐和LLM LoRA分阶段训练；语法约束减少无效序列，几何拓扑、编辑意图和原对象保留需独立验证。

编辑CD13.5/IR8.38对CAD-Editor40.7/1.50，几何更近但无效比例更高；text-to-CAD CD26.7/IR1.50对CADFusion38.5/22.5，VLM3.82低于5.41、HE1.62优1.91。FSA/同backbone top-p/beam IR4.94/17.2/45.2，CD20.1/66.4/49.8；语法解码收益配设置解释。curve/loop/single重建F1为94.1/91.5/76.5，压缩与重建取舍。正文curve与附录loop措辞存在粒度描述差异，按具体变体/表项区分，不将名称当完整可复现配置。

FSA只约束有限语法和0–63离散数值等范围，不保证闭合几何、公差或意图。Algorithm1的乘法mask语义与实际hard-mask实现尚需桥接；无作者实现可核，不执行伪代码充当复现。两个同源派生任务合并未额外去重，家族/测试关系需要源ID审计。分布指标可偏好保留未改原物体，VLM与50例人工rank也有条件；单一sketch-extrude数据限制复杂CAD推广，curve/loop变体需固定。


## 几何材质先验、偏好与物理端点

[Seed3D 2.0](https://arxiv.org/abs/2605.13862v1)

Seed3D2.0以locality-aware VecSet VAE压缩几何并稀疏路由SDF query，image条件rectified-flow DiT先生成粗结构，再用部分加噪coarse latent和voxel位置先验细化。统一PBR模型以双stream MMDiT联合生成albedo与metallic/roughness，MoE扩容量、VLM语义在SFT阶段加入。PartSeg分部再由PartDiT补全part几何，场景layout和训练外articulation另组成suite；后者结合几何轴候选、VLM选择、生成视频运动先验和可微render拟合范围。

shape-only对Hunyuan3D3.1/2.5 win55.2/65.1%，对Tripo3.0/RodinGen2v1.9/HiTemv2.0为92.8/89.6/79.2%，对Seed1.0为98.3%。textured对同5外部模型为69.0/81.2/81.1/89.9/84.7%，对Seed1.0为87.3%；69.0–89.9是外部textured比较范围，不能混成shape最低值。论文给定性场景、part补全与受力交互示例，未给同规模定量suite物理成功表；蒸馏质量“可比”的判断也缺逐预算量化展开。

VLM材质描述、mass/friction与生成视频运动是先验/估计，不是实测材料和动力学真值；URDF导出或单例仿真不能外推广域sim-to-real安全。缺开放训练规模/划分、模型参数/预算和充分量化消融，独立复现与机制归因有边界。首面署名ByteDance Seed，28个人在贡献页分core/其他贡献者，保留与arXiv元数据不同的署名层次。首稿/所读日期以实际v1首面和arXiv历史2026-04-22为准，ID2605前缀不改写成五月；服务release日与论文日期分开。


## 语义结构纹理对应与分层变形评价

[Interp3D](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)

Interp3D从source/target图像生成带纹理的中间三维状态。以预训练TRELLIS为先验，DINOv2条件patch先做语义对应；再将端点SLAT特征投到结构阶段KV网格，按去噪进度从粗patch缩小，重排target KV，与中间状态自己的KV做双端outer-attention融合。纹理阶段对每个中间token分别检索最相似的source/target token，加入自身特征后按原范数归一化，K/V同样更新，容纳不同active voxel数。输出解码为3D Gaussians，适合概念造型和连续外观变换。

Table1平均FID/PPL/LPIPS为78.97/2.47/0.086，对AID-O为81.03/2.92/0.102；hard FID82.54高于AID-O81.81，整体优势不覆盖每项。逐步消融的平均FID85.55→83.51→81.62→78.97，LPIPS0.113→0.105→0.098→0.086，对应初始条件、语义、结构、纹理累计加入；该顺序路径不等独立因果贡献。Table4 P-KID0.3961、CLIP-Dis0.0529、CLIP-Sim0.9471；人评fidelity/smoothness/plausibility/overall为54.12/50.20/58.04/54.12%，各自分母/不确定区间需另核。展示可视连续性，未测动画rig、材质PBR或物理可执行性。

语义/结构差距较大时，过渡可能塌向端点；平面卡通等OOD输入的几何受TRELLIS先验影响。所读2026-01-20 v1的Eq2/4使用所有j,k或p,q的双重求和，完整target置换保持全对总和。条件算例：2×2单位相似矩阵的两种置换均给出双和2，逐配对目标则为2或0。比较时固定实际pairwise assignment目标、阈值、未匹配patch规则和一对一约束，并将该印刷表达与作者实现分别归属。ICLR2026正式身份依据官方论文集；上述方法与数值的阅读范围为2026-01-20 v1，正式正文的公式与结果对应关系另核，正式出版具体日留空。


## 分离顶点拓扑生成、预算控制与真实输出

[LATO.2](https://arxiv.org/abs/2607.10623v2)

LATO.2将顶点与连接拆成V-VAE/V-Flow和T-VAE/T-Flow，两支共享粗voxel scaffold。VDF的position/normal/到面顶点位移先高分辨率聚合，稀疏细分/剪枝后用sub-voxel offset恢复连续顶点。T-VAE在训练encoder以GT adjacency mask注入边关系，decoder从per-vertex latent对双向顶点对打分；推理T-Flow只按已实现顶点及粗结构采样拓扑latent，再loop detection恢复面。控制顶点预算、先变形顶点再重采样连接，以及各part归一化占满latent容量后拼回统一坐标，提供造型、局部加密和拓扑适配接口。

Table2几何条件生成CD(L2)/CD(L1)/HD/|NC|为0.0407/0.0596/0.0657/0.8341，对LATO0.0421/0.0617/0.0738/0.8262；Table3 full V-Flow/T-Flow为0.0407/0.0570/0.1029/0.8051，GT-Verts/T-VAE为0.0351/0.0478/0.0859/0.8615，测试桥接未展开。V-VAE去offset后CD(L1)0.0003→0.0011、HD0.0069→0.0082，F1仍0.9735；去VDF下采样路径CD(L1)到0.0034、F1到0.9025。移除T-Flow粗结构条件后HD0.0657→0.0694、|NC|0.8341→0.8238。分part示例含9 parts/15690 faces和34/24003，属示例规模，未给每个part预算匹配的普遍加速或成功率。

T-Flow按已有顶点建连接，无法纠正V-Flow几何位置错误；多part提高容量同时增加独立生成和全局连接成本。图中顶点预算0.2K→4K，实际输出例如231/4235，计数条件是可调预算、并非严格精确输出数保证。拓扑一致性需独立edge/face/流形与自交测量，UV、纹理、材质和rig不在本方法生成目标内。v1元数据10作者，v2首面和元数据11作者，在Matthias Nießner之后、Wei Yang之前新增Yuanming Hu；其余相对顺序保留，分别记录作者增加与版本日期，未推断改名。首稿2026-07-12、所读v2为2026-07-20；参考表引用LATO是另一规范ID的前期方法。


## 对象细节评价、密集对应与条件融合

[Hi3D 3.0 (Twinkle3D)](https://arxiv.org/abs/2610.11685v2)

Twinkle3D是Hi3D3.0的几何模型，目标是单图对象的铭文、标记、重复薄结构等object-specific fidelity。报告沿O-Voxel/FaithC的每cell多surface-sheet表示改进AE与watertight提取，保留2048³级细节；重设DiT及分布训练以处理至300K几何token，并强化初始生成和细粒度image–3D对应。具体网络/损失和watertight构造未充分展开，按技术报告的机制描述理解。单stage属于生成阶段数，不能推单个denoising step或原生artist topology。

Hi3D3.0四指标为0.9184/0.3782/0.757/50.91；Meshy7为0.9013/0.3694/0.638/50.00，normal差0.0088不据33样本推稳定组内排序。OCR missed/wrong/extra为87/7/1，526−87−7=432正确，recall82.1%、precision98.2%、F1 89.4%；Meshy7 recall21.7%。结构same-or-better对4系统78.0–89.8%、细节88.1–95.5%，不是纯胜率；人评原始分母待配。0.757 completeness与16.5%字符miss仍呈现实际失败条件。

高分辨率、闭合提取和对象细节是不同端点；闭合mesh不自动具备可编辑拓扑/正确UV/物理参数。稀疏公开架构细节、缺训练预算和测试筛选ID限制复现与归因；法线参照/pose过滤/VLM rubric各带条件。首面Hi3D Team，末页25人分4 core、18 contributors、3 leaders，与元数据个人署名分层保留；首稿2026-10-08、所读v2为2026-10-24。

[SAM3D-Part](https://arxiv.org/abs/2609.15639v1)

SAM3D-Part按输入mesh和点击生成的2D part mask，直接生成完整选中part几何。RGB/mask的DINOv2特征与point-map按同patch channel融合，再与Hunyuan ShapeVAE mesh anchors串接，减少重复2D token。两阶段先生成occupancy及source-frame dense XYZ，再细化几何；对应voxel的局部/全局坐标闭式拟合等比scale和translation，训练只center/scale而不旋转canonicalize，方向一致由学习承担。已提取part的二值voxel cache附到anchor以约束后续查询，适合交互拆分/部件复用。

主测试BBox/CD/F1-0.05/F1-0.1为0.641/0.053/0.716/0.849，OmniPart为0.552/0.192/0.666/0.756；Tiny为0.688/0.054/0.694/0.851。累计加mesh/fusion/XYZ/cache/Stage2mesh后BBox0.275→0.426→0.518→0.611→0.625→0.641，不当独立效应。token从未融合12314到6836，SAM3D为8218；FLOPs5.99T→3.51T、延迟13416.1→10450.7ms、VRAM23.73→21.53GB。相对SAM3D的−7%延迟仅该profile协议。

薄于64³voxel的藤蔓/灯架、ShapeVAE瓶颈及重叠深度层会导致平滑、误层或断裂；单视角mask与学习到的轴一致性限制闭式scale/translation对齐，cache也不保证接触/互不穿插。所读arXiv v1首稿2026-09-14，含SIGGRAPH Asia2026、2026-12-01至2026-12-04和DOI10.1145/3829340.3842187的作者版会议引用。


## 顶点、面与部件解码的比较条件

- [MeshWeaver](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html)用表面占据支架限制顶点支持域，[FACE](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html)缩短主Transformer面序列但面内仍有9坐标预测；[PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html)每部件重复去噪，[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html)在整体后逐part生成双坐标latent。固定输入mesh/点/法向/占据条件，再分别报主AR步、面内步、每块去噪和全链时间；整体CD也需配部件对应/边界与固定姿态评价。

### MeshWeaver的协议补充

800K多源mesh、1000–16000面，600M/24层LLaMA3-style、7bit、16×8分层；8GPU每卡batch4、200K步约2周，AdamW学习率1×10^-4余弦降至1×10^-5，GPU型号未列。Toys4K统一seed和temperature0.5；缓存吞吐单独取200mesh，同GPU。

CD按原表×10^-1列保留显示值、HD、有符号NC及绝对NC；压缩L/(9N)，N为三角面数；200mesh上的token/s另计编码和完整资产耗时，独立检查自交/流形/水密性。

先匹配表面占据、点/法向信息、面数范围与训练预算，再解释压缩收益。占据约束定位顶点，连边自交与全局拓扑仍需独立测量；7bit限制细节。压缩和token吞吐分母不同，前置编码和上游图生另计。

### FACE / Face ARAE的协议补充

500M ARAE，130K Objaverse<4000面、8192法向点、2048×64 VecSet、128bin；8A100-80GB/100K步，Muon学习率6×10^-4、weight decay0.1，top-1确定性解码。图像DiT350M、50K×10view、32A100/400K步，Muon学习率1×10^-4且无weight decay，100步Euler；测试500Obj/900Toys/100Famous。较小decoder做消融；large1.2B同时改380K内部集、65536点与1024bin。

表面采样HD/CD；主评测未列确切距离采样数和平方/非平方约定。主Transformer N对9N坐标长度，压缩0.11；81倍为self-attention理论长度平方比，完整耗时含encoder、面内九步和图像DiT。

每面一token对应主Transformer，面内九坐标仍因果预测；81倍attention理论比与完整实测加速分开。large同时改变数据、采样、分辨率与模型，无法单独归因规模；薄结构可被点采样遗漏。图像生成展示和重建表分别解释。

### UniPart / Geom-Seg VecSet的协议补充

300K ABO/Objaverse/Objaverse-XL部件对象，连接性标注/爆炸图筛选、winding修补与最近原面标签转移；Hunyuan3D-2.1初始化，8A800-80GB/batch32，AdamW weight decay0.01、CFG dropout0.1。合并全部部件评几何，归一[-1,1]、四个直角旋转取最好；mesh输入对手额外Hunyuan对象。主设置未列确切测试数/成员与完整分割量化。

合并mesh CD×10^2/F1@0.1×10^2/IoU×10^2；VAE另用CD×10^4/F1@0.01×10^2；最佳四旋转与固定姿态另计，整体几何与部件边界/语义/运动分开测。

合并整体几何留给部件对应/边界独立评价；姿态敏感任务保留固定姿态分数。整体VAE规模不变与两阶段/逐部件L×2d工作量分别计算。训练GT whole条件与推理生成条件不同；连接性标签与watertight修补影响部件定义，复杂结构可几何/语义失败。

### PartDiffuser的协议补充

约81K Objaverse/3DFront筛选对象，任一部件token>1024即排除该样本；0.3B/4096上下文/1024块；8H100-80GB三天后4H100两周。Objaverse/HSSD/3DFront各300随机测试，主设置未列成员去重清单；条件消融继承完整模型再多训原步数30%。

CD为平均平方最近邻距离，显示值×10^3；HD、EMD、F1，主指标段未列F1阈值与确切距离点数。Table3为每mesh平均秒数与每块去噪步；块内并行、块间顺序和反复去噪分别计量。

上游分割/点特征与eligible部件筛选纳入预算，1024token部件限制复杂度。条件消融是完整模型继承后的额外适应实验，与等预算从零训练分开。减步带来时间/几何取舍，距离与语义可编辑/自交/拓扑另测。

