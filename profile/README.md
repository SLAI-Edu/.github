<a id="top"></a>

<div align="center">

# 深圳河套学院 · 开源项目

### SLAI Open Source

**开放科研成果 · 连接开发者 · 共建 AI 生态**

探索来自学院科研中心的工具、模型、数据集、评测基准与开放教学资源。

[河套学院GitHub](https://github.com/SLAI-Edu) 

</div>








## 全部项目

按科研中心分类展示各项目，提供项目介绍和访问入口，方便浏览与查找。

**资源类型：** 资源类型仅作浏览参考；暂未提供的项目地址标为“待补充”。

<br>
<br>

### 人工智能理论与系统中心

| 项目名称 | 简介 | 资源类型 | 访问入口 |
| :--- | :--- | :--- | :--- |
| **ops-blas** | ops-blas是CANN （Compute Architecture for Neural Networks）算子库中提供高性能线性代数计算以及轻量化GEMM调用的算子库 | 算子库 | 待补充 |
| **AscendEvolve** | AscendEvolve是一套agentic的Ascend算子优化框架，目前涵盖了知识库构建、书搜索和遗传算法等内容，后续会持续新增新的内容。 | 优化框架 | 待补充 |
| **CANN-Bench** | 评测AI在处理CANN领域代码任务的能力，涵盖算子生成、算子优化等领域，支撑模型选型、训练效果评估，统一量化评估标准，识别Agent能力短板，构建CANN领域评测平台，推动AI能力在CANN领域的持续演进。 | 评测 · 平台 | [项目官网](https://cannbench.com/) |
| **CANNBot DSL** | 基于 CANNBot-DSL 的 Ascend NPU 复杂算子示例集合。 | 算子示例 | [GitCode](https://gitcode.com/cann/cannbot-dsl) |
| **AI4SE工具链** | 人工智能驱动的软件工程工具链 | 工具链 | [GitCode 集合入口](https://gitcode.com/AI4SE) |

<br>
<br>

### 科学与工程智能中心

| 项目名称 | 简介 | 资源类型 | 访问入口 |
| :--- | :--- | :--- | :--- |
| **具身智能体安全审计数据仿真与能力评估** | 本项目面向以智能网联系统为代表的具身智能应用，针对安全审计数据依赖人工编写关键案例、生成效率低、场景覆盖与质量难以保障等问题，拟依托现有车端—云端—移动端仿真靶场，构建自动化数据生成与能力评估体系。通过协议约束建模、漏洞原语组合和参数化场景生成，批量构造可执行的安全测试任务，自动采集交互轨迹、状态变化及因果证据；结合安全对照、困难负样本、确定性重放与恢复验证，筛选可复现、可验证、可追溯的数据。在此基础上，构建覆盖典型车联网攻击场景的安全审计数据集，隔离公开任务与私有判定依据，防止评测答案泄露，并从漏洞发现率、影响确认率、误报率及测试效率等维度测评现有车辆安全工具，为工具能力比较与改进提供可信依据。 | 数据仿真 · 评估 | 待补充|
| **明月·万象新能源出力预测 Agent Harness 框架（面向多源不确定性的电力世界模型）** | 面向真实新能源场站的时间序列预测智能体。<br>本项目将自然语言驱动的 Agent 工作流与可审计的 AutoML 执行结合起来，支持模型构建、出力预测、滚动回测和模型更新。本框架基于harness架构实现，由外部 Agent 如codex 理解需求、补齐必要信息并调用工作流，执行SKILLs和工具完成任务； | 预测 · Agent 框架 | [GitHub](https://github.com/SLAI-wanxiang-automl/EnergyTSF) |
| **明月·万象新能源出力预测 Agentic Workflow 框架（面向多源不确定性的电力世界模型）** | 面向真实新能源场站的 Agentic Workflow 时间序列预测系统，融合自然语言驱动的智能体工作流、多类预测模型与天气外生信息，通过训练内调参和滚动验证实现客观模型选型，并由 LLM 生成训练经验与最终预测分析报告。 | 预测 · Agent 框架 | [GitHub](https://github.com/SLAI-wanxiang-automl/EneygyExpert) |
| **OpenAirTwin** | 随着6G、人工智能和无线数字孪生技术的快速发展，如何在真实复杂的城市环境中开展可复现、可扩展的无线通信研究，已成为学术界和产业界共同关注的重要问题。在实际无线网络中，建筑物遮挡、街道结构、材料特性、用户移动轨迹等因素都会显著影响信号传播。传统无线仿真方法往往依赖简化场景或理想模型，难以充分刻画真实三维城市环境中的传播路径、覆盖分布和时变信道特征。同时，真实三维场景数据处理、射线追踪仿真、结果可视化和数据集生成通常分散在不同工具链中，给研究复现与系统开发带来较高门槛。OpenAirTwin 正是面向这一挑战而构建。平台以真实三维城市场景为基础，将场景管理、无线网络交互式部署、射线追踪仿真、无线电地图生成和数据集导出等功能集成到统一工作流中，帮助研究者更加高效地开展面向真实环境的无线通信实验。 | 平台 · 仿真 | [GitHub](https://github.com/HKUOpenSource/OpenAirTwin) |
| **TripleMixer:一个用于恶劣天气下点云去噪的三域混合模型<br>TripleMixer: A Triple-Domain Mixing Model for Point Cloud Denoising under Adverse Weather** | 恶劣天气如雨、雪和雾通过引入噪声和破坏点云测量数据对基于激光雷达的感知模型构成重大挑战。为解决这个问题，我们做出以下三项贡献：<br>1.点云去噪网络：我们提出TripleMixer，这是一个稳健高效的集成空域、频域和通道域三域混合的点云去噪网络。TripleMixer可以在现有LiDAR感知流水线中无缝部署，即插即用;<br>2.大规模恶劣天气数据集：我们构建了两个大型模拟数据集，Weather-KITTI和Weather-NuScenes，涵盖多样化的天气场景，并配有密集的点语义和噪声注释;<br>3.LiDAR感知基准：我们建立了四个基准：去噪、语义分割（SS）、位置识别（PR）和物体检测（OD）。这些基准测试能够系统评估去噪泛化、可迁移性及在模拟和现实恶劣天气条件下的影响。 | 模型 · 数据集 · 评测 | [GitHub](https://github.com/Grandzxw/TripleMixer/) |



<br>
<br>

### 社会科学智能中心

| 项目名称 | 简介 | 资源类型 | 访问入口 |
| :--- | :--- | :--- | :--- |
| **WonderEcon** | 交互式大语言模型智能体经济模拟系统 | 智能体 · 模拟系统 | [GitHub](https://github.com/Planet-300894/WonderEcon) |
| **EconSafeBench** | 经济智能体安全评测数据集 | 数据集 · 评测 | [GitHub](https://github.com/lingyz0921-cuhk/EconSafeBench) |


<br>
<br>


### 具身智能与计算机视觉中心

| 项目名称 | 简介 | 资源类型 | 访问入口 |
| :--- | :--- | :--- | :--- |
| **视频基座MiniMax-H3的流式少步交互世界模型** |   此次升级以330亿参数模型为基础，实现原生768P画面生成与4步推理，在游戏场景中展现出强劲的零样本泛化能力。 | 世界模型 | [GitHub](https://github.com/Junchao-cs/SolarWM) · [项目主页](https://junchao-cs.github.io/SolarWM-Web/) |

视频基座MiniMax-H3的流式少步交互世界模型相关报导：https://mp.weixin.qq.com/s/keebdzHQrHqOwhtMfz6c_Q 

<br>
<br>


### 语言模型与人机交互中心

| 项目名称 | 简介 | 资源类型 | 访问入口 |
| :--- | :--- | :--- | :--- |
| **Speech Information Processing** | An open-source collection of Python notebooks and educational materials developed for the PhD course “Speech Information Processing” at Shenzhen Loop Area Institute (SLAI). The materials cover fundamental concepts and computational methods in speech information processing and support hands-on learning and research training. | 教学 · Notebooks | [GitHub](https://github.com/matsui-tomoko/speech-information-processing) |
| **ArgGenBench** | 面向大语言模型复杂受控论证生成的评测基准，涵盖主题、立场、长度、风格、论辩策略、目标受众及关键内容要点等维度；提供82个主题、803条生成指令及经人工核验的参考论点。 | 评测基准 | [GitHub](https://github.com/bj-jin/ArgGenBench) |






---

<br>

<div align="center">

**   让科研成果被发现、被使用，也被共同改进。 **

 [返回顶部](#top)

</div>


<!-- 项目内容依据：开源项目信息汇总表-5中心(1).xlsx，Sheet1，2026年10月收集。名称和链接保留原表，项目简介采用原表原文，单元格内换行使用 <br> 展示；未自行修正 EneygyExpert 的链接拼写。 -->

