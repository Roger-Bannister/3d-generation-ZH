[返回论文目录](../README.md)

# 分数蒸馏：目标、近似与优化代价

围绕LoRA与三维模型的相互作用，区分理论分布目标、有限粒子实现、更新顺序和外部反馈。优化更快或2D loss更低，均不自动意味着几何更正确。

| 路线 | 梯度/信息来自哪里 | 正文证据 | 不能混同的结论 |
| --- | --- | --- | --- |
| [ProlificDreamer](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) / VSD | 用图像噪声预测ε_pre−LoRA噪声预测ε_render构造损失梯度项，反传到三维参数。 | 100prompt的teacher-render FID118.92→107.02；n1→n4收益较小。 | 理想Wasserstein flow与有限粒子/未完全收敛LoRA分开；SDS/VSD的CFG分别100/7.5，非仅改变一个损失；mesh geometry仍选SDS。 |
| [L²-VSD](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) | LoRA一步更新方向的一阶预测修正 | 20prompt FID284.06优VSD301.54；最后层近似可能有floaters。 | 更多LoRA步数使去噪loss更低，不必使3D更好；一阶修正仍缺完整分布目标/全局收敛保证。 |
| [Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) | MLLM分步prompt与投票修正render，再回传3D | Wonder3D CD .1335→.1297，IoU .4025→.4343。 | 外部推理/多样本成本需加总；视觉共识与语义feature相近不等几何真值。 |
| [Image-Guided Geometric Stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) | 风格LoRA和SDS优化面Jacobian，经Poisson恢复mesh | 近似encoder/cage主要图示消融，32人/8例风格排名。 | 同为SDS也有新增LoRA训练、近似encoder与局部cage；不应只按扩散backbone比较。 |
| 与偏好后训的接口 | [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)、[AR3D-R1](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) | 前者跨阶段重编码偏好数据，后者在策略内部处理层级优势。 | 每个输入的3D参数优化、训练生成器权重、训练judge/LoRA是不同的更新对象。 |
| 统一核查口径 | 输出表示、rendering、teacher与条件预算 | 同时列3D表面/拓扑、全部视角、人工评价和实际总时长。 | 2D生成分布FID不是3D结构验证；解码、候选选择与前置生成都可能转移计算成本。 |
| [VLM3D](https://proceedings.mlr.press/v306/bai26d.html) | SDS−lambda*(zYes−zNo)，保留tensor图像梯度 | 110prompt优化约2.2h/A100；native50步约60s。 | 可微处理链和decoder是关键；该代码入口对应MVDream优化分支。 |
| [TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html) | 静态SDS/VSD＋动态视频score，更新Jacobian | Poisson恢复每帧mesh，ARAP与DINO约束形变/语义。 | 优化单位和正则改变了几何行为，不能只按teacher模型评判。 |
| [HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) | MANO初始化、骨架ControlNet条件SDS、渐退轮廓约束。 | CLIP28.63对CFD26.62；无CHS28.48；论文初始化15分、SDS45分。 | 源码CHS仅乘一次澄清正文重复记号；当前24K配置不等正文10K，理论动机不保证无Janus。 |
| [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) /[TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) | 多参考LoRA VSD纹理优化，对照骨架/接触条件SDS交互几何。 | [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html)高分辨率约48小时[TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html)接触增加但碰撞不全面改善。 | 纹理、多物体几何和接触约束的梯度对象不同；统一CLIP排行会隐藏输出/预算差异。 |
| [ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) | 渲染+参考图的单步增强产生成对新视图/表情监督，再更新3D prior。 | 增强单图.3秒对CAP4D18秒；每ID20分钟对400分钟。 | 这里适配的是avatar先验，不是VSD的分数LoRA；图像增强速度不能称完整3D生成速度。 |
| [OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) /[DirectUV](https://neurips.cc/virtual/2026/poster/153147) | 显式UV landmark能量梯度，对照UV DiT内的坐标RoPE。 | 前者去梯度PSNR27.22→25.16；后者去SAPE25.13→23.82。 | 输出/数据/上游条件不同；少量特定结构消融不能推出通用gradient-guidance优于条件网络。 |

## DreamFusion: Text-to-3D using 2D Diffusion

Ben Poole; Ajay Jain; Jonathan T. Barron; Ben Mildenhall

arXiv 2209.14988v1；所读HTML版本日期2022-09-29，会议身份单列。 · ICLR 2023

[Paper](https://arxiv.org/abs/2209.14988) · [PDF](https://arxiv.org/pdf/2209.14988v1)

**方法：** SDS将冻结Imagen的噪声残差经renderer反传至NeRF；density/albedo、随机光照与textureless视图共同约束形状。

**实验协议：** 64x64 Imagen；15000iterations，4 TPUv4 chips，约1.5h。CFG采用(1+omega)conditional−omega unconditional，omega100。

**数据与划分单位：** 153条object-centric COCO validation prompts；prompt、seed、view与图像计数分别保留。预训练暴露和prompt去重另作审计，资产/基座访问条件随原来源。

**指标：** CLIP R-Precision为干扰caption中的检索正确率；Color与textureless Geo分别计。固定prompt、相机与seed，配表面和跨view检查。

**结果与消融：** L/14 Color79.7/Geo58.5；view、lighting与textureless为累积消融。albedo评分与立体形状可出现不同趋势。

**适用条件：** 逐prompt优化；reverse-KL集中模式、饱和/平滑与多面伪影需分别检查。渲染检索分数和隐藏几何各设端点；基座调用与NeRF计算均计入成本。

## Magic3D: High-Resolution Text-to-3D Content Creation

Chen-Hsuan Lin; Jun Gao; Luming Tang; Towaki Takikawa; Xiaohui Zeng; Xun Huang; Karsten Kreis; Sanja Fidler; Ming-Yu Liu; Tsung-Yi Lin

arXiv 2211.10440v2；所读HTML版本日期2023-03-25，会议身份单列。 · CVPR 2023

[Paper](https://arxiv.org/abs/2211.10440) · [PDF](https://arxiv.org/pdf/2211.10440v2)

**方法：** 低分辨率eDiff-I监督hash-grid coarse field，再以LDM细化可变形tetrahedral SDF提取的mesh；latent encoder梯度进入高分辨率renderer。

**实验协议：** coarse5000/fine3000iterations，batch32，8A100；15+25=40min。64x64→512x512是线性图像尺寸变化，先验latent仍64x64。

**数据与划分单位：** 397条DreamFusion gallery prompts，每prompt3个评价者给出1191次pairwise比较；独立参与者总数另计。保留prompt/helper-caption、版本与上游模型条款。

**指标：** 视频偏好比较realism/detail；按prompt聚类并固定相机、seed与baseline来源，再比较几何和全链预算。

**结果与消融：** 综合偏好61.7%，realism58.3%/detail66.0%；fine相对coarse87.7%。DreamFusion约1.5h与40min使用不同硬件条件，速度比另作同硬件对照。

**适用条件：** coarse初始化、局部camera close-up和mesh提取共同影响细节；分别检查拓扑、接缝、隐藏表面与可编辑区域保持。

