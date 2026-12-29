# Beyond pairwise edges: What higher-order, multilayer, temporal, and reconstructed networks change

Use this when answering questions such as “is a pairwise network model too simplistic”, “how do you model multilayer / interdependent networks”, “can I just aggregate time away”, “can I infer a network from time series”, and “is there a general law of network resilience”.
Read it when the user's data involve simultaneous interactions among multiple people, multiple overlapping relations, or timestamped contacts, or when the user wants to do network reconstruction.
Basic pairwise network measures are in `network-science.md`; spreading / synchronization / cascades on networks are in `network-dynamics.md`.

## Core claims

1. **Pairwise edges are a simplification, not a fact: interactions among three or more agents produce phenomena that pairwise models cannot predict.** Battiston et al. (2020) review how higher-order structures such as simplicial complexes and hypergraphs change spreading, synchronization, and evolutionary dynamics, noting that pairwise edges cannot capture group effects. Battiston et al. (2021) further summarize: many-body interactions lead to nonlinearity, bistability, and explosive transitions that pairwise network models cannot predict. Evidence strength: mainly reviews and physical models; experimental evidence is concentrated in specific systems. **When the mechanism involves group norms, multi-person collaboration, or simultaneous exposure, first ask whether a pairwise representation is enough.**

2. **“Higher-order” is not “a bigger network”: it requires new mathematical representations, and choosing a representation means choosing assumptions.** Common representations are simplicial complexes and hypergraphs; simplicial complexes can be combined with topological data analysis to characterize many-body interactions and high-dimensional structure (Bianconi, 2021). Different representations encode a “single three-person interaction” differently (Battiston et al., 2020). Evidence strength: textbook and review; methods are still developing.

3. **Higher-order interactions can change the type of phase transition: from a continuous transition to an explosive / first-order transition, accompanied by bistability and hysteresis.** Battiston et al. (2021) summarize how the nonlinearity of many-body interactions makes synchronization, spreading, and other processes exhibit abrupt changes absent from pairwise models. **The consequence is practical: the system may be harder to warn about, harder to recover, and harder to extrapolate with pairwise models.** Evidence strength: mainly theory and simulation; experimental evidence is concentrated in specific systems (preliminary).

4. **A multilayer network is not “the average of several single-layer networks”: interlayer coupling and multilayer measures must be defined separately.** Kivelä et al. (2014) provide a unified framework for multilayer networks, representing multiple interconnected networks (social, transport, biological, etc.) as multilayer structures and defining multilayer measures and dynamics. De Domenico et al. (2013) formalize interlayer coupling in multiplex networks with tensors and define diffusion and centrality on multilayer networks. **Without saying what the layers are and what the coupling is, conclusions about multilayer networks cannot be compared.** Evidence strength: consensus on formal frameworks; empirical results depend on sampling.

5. **Stack interdependent layers together and risks amplify each other: failures can propagate recursively and cause sudden collapse.** The interdependent network model of Buldyrev et al. (2010) shows that interlayer coupling turns the continuous transition of single-layer percolation into a first-order abrupt collapse. **The robustness of a multilayer system cannot be derived by summing the robustness of its layers.** Evidence strength: model theory; coupling patterns and failure rules are simplified.

6. **Temporal networks: aggregating edges into a static graph erases “when it happened” and thereby changes conclusions about spreading, synchronization, and cascades.** Holme & Saramäki (2012) review how edges appearing and disappearing over time change these processes, and how static aggregation loses important temporal information. Evidence strength: review consensus; statistical tests and model comparison for temporal data are still immature.

7. **Inferring network structure from dynamical observations is feasible, but not unique, and strongly dependent on the generative model.** Peixoto (2019) combines stochastic block models with continuous-time Markov dynamics to jointly reconstruct the network and perform community detection from dynamical observations, showing that dynamics can reveal latent structure; the premise is that the generative process conforms to a specific stochastic block model and Markov assumptions. Evidence strength: methodological frontier (preliminary); reliability remains to be tested when observations are incomplete.

8. **Network resilience has a low-dimensional “landscape” characterization: use each node's effective distance to the recovery threshold to predict collapse and recovery.** Gao et al. (2016) use a one-dimensional landscape to characterize the resilience of different networks in a unified way, but it relies on specific dynamics and approximations and should be used cautiously for highly heterogeneous or multilayer networks. Evidence strength: preliminary / contested; the key point rests on general knowledge and the full text was not checked, so cite conservatively.

## How to use this when giving advice

**First decide: is higher-order / multilayer / temporal really needed?**
- Is the mechanism behind missing or clustering effects the simultaneous action of three or more agents (group norms, multi-person collaboration, simultaneous exposure)? Only if yes, consider higher-order (Battiston et al., 2020; Battiston et al., 2021).
- Can multiple relations (online/offline, transport/power, different layers) be merged into one type of edge? If not, use multilayer (Kivelä et al., 2014).
- Do edges have explicit appearance times, durations, and ordering? If yes, use temporal (Holme & Saramäki, 2012).
- [Experience] Start with the simplest pairwise static baseline, then ask what higher-order / multilayer / temporal models explain additionally; if there is no gain, do not add them.

**Constructing higher-order representations**
- Make explicit how a “group interaction” is encoded: one hyperedge, one simplex, or multiple pairwise edges? [Experience] Different encodings can produce different results (Battiston et al., 2020).
- When using simplicial complexes, note their requirements on subsets; use topological data analysis to examine high-dimensional structure (Bianconi, 2021).
- Acknowledge data sparsity and reconstruction error: definitions and reconstruction methods for higher-order structure are still developing, and conclusions depend on the representation (Battiston et al., 2020).
- [Experience] Report the gain of higher-order terms over pairwise terms (e.g., goodness of fit or prediction error), rather than just saying “higher order is more realistic”.

**Multilayer network analysis**
- First state whether the node sets of each layer are identical (multiplex) and the direction / strength of interlayer coupling (De Domenico et al., 2013; Kivelä et al., 2014).
- Report within-layer measures and multilayer measures separately; do not simply average single-layer centralities to substitute for multilayer centrality [Experience].
- High-dimensional tensor formulations are computationally demanding; reduce dimensionality, sample, or block when the number of layers or nodes is large (De Domenico et al., 2013).
- For failure analysis, use recursive failure models, not single-layer percolation threshold approximations (Buldyrev et al., 2010).

**Temporal networks**
- Keep the event list (timestamp, source, target, duration); do not aggregate into a static graph first (Holme & Saramäki, 2012).
- Report the time window, aggregation method, and null model; compare conclusions across multiple time scales [Experience].
- If a conclusion holds only on the aggregated graph, say so explicitly; temporal tests and model comparisons are still immature (Holme & Saramäki, 2012).
- [Experience] Check whether the sampling interval is shorter than the inter-event interval; severe undersampling can create spurious temporal structure.

**Network reconstruction**
- First clarify what the observations are: node state time series, spreading events, or cascade records; the missingness mechanism determines identifiability [Experience].
- Use statistical inference with a generative model (stochastic block model + continuous-time Markov), not just correlations or mutual information to wire edges (Peixoto, 2019).
- Report model assumptions, uncertainty, and held-out predictions; do not treat the reconstructed network as the true network for computing centrality / key nodes [Experience].
- Rerun with a different dynamical assumption or initial condition and check whether the reconstruction is stable [Experience].

**Resilience assessment**
- Use effective distance / low-dimensional landscape for rapid screening, but recalibrate on your own dynamics; use cautiously for heterogeneous or multilayer networks (Gao et al., 2016).
- First define what the “recovery threshold” refers to (function, connectivity, or load); different dynamics have different thresholds [Experience].
- Compare with simulations or perturbation experiments; do not treat universal patterns as laws (Gao et al., 2016).

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| All interactions can be reduced to pairwise edges | Group effects, simultaneous exposure, etc. need higher-order representations; pairwise models miss new phenomena | (Battiston et al., 2020; Battiston et al., 2021) |
| Higher-order networks are just “more complex graphs” | They need new representations such as simplicial complexes / hypergraphs and topological tools; choosing a representation is choosing assumptions | (Bianconi, 2021; Battiston et al., 2020) |
| Higher-order effects are just small corrections | They can change the type of phase transition, producing explosive transitions and bistability | (Battiston et al., 2021) |
| A multilayer network's measures are just the average of each layer's measures | Interlayer coupling and multilayer measures must be redefined | (Kivelä et al., 2014; De Domenico et al., 2013) |
| The robustness of a multilayer system equals the sum of its layers' robustness | Interdependence amplifies failures recursively, producing sudden collapse | (Buldyrev et al., 2010) |
| Aggregating time does not affect conclusions | Temporality changes spreading, synchronization, and cascades; aggregation loses information | (Holme & Saramäki, 2012) |
| Time series can uniquely reconstruct a network | Reconstruction depends on a stochastic block model and Markov assumptions; not unique | (Peixoto, 2019) |
| Network resilience has a universal law | The low-dimensional landscape depends on specific dynamics and approximations | (Gao et al., 2016) |
| Early network reviews already covered higher-order networks | Early reviews did not cover higher-order and multilayer networks | (Boccaletti et al., 2006; Albert & Barabási, 2002) |
| With enough data, higher-order structure can surely be estimated accurately | Definitions and reconstruction methods are still developing; conclusions depend on the representation | (Battiston et al., 2020) |

## Controversies and frontier

- **How common higher-order interactions really are** (contested): Battiston et al. (2020, 2021) provide theoretical and modeling evidence, but experimental evidence is concentrated in specific systems; there is no unified criterion for which phenomena in real systems require higher-order models and which are adequately captured by pairwise models.
- **Benchmarking higher-order against pairwise models** (frontier, preliminary): different representations (simplicial complexes vs. hypergraphs) and different reconstruction methods yield different conclusions (Battiston et al., 2020); there is no unified benchmark; when citing “higher-order models are better”, check what was compared.
- **Higher-order interactions and phase transitions** (frontier): Battiston et al. (2021) summarize explosive transitions and bistability; observational evidence for these phenomena in real systems is still accumulating.
- **Identifiability of network reconstruction** (frontier): the reconstruction of Peixoto (2019) relies on a specific stochastic block model and Markov assumptions; when the real dynamics are unknown and observations are incomplete, whether reconstruction is unique and robust remains contested.
- **Universal patterns of resilience**: Gao et al. (2016) propose a unified landscape framework, but it relies on specific dynamics and approximations; whether it holds for highly heterogeneous or multilayer networks is contested. This key point rests on general knowledge and the full text was not checked; cite conservatively.
- **Computational feasibility of multilayer networks**: the tensor formulation of De Domenico et al. (2013) is computationally difficult at high dimensions; the scalability of multilayer measures and dynamics is still developing.
- **Statistical inference for temporal networks** (frontier): Holme & Saramäki (2012) note that statistical tests and model comparisons for temporal data are still immature.

## Citation boundaries

- Battiston et al. (2021): a perspective review; experimental evidence is concentrated in specific systems; not evidence that “all systems have explosive transitions”.
- Battiston et al. (2020): definitions and data reconstruction methods for higher-order structure are still developing; conclusions depend on the representation used.
- Bianconi (2021): high mathematical threshold, limited application cases; suitable as a formal introduction, does not provide empirical criteria.
- De Domenico et al. (2013): tensor formulations are computationally difficult at high dimensions; the interlayer coupling form of multiplex networks is a modeling choice.
- Kivelä et al. (2014): the review is formal in orientation; empirical conclusions depend on how multilayer networks are sampled.
- Holme & Saramäki (2012): statistical tests and model comparisons for temporal data are still immature; aggregation losing information does not mean all conclusions change.
- Peixoto (2019): assumes the generative process conforms to a specific stochastic block model and Markov assumptions; cannot guarantee unique reconstruction from real data.
- Gao et al. (2016): relies on specific dynamics and approximations; highly heterogeneous or multilayer networks require caution; the key point rests on general knowledge and the full text was not checked.
- Buldyrev et al. (2010): simplifies coupling patterns and failure propagation rules.
- Boccaletti et al. (2006), Albert & Barabási (2002): early reviews that do not include higher-order and multilayer networks; do not use them to support higher-order claims.
