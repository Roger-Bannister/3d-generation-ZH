# 观测点、绘制顺序与条件保真

## Contents

- [两种几何条件接口](#两种几何条件接口)
- [实际观测了什么](#实际观测了什么)
- [总体与指标](#总体与指标)
- [可执行的受控比较](#可执行的受控比较)
- [资源与发展脉络](#资源与发展脉络)

## 两种几何条件接口

[Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html)用TRELLIS结构VAE编码部分占据点，下采样occupancy mask区分已观测latent支撑与噪声区。结构flow同时读取组合latent和mask，后接SLAT/资产解码。条件包含几何观测，精度取决于点云来源。

[VRSketch2Shape](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html)用有序笔画/点表示设计输入，空间Fourier与显式stroke/point索引条件化latent生成器。顺序消融删除显式索引而保留空间点token；零样本真实chair的F/CD56.8/5.1变48.9/7.1，结论保留该生成器、消融和合成到真实设置。

## 实际观测了什么

Points-to-3D高精partial由目标mesh采样、渲染深度选可见点；VGGT则从单图预测。Toys4K两者CD/F分别0.013/0.964和0.024/0.881，纯图TRELLIS0.034/0.832。GT派生几何和图像推断提供不同信息，应先匹配prior来源再归因架构收益。

mask由观测占据点生成，标识occupied支撑，完整传感器可见自由空间需另编码。VAE压缩与下采样会改变其空间覆盖；25步补全后25步全1mask细化能改善边界，也允许已观测几何移动。可见区CD0.007/F0.998是阈值统计，逐点保真和无碰撞补全分别测。

VRSketch2Shape基准900草图由用户贴reference表面绘制并snapping；额外人评只有20自由草图和20参考草图。主量化还使用GT box平移/尺度对齐，应同时保留采集辅助与评测对齐。自由手绘3.60±1.01对Luo2.02±0.89描述小规模对应评分，与有GT几何误差分开。

## 总体与指标

| 协议 | 单位与划分 | 条件质量 | 评测 |
| --- | --- | --- | --- |
| Points-to-3D | 训练每对象24view/50000点；Toys4K对象与3D-FRONT场景 | 精确可见点/单图VGGT估计；Pix3D定性 | RGB/normal与全体/可见几何；主文精确测试数和F阈值未列 |
| VR主量化 |20838合成、真实500微调/400测试；另3DVRChair803/202 | reference表面snapping与两级显式顺序 |4096点，论文F@0.02/CD×1000、GT box对齐 |
| VR人评 |40草图/100 sketch-shape对/38评者/1900评分 |20自由与20参考条件 |1–5对应评分；自由输入无GT几何误差 |

资产ID、采集者/对象/来源家族划分和许可随数据保存。同对象view和点是相关观测。合成草图约10工作站小时，模型训练/微调约50/10小时，为不同活动。RTX4090全链6.61±1.18秒，约0.026编码、6.55去噪、0.031解码/提面。

Points-to-3D Table4固定50结构步：全补全normalPSNR25.88/F0.960，25+25细化27.10/0.963；主表0.964按其上下文保留。渲染、边界与已观测区保留分别评价；DINO(%)沿用表中向下约定，并在实现明确时附精确计算。

## 可执行的受控比较

1. 固定对象，分开GT派生、传感器实测、图像估计、自由手绘条件；匹配密度、不确定性、坐标及上游成本。
2. 分测已观测支撑、未知区补全和边界；传感器增加外点、缺失、标定误差与自由空间违约。
3. 草图保留snapping状态，在相同数据池比较显式索引、顺序增强、空间token，合成预训练与真实适配分开。
4. 比较发布评测入口前列清归一化范围、欧式/平方距离、阈值和GT辅助对齐；数值阈值随坐标尺度改变含义。
5. 不确定性按对象聚合，全链纳入点估计/草图预处理、采样和解码；评者、草图、生成样本保持不同单位。

## 资源与发展脉络

显式占据支撑将补全锚定到观测，绘制顺序把设计过程信息加入空间笔画；条件价值由提供的信息与评测协议决定。[Points-to-3D作者项目](https://jiatongxia.github.io/points2-3D/)提供方法入口，[VRSketch2Shape作者仓库](https://github.com/chenyizi086/VRSketch2Shape)提供顺序开关、推断和mesh评估接口。预训练形状编码器及源数据分别保留配置和访问条件。
