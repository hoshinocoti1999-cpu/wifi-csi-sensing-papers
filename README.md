# WiFi CSI Sensing Papers / WiFi CSI 感知文献库

一个按任务整理的 WiFi 信道状态信息（CSI）感知文献索引，重点覆盖：有人/无人检测、静止人体、房间或分区级定位、跨环境泛化、轻量模型、物理引导学习、多任务基础模型，以及产业方案。

- 每篇给出原文链接和一句话要点。要点是整理者的阅读摘记，不代替原文，引用指标前请核对原文的数据集、划分和评测设置。
- 只有许可证明确允许再分发的 PDF 才放在 [`papers/`](papers/) 中（表中“PDF”列标 ✅）。其余论文请从原文链接获取。
- 更新日期：2026-11-30
- 按任务筛过的重要文献和阅读顺序见 [优先阅读](优先阅读.md)。下表只列出标记为“优先”的 15 篇。

## 优先阅读

| 标记 | 论文 | 先读它是为了 |
|:---:|---|---|
| 优先 | [Wi-Fi Sensing Generalizability 综述](https://arxiv.org/abs/2503.08008) | 建立泛化方法和 43 个数据集的地图 |
| 优先 | [WiDetect](https://cswu.me/papers/ubicomp19_widetect_paper.pdf) | 有人/无人的 ACF 统计基线 |
| 优先 | [DeMan](https://ieeexplore.ieee.org/document/7102722) | 运动人体与静止人体双分支 |
| 优先 | [多房间存在检测](https://arxiv.org/abs/2304.13107) | 多房间、动态/静态和时间选择 |
| 优先 | [CSI-Bench](papers/06_real_world_benchmarks/2025_CSI_Bench.pdf) | 真实环境、房间级定位、人与非人运动源 |
| 优先 | [活动与定位双任务头](https://arxiv.org/abs/1904.04964) | 共享骨干加两个任务头 |
| 优先 | [AmbientFM](papers/07_foundation_models_multitask/2026_AmbientFM_Foundation_Model_Ambient_Sensing.pdf) | 多个任务共用一个预训练骨干 |
| 优先 | [OpenCSI](papers/03_cross_domain_lightweight/2026_OpenCSI_Self_Calibration_Layer.pdf) | 空房自校准、漂移监测和拒识 |
| 优先 | [OPERAnet](papers/00_surveys_benchmarks/2022_OPERAnet_Multimodal_Dataset.pdf) | 含空房和两个房间的公开多模态数据 |
| 优先 | [华为 CSI 感知白皮书](notes/huawei_wlan_csi_whitepaper.md) | 按有人/无人切换检测周期的产品口径 |
| 优先 | [SDP 竞赛数据](https://sdp8.org/) | 多房间人员检测与计数，含机器人和走廊；尚未入库 |
| 优先 | [WiMANS](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/05826.pdf) | 多人活动基准，含空场景；尚未入库 |
| 优先 | [人/非人运动识别](https://doi.org/10.1109/percomworkshops59983.2024.10502413) | 放大 ACF 区分人、宠物、机器人和风扇；尚未入库 |
| 优先 | [RISE](https://doi.org/10.1145/3447993.3483253) | 找出可能判错的样本；尚未入库 |
| 优先 | [DAFI](https://doi.org/10.1145/3494954) | 无设备定位的跨环境适配；尚未入库 |

其次和选读的篇目、链接和阅读注意见 [优先阅读.md](优先阅读.md)。分类目录里，优先篇的论文名以“优先”起头。

## 目录

- [优先阅读](#优先阅读)
- [00 综述与基准](#00-综述与基准--surveys--benchmarks)
- [01 存在检测与静止人体](#01-存在检测与静止人体--presence--stationary-human)
- [02 定位与多链路](#02-定位与多链路--localization--multi-link)
- [03 跨域泛化与轻量模型](#03-跨域泛化与轻量模型--cross-domain--lightweight)
- [04 物理引导与 PINN](#04-物理引导与-pinn--physics-guided-learning)
- [05 统计电磁与时间反演路线](#05-统计电磁与时间反演路线--statistical-em--time-reversal)
- [06 真实环境实测与数据集](#06-真实环境实测与数据集--real-world-systems--datasets)
- [07 基础模型与多任务共享骨干](#07-基础模型与多任务共享骨干--foundation-models--multi-task)
- [08 产业方案与技术综述](#08-产业方案与技术综述--industry-reports)
- [使用提醒](#使用提醒)
- [许可](#许可)

## 00 综述与基准 / Surveys & Benchmarks

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2017 | A Survey of Human Activity Recognition Using WiFi CSI | CSI 预处理、特征提取与分类模型路线综述 | [arXiv:1708.07129](https://arxiv.org/abs/1708.07129) | |
| 2022 | SenseFi: A Library and Benchmark on Deep-Learning-Empowered WiFi Human Sensing | 深度学习 WiFi 感知的开源库与基准，统一比较模型、数据集和计算量 | [arXiv:2207.07859](https://arxiv.org/abs/2207.07859) | |
| 2022 | 优先 · OPERAnet, a multimodal activity recognition dataset acquired from radio frequency and vision-based sensors | 同步采集 CSI、无源 WiFi 雷达、UWB 与 Kinect 的多模态数据集，含空房、两房间、静态位置和动态路径 | [Scientific Data](https://doi.org/10.1038/s41597-022-01573-2) · CC BY 4.0 | [✅](papers/00_surveys_benchmarks/2022_OPERAnet_Multimodal_Dataset.pdf) |
| 2023 | Self-Supervised Learning for WiFi CSI-Based Human Activity Recognition: A Systematic Study | 系统比较多种自监督预训练方法在 CSI 动作识别上的效果与少样本适配 | [arXiv:2308.02412](https://arxiv.org/abs/2308.02412) | |
| 2025 | 优先 · A Survey on Wi-Fi Sensing Generalizability: Taxonomy, Techniques, Datasets, and Future Research Prospects | 按实验布置、信号预处理、特征学习、模型部署四个阶段整理 Wi-Fi 感知泛化方法，汇总43个公开数据集和 CSI 采集工具；以动作和手势识别为主 | [arXiv:2503.08008](https://arxiv.org/abs/2503.08008) | |
| 2026 | A Survey on Green Wireless Sensing: Energy-Efficient Sensing via WiFi CSI and Lightweight Learning | 以能效为主线的 CSI 感知与轻量学习综述 | [Energies 19(2):573](https://doi.org/10.3390/en19020573) · CC BY 4.0 | [✅](papers/00_surveys_benchmarks/2026_Green_Wireless_Sensing_Survey.pdf) |

## 01 存在检测与静止人体 / Presence & Stationary Human

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2015 | 优先 · Non-Invasive Detection of Moving and Stationary Human With WiFi (DeMan) | 运动人体与静止人体（呼吸微动）双分支检测 | [IEEE](https://ieeexplore.ieee.org/document/7102722) | |
| 2019 | DeepCount: Crowd Counting with WiFi via Deep Learning | CNN+LSTM 的 WiFi 人数估计 | [arXiv:1903.05316](https://arxiv.org/abs/1903.05316) | |
| 2022 | Monitoring Respiratory Motion With Wi-Fi CSI: Characterizing Performance and the BreatheSmart Algorithm | NIST/FDA 团队，系统刻画帧率、路径损耗等对呼吸检测的影响，并提出幅相联合算法 | [IEEE Access](https://doi.org/10.1109/ACCESS.2022.3230003) · CC BY 4.0 | [✅](papers/01_presence_stationary/2022_BreatheSmart.pdf) |
| 2022 | Wi-Fi Based Passive Human Motion Sensing for In-Home Healthcare Applications | 从大幅动作到呼吸的实时信号处理流程 | [arXiv:2204.06219](https://arxiv.org/abs/2204.06219) · CC BY 4.0 | [✅](papers/01_presence_stationary/2022_In_Home_Healthcare_WiFi_Sensing.pdf) |
| 2023 | Attention-Enhanced Deep Learning for Device-Free Through-the-Wall Presence Detection | 动态/静态特征结合注意力机制的穿墙存在检测 | [arXiv:2304.13105](https://arxiv.org/abs/2304.13105) | |
| 2023 | 优先 · Time-Selective RNN for Device-Free Multi-Room Human Presence Detection | 多房间存在检测，含动态/静态预处理与时间选择机制 | [arXiv:2304.13107](https://arxiv.org/abs/2304.13107) | |
| 2024 | WiFi-based non-contact human presence detection technology | 传统预处理、特征与分类的存在检测流水线；自有数据集规模有限 | [Scientific Reports](https://doi.org/10.1038/s41598-024-54077-x) · CC BY 4.0 | [✅](papers/01_presence_stationary/2024_Non_Contact_Human_Presence.pdf) |

## 02 定位与多链路 / Localization & Multi-link

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2015 | SpotFi: Decimeter Level Localization Using WiFi | AoA/ToF 联合超分辨率估计的经典设备定位方案，依赖多天线相位 | [SIGCOMM'15（作者版）](https://web.stanford.edu/~mkotaru/sigcomm15-spotfi.pdf) | |
| 2016 | CSI-based Fingerprinting for Indoor Localization: A Deep Learning Approach (DeepFi) | CSI 指纹与深度网络的离线训练、概率定位 | [arXiv:1603.07080](https://arxiv.org/abs/1603.07080) | |
| 2018 | CrossSense: Towards Cross-Site and Large-Scale WiFi Sensing | 跨场景样本迁移与混合专家，面向大规模部署 | [Lancaster 开放版本](https://eprints.lancs.ac.uk/id/eprint/126425/) | |
| 2019 | 优先 · Joint Activity Recognition and Indoor Localization with WiFi Fingerprints | 共享骨干、活动与位置双任务头 | [arXiv:1904.04964](https://arxiv.org/abs/1904.04964) | |
| 2021 | WiFiNet: WiFi-based indoor localisation using CNNs | 基于 113 个 AP 的 RSSI 指纹，用 CNN 定位终端设备（不是 CSI 无设备感知） | [Expert Syst. Appl. 177:114906](https://doi.org/10.1016/j.eswa.2021.114906) · CC BY-NC-ND 4.0 | [✅](papers/02_localization_multilink/2021_WiFiNet_Indoor_Localisation_CNN.pdf) |
| 2025 | LoFi: Vision-Aided Label Generator for Wi-Fi Localization and Tracking | 用普通摄像头自动生成连续二维位置真值，并发布 ESP32 CSI 定位数据 | [arXiv:2412.05074](https://arxiv.org/abs/2412.05074) | |
| 2026 | WiFi Fingerprint Indoor Positioning System Based on IWSO-CNN-Transformer | CNN（2层 Conv2D）提取局部时频特征后接 Transformer，回归二维坐标；超参数用改进白鲨优化（IWSO）搜索。Intel 5300，实验室52点、走廊30点，平均误差 1.35 m | [IEICE Trans. Fundamentals E109.A(8)](https://doi.org/10.1587/transfun.2025EAP1184) | |

## 03 跨域泛化与轻量模型 / Cross-domain & Lightweight

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2019 | Widar3.0: Zero-Effort Cross-Domain Gesture Recognition With Wi-Fi | 从 CSI/多普勒构造与位置朝向无关的身体坐标速度谱（BVP） | [MobiSys'19（作者版）](https://cswu.me/papers/mobisys19_widar3_paper.pdf) | |
| 2022 | AirFi: Empowering WiFi-based Passive Human Gesture Recognition to Unseen Environment via Domain Generalization | 不使用目标环境数据的域泛化 | [arXiv:2209.10285](https://arxiv.org/abs/2209.10285) | |
| 2023 | SLNet: A Spectrogram Learning Neural Network for Deep Wireless Sensing | 复数频谱算子与相位调制卷积，轻量时频网络 | [NSDI'23](https://www.usenix.org/conference/nsdi23/presentation/yang-zheng) | |
| 2024 | Data Augmentation Techniques for Cross-Domain WiFi CSI-based Human Activity Recognition | 跨场景、跨硬件的数据增强系统消融 | [arXiv:2401.00964](https://arxiv.org/abs/2401.00964) · CC BY-NC-SA 4.0 | [✅](papers/03_cross_domain_lightweight/2024_Cross_Domain_Data_Augmentation.pdf) |
| 2026 | 优先 · OpenCSI: Self-Calibration Layer for Heterogeneous Mesh Wireless Sensor Networks | 每条链路用约120 s 空房数据在线估计均值与时间标准差，输出无量纲 Z 分数并附成熟度标签，便于漂移监测和拒识。3个房间、3代 ESP32 上，二分类存在检测阈值零样本迁移。作者说明它只适用于二分类阈值，会丢失区分静止与运动所需的绝对幅度。代码 Apache-2.0 | [arXiv:2607.26665](https://arxiv.org/abs/2607.26665) · CC BY 4.0 · [代码](https://github.com/sensing-group/OpenCSI) | [✅](papers/03_cross_domain_lightweight/2026_OpenCSI_Self_Calibration_Layer.pdf) |

## 04 物理引导与 PINN / Physics-guided Learning

2026 年的这些论文多为预印本，应视为候选方法。

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2026 | Physics-Guided Attention in a Lightweight TCN for Efficient WiFi CSI-Based HAR | 用多普勒能量和子载波方差引导轻量 TCN 的注意力 | [arXiv:2606.01834](https://arxiv.org/abs/2606.01834) | |
| 2026 | Untangling the Geometry and Speed for RF Sensing Spectrograms | 可微 RF 前向模型加结构化瓶颈，把运动速度与链路几何解耦 | [arXiv:2609.26960](https://arxiv.org/html/2609.26960v1) | |
| 2026 | Physics-Informed WiFi Sensing for Robust 3D Human Pose Estimation | 多径注意力与环境/人体因素解耦的三维姿态估计 | [arXiv:2608.23995](https://arxiv.org/abs/2608.23995) · CC BY-NC-SA 4.0 | [✅](papers/04_physics_guided/2026_Physics_Informed_WiFi_Pose.pdf) |
| 2026 | Interpretable Physics Informed WiFi Indoor Localization | 学习等效 AP 几何并裁剪特征；主要基于 RSSI 指纹 | [arXiv:2609.32539](https://arxiv.org/abs/2609.32539) | |
| 2026 | Physics-Informed Path-Parametric Learning for Efficient and Lightweight CSI Feedback | 多径参数化 CSI 重建；属于通信 CSI 反馈，不是人体感知 | [arXiv:2606.23730](https://arxiv.org/abs/2606.23730) | |

## 05 统计电磁与时间反演路线 / Statistical EM & Time Reversal

K. J. Ray Liu、Chenshu Wu 等人（Origin Wireless 及合作者）的公开论文。使用前须先分清三类任务：无设备感知、携带设备跟踪和 60 GHz 雷达式感知。

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2018 | WiSpeed | 基于 CSI 自相关函数（ACF）的速度估计统计模型 | [arXiv:1712.00348](https://arxiv.org/abs/1712.00348) | |
| 2018 | WiBall | 目标携带接收机与 IMU 的时间反演测距与地图跟踪（非无设备感知） | [作者公开版](https://www.originwirelessai.com/wp-content/uploads/2024/04/feng_wiball.pdf) | |
| 2019 | 优先 · WiDetect | 无设备运动检测，用 ACF 第一非零时延作为统计量，配合理论阈值 | [UbiComp'19（作者版）](https://cswu.me/papers/ubicomp19_widetect_paper.pdf) | |
| 2019 | RF-based Inertial Measurement (RIM) | 用移动天线阵列做设备运动测量；单 AP、高包率 | [SIGCOMM'19（作者版）](https://cswu.me/papers/sigcomm19_rim_paper.pdf) | |
| 2020 | EasiTrack | 携带 WiFi 加 IMU 的客户端，配合地图粒子滤波跟踪 | [IoT-J（作者版）](https://cswu.me/papers/iotj19_easitrack_paper.pdf) | |
| 2020 | mmTrack | 60 GHz、大带宽、32 元阵列的无设备多人定位 | [INFOCOM'20（作者版）](https://cswu.me/papers/infocom20_mmtrack_paper.pdf) | |
| 2021 | GaitWay | 丰富散射模型、最大比合并（MRC）与贝塞尔 ACF 的单人步态分析；需要 1500 Hz 采样 | [TMC（作者版）](https://cswu.me/papers/tmc20_gaitway.pdf) | |
| 2021 | SMARS | ACF 周期估计与 MRC 的单人呼吸/睡眠监测 | [TMC（作者版）](https://cswu.me/papers/tmc19_smars.pdf) | |
| 2021 | mmEye | 60 GHz 雷达式成像，需要 GHz 级带宽和附加阵列 | [IoT-J（作者版）](https://cswu.me/papers/iotj21_mmEye_paper.pdf) | |

## 06 真实环境实测与数据集 / Real-world Systems & Datasets

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2017 | MFDL: A Multicarrier Fresnel Penetration Model based Device-Free Localization System leveraging Commodity Wi-Fi Cards | 基于多载波菲涅尔穿透模型的无设备定位 | [arXiv:1707.07514](https://arxiv.org/abs/1707.07514) | |
| 2021 | Single-Target Real-Time Passive WiFi Tracking (WiDFS) | 基于多普勒频移的单目标实时无源跟踪 | [arXiv:2109.06006](https://arxiv.org/abs/2109.06006) | |
| 2022 | SiFall: Practical Online Fall Detection with RF Sensing | 把跌倒作为异常检测而非动作分类的在线方案 | [SenSys'22](https://doi.org/10.1145/3560905.3568517) | |
| 2025 | 优先 · CSI-Bench: A Large-Scale In-the-Wild Dataset for Multi-task WiFi Sensing | 26个真实环境、35名用户、16类商用设备的多任务 CSI 数据集与跨域协议 | [arXiv:2505.21866](https://arxiv.org/abs/2505.21866) · CC BY-NC-ND 4.0 | [✅](papers/06_real_world_benchmarks/2025_CSI_Bench.pdf) |

## 07 基础模型与多任务共享骨干 / Foundation Models & Multi-task

| 年份 | 论文 | 要点 | 来源 | PDF |
|---:|---|---|---|:---:|
| 2026 | 优先 · AmbientFM: A Foundation Model for Ambient Sensing | 用 9.2M 条真实家庭无标签 CSI（439天、20类设备）预训练一个约5M 参数的 Transformer 骨干，目标包括对比学习、掩码重建和 ACF 物理目标。9个下游任务（含占用、定位、人/非人运动源、跌倒）共用该骨干，各接 LSTM 和任务头，可以只训练任务头（骨干冻结），也可以再加任务专属 adapter。每个任务单独适配，不是多头联合训练。预训练数据不公开，权重需申请 | [arXiv:2602.11200](https://arxiv.org/html/2602.11200v2#S2)，NeurIPS 2026 · CC BY-NC-ND 4.0 | [✅](papers/07_foundation_models_multitask/2026_AmbientFM_Foundation_Model_Ambient_Sensing.pdf) |
| 2025 | Scale What Counts, Mask What Matters: Evaluating Foundation Models for Zero-Shot Cross-Domain Wi-Fi Sensing | 在14个公开数据集、约132万样本上做 MAE 预训练（80%掩码）。跨域准确率随数据量呈对数线性增长；在现有数据量下，加大模型只有边际收益。标题中的 “Zero-Shot” 指目标域不用标签，下游仍需用源域标签微调 | [arXiv:2511.18792](https://arxiv.org/abs/2511.18792v1) | |

## 08 产业方案与技术综述 / Industry Reports

| 年份 | 资料 | 要点 | 来源 |
|---:|---|---|---|
| 2025 | 优先 · Huawei Campus Network WLAN CSI Sensing Technology White Paper | 单 AP 1T3R 自发自收、33帧/s；检测周期按状态切换（无人 500 ms，有人 1 s），呼吸检测累积10 s，运动/微动与呼吸两路结果合并。见[阅读笔记](notes/huawei_wlan_csi_whitepaper.md) | [华为官网](https://e.huawei.com/en/material/enterprise/4f7083341340472f9527f107e2ea2872) |
| 2026 | WiFi CSI 感知技术：从实验室到产品的完整技术图谱 | 中文科普综述，列出11个应用方向、硬件平台、数据集和开源工具，适合作为找原文的线索；部分说法没有出处 | [知乎专栏](https://zhuanlan.zhihu.com/p/2014281011693909058) |

## 使用提醒

- 论文中的高准确率通常来自特定设备、房间和数据划分，不能直接移植为其他系统的指标。
- 评估时应按人员、房间、日期和会话分组划分，避免相邻滑窗同时进入训练集和测试集。
- 房间级占用、设备定位和人体连续坐标跟踪是不同问题。引用 SpotFi、WiBall、RIM 等工作前，先确认目标是否携带设备，以及是否需要相干阵列。
- 厂商白皮书通常不提供数据集和评测协议，适合了解产品口径和工程约束，不宜作为算法效果证据。

## 许可

- 本仓库自写的索引和笔记采用 [CC BY 4.0](LICENSE)。
- `papers/` 中的 PDF 版权归原作者和出版方，按表中所列的原许可证（CC BY / CC BY-NC-SA / CC BY-NC-ND）再分发，未作修改。使用时请遵守各自条款，NC 类许可禁止商业使用。
- 如认为某个文件不应在此分发，请提交 Issue，我们会尽快移除。
