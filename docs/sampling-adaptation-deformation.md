# 采样、适配与形变预算

## Token加速与接受质量

[XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html)结合条件预测头、LoRA和骨干阈值验证。接受token产量与验证开销一起记录：SCR2.021伴单步40.51→47.83ms。完整序列257.6/151.4约1.70倍，按SCR/step推算约1.71倍，保留两种定义。测试参照来自仓库示例图的上游生成mesh，与真实扫描资产精度分别解释。

## 表面误差与拓扑可用性

XSpecMesh的CD0.1168、HD0.2261伴watertight及two-manifold ratio均0.04。面向打印、仿真、几何处理时，CD/HD与有效率、边缺陷并列。更多预测头可能同时增加接受产量和step开销。阈值接受与LoRA给出实测速度/质量折中；原采样分布相等需另有接受校正论证。

## 人脸适配与固定mesh纹理

[SAMT](https://proceedings.mlr.press/v306/wang26bf.html)joint训练DiT和rank32 LoRA，主干/adapter学习率5e-6/2e-4。按相同训练条件比较joint CD0.105与冻结DiT的LoRA0.116。纹理研究固定mesh与图像，alignment-only ArcFace0.324、prior-only0.319、完整0.316能更直接区分组件作用。生成脸视图与渲染几何逐视匹配，预算分别记录对齐、纹理生成和UV烘焙。

## 投影为连贯mesh

[TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html)优化逐面Jacobian，通过Poisson最小化面积加权梯度残差恢复顶点。连贯表面与平滑运动之外，自交、接触和动力学单测。其全局正则以e^r·r惩罚动态/静态Jacobian偏移，局部使用ARAP；解释semantic regularizer时保留这个几何机制。

## 人群、指标与预算

| 方法 | 评测单位 | 条件和参照 | 预算边界 |
| --- | --- | --- | --- |
| XSpecMesh | 200mesh；70参与者每人20case | 上游生成参照及点云，每表面1024点 | 两A800约8h训练，RTX3090完整mesh序列推理 |
| SAMT | 35K训练头、1300+身份；50相似度case；另RenderMe360几何case | portrait和生成六视先验；纹理固定mesh | joint训练及多视/对齐/纹理，完整耗时未明 |
| TextMesh4D | 31参与者/48 prompts，多view/frame | 预训练图像/视频先验，固定canonical连接和纹理 | 24GB A5000逐prompt约1.5h，与基线数据集训练分开 |

身份、shape、prompt、视图和评分是不同单位。复用数据时明确资产/身份交叠、划分版本和访问许可；所读描述对部分字段披露不全。TextMesh4D主表GPT4V总体选择43.19%和消融77.3%使用不同选择集合，人评4.5为1–5分。

## 发展比较

投机预测头改变串行token成本，领域适配改变几何先验，Jacobian优化改变先验梯度落到表面运动的方式。按各自干预环节比较，再把上游生成、几何提取、纹理和逐例优化合入目标资产预算。

## 风格适配、粗结构与局部梯度

[Image-Guided Geometric Stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)首稿2026-04-09，在源mesh上优化Jacobian，粗阶段由PartField部件OBB与辅助球提供较大结构变换。其λ6(1−0.99t/N1)使cage权重在粗阶段末降至初值1%，随后才在细阶段移除；这样可以区分渐退软约束和完全自由的细化阶段。

4–12图的rank16 LoRA与500图-latent对拟合的4×4颜色映射属于不同适配成本。原VAE与仿射近似的形变差异是定性，比较时固定风格图和源mesh，另测近似误差、形变幅度、翻面/自交与壁钟预算。32人各排8任务、6方法的几何/内容/审美评分属于重复测量，按参与者与任务保留分组。

局部编辑只向选中面的Jacobian反传，之后仍经全局Poisson解顶点；评估非选区位移和连接边界可检验编辑隔离。反射对称式10使配对连线沿法向，中点另受共面项约束；目标需要非对称形变时可关闭这一先验。

## 膨胀先验、噪声锚与保持端点

[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)

从前景轮廓建立2D三角网格，用带零边界的cotangent Poisson方程和带符号平方根高度场生成Base 3D；SAM2部件mask经边界、重叠、面积、细长度过滤后逐个膨胀并叠加到前侧高度。该Inflated Prior先给出体积与局部线索，再编码到Hunyuan3D-2.1或Direct3D的3D latent，以z(t0)=a(t0)z0+b(t0)ε加噪，按输入图条件去噪并解码/MC提取mesh。t0增大可释放凸起先验以生成凹部和背面细节，同时降低原体积保持；在0.7–0.8间比较形状与语义。

主表Hunyuan backbone：Uni3D0.3043/ULIP0.1265/C0.2179/NA0.0767，对原backbone0.2759/0.1193/0.1408/0.1347；Direct3D分支0.3097/0.1375/0.2178/0.0908，对原0.2796/0.1315/0.2012/0.1019。Art3D消融c1.5下t0=0.6的C0.4296/NA0.0511/Uni3D0.3043/ULIP0.0979，t0=0.8则0.2691/0.0610/0.3382/0.1153：默认设置牺牲体积代理换语义对齐。局部部件和图像特定先验的定性消融优于仅轮廓或球先验，未给相同总体的完整显著性区间。

轮廓、部件mask与backbone共同决定结果，背面/凹部属于先验驱动的合理生成；2,232图没有3D真值，难例筛选限制总体外推。体素补洞和最大分量处理改变测量对象，需报告原mesh与修补mesh的孔、组件、薄结构存活率；低NA并不保证局部结构正确。平面卡通可能被预训练模型拉向写实风格；3分钟与50步是所述硬件/流程下成本，backbone、mask和数据许可需分别核验。编辑分支定性结果与100样本编辑基准的定量结果分开比较。

[AnchorFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html)

将源mesh编码到Hunyuan3D-2.1 ShapeVAE；8个源视角经Gemini-2.5-Flash选图，图像编辑器按指令生成目标条件。源/目标共享加噪参照，Ft(X)=X+(1−t)vθ近似噪声端锚，算法1用(2−t)(Ftarget−Fsource)更新编辑latent。全局锚的精确约化目标含逐时配对差和跨时中点方差；实际损失只保留前者的下界，因此比较时另外记录跨时中点漂移。用两个条件共享的3D flow模型和latent解码实现动作、增删、替换与风格编辑，无额外训练/显式3D mask。

表1整体CLIPimg0.7173/CLIPtxt0.4866，对FlowEdit式inversion-free0.7106/0.4705，差0.0067/0.0161；editing-by-inversion0.7119/0.4737。删除类别本法0.7167/0.4735，对inversion-free0.7293/0.4884，保留类别退步。表2时长26.71秒，对inversion-free25.77、inversion34.86、direct21.01；同表与完整系统条件构建成本分开。增大nmax/target通常增强语义修改，删除/风格偏好较小参数，动作偏强；平均多个噪声方向可进一步稳定但增加调用。

单步噪声端估计与Jacobian标量近似是实际机制，逐时对齐下界没有约束跨时中点方差，需同时观察锚漂移、语义与几何保持。VAE重建已会损失高频脸部/衣服细节；用重建基线区分编码损失与编辑损失。正面视角、目标编辑图和CLIP评价共享语义偏好，6视角分数未验证未编辑区对应或真实新几何。正文更新表达与算法1的时间因子需固定具体采样约定后逐项比较；保留参数敏感性、删除类退步和26.71/25.77秒成本差，不外推为全部类别同增。

