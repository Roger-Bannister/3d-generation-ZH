[返回论文目录](../README.md)

# 三维偏好对齐与强化学习

偏好和视觉reward改变了模型偏向。它们是否改善三维结构，需要独立于训练judge的证据。

| 方法 | 信用如何传递 | 消融与反例 | 评价条件 |
| --- | --- | --- | --- |
| [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) | 先Flow-DPO阶段2，重编码候选构成阶段1偏好；跨阶段通过数据回流 | IR -.4596→-.3146；只对齐阶段2反而-.5512；MVDream R3D仍弱于DreamReward。 | 不是跨体素化的端到端梯度；100测试prompt中30来自3DRewardDB，不能宣称独立提示来源泛化。 |
| [AR3D-R1](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) / Hi-GRPO | 文本计划/三维token分层优势，低层reward回到高层 | reward组合25.2、算法调整26.5再到Hi-GRPO29.3；三倍迭代会退化。 | 六视图取最大可能遗漏坏视角；Toys4K与MME3DR同源，CLIP不足验证机械功能。 |
| 公开实现 | [Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)偏好反馈循环；AR3D作者公开单阶段训练 | 按单阶段、双阶段训练和评测分别比较实现覆盖。 | 按具体训练阶段与评测入口解释结果。 |
| 独立验证 | 固定输入、采样数、训练步和GPU预算 | 把人评语义、几何、可动性与reward分开；报告全视图最差值。 | 多judge不保证无reward hacking；偏好百分比需明确分母与平局。 |
| [Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) | 评估器词梯度→prompt增强→筛选text-3D微调 | T3多物体Avg28.5→37.5；CFD更多采样也可能更强。 | 梯度是judge敏感性而非因果bias；训练/评测prompt隔离未完整说明。 |
| [Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) | 外部MLLM规划、反思、候选投票＋SDS/特征对齐 | GaussianDreamer CLIP-L14 27.33→30.39。 | 跨视平均CLIP不验证3D一致性；需报告MLLM调用和多候选成本。 |
| [ViLearn](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) | 训练时可见/隐藏token分组和位置编码 | 指标达到同水平约4.4×迭代加速，另一个指标约2.4×。 | 这是收敛步数而非推理速度；推理用固定1/3可见比例，非真实visibility测量。 |
| [VLM3D](https://proceedings.mlr.press/v306/bai26d.html) | 多视二元query的Yes/No logit差→三维参数/latent梯度 | 110prompt GPTEval Overall1268.6优DreamDPO1203.1。 | VLM像素reward不是3D真值；24例native测试有骨干版本描述歧义。 |
| [Spe3DUp](https://arxiv.org/abs/2611.34141v1) | CFG蒸馏后匹配同条件teacher轨迹区间终点 | 粗10/细5步；同teacher粗形实验隔离refiner贡献。 | 主DMD570GPUh vs FTD1300，延长1400只对该recipe有效；非严格分布保持。 |
| [FutureCAD](https://proceedings.mlr.press/v306/li26jd.html) | CD截断reward＋序列GSPO | 高级SFT IR42.67→1.01%，R-F1却91.44→85.35。 | token/操作名准确不等参数正确；需保持描述精度和baseline命令集一致。 |
| [HiCAD](https://proceedings.mlr.press/v306/zhang26de.html) | 四任务SFT→GED/体积IoU奖励GSPO | 草图＋部分文字IoU72.39→76.03，IR1.07→.42%。 | 随机删句、合成手绘和GT程序文字不覆盖所有真实意图；GED不是机械功能。 |
| [ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html) | SFT与几何GRPO两轮交替/回灌 | 8A100，SFT2epoch/周期、GRPO40步/周期。 | 生成的monologue是GT布局反向标注；不能自动视作忠实内部推理或收敛证明。 |
| [SARe++](https://arxiv.org/abs/2612.05199v1) | 从监督纹理/几何先验到多候选GT reward筛选及flow后训练。 | Omni随机纹理95.02/.41，对齐纹理97.72/.23；四奖励全开98.82/.21。 | reward依赖GT组装，精确公式/权重仅SI；不能宣称在线自验证或无监督强化。 |
| WorkflowCAD /[BrickWright](https://arxiv.org/abs/2610.31651) | 内核执行/validator反馈给模型，分别使用工作流和连接件工具。 | Workflow同Qwen装配.50对CADDesigner .28；Brick有限512提示可达100%valid。 | 工具反馈不是自动等同参数训练；one-shot原子基线与去validator也去render的消融均非纯变量对照。 |
| [IterCAD (Hu et al.)](https://aclanthology.org/2026.emnlp-main.1466/) | 图纸维度反馈→GSPO；可行prefix mask与单侧advantage截断。 | Draw AUC .61/IR .30%；Edit AUC .54却低于GPT5 .79。 | AUC包含失败而meanCD仅有效；选择性mask有偏，不宣称无偏信用分配或懂机械功能。 |
| [RA-CAD](https://arxiv.org/abs/2608.05714) | 同policy联合生成/执行后critique/改写，末端tokenF1与CD奖励。 | Text2CAD CD33.35好于IterCAD37.81，但AvgF1 76.57低于77.16（表×100）。 | 去critique同时去多轮；不能纯归因批评文字，与8shot通用模型训练条件不同。 |
| [IterCAD (Wu et al.)](https://arxiv.org/abs/2608.24020) | 代码历史REVISE/STOP监督与轨迹GRPO，effective code回溯。 | Q3.5 full多轮IoU91.61对单轮89.91；无RL的Q3VL修订28.30反低于初稿37.37。 | 正文未显式提供执行器反馈状态，奖励细节另见补充说明；不与Hu等同名方法合并或借用其机制。 |
