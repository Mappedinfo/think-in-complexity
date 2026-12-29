# Network science: The basic vocabulary of networks, their measures, and what they can answer

Read this when answering questions such as “can this system be turned into a network”, “is the degree distribution scale-free”, “who are the key nodes”, “are there communities”, and “how should I read this network diagram”.
For dynamics on networks (synchronization, contagion, cascades, evolutionary games) read `network-dynamics.md`; for higher-order, multilayer, and temporal networks read `higher-order-networks.md`;
for the details of power-law and scaling tests read `criticality-and-scaling.md`.

## Core claims

1. **A network is a modeling choice, not an intrinsic property of the system: first write down the nodes, edges, boundary, and time window.** Newman (2003) places network measurement, random graph models, degree distributions, and community structure in one framework, and the textbook of Barabási (2016) takes “structure determines function” as its main thread. For the same system, building networks from collaboration, citation, comorbidity, or communication relations yields different structures and different conclusions — “who is connected to whom” is itself part of the question. In practice: any network analysis should first report the node and edge definitions, direction, weights, whether binarized, and the time window; edges in papers are often what remains after thresholding [Experience]. (Disciplinary consensus)

2. **Real networks resemble neither random graphs nor regular lattices: the small world (high clustering + short average path) is a ubiquitous structure.** The regular lattice model of Watts & Strogatz (1998) shows that adding a small amount of random rewiring yields both a high clustering coefficient and a short average path, explaining a structural combination common from social networks to neural networks. The common belief it overturned is that “high clustering” and “short paths” are incompatible. Boundary: the model is artificially constructed and does not explain how real networks form. In practice: when reporting clustering and path length, compare with a random graph of the same size; average path length is meaningful only in a connected graph (or within the largest connected component) [Experience]. (Disciplinary consensus)

3. **The degree distribution is the first diagnostic: heavy tails do not imply scale-free, and still less a power law.** In the preferential attachment model of Barabási & Albert (1999), new nodes connect to old nodes in proportion to degree, generating a power-law degree distribution; Albert & Barabási (2002) review degree distributions, clustering, correlations, and the giant connected component. But preferential attachment is only one possible mechanism, and the degree distributions of many real networks are not strictly power-law; testing a power law requires maximum likelihood estimation, a goodness-of-fit test, and comparison with alternative distributions such as lognormal and exponential (Clauset et al., 2009), and fitting itself has many pitfalls (Newman, 2005). In practice: do not summarize a heavy tail with the “average degree”; first check whether the tail has enough samples. (Heavy tails are consensus; the ubiquity of “scale-free” is contested)

4. **Structure is a set of metrics, not a single score: report clustering, assortativity, path length, and degree correlations together, each with a null model.** The clustering coefficient measures how much “neighbors are also connected”, average path length measures “typical distance” (Watts & Strogatz, 1998); assortativity measures whether high-degree nodes tend to connect to high-degree nodes, and degree correlations affect contagion and robustness (Newman, 2003; Albert & Barabási, 2002). Empirically, social networks tend to be assortative while technological and biological networks tend to be disassortative (Newman, 2003) — this is a trend, not a law, and citations should be tied to a specific dataset. In practice: only a set of baseline metrics plus a degree-preserving randomized network can establish that a metric is “high”. (Disciplinary consensus)

5. **Centrality comes in several flavors that measure four different things.** Freeman (1978) turned centrality into operational measures: degree centrality measures the number of connections, closeness centrality measures distance to other nodes, betweenness centrality measures how many shortest paths pass through a node (broker position); eigenvector centrality measures “how important the neighbors are” (Newman, 2010). The common belief it overturned is that “the most important node is the one with the highest degree”. In practice: first define what “important” means — spreading fast (closeness), stuck at a bottleneck (betweenness), many connections (degree), close to the core (eigenvector) — then choose the metric. Boundary: centrality only describes structural position and does not directly infer power or influence (Freeman, 1978). (Disciplinary consensus)

6. **Community structure is real, but “community” has no unique definition and algorithm output is not truth.** The edge betweenness algorithm of Girvan & Newman (2002) reveals community boundaries by progressively removing the edges with the highest betweenness; the review of Fortunato (2010) systematically compares modularity, spectral methods, statistical inference, and other approaches, and points out the ambiguity of community definitions and the difficulty of evaluation. Implication: different algorithms and different resolutions give different partitions, and modularity-based methods suffer from a resolution problem (discussed in the review of Fortunato, 2010). In practice: use multiple algorithms and multiple resolutions, compare with null models, and report the stability of partitions; treat a partition as an exploratory result, not a fact. (Consensus + methodological debate)

7. **Null models are the reference frame for every network conclusion: without a null model, a metric means nothing.** The configuration model preserves the degree sequence and rewires randomly, and is used to test whether clustering, assortativity, and motifs exceed random expectation; random graphs and random graphs with arbitrary degree distributions are treated uniformly in the framework of Newman (2003), and Newman (2010) gives the standard treatment. In practice: compare clustering against a random network with the same degree sequence; compare communities against a stochastic block model or degree-preserving randomization; the significance of motifs is likewise judged against randomized networks (disciplinary common knowledge). The choice of null model changes what “significant” means — what is preserved and what is shuffled is the key [Experience]. (Methodological consensus)

8. **Network visualization and statistical traps: layouts create clusters, and sampling creates hubs.** Force-directed layouts place highly connected nodes in the center, so cliques and cores in a figure may be artifacts of the algorithm [Experience]; observed networks commonly have missing edges, sampling bias, and boundary truncation, so estimates of degree and paths deviate systematically [Experience]; with finite samples, tail estimates of degree distributions are especially unstable (Clauset et al., 2009). In practice: use visualization only to spot anomalies, not to draw conclusions; base key judgments on statistics plus null models; run sensitivity analyses for sampling and missing edges first. (Methodological consensus + experience)

9. **Static snapshots lose information: temporal, multilayer, and higher-order structure change conclusions.** Aggregating edges that appear or disappear over time into a static network loses temporal information about contagion and cascades (Holme & Saramäki, 2012); collapsing multiple relations into one layer loses interlayer coupling (Kivelä et al., 2014); pairwise edges are insufficient to characterize interactions among three or more individuals (Battiston et al., 2020). In practice: first ask whether the data have timestamps, whether there are multiple relations, and whether interactions happen at the individual or group level; if so, upgrade to the corresponding representation (see `higher-order-networks.md`). (Disciplinary consensus)

## How to use this when giving advice

**Analyzing an unfamiliar network (standard workflow)**
- Start with a data audit: node and edge definitions, direction, weights, self-loops, duplicate edges, missing data, time window [Experience].
- Basic profile: number of nodes, number of edges, average degree, degree distribution and its tail, connected components, clustering, average path length, assortativity (Newman, 2003; Newman, 2010).
- Pair every structural conclusion with a null model: a degree-preserving randomized network (Newman, 2003; Newman, 2010).
- When the degree distribution is heavy-tailed: use maximum likelihood estimation, goodness of fit, and comparison with alternative distributions, and report the lower bound and sample size (Clauset et al., 2009).
- Use plots only to spot anomalies; base key conclusions on statistics (Newman, 2010) [Experience].

**Answering “who is the most critical node”**
- First ask what “critical” means, then choose the centrality: many connections (degree), close to the whole network (closeness), sitting on shortest paths (betweenness), connected to important nodes (eigenvector) (Freeman, 1978; Newman, 2010).
- Look at several metrics together: high degree with low betweenness is a “star”, high betweenness with low degree is a “bridge” [Experience]; when they diverge, explain the structural meaning.
- Boundary: centrality only indicates position, not influence; to talk about influence you must first define the dynamical process (contagion, cascades) (Freeman, 1978).
- In heavy-tailed networks, the highest-degree node may be an artifact of definition or sampling; check the degree estimate and data source first [Experience].

**Answering “is this network scale-free / is the long tail of the degree distribution real”**
- Do not judge from a log-log plot (Clauset et al., 2009; Newman, 2005).
- Follow the procedure of Clauset et al. (2009): estimate the exponent by maximum likelihood, choose the lower bound, run a KS goodness-of-fit test, and compare with alternative distributions such as lognormal and exponential.
- Be explicit: even a good power-law fit is only a description of the distribution, not a mechanistic explanation (Clauset et al., 2009); the mechanism may be preferential attachment (Barabási & Albert, 1999), or something else.
- If the data are truncated or degrees have an upper limit, explain the effect on tail inference [Experience].

**Answering “does this network have communities / can it be partitioned by community”**
- First give an operational definition of community (dense within groups, sparse between groups) (Girvan & Newman, 2002; Fortunato, 2010).
- Compare multiple algorithms and multiple resolutions; report modularity and partition stability; compare against degree-preserving null models (Fortunato, 2010; Newman, 2003).
- A community partition is an exploratory tool for generating hypotheses; do not treat the partition directly as real boundaries (such as administrative regions or disciplines) (Fortunato, 2010) [Experience].

**Reading a network analysis paper / reviewing**
- Check network construction: are node and edge definitions, boundaries, sampling, and time window stated clearly (Newman, 2010).
- Check null models and significance: are clustering, communities, and motifs compared against randomized networks (Newman, 2003).
- Check power laws: is there maximum likelihood estimation and comparison with alternative distributions (Clauset et al., 2009).
- Check centrality: which one is used, and is it treated as influence (Freeman, 1978).
- Check dynamic claims: are conclusions from a static snapshot presented as conclusions about a temporal process (Holme & Saramäki, 2012).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| A degree distribution that looks like a straight line on a log-log plot is scale-free | Requires maximum likelihood estimation, goodness of fit, and comparison with alternative distributions; a straight line is not a criterion | (Clauset et al., 2009; Newman, 2005) |
| Scale-free networks are ubiquitous; most networks are | Many real networks are not strictly power-law; preferential attachment is only one mechanism | (Barabási & Albert, 1999; Clauset et al., 2009) |
| The highest-degree node is the most important node | Centrality comes in several kinds measuring different positions; high degree is not brokerage or influence | (Freeman, 1978; Newman, 2010) |
| If a network diagram shows several clumps, there are communities | Layout algorithms create visual clusters; the definition of community and the partition itself are ambiguous | (Fortunato, 2010; Girvan & Newman, 2002) |
| A high clustering coefficient means the network is modular and structured | Only comparison with a degree-preserving randomized network shows whether it is really high | (Watts & Strogatz, 1998; Newman, 2003) |
| A small world just means short average paths — six degrees of separation for everyone | A small world is high clustering + short paths; in disconnected networks paths are defined only within the giant component | (Watts & Strogatz, 1998) |
| Scale-free networks are either very robust or very fragile | Robust to random failures, fragile to targeted attacks; depends on the attack model | (Albert et al., 2000) |
| If two nodes are strongly connected, they influence each other | Structural position is not causation; assortativity can arise from shared environment or selection | (Christakis & Fowler, 2007; Freeman, 1978) |
| Friendship, collaboration, citation, and other relations can simply be merged into one network | Multilayer structure has interlayer coupling; merging loses information | (Kivelä et al., 2014; De Domenico et al., 2013) |
| Collapsing edges from all time points into one static network is enough | Aggregation loses temporal information, and conclusions about contagion and cascades may change | (Holme & Saramäki, 2012) |
| If the network diagram looks like the figures in papers, the structure is like that | Layout, thresholding, and sampling all shape the figure; looking at a figure cannot replace statistics | (disciplinary common knowledge; Clauset et al., 2009) |
| The average degree summarizes how connected a network is | The shape of the degree distribution (especially the tail) is often more important than the mean | (Newman, 2003; Barabási, 2016) |

## Controversies and frontier

- **Is scale-free ubiquitous, and are degree distributions truly power-law?** (contested): The preferential attachment model of Barabási & Albert (1999) provides a mechanism; the systematic tests of Clauset et al. (2009) show that many claimed power laws do not survive comparison with alternative distributions. The current defensible position: heavy tails are common, strict power laws must be tested, and mechanisms can be diverse.
- **Ambiguity of community definitions and statistical significance of partitions** (contested): The review of Fortunato (2010) notes difficulties in community definition, algorithm evaluation, and significance testing; the resolution problem of modularity-based methods and the debate over whether “communities are just random fluctuations” continue.
- **Formation mechanisms of small-world structure** (frontier): Watts & Strogatz (1998) is an artificially constructed model and does not explain how real networks form; mechanisms such as evolution, geometric constraints, and optimization remain unsettled.
- **Assortativity and causation in observed networks** (contested): Conclusions about “contagion” in social networks must rule out homophily and shared environment (Christakis & Fowler, 2007); a structure observed at a single point in time cannot be given a causal interpretation directly.
- **Measures for higher-order, multilayer, and temporal networks are not yet standardized** (frontier): Different representations may lead to different conclusions (Battiston et al., 2020; Kivelä et al., 2014).

## Citation boundaries

- Watts & Strogatz (1998): an artificial model of a regular lattice plus a small amount of rewiring; it does not explain how real networks form, and cannot be used to prove that some real network “is a small world”.
- Barabási & Albert (1999): preferential attachment is only one possible mechanism; the degree distributions of many real networks are not strictly power-law.
- Albert & Barabási (2002): the review covers work up to 2002 and does not include later advances in higher-order and multilayer networks.
- Newman (2003): mainly a physics and graph-theory perspective, leaning theoretical.
- Newman (2010): leans toward mathematical derivation and physical models, with few empirical cases.
- Barabási (2016): some historical and case narratives carry the author's personal stance.
- Boccaletti et al. (2006): an early review that does not include higher-order and multilayer networks.
- Fortunato (2010): the discussion of algorithms and evaluation builds on work before 2010.
- Girvan & Newman (2002): computationally expensive; the community partition depends on the stopping criterion for edge removal.
- Freeman (1978): only describes structural position and does not directly infer power or influence.
- Albert et al. (2000): based on static topology and idealized attack models; does not consider load redistribution and recovery.
- Clauset et al. (2009): applies only to univariate distributions and cannot replace mechanistic explanation.
- Newman (2005): a mathematical and physical perspective; empirical test details are less thorough than in Clauset et al. (2009).
- Kivelä et al. (2014): leans formal; empirical conclusions depend on the sampling of multilayer networks; Holme & Saramäki (2012): statistical tests and model comparison for temporal data are still immature.
- Motifs, null models, network layouts: this table has no corresponding claim cards; related techniques are given as disciplinary common knowledge, and specific numbers and conclusions should be verified before citation.
