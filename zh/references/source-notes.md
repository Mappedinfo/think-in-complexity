# 文献要点卡

> 由 `scripts/build_references.py build` 从 `sources.json` 生成，请勿手改（要点写在 `sources.json` 的 note / caveat 字段）。
> 每条 = 正文该写的短引用 → 这篇文献说了什么（转述）→ 引用边界。引用前先读这里：不确定一篇文献说了什么，就不要替它说更多。
> 要点是转述，不是摘录；不要把原文段落复制进 skill（版权）。

## 网络科学基础

- **Albert & Barabási (2002)** Statistical mechanics of complex networks. 系统综述复杂网络的统计力学：度分布、聚类、相关性与巨大连通分量等拓扑性质，以及这些性质如何影响网络上的过程。 *边界*：综述截至 2002 年，后续高阶与多层网络进展未涵盖。
- **Barabási (2016)** Network science. 网络科学教材：以度分布、小世界、无标度、社区与网络鲁棒性为主线，强调网络结构对真实系统功能的决定作用。 *边界*：部分历史与案例叙述带有作者个人立场。
- **Barabási & Albert (1999)** Emergence of Scaling in Random Networks. 引入优先连接机制：新节点按度数成比例地连接旧节点，就能生成无标度网络，自然解释许多真实网络的幂律度分布。 *边界*：优先连接只是可能机制之一，很多真实网络的度分布并非严格幂律。
- **Boccaletti et al. (2006)** Complex networks: Structure and dynamics. 系统梳理复杂网络的结构与动力学：小世界、无标度、社区、同步、传播与级联等主题的物理机制与模型。 *边界*：综述较早，未包括高阶网络与多层网络。
- **Fortunato (2010)** Community detection in graphs. 社区检测的权威综述：系统比较模块度、谱方法、统计推断等方法，并讨论社区结构定义的歧义与评估难题。 *边界*：算法与评估讨论基于 2010 年前的工作。
- **Freeman (1978)** Centrality in social networks conceptual clarification. 把『中心性』从直觉概念变成可操作指标：度、接近、介数三种中心性分别刻画连接数量、距离与中介位置，奠定社会网络分析的测量基础。 *边界*：指标只描述结构位置，不直接推断权力或影响力。
- **Girvan & Newman (2002)** Community structure in social and biological networks. 提出基于边介数的社区发现方法（Girvan–Newman 算法）：通过逐步移除介数最高的边来揭示网络中的社区边界，并在合作网络与食物网等真实网络上验证。 *边界*：算法计算开销大，社区划分依赖移除边的停止准则。
- **Newman (2003)** The Structure and Function of Complex Networks. 复杂网络结构与功能的权威综述：把网络测量、随机图模型、度分布与社区结构放在统一框架下，并讨论网络上的动力学。 *边界*：以物理与图论视角为主，偏理论。
- **Newman (2010)** Networks: An introduction. 网络科学的标准教科书：从图论基础、网络测度到随机图、度分布、社区结构与网络动力学，给出完整的数学框架。 *边界*：偏数学推导与物理模型，实证案例较少。
- **Watts & Strogatz (1998)** Collective dynamics of ‘small-world’ networks. 少量随机连边（重连）就能让规则晶格变成小世界网络：高聚类与短平均路径同时存在，解释了从社会网络到神经网络的普遍结构特征。 *边界*：模型是人工构造的，不能说明真实网络如何形成。

## 网络上的动力学

- **Albert et al. (2000)** Error and attack tolerance of complex networks. 无标度网络对随机故障高度鲁棒，但对蓄意攻击高度脆弱：移除少数高度节点就会让网络迅速瓦解，这一发现改写了网络鲁棒性的认识。 *边界*：基于静态拓扑与理想化攻击模型，未考虑负载重分配与恢复。
- **Arenas et al. (2008)** Synchronization in complex networks. 同步复杂性综述：讨论网络拓扑、耦合方式与振子异质性如何决定同步的出现与稳定性。 *边界*：综述覆盖到 2008 年，未包括高阶相互作用。
- **Buldyrev et al. (2010)** Catastrophic cascade of failures in interdependent networks. 相互依存的网络（如电力与通信）在级联失效下会形成一阶相变：连通分量在转变点突然崩塌，比单层网络脆弱得多。 *边界*：模型简化了耦合方式与失效传播规则。
- **Castellano et al. (2009)** Statistical physics of social dynamics. 社会动力学统计物理综述：把舆论、选民、文化传播、群体行为等模型置于统一框架，讨论相变、临界与网络效应。 *边界*：理论模型与经验社会数据的距离仍大。
- **Newman (2002)** Spread of epidemic disease on networks. 在随机网络上建立 SIR 传播的精确理论框架：用生成函数给出传播阈值与最终规模，说明网络度分布如何决定疫情结果。 *边界*：假设局部树状网络与均匀混合，不适用于强聚类或时序网络。
- **Nowak & May (1992)** Evolutionary games and spatial chaos. 在空间网络上演化博弈：合作者在囚徒困境中能通过空间互惠存活并形成动态斑块，空间结构改变了经典博弈的均衡预测。 *边界*：规则晶格上的同步更新模型，结果依赖更新规则与收益参数。
- **Pastor-Satorras & Vespignani (2001)** Epidemic Spreading in Scale-Free Networks. 在无标度网络上，传染病没有非零的流行阈值：度分布的重尾让低度节点也能被高度节点反复感染，删除节点需覆盖极大比例才能阻断传播。 *边界*：模型假设无关联网络与均匀传播，现实网络中的行为反馈会改变阈值。
- **Pecora & Carroll (1998)** Master Stability Functions for Synchronized Coupled Systems. 提出主稳定性函数：把耦合振子网络的同步稳定性化为单一振子方程的李雅普诺夫指数分析，使网络拓扑与节点动力学可以分开处理。 *边界*：只适用于可分离的线性耦合与特定同步流形。
- **Strogatz (2000)** From Kuramoto to Crawford: Exploring the onset of synchronization in populations of coupled oscillators. 梳理 Kuramoto 模型到大规模耦合振子同步的进展：说明耦合强度、频率分布与网络效应如何导致同步相变。 *边界*：以均值场与全连接耦合为主，网络拓扑讨论有限。
- **Watts (2002)** A simple model of global cascades on random networks. 提出全局级联的阈值模型：每个节点需要多个邻居激活才会被感染，因此即使在规则网络中也可能出现从局部失败到全局雪崩的相变。 *边界*：模型简化了阈值异质性与网络相关性。

## 跨领域应用

- **Allesina & Tang (2012)** Stability criteria for complex ecosystems. 用随机矩阵理论重新检验 May 的复杂性-稳定性结论：混合相互作用类型改变稳定性判据，捕食者-猎物型相互作用可以让复杂生态系统比随机预期更稳定。 *边界*：线性稳定性分析与随机矩阵假设，不能直接预测真实生态系统的崩溃。
- **Barabási et al. (2011)** Network medicine: a network-based approach to human disease. 提出网络医学：疾病基因不是孤立的，而是位于分子相互作用网络的模块中，模块间的连接解释共病与药物副作用。 *边界*：分子网络数据不完整，因果方向难以确定。
- **Bassett & Sporns (2017)** Network neuroscience. 提出网络神经科学：用多尺度网络模型连接分子、神经元、脑区与行为，强调网络结构对认知与疾病的约束。 *边界*：综述性文章，方法整合仍处于早期。
- **Battiston et al. (2016)** Complexity theory and financial regulation. 主张金融监管需要复杂系统视角：异质主体、网络传播与反馈使传统风险模型失效，应转向宏观审慎与压力测试。 *边界*：政策评论，具体制度建议争议较大。
- **Bullmore & Sporns (2009)** Complex brain networks: graph theoretical analysis of structural and functional systems. 综述脑网络的小世界、无标度与模块结构：结构连接与功能连接的网络分析把脑科学变成网络科学问题。 *边界*：成像数据的分辨率与连接定义会影响结论。
- **Fortunato et al. (2018)** Science of science. 科学学综述：用大规模文献数据与网络方法研究科学家的职业轨迹、合作与引文网络、创新扩散与科学奖励。 *边界*：数据偏差（引文数据库覆盖不均）与方法选择影响结论。
- **Haldane & May (2011)** Systemic risk in banking ecosystems. 把银行系统视为生态系统：网络结构与规模异质性放大了系统性风险，监管需要关注机构之间的相互关联而非单个机构。 *边界*：比喻性论述，缺乏细致的银行网络数据。
- **Helbing (2013)** Globally networked risks and how to respond. 提出全球网络化风险：高度互联的金融、能源、交通与信息系统使局部故障可演变为系统性危机，需要更强的韧性治理。 *边界*：宏观评论，实证机制有限。
- **Lenton et al. (2008)** Tipping elements in the Earth's climate system. 识别气候系统中可能跨越临界点的『关键元素』（冰盖、季风、森林等），讨论其阈值与级联风险。 *边界*：阈值估计不确定性大，部分元素是否临界有争议。
- **Wang et al. (2013)** Quantifying Long-Term Scientific Impact. 提出预测论文长期引用轨迹的模型：单篇论文的引用动态可由参数化函数描述，短期内难以预测长期影响。 *边界*：基于特定数据库，模型对跨领域论文的预测有限。

## 复杂系统基础

- **Anderson (1972)** More Is Different. 提出『多者异也』：当大量组成单元组合成更大尺度时，会出现无法从单个单元行为推出的新规律与新性质，还原论无法单独解释高层涌现。 *边界*：这是一篇纲领性评论，不提供可操作的涌现判据。
- **Bedau (1997)** Weak Emergence. 提出弱涌现：宏观性质虽由微观规则生成、原则上可推导，但在实践中只能通过模拟去发现，不可通过简单归约预先算出。 *边界*：概念辨析文章，不提供量化定义。
- **Corning (2002)** The re‐emergence of “emergence”: A venerable concept in search of a theory. 综述『涌现』概念的源流：从哲学与系统论到复杂性科学，区分涌现的不同含义，并主张需要更精确的理论表述。 *边界*：概念史综述，未给出统一的形式化定义。
- **Gell-Mann (1994)** The quark and the jaguar: Adventures in the simple and the complex. 从基本粒子物理到演化与人类制度，用『简单与复杂的交织』叙述复杂性：复杂适应系统通过从经验中提取规律、压缩描述来适应环境。 *边界*：面向大众的著作，不是技术性论证。
- **Goldenfeld & Kadanoff (1999)** Simple Lessons from Complexity. 总结复杂性研究中的普适经验：大量看似不同的复杂系统在临界点附近共享标度、幂律与普适类，简单模型可以抓住核心机制。 *边界*：短评性质，未给出系统方法。
- **Kauffman (1993)** The Origins of Order: Self-Organization and Selection in Evolution. 主张自组织与自然选择共同塑造生物秩序：大量相互作用的组分在适应度地形上自发形成有序结构，复杂性不只是选择的产物。 *边界*：以 NK 模型等理论模型为主，经验检验有限。
- **May (1972)** Will a Large Complex System be Stable?. 证明随机耦合的大型线性系统在组分数量增大时趋于不稳定：复杂生态系统要维持稳定，必须有非随机的结构或约束。 *边界*：线性稳定性分析与随机矩阵假设，不能直接搬用到非线性系统。
- **Mitchell (2009)** Complexity: A guided tour. 复杂系统科学导论：用信息处理、网络、演化与自指等主题串起复杂性研究，并强调涌现、适应与不可预测性是共同线索。 *边界*：教材式综述，部分章节观点截至 2009 年。
- **Rosas et al. (2020)** Reconciling emergences: An information-theoretic approach to identify causal emergence in multivariate data. 用信息论统一若干涌现概念（因果涌现、向下因果等），把涌现分解为协同、冗余等成分，并给出识别因果涌现在多变量数据中的方法。 *边界*：要求可观测到完整变量集并做分布估计，高维系统难直接应用。
- **Simon (1962)** The architecture of complexity. 用『近可分解性』解释复杂性：稳定的复杂系统往往由半独立的子系统按层级装配而成，层级结构让复杂系统能被逐步构造与理解。 *边界*：基于理论论证与类比，不是经验检验。

## 临界、标度与幂律

- **Arcaute et al. (2015)** Constructing cities, deconstructing scaling laws. 用英格兰和威尔士数千种城市边界划分方案检验城市标度律：大多数城市指标随人口近似线性，指数对边界定义高度敏感、只对存在非线性相关的指标稳定；普适的城市标度律未得到证实，具体指数不宜直接用于预测。 *边界*：单一国别（英格兰和威尔士）案例；不能据此否定所有标度发现，但说明具体指数需谨慎。
- **Bak (1996)** How nature works: The science of self-organized criticality. 用自组织临界性解释地震、物种灭绝、股市等看似不同的幂律现象，主张复杂系统会自发停在临界态附近。 *边界*：科普性论述，把大量现象归并入自组织临界性的论证较弱。
- **Bak et al. (1987)** Self-organized criticality: An explanation of the 1/f noise. 提出自组织临界性：沙堆模型在无外部调参下自发演化到临界态，产生幂律分布的雪崩，说明复杂性可以自发出现。 *边界*：沙堆模型的幂律是模型性质，不能直接推出真实系统处于自组织临界。
- **Barabási (2005)** The origin of bursts and heavy tails in human dynamics. 人类行为的时间统计：任务排队模型产生重尾的等待时间分布，说明人类活动不是泊松过程，而是具有突发性。 *边界*：基于电子邮件等特定数据，普适性有争议。
- **Bettencourt et al. (2007)** Growth, innovation, scaling, and the pace of life in cities. 城市标度律：城市规模扩大时，基础设施与面积呈亚线性、社会经济产出与创新呈超线性，多数指标遵循幂律。 *边界*：基于截面数据与特定国家的城市定义，标度系数会随定义变化。
- **Clauset et al. (2009)** Power-Law Distributions in Empirical Data. 给出检验幂律分布的严格流程：极大似然估计、KS 拟合优度、与对数正态和指数等替代分布比较，指出很多声称的幂律经不起检验。 *边界*：只适用于单变量分布，不能替代机制解释。
- **Newman (2005)** Power laws, Pareto distributions and Zipf's law. 综述幂律、Pareto 与 Zipf 定律的来源与性质，讨论优先连接、Yule 过程等生成机制以及拟合时的常见陷阱。 *边界*：偏数学与物理视角，实证检验细节不如 Clauset 等（2009）。
- **Scheffer et al. (2009)** Early-warning signals for critical transitions. 临界转变的早期预警信号：系统接近临界点时恢复速率变慢、方差与自相关升高，可用时间序列监测。 *边界*：预警信号并非充分条件，噪声与季节性等因素会产生假阳性。
- **Scheffer et al. (2012)** Anticipating Critical Transitions. 讨论临界转变的可预测性：不同系统可用不同指标预警，但预测何时跨越阈值仍受随机性与观测尺度限制。 *边界*：综述性文章，未给出通用的预测方法。
- **Sornette (2000)** Critical phenomena in natural sciences: Chaos, fractals, selforganization and disorder: Concepts and tools. 临界现象、混沌、分形、自组织与无序的教科书，系统介绍幂律、标度与临界点的数学工具及其在自然与社会系统中的应用。 *边界*：覆盖面广，部分应用案例（如金融预测）争议较大。
- **West et al. (1997)** A General Model for the Origin of Allometric Scaling Laws in Biology. 用分形运输网络（WBE 模型）解释生物异速标度律：代谢率与体重的 3/4 次幂源于运输网络的分形几何与资源分配。 *边界*：理论推导，后来对部分生物数据的拟合存在争议。

## 图神经网络与复杂系统建模

- **Battaglia et al. (2018)** Relational inductive biases, deep learning, and graph networks. 提出『图网络』框架：把图结构作为关系归纳偏置，统一消息传递与组合泛化，连接深度学习与复杂系统建模。 *边界*：观点性综述，缺少统一基准的实验比较。
- **Cranmer et al. (2020)** Discovering Symbolic Models from Deep Learning with Inductive Biases. 用图网络与符号回归从观测数据中发现物理定律：把神经网络作为先验，自动恢复力定律与哈密顿量等符号表达式。 *边界*：依赖先验归纳偏置，高维噪声数据的适用性待验证。
- **Hamilton et al. (2017)** Inductive Representation Learning on Large Graphs. 提出 GraphSAGE：通过邻居采样与聚合函数归纳式学习节点表示，可推广到训练时未见过的节点与图。 *边界*：邻居采样会丢失部分结构信息；NeurIPS 2017。
- **Kipf & Welling (2016)** Semi-Supervised Classification with Graph Convolutional Networks. 提出图卷积网络（GCN）：用局部一阶近似谱卷积在图上做半监督节点分类，计算复杂度随边数线性增长。 *边界*：经典 GCN 层数浅，过平滑限制了深度；此处为 arXiv 2016 版（ICLR 2017）。
- **Sanchez-Gonzalez et al. (2020)** Learning to Simulate Complex Physics with Graph Networks. 用图网络学习粒子物理模拟器：在保持平移与旋转等对称性的同时预测复杂流体与结构，速度优于传统物理引擎。 *边界*：长时程滚动误差累积，泛化到不同物理条件需验证。
- **Scarselli et al. (2009)** The Graph Neural Network Model. 最早的图神经网络模型：用递归信息传播与不动点迭代学习图结构上的函数，为后续 GNN 奠基。 *边界*：早期模型计算开销大，难以训练深层网络。
- **Veličković et al. (2017)** Graph Attention Networks. 提出图注意力网络（GAT）：用注意力机制为邻居分配权重，不依赖预先指定的图卷积结构即可学习节点表示。 *边界*：注意力权重不一定是可解释的因果重要性；arXiv 2017 版（ICLR 2018）。
- **Wu et al. (2021)** A Comprehensive Survey on Graph Neural Networks. 系统综述 GNN：区分谱方法与空间方法，讨论门控、注意力、池化与自编码器等变体及应用。 *边界*：综述截至 2020 年，未涵盖最新架构。
- **Xu et al. (2018)** How Powerful are Graph Neural Networks?. 用 Weisfeiler-Lehman 测试分析 GNN 的表达能力：消息传递 GNN 的表达力上限等同于 1-WL 测试，多数 GNN 无法区分某些图结构。 *边界*：理论分析假设理想化聚合与可数节点特征；arXiv 2018 版（ICLR 2019）。

## 高阶、多层与时变网络

- **Battiston et al. (2021)** The physics of higher-order interactions in complex systems. 总结高阶相互作用的物理：多体相互作用导致非线性、双稳态与爆炸式转变等现象，是成对网络模型无法预测的。 *边界*：观点综述，实验证据主要集中在特定系统。
- **Battiston et al. (2020)** Networks beyond pairwise interactions: Structure and dynamics. 综述超越成对相互作用的高阶网络：单纯形、超图等结构如何改变网络上的传播、同步与演化动力学，指出成对边不足以刻画群体效应。 *边界*：高阶结构定义与数据重构方法仍在发展中，结论依赖所采用的表示。
- **Bianconi (2021)** Higher-order networks: An introduction to simplicial complexes. 高阶网络教材：用单纯复形与拓扑数据分析刻画多体相互作用，讨论高阶网络的谱、同步与演化。 *边界*：数学门槛高，应用案例有限。
- **De Domenico et al. (2013)** Mathematical Formulation of Multilayer Networks. 提出多层网络（multiplex）的数学形式化，用张量描述层间耦合，并定义多层网络上的扩散与中心性。 *边界*：张量形式在高维时计算困难。
- **Gao et al. (2016)** Universal resilience patterns in complex networks. 提出复杂网络弹性的普适模式：用节点到恢复阈值的有效距离这一维景观预测网络的崩溃与恢复，指出不同网络的弹性可用统一框架刻画。 *边界*：依赖特定动力学与近似，对高度异质或多层网络需谨慎；要点据通识，未核全文。
- **Holme & Saramäki (2012)** Temporal networks. 时序网络综述：边随时间出现或消失会改变传播、同步与级联，静态网络聚合会丢失重要的时间信息。 *边界*：时序数据的统计检验与模型比较仍不成熟。
- **Kivelä et al. (2014)** Multilayer networks. 多层网络的统一框架：把相互连接的多种网络（社交、交通、生物等）表示为多层结构，并给出多层网络的测度与动力学。 *边界*：综述偏形式化，实证数据依赖多层网络的采样方式。
- **Peixoto (2019)** Network Reconstruction and Community Detection from Dynamics. 从动力学观测重构网络并同时做社区检测：把随机块模型与连续时间马尔可夫动力学结合，说明动力学可以反推出潜在结构。 *边界*：假设生成过程符合特定随机块模型与马尔可夫假设。

## 集体行为

- **Bikhchandani et al. (1992)** A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades. 信息 cascade 理论：个体依次观察前人行为并忽略自身信息，理性地跟随大众，导致时尚、文化变迁与集体行为的突然转变。 *边界*：模型依赖顺序行动与同质先验假设。
- **Centola (2010)** The Spread of Behavior in an Online Social Network Experiment. 在线社会网络实验：健康行为在强连接网络中传播更快更广，验证了复杂 contagion 需要多次暴露而非单次接触。 *边界*：单一平台与特定行为，外推到其他行为需谨慎。
- **Centola & Macy (2007)** Complex Contagions and the Weakness of Long Ties. 复杂 contagion：当行为需要多个邻居同时采纳时，长弱连接反而无效，稠密的局部网络与强连接更有利于传播。 *边界*：基于模拟研究，经验检验依赖具体行为。
- **Christakis & Fowler (2007)** The Spread of Obesity in a Large Social Network over 32 Years. 纵向社会网络研究：肥胖在朋友网络中成簇传播，提示行为与社会规范通过社会连接扩散。 *边界*：观察性网络数据存在同质性与共同环境影响，因果推断有争议。
- **Couzin et al. (2002)** Collective Memory and Spatial Sorting in Animal Groups. 用局部规则模型解释动物群体的空间排序与集体记忆：个体只需感知有限邻居即可协调转向与聚集。 *边界*：模型未包含真实动物的感知与学习细节。
- **Granovetter (1978)** Threshold Models of Collective Behavior. 阈值模型：行动参与取决于他人行动的阈值，不同阈值分布会导致从局部骚乱到全面爆发的陡峭转变，解释集体行为的非线性。 *边界*：阈值同质假设与静态模型简化了真实的参与决策。
- **Helbing et al. (2000)** Simulating dynamical features of escape panic. 逃生恐慌模拟：个体在拥挤出口处的从众与加速会把相向流动变成壅塞与踩踏，单个个体的理性行为导致集体灾难。 *边界*：模型参数来自有限实验，真实人群行为更复杂。
- **Reynolds (1987)** Flocks, herds and schools: A distributed behavioral model. 提出 Boids 模型：分离、对齐、聚合三条局部规则就能生成逼真的鸟群与鱼群运动，是群体动画与多主体模拟的经典。 *边界*：计算机图形学论文，规则是设计出来的，不是从生物数据估计的。
- **Salganik et al. (2006)** Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market. 人工文化市场实验：社会影响使流行度分布更不平等且更不可预测，说明集体选择中存在『强者恒强』与偶然性。 *边界*：实验为在线音乐市场，外推到文化市场需谨慎。
- **Vicsek et al. (1995)** Novel Type of Phase Transition in a System of Self-Driven Particles. 提出自驱动粒子模型：个体按邻居平均方向调整运动，噪声下会出现从无序到集体定向运动的相变，解释鸟群与鱼群的集体运动。 *边界*：模型简化为恒定速率与局部平均规则。

## 复杂适应系统与多主体建模

- **Bonabeau (2002)** Agent-based modeling: Methods and techniques for simulating human systems. 综述基于主体的建模：说明个体规则如何生成宏观模式，并讨论 ABM 在交通、经济与组织等领域的优势与局限。 *边界*：综述性文章，未提供模型验证的统一标准。
- **Epstein (1999)** Agent-based computational models and generative social science. 提出『生成社会科学』：社会科学理论应当能生成所解释的宏观现象，ABM 是检验理论能否『长出来』的计算实验室。 *边界*：『生成』不等于经验验证，模型仍需与数据对照。
- **Epstein & Axtell (1996)** Growing Artificial Societies: Social Science from the Bottom Up. Sugarscape 模型：简单的主体规则（觅食、繁殖、交易、斗争）能生成迁徙、财富分布、疾病与贸易等社会宏观模式。 *边界*：模型参数与规则刻意简化，不能直接对应真实社会。
- **Farmer & Foley (2009)** The economy needs agent-based modelling. 主张经济学需要基于主体的建模：金融危机显示代表性主体与均衡模型不足，异质主体与网络结构才能刻画系统性风险。 *边界*：评论文章，未给出完整模型。
- **Holland (1995)** Hidden order: How adaptation builds complexity. 提出复杂适应系统的基本框架：由适应性的『主体』组成，通过规则、信用分配与内部模型产生涌现的宏观秩序。 *边界*：概念框架，缺少形式化定理与经验检验。
- **Miller & Page (2007)** Complex adaptive systems: An introduction to computational models of social life. 复杂适应系统教科书：用计算模型（元胞自动机、网络、遗传算法等）理解社会生活中的适应、涌现与复杂性。 *边界*：偏概念与方法介绍，定量分析不深。
- **Schelling (1971)** Dynamic models of segregation. 谢林隔离模型：即使个体只偏好少量同类邻居，局部互动也会导致高度隔离的宏观格局，说明微观偏好与宏观结果之间并非直观对应。 *边界*：格子上的极简模型，不能直接用于政策预测。
- **Tesfatsion (2006)** Agent-Based Computational Economics: A Constructive Approach to Economic Theory. 综述基于主体的计算经济学（ACE）：把经济视为由异质、适应的主体组成的演化系统，用计算实验研究市场与制度。 *边界*：章节性综述，ACE 与主流经济学的对话仍在进行。
- **Wilensky & Rand (2015)** An introduction to agent-based modeling: Modeling natural, social, and engineered complex systems with NetLogo. 基于 NetLogo 的 ABM 教材：从个体规则、涌现到模型验证，覆盖自然、社会与工程系统。 *边界*：以教学与 NetLogo 实现为主，理论深度有限。

## 复杂性测度与信息论

- **Crutchfield & Young (1989)** Inferring statistical complexity. 提出统计复杂度：从观测序列的递归结构中重建最小动力学模型（因果状态），用其信息量刻画系统的结构化复杂性，与熵和维数互补。 *边界*：需要从数据推断生成过程，有限数据下估计困难。
- **Grassberger (1986)** Toward a quantitative theory of self-generated complexity. 提出自生成复杂性的定量纲领：用系统自身产生的序列中可预测的结构信息来刻画复杂度，区别于单纯的随机性。 *边界*：要点据通识，未核全文；后续测量方法不统一。
- **Hoel et al. (2013)** Quantifying causal emergence shows that macro can beat micro. 有效信息（effective information）作为因果涌现的度量：宏观粗粒化后的有效信息可以超过微观，支撑『宏观因果优于微观』。 *边界*：测度依赖状态空间的粗粒化选择与干预分布。
- **Kolmogorov (1968)** Three approaches to the quantitative definition of information. 算法复杂度：一个对象的复杂度定义为其最短描述程序的长度，把『复杂』与不可压缩性联系起来。 *边界*：不可计算且依赖描述语言；此处为 1968 年英文转载，原文 1965 年刊于 Problems of Information Transmission。
- **Li & Vitányi (2008)** An introduction to Kolmogorov complexity and its applications. Kolmogorov 复杂度的标准教科书：从算法信息论到不可计算性、随机性与推论，覆盖理论与应用。 *边界*：数学性强，实际应用需注意可计算近似。
- **Lloyd (2001)** Measures of complexity: A nonexhaustive list. 给出复杂性测度的非穷尽列表：信息熵、算法复杂度、有效复杂度、逻辑深度、热力学复杂度等，说明『复杂性』没有单一含义。 *边界*：短文清单，未深入比较各测度的性质。
- **Prokopenko et al. (2009)** An information‐theoretic primer on complexity, self‐organization, and emergence. 信息论入门综述：用熵、互信息、条件熵等概念统一解释复杂性、自组织与涌现，并梳理相关测度。 *边界*：综述性文章，对测度的实证比较有限。
- **Shannon (1948)** A Mathematical Theory of Communication. 信息论奠基：用熵刻画信息量，提出信道容量与编码定理，为复杂性的信息论度量提供了基础。 *边界*：熵度量的是不确定性与平均信息量，不是『复杂性』本身。
- **Tononi et al. (1998)** Complexity and coherency: integrating information in the brain. 讨论复杂性与相干性：把大脑的整合信息与复杂性度量联系起来，区分分化与整合两个维度。 *边界*：理论性文章，经验支持有限。
- **Tononi et al. (1994)** A measure for brain complexity: Relating functional segregation and integration in the nervous system. 提出脑复杂性测度：用神经网络中信息在子集间的整合与分化来刻画功能分离与整合的平衡。 *边界*：依赖对神经系统的模型化与粗粒化尺度。

## 混沌、分形与非线性动力学

- **Feigenbaum (1978)** Quantitative universality for a class of nonlinear transformations. 发现倍周期分岔到混沌的普适常数与标度律：不同非线性系统的倍周期级联遵循相同的数值规律。 *边界*：适用范围限于单峰映射的倍周期路线。
- **Grassberger & Procaccia (1983)** Measuring the strangeness of strange attractors. 提出从时间序列估计吸引子关联维数的算法，使混沌与分形维数的经验测量变得可行。 *边界*：需要足够长的低噪声时间序列，参数选择影响估计。
- **Lorenz (1963)** Deterministic Nonperiodic Flow. 发现确定性混沌：简单的大气对流三变量模型对初值极度敏感，长期行为非周期且不可预测，动摇了长期天气预报的确定性幻想。 *边界*：模型高度简化，不是真实大气的定量模型。
- **Mandelbrot (1967)** How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension. 用分形维数处理海岸线长度：测量尺度越小，海岸线表观长度越长，说明自然边界具有统计自相似性。 *边界*：只讨论海岸线这一例子，未覆盖一般分形。
- **Mandelbrot (1982)** The fractal geometry of nature. 系统阐述分形几何：海岸线、山脉、云与血管等自然结构具有自相似性与分形维数，欧氏几何无法描述。 *边界*：书中部分自然分形的解释是启发性的，不是严格统计检验。
- **May (1976)** Simple mathematical models with very complicated dynamics. 逻辑斯蒂映射：看似简单的非线性迭代能产生稳定点、倍周期分岔与混沌，说明简单规则也能产生极其复杂的动力学。 *边界*：极简模型，不能直接套用到真实种群。
- **Ott (2002)** Chaos in Dynamical Systems. 混沌动力学教材：系统介绍混沌吸引子、Lyapunov 指数、分形维数与混沌控制，强调物理系统中的应用。 *边界*：数学推导较多，需要微分方程与动力系统基础。
- **Ruelle & Takens (1971)** On the nature of turbulence. 提出湍流的奇怪吸引子图景：流体湍流可视为相空间中具有分形结构的吸引子上的混沌运动，而非完全随机。 *边界*：概念性论文，未给出可直接拟合的模型。
- **Strogatz (2003)** Sync: The emerging science of spontaneous order. 讲述同步现象的历史与科学：从惠更斯摆钟到萤火虫、心脏起搏细胞与社交网络，说明耦合振子自发同步是自然界与人类社会的普遍现象。 *边界*：科普著作，不能替代严格的模型分析。
- **Strogatz (2015)** Nonlinear dynamics and chaos: With applications to physics, biology, chemistry, and engineering. 非线性动力学的标准教科书：覆盖一维流、分岔、极限环、混沌、分形与同步，强调几何直观与实际应用。 *边界*：偏入门到研究生课程，未覆盖高维与随机动力学前沿。

## 研究范式综述

- **Robins et al. (2007)** An introduction to exponential random graph (p*) models for social networks. ERGM（指数随机图模型，p* 模型）的方法导论：把网络结构的理论假设写成局部构型（如互惠、传递、度分布）的统计模型，用最大伪似然等方法拟合观测网络，并解释参数与模型拟合。 *边界*：面向社会网络的方法导论；ERGM 依赖模型设定与拟合收敛，参数显著不等于因果效应，退化与拟合失败在实际数据中常见。
- **Squartini & Garlaschelli (2017)** Maximum-Entropy Networks: Pattern Detection, Network Reconstruction and Graph Combinatorics. 最大熵网络短著：以最大熵原理系统构造零模型，用于模式检测、网络重构与图组合计数，说明在给定约束（如度序列、强度）下最随机的网络如何作为统计基准。 *边界*：零模型结论依赖约束的选择与设定；它是统计基准而非生成机制，不能把「符合最大熵零模型」当作因果解释。

