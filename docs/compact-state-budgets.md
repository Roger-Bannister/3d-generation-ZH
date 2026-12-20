# 紧凑状态、可见性与计算预算

## 输出与研究范围

[O-Voxel / SC-VAE](https://arxiv.org/abs/2512.14692v1)通过占据、几何和材质三阶段生成原生资产；[RnG](https://arxiv.org/abs/2603.01194v1)查询源图缓存中的RGB与几何，累积点图补全未见区域；[C3G](https://cvlab-kaist.github.io/C3G)主要处理多视图重建和语义提升。资产生成、条件补全与邻近的重建研究分别比较和计量。

## 压缩单位与有限分辨率

SC-VAE的16倍下采样描述空间坐标尺度，稀疏活跃token数量还取决于表面占据。1024^3记录约9.6K token和306K latent维度，两者分别报告。Table1的全表面MD与可见表面CD显示值均乘10^6，Toys4K的0.0042属于该列。内部结构和外部可见表面使用不同采样与距离定义。

## 可缓存的信息流

RnG源查询屏蔽目标键，因此源KV可重复使用。实现核对应改变目标位姿并检查源状态不变性；固定源码使用布尔attention mask。两个零logit的自算例子中，乘零后softmax为0.5/0.5，实际排除一个键时为1/0；这是算子差异示例。全attention PSNR24.861与mask24.856属于15K步小数据消融。

## 前馈输出与测试时优化

C3G前馈使用2048查询；36输入视图下，TTO令PSNR从23.812升至30.250dB，同时Gaussian数从2K增至26K。固定最终数量或同时报告质量—存储—计算曲线，再比较紧凑表示。4096查询消融低于2048，新增容量也改变优化行为。

## 匹配时间与显存边界

RnG的85ms是单目标查询，7.10G是峰值工作显存；SC-VAE的0.301秒只含decoder，1024^3生成示例约20秒；C3G的785.35FPS是渲染吞吐，4.1MB是表示存储。共同协议分别测量源预处理、状态构建、重复查询、提取融合与导出，并同时列表示存储和峰值工作显存。RnG的A800、SC-VAE计时的A100和具体batch需保持可见。

## 观测覆盖与比较条件

RnG在GSO使用中心相机和尺度对齐；C3G两输入图与逐场景优化的全图输入信息量不同；SC-VAE的90个Sketchfab资产与100合成提示对应不同评测分布。先固定物体身份、输入覆盖和人群，再比较重建、分割和生成合理性。ScanNet目标视图中C3G的LSeg mIoU从0.503升至0.513，准确率从0.793降至0.783，分别保留指标含义。

## 从SLAT到原生PBR的表示与成本

[TRELLIS / SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)

默认64³稀疏格约20K active voxels，从每资产150个视图的DINOv2特征投影均值学习8维局部latent。先用Gaussian渲染训练encoder，再冻结encoder分别训练RF与FlexiCubes mesh decoder；mesh上采样至256³。两个独立rectified-flow模型先生成结构、再生成局部SLAT；共享latent与专用输出head分别计量。固定结构可改细节，Repaint式局部编辑只重采样指定区域。

AE Gaussian PSNR32.74/LPIPS0.025，mesh CD0.0083/F-score0.9999；RF外观PSNR32.19另列。Toys4K图生Inception FD9.35对InstantMesh20.22，PointNet++ FD2.03对9.63；此图生行为Large结果，XL图生表为空。64³×8的PSNR32.74优于32³×64的31.85。文本L→XL的DINO FD238.60→237.48改善较小，人评文字67.1%/图像94.5%偏好与FD总体分开。

适合多输出表示的原生资产生成及局部latent编辑。共享SLAT仍需专用decoder和结构/局部两阶段采样；Gaussian半透明外观不等完整物理PBR或透明mesh材质。固定latent/粗结构与全部decoder表面不变性分别测量，编辑主要定性。FD/KD随feature与renderer改变，训练数据/语义覆盖与人评AI条件要匹配；mesh有渲染监督和有限256³输出，拓扑质量需独立检查。


## 质量条件、表示预算与原生block比较

[HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101)

HilbertGen-3D将归一化体素质量沿Hilbert曲线重排，分窗Transformer编码多尺度序列；q=1/2/3广义维数经MLP形成全局条件。几何patch与HMC序列通过128个Perceiver瓶颈latent融合，全局描述调制AdaLN，DiT-3D预测点云噪声。训练从干净形状提取条件；生成分别使用训练集bank抽样或独立条件VAE生成原始条件，经过相同encoder。Hilbert序列提供空间排序，广义维数描述质量跨尺度统计。

Chair VAE的CD/EMD 1-NNA为50.25/48.42，TopoDiT为48.87/46.53；COV为54.32/54.83，对TopoDiT 56.67/57.12，bank则57.62/57.98。Car VAE 1-NNA为51.14/49.81，bank COV56.82/57.86；条件来源在分布匹配与覆盖之间有不同取舍。Airplane消融去全局embedding的EMD 1-NNA53.58，比完整53.66更近50；去瓶颈的CD 1-NNA60.00对完整55.57，COV55.92/55.83对60.98/59.27。

质量密度统计与空间序列在不同轴向、采样密度和归一化下需校准，有限尺度描述不会自动给出拓扑同胚保证。bank是非参数条件库，VAE是学习先验，reference条件是另一输入任务；三者各用明确来源及split比较。主实验类别有限且采用长DDPM采样；瓶颈latent数不代表全部HMC提取、encoder和采样开销。点云分布指标与可编辑mesh、材质、物理及下游任务分别评价。

[Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)

Dream-Cubed直接生成32³ Minecraft类别block ID。共用约280M参数、25层/宽768/8 head DiT，以AdaLN注入biome及时间；比较MD4 masked类别扩散和固定16维block名称embedding上的v-prediction DDPM。MD4每步仅更新mask位置，未mask块保持，支持用户block硬条件；论文通过逐窗生成并固定重叠block扩展世界。原生block同时表示几何、外观和游戏功能，省去学习式几何codec接口。

正文MD4 patch2/DDPM patch2平均FID为59.26/59.29，Table5、8、9沿用这组未减参考值；Figure2的调整后均值为13.36/13.38，MD4 patch4为14.28。正文patch4平均FID60.64、Village patch2/4为61.65/78.27，分别保留原指标口径。MD4 patch2相对DDPM patch2人评胜49.4%（158 trials），相对真实chunk胜67.1%（173 trials），评价同时要求biome符合性。512模型对模型trial中低FID组获选54.3%；FID差至少15时为66.1%（109 trials）。Table8/9的MD4在1000/100/10步平均FID59.26/79.55/174.53，DDPM为59.29/55.15/65.79；采样步数改变两族模型的比较。Table10/11非air词表覆盖MD4/DDPM patch2为.503/.304，block名称分布JS为.011/.022。5×5世界每例H100推理超过1小时，4×4及用户block例图提供有限尺度扩展示范。

渲染FID覆盖外观而内部/地下/可达性需真实block级测量；CFG会加强biome原型，19名熟悉用户的重复偏好试验支持有限人群判断。core概述与逐biome表的计数口径需保留原始来源，不据此反推唯一无重叠总量。滑窗重叠一致性与长期可玩规划是独立端点；用户条件另含air以防图案被埋。旧版游戏及词表压缩限制内容表达，地图/渲染/全部训练环境与代码组件各有资源要求。


## 共享三维状态与多尺度重建比较

[DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)

DiffusionGS在多视角RGB图像上加噪，每个去噪步将干净条件视图、带噪视图和相机射线映射为逐像素3D Gaussian，再联合渲染干净视图作为x0预测。共享Gaussian使多视角通过同一3D表示交互，30步DDIM后直接输出Gaussian。混合训练以视点位置/朝向角约束保持重叠，物体与场景使用不同深度范围的双解码器。RPPC以射线到世界原点的最近点和方向编码相机，为网络提供几何参数化偏置。

ABO PSNR25.89/FID9.03，对DMV3D 23.69/32.28；GSO为22.07/11.52。RealEstate10K为21.63/15.87，对Flash3D 20.29/35.03。GSO累积消融PSNR17.63→20.57→20.94→21.73→22.07，对应基础、扩散、分布损失、混训、RPPC，FID118.31→47.86→28.41→17.79→11.52。人评分5.89，对DMV3D 4.07；推理5.8秒对31.4秒，LGM4.1和DiffSplat4.3另有更短时延。

单图允许多种隐藏面解释，像素指标配合mesh/深度和遮挡分层评价；混训的视图重叠筛选与双深度范围限定泛化设置。比较DDPM时固定同一alpha_bar约定：正式稿高斯分布的条件均值写为sqrt(alpha_bar)x_0，采样表达使用alpha_bar x_0。给定alpha_bar=0.25、x_0=2的条件算例，两者均值分别为1和0.5；噪声日程、符号约定和目标转换需明确对应。后续作者Open-DiffusionGS属于重新实现并重新训练的独立版本，其配置、速度与实验按该版本解释；原论文表格另按原协议评价。所选实现覆盖扩散、解码器、renderer和pipeline，完整训练配置、数据条件与环境设置分别核对。

[MS3D / Multi-scale Latents](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)

MS3D以有位姿的多视角RGB和法线重建mesh。层次结构latent从粗到细，Transformer处理全局关系，稀疏卷积注入局部信息；占据预测筛选体素并分裂为8子节点。跨尺度插值特征拼接后由MLP解码连续SDF，SAMv2多尺度图像特征通过视图感知局部cross-attention注入相应层。几何后轻量纹理autoencoder融合RGB、几何位置与法线，并补全未见区域。层次占据、TSDF及多尺度颜色/法线渲染共同监督。

主表GSO PSNR20.54/F-score0.979/CD0.026，对TRELLIS 20.34/0.955/0.035；OmniObject3D为21.86/0.963/0.033，对21.09/0.933/0.039。GT视图模块消融完整模型颜色PSNR34.08，DINO为32.10、单尺度SAM为30.16；完整模型法线PSNR34.71/CD0.010。文字中的24小时多/单尺度监督比较为33.52/32.32，保持其预算来源。文本到3D在主文以图例展示，几何质量定量来自明确的图像/多视图设置。

生成多视图的相机、纹理与法线一致性决定后端输入质量；与真实有位姿视图分组测试可定位前端误差。Watertight预处理和连续SDF对开放薄面/复杂内部需补专门样本，层次细化的占据筛选也需检查细小结构召回。固定24小时监督比较、完整模型消融及主单图评估各保留输入/预算口径。模型支持外部图像或文本生成前端的组合，分别记录前端、重建与纹理的预算、许可及泄漏控制；公开代码留空，所读论文不等于可运行环境。


## Easy3E: Feed-Forward 3D Asset Editing via Rectified Voxel Flow

Shimin Hu; Yuanyi Wei; Fei Zha; Yudong Guo; Juyong Zhang

arXiv 2602.21499v2;所读版本日期2026-03-22 · CVPR 2026 · 作者项目注明CVPR2026录用

[Paper](https://arxiv.org/abs/2602.21499) · [PDF](https://arxiv.org/pdf/2602.21499v2) · [Code](https://github.com/linchanyi/Easy3E)

**方法：** Voxel FlowEdit在TRELLIS稀疏体素中以目标减源速度编辑结构；轮廓梯度与轨迹残差共同校正，SLAT repainting保留源区域，法线引导的多视图模块细化纹理。

**实验协议：** 输入为源3D资产、3D编辑mask与单张编辑目标图。按1→0积分25步，目标CFG为5–15、源CFG为5，噪声平均2或4次；轮廓梯度范数匹配编辑速度，权重0.2，轨迹权重0.1。冻结ControlNet/ERA3D，仅训练Ctrl-Adapter。

**数据与划分单位：** 评测100项资产，来自Sketchfab、NPHM、THuman2.1和Objaverse；训练使用Objaverse子集，每项资产渲染6张512×512图像及法线。100是资产数；46名参与者比较10组编辑结果，参与者、案例组与评分分别计数。逐源规模、训练子集规模及划分隔离以作者数据协议为准；访问和许可遵循各原始数据源。

**指标：** CLIP-T↑/DINO-I↑/LPIPS↓/FID↓评价语义、图像特征和分布。固定资产、mask与相机，另测编辑区域达成、保留表面位移、接缝和隐藏几何。文本引导基线接收统一文本，Easy3E接收编辑图像与3D mask，比较时保留输入差别。

**结果与消融：** Table1为0.326/0.952/0.138/25.8；VoxHammer为0.295/0.938/0.193/31.7。Table2提示保持88.98%、身份保持94.63%、编辑质量94.92%、三维一致性97.51%、综合97.00%，均为问题内“最佳”评分比例。Fig5联合切换轮廓和轨迹两项；Fig6比较纹理模块。

**适用条件：** 适合在已有资产和粗3D mask上进行局部几何及外观编辑。羽化mask的过渡带、极端形变与512×512辅助视图的高频细节需分别评价；联合消融提供两项校正的组合效果。作者实现入口覆盖几何编辑。

## SceneTok: A Compressed, Diffusable Token Space for 3D Scenes

Mohammad Asim; Christopher Wewer; Jan Eric Lenssen

arXiv 2602.18882v2;所读版本日期2026-02-26 · CVPR 2026 · 作者项目注明CVPR2026录用

[Paper](https://arxiv.org/abs/2602.18882) · [PDF](https://arxiv.org/pdf/2602.18882v2) · [Code](https://github.com/mohammadasim98/scenetok)

**方法：** SceneTok把多视图压缩为共享场景token，再由带射线条件的rectified-flow渲染器解码；SceneGen冻结该编码/解码器，以图像和anchor位姿生成新的场景token。

**实验协议：** SceneTok用4张A100 40GB、batch128、760K步；SceneGen用4张A100 80GB、batch96、1M步。作者分别标记约250与238 GPU+CPU小时。单图生成评测200场景，每场景192目标视图及12个anchor位姿；H100 80GB上分别记录token生成与192视图渲染。

**数据与划分单位：** RealEstate10K窄视角270场景、5 context/64 target，宽视角136场景、12/128；DL3DV为140场景、16/64，ACID采用宽视角零样本迁移协议。轨迹交换将DL3DV的140场景配为70对；场景是聚类单位。训练集、验证集和跨视频相似场景按原始划分追踪，数据访问和许可沿官方来源。

**指标：** 表示容量按float32数值计；PSNR/LPIPS/SSIM、重建rFID/rFVD、生成gFID/gFVD与MEt3R各自报告。TPS评价新轨迹的姿态精度；UniDepthV2伪深度解码与真实几何误差分开。

**结果与消融：** RE10K宽视角用32.76K float32，PSNR23.99、LPIPS0.159、rFVD79.80、rFID11.12。SceneGen的gFVD157.89/gFID18.90/MEt3R0.0156，SEVA为133.00/17.69/0.0164。H100表列总时26s，分项为11s生成及16s渲染；RTX4090单列5+5=10s。

**适用条件：** 适合可采样的紧凑场景状态和跨轨迹视图生成。固定图像、anchor、数据和硬件后比较压缩、生成、解码和一致性；高频细节、跨采样方差及显式表面/物理任务各设端点。H100表的总时和取整分项分别保留。作者仓库提供训练入口。

