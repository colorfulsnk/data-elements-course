<div align="center">

# 数据要素理论与实践

**Data Elements: Theory and Practice** · 课程课件（PDF）

![Data Economics](https://img.shields.io/badge/Topic-Data%20Economics-0f766e)
![Bayesian](https://img.shields.io/badge/Method-Bayesian%20%26%20Kalman-7c3aed)
![Graduate](https://img.shields.io/badge/Level-Graduate-orange)
![Course](https://img.shields.io/badge/Course-2026-blue)

**授课：谢佳松** · 东北财经大学经济学院 · 数字经济与创新发展研究中心 副教授

[个人主页](https://xiejs.netlify.app) · [课程课件仓库](https://github.com/colorfulsnk/data-elements-course)

</div>

---

> 课程围绕「**数据作为生产要素**」这一核心命题，讨论数据如何影响资源配置、市场结构、平台治理与宏观经济波动，帮助同学们形成对「数据驱动经济学」的整体性认知。

## 课程简介

本课程为数字经济专业硕士必修课（54 学时，18 次课）。课程以 *The Data Economy: Tools and Applications*（Baley & Veldkamp, 2025）的理论模型与应用案例为主线，辅以中英文前沿文献导读，系统讲授数据要素的经济学基础、统计与预测工具、数据市场机制及其对宏观经济与企业行为的影响。

前置要求：经济学原理与基础数据分析方法（回归、概率）。

### 时代背景

数据、算法与算力正在形成新的生产要素组合。理解数据经济，首先要理解这场从规则系统到大模型驱动的技术浪潮：

![AI 发展历程](images/ai-timeline.png)

## 主要课程内容

课程聚焦数据经济学的五个相互关联的研究方向：

1. **数据的基本经济学特征** — 非竞争性、信息属性、可复用性与预测功能
2. **信念更新与决策工具** — 贝叶斯学习、卡尔曼滤波与动态信息处理
3. **数据、市场势力与平台治理** — 企业定价、客户资本、匹配效率与竞争结构
4. **数据反馈循环与总量波动** — 数据积累如何塑造创新、增长与宏观经济波动
5. **数据估值与数据政策** — 估值方法、隐私权与数据供给的经济学逻辑

下图概括了核心论点：算力—算法—数据并非孤立投入，而是**互补性生产要素**；经济价值取决于能否把原始记录转化为可行动、可验证的预测，并依赖人才、组织与业务流程的共同适配。

![算力—算法—数据互补框架](images/data-ai-triad.png)

### 课程示例一：预测精度如何改变企业决策

在垄断定价模型中，更精确的需求预测并不总是带来更高的期望利润——利润函数在最优价格附近越平坦（曲率小），预测误差造成的损失越小；曲率越大，偏离最优点的代价越高。这一「利润曲率」机制是理解数据预测价值的关键入口。

![利润曲率与预测误差](images/profit-curvature.png)

### 课程示例二：向上跳跃的卡尔曼滤波与不确定性周期

标准卡尔曼滤波里，后验方差随观测积累单调下降；但若状态本身会以泊松跳跃发生结构性变化（新技术冲击、需求状态切换），每一次跳跃都会把不确定性**向上重置**，随后再被新数据逐步消解，形成图中锯齿状的「向上不确定性周期」（upward uncertainty cycles）。这说明数据积累并不单调地消除不确定性：信息存量与外生冲击共同决定预测精度和企业的决策时机，对应 Lecture 4「动态信念更新与卡尔曼滤波」与模块四「数据反馈循环与总量波动」。

<div align="center">
  <img src="images/upward_jumps_example.png" width="720" alt="带向上跳跃的卡尔曼滤波：后验方差的锯齿形周期">
</div>

### 课程示例三：平台定价、数据外部性与「过多数据」

平台以低价换取个体数据，并不只是「让利」。Acemoglu、Makhdoumi、Malekian 与 Ozdaglar（2022, *AEJ: Microeconomics*）指出：一个人的数据会泄露他人的信息（数据外部性），且信息的价值是次模的——当两位用户同时分享时，平台付给每人的价格仅为 (2 − ρ²)² / [2(4 − ρ²)]，在 ρ 足够大时反而低于只收买一人时的 1/2（ρ 为个体信息的相关度）。图中 p₁、p₂ 是平台给两类用户的报价，a₁、a₂ ∈ {0, 1} 是各自是否分享数据的均衡选择；价格越过虚线阈值，均衡便跳入 a₁ = a₂ = 1 的「全都分享」区域，紫色方框标出平台以低于单人价格同时收买两人的临界区间。平台因此能以很低的成本拿到全体个体数据，市场均衡出现**过度数据共享**与福利损失；平台竞争并不能纠正被压低的数据价格，甚至可能进一步降低福利。这是模块五「战略环境中的数据行为」、模块七「数据与市场势力」乃至数据产权与隐私规制讨论的理论起点。

<div align="center">
  <img src="images/ace.png" width="520" alt="平台定价与数据共享的博弈均衡区域">
</div>

## 教学目标

完成本课程后，你将能够：

- 理解数据的经济学特征，解释数据为何不同于传统生产要素
- 掌握贝叶斯学习与卡尔曼滤波器，并用于经济建模与决策问题
- 分析数据如何影响企业定价、平台匹配与市场势力形成
- 理解「数据反馈循环」对创新、增长与波动的宏观影响
- 掌握数据要素估值方法，理解数据政策与隐私权的经济学逻辑
- 阅读并评估数据经济领域研究论文，独立完成课程论文

## 课程模块

课程按十个模块组织，已发布课件覆盖前六个讲次，后续将持续更新。

| 模块 | 内容主题 | 节数 |
|------|----------|------|
| 模块一 | 数据经济导论与基本特征 | 3 |
| 模块二 | 数据的统计处理与预测建模 | 4 |
| 模块三 | 数据来源与理性注意力选择 | 3 |
| 模块四 | 数据驱动的总量经济波动 | 3 |
| 模块五 | 战略环境中的数据行为 | 2 |
| 模块六 | 投资决策与金融市场中的数据价值 | 3 |
| 模块七 | 数据与市场势力：企业与客户资本 | 3 |
| 模块八 | 数据市场与平台经济 | 2 |
| 模块九 | 数据反馈机制与生产率提升 | 2 |
| 模块十 | 数据估值与数据政策 | 3 |
| 总结讲 | 前沿文献导读与课程论文工作坊 | 1 |

## 课件目录 / Lecture Slides

| 讲次 | 主题 | 核心内容 | 文件 |
|------|------|----------|------|
| Lecture 1 | 数据要素与数据经济 | 数据作为生产要素：非竞争性、信息属性与预测功能 | [PDF](Lecture%201%20%E6%95%B0%E6%8D%AE%E8%A6%81%E7%B4%A0%E4%B8%8E%E6%95%B0%E6%8D%AE%E7%BB%8F%E6%B5%8E.pdf) |
| Lecture 2 | 统计工具：贝叶斯定理 | 先验、似然与后验：信念更新的统计基础 | [PDF](Lecture%202%20%E7%BB%9F%E8%AE%A1%E5%B7%A5%E5%85%B7%EF%BC%9A%E8%B4%9D%E5%8F%B6%E6%96%AF%E5%AE%9A%E7%90%86.pdf) |
| Lecture 3 | 贝叶斯定理在经济学建模中的应用 | 信号、学习与决策：把贝叶斯工具嵌入经济模型 | [PDF](Lecture%203%20%E8%B4%9D%E5%8F%B6%E6%96%AF%E5%AE%9A%E7%90%86%E5%9C%A8%E7%BB%8F%E6%B5%8E%E5%AD%A6%E5%BB%BA%E6%A8%A1%E4%B8%AD%E7%9A%84%E5%BA%94%E7%94%A8.pdf) |
| Lecture 4 | 动态信念更新与卡尔曼滤波 | 状态空间模型、递归滤波与信息价值 | [PDF](Lecture%204%20%E5%8A%A8%E6%80%81%E4%BF%A1%E5%BF%B5%E6%9B%B4%E6%96%B0%E4%B8%8E%E5%8D%A1%E5%B0%94%E6%9B%BC%E6%BB%A4%E6%B3%A2.pdf) |
| Lecture 5 | 数据来源与学习机制 | 数据从何而来：数据生成、理性注意力与信息选择 | [PDF](Lecture%205%20%E6%95%B0%E6%8D%AE%E6%9D%A5%E6%BA%90%E4%B8%8E%E5%AD%A6%E4%B9%A0%E6%9C%BA%E5%88%B6.pdf) |
| Lecture 6 | 数据如何驱动预测？ | 预测如何进入利润函数：曲率、误差与最优决策 | [PDF](Lecture%206%20%E6%95%B0%E6%8D%AE%E5%A6%82%E4%BD%95%E9%A9%B1%E5%8A%A8%E9%A2%84%E6%B5%8B%EF%BC%9F.pdf) |

> 课件将持续更新，建议按讲次顺序学习。

## 参考教材与文献

**主要教材**

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/colorfulsnk/data-elements-course/main/images/textbook-data-economy.png" width="170"><br><b>The Data Economy: Tools and Applications</b><br>Isaac Baley & Laura Veldkamp<br>Princeton University Press, 2025</td>
<td align="center"><img src="https://raw.githubusercontent.com/colorfulsnk/data-elements-course/main/images/textbook-big-data.png" width="170"><br><b>《大数据分析：Python实践与大型语言模型应用》</b><br>谢佳松 主编，刘娟 副主编<br>东北财经大学出版社, 2026</td>
</tr>
</table>

**参考文献**

*数据与总量经济 / 数据估值*

- Veldkamp, L., & Chung, C. (2024). Data and the Aggregate Economy. *Journal of Economic Literature*, 62(2), 458–484.
- Farboodi, M., & Veldkamp, L. (2023). Data and Markets. *Annual Review of Economics*, 15, 23–40.
- Veldkamp, L. (2023). Valuing Data as an Asset. *Review of Finance*, 27(5), 1545–1562.
- Jones, C. I., & Tonetti, C. (2020). Nonrivalry and the Economics of Data. *American Economic Review*, 110(9), 2819–2858.

*数据、企业与金融市场*

- Farboodi, M., Singal, D., Veldkamp, L., & Venkateswaran, V. (2025). Valuing Financial Data. *Review of Financial Studies*, 38(3), 938–980.
- Farboodi, M., Matray, A., Veldkamp, L., & Venkateswaran, V. (2022). Where Has All the Data Gone? *Review of Financial Studies*, 35(7), 3101–3138.
- Begenau, J., Farboodi, M., & Veldkamp, L. (2018). Big Data in Finance and the Growth of Large Firms. *Journal of Monetary Economics*, 97, 71–87.
- Farboodi, M., Mihet, R., Philippon, T., et al. (2019). Big Data and Firm Dynamics. *AEA Papers and Proceedings*, 109, 38–42.

*数据市场、隐私与政策*

- Acemoglu, D., Makhdoumi, A., Malekian, A., & Ozdaglar, A. (2022). Too Much Data: Prices and Inefficiencies in Data Markets. *AEJ: Microeconomics*, 14(4), 218–256.
- 李兆睿、许志伟（2024）《数据、生产与宏观经济：一个具有企业数字化的一般均衡理论》，《管理世界》。

*数据驱动创新（前沿文献）*

- Beraja, M., Yang, D. Y., & Yuchtman, N. (2023). Data-intensive Innovation and the State: Evidence from AI Firms in China. *Review of Economic Studies*, 90(4), 1701–1723.
- Kohlhas, A., & Asriyan, V. (2025). The Macroeconomics of Data: Scale, Product Choice, and Pricing in the Information Age. BSE Working Paper 1486 / UPF Economics Working Paper 1904.
- 谢佳松、樊嘉诚、林建浩（2025）《信息摩擦、公共数据与企业创新边界》，《经济研究》第11期，51–73。

---

## 使用说明

课件仅供课程学习与教学研究使用，请勿用于商业用途。引用或转载请联系作者：xiejs@dufe.edu.cn
