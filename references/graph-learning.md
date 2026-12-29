# Graph learning: What graph neural networks can learn and what they cannot guarantee

Read this when answering questions such as “should I use a GNN”, “how do I choose between GCN, GAT, and GraphSAGE”, “can a GNN serve as a physics simulator / discover dynamics”, and “why does it blur once deep and collapse once off the training distribution”.
Read it when a user is doing node/link/graph-level prediction on graphs, using graph networks for scientific simulation, or reviewing an article on “GNNs + complex systems”.
The statistics and null models of graphs are in `network-science.md`; network reconstruction and higher-order representation are in `higher-order-networks.md`.

## Core claims

1. **The key to GNNs (graph neural networks) is not “deeper” but treating relations as an inductive bias: message passing among neighbors.** Scarselli et al. (2009), the earliest graph neural network, learns functions on graphs with recursive information propagation and fixed-point iteration; the “graph network” framework of Battaglia et al. (2018) treats graph structure as a relational inductive bias, unifying message passing and combinatorial generalization. **So “the data are a network and the system is complex” is not a reason to use a GNN; first ask whether the relations actually carry the information needed for prediction.**

2. **The three mainstream families differ substantially in “how neighbors are aggregated” and “whether they can generalize to new nodes”.** GCN (graph convolutional network) uses a localized first-order approximation of spectral convolution for semi-supervised node classification, with computational complexity growing linearly in the number of edges (Kipf & Welling, 2016); GAT (graph attention network) uses attention to assign weights to neighbors and does not depend on a pre-specified graph convolution structure (Veličković et al., 2017); GraphSAGE does inductive learning through neighbor sampling and aggregation functions, and can generalize to nodes and graphs not seen during training (Hamilton et al., 2017). Wu et al. (2021) divide such methods into spectral methods and spatial methods, and review variants such as gating, attention, pooling, and autoencoders.

3. **Message-passing GNNs have a hard ceiling on expressivity: theoretically no more than the 1-WL test.** Xu et al. (2018) analyze GNN expressivity with the Weisfeiler-Lehman test: the ceiling of message-passing GNNs equals the 1-WL test, and some graphs with different structures cannot be distinguished. **Structure discrimination problems cannot be solved by simply adding layers or width; when you need to distinguish structures that 1-WL cannot, change the representation or the architecture.** When the relation itself is many-body, a pairwise graph may be insufficient — the higher-order network review notes that pairwise edges cannot capture group effects (Battiston et al., 2020).

4. **“Deep” is not a virtue of GNNs: over-smoothing limits the number of layers.** Classic GCNs have few layers, and over-smoothing limits depth (Kipf & Welling, 2016). [Experience] Effective configurations are mostly shallow; to go deeper you need designs such as skip connections and normalization, and even then gains are not guaranteed.

5. **GNNs can learn physical simulation, but what they learn is the “next state”, not physical laws.** Sanchez-Gonzalez et al. (2020) use graph networks to learn a particle physics simulator that predicts complex fluids and structures while preserving symmetries such as translation and rotation, and is faster than traditional physics engines; the boundaries are accumulation of long-horizon rollout error and the need to verify generalization to different physical conditions. Cranmer et al. (2020) combine graph network priors with symbolic regression to recover symbolic expressions such as force laws and Hamiltonians from data; this relies on prior inductive bias, and applicability to high-dimensional noisy data remains to be verified. **“Can roll out predictions” and “discovered a law” are two different achievements.**

6. **“Fits well” is not “explains the mechanism”: GNN explanations must pass causal and invariance checks.** Attention weights are not necessarily interpretable causal importance (Veličković et al., 2017); the 1-WL bound shows that models cannot even distinguish some structures (Xu et al., 2018), let alone automatically discover mechanisms. **GNNs are modeling tools, not automatic scientific discovery machines for complex systems** — going from correlation to mechanism still requires interventions, symmetry/conservation checks, and symbolic expression (Cranmer et al., 2020).

7. **Where the graph comes from determines what a GNN can learn: observed edges, inferred edges, or a complete graph?** Reconstructing a network from dynamical observations requires assumptions about the generative process, such as stochastic block models and continuous-time Markov dynamics (Peixoto, 2019); if the graph itself is inferred, the downstream GNN inherits reconstruction error and those assumptions. **The first risk of “build the graph first, then apply a GNN” lies in the graph, not in the model architecture.**

8. **Extrapolation is the weakest link of GNNs, and random point splits often hide it.** The inductive setting lets models handle nodes and graphs not seen during training (Hamilton et al., 2017), but “unseen nodes/graphs” is not the same as “new physical conditions, new scales, out-of-distribution structure”; long-horizon error accumulation in physical simulation (Sanchez-Gonzalez et al., 2020) and the prior dependence of symbolic regression (Cranmer et al., 2020) both show that extrapolation must be validated separately. **Split evaluation by time, graph size, and condition, not only by random points [Experience].**

## How to use this when giving advice

**Should I use a GNN?**
- First ask: do the nodes/edges actually exist, and do the relations add predictive value? When relations are only incidental features, run non-graph baselines first [Experience].
- Run structural baselines: neighbor averages, degree features, label propagation, graph kernels; if a GNN cannot beat them, the problem is not the model [Experience].
- When relations are inherently many-body (three or more nodes interacting jointly), a pairwise graph may be insufficient; consider higher-order representations (Battiston et al., 2020).

**Choosing a model**
- Strong baseline for semi-supervised node classification: GCN (Kipf & Welling, 2016).
- Large graphs, inductive learning needed: GraphSAGE's neighbor sampling (Hamilton et al., 2017).
- Large differences in neighbor importance: GAT (Veličković et al., 2017); but do not read attention weights as causal importance.
- Learning particle/field dynamics: graph networks with symmetries (Sanchez-Gonzalez et al., 2020); wanting readable formulas: graph networks + symbolic regression (Cranmer et al., 2020).

**Evaluation and tuning**
- Splits: besides random point splits, add time/graph-size/condition splits and report out-of-distribution results [Experience].
- Start shallow: over-smoothing limits depth (Kipf & Welling, 2016); going deeper requires designs such as skip connections/normalization [Experience].
- Expressivity check: does the task require distinguishing structures that 1-WL cannot (Xu et al., 2018).
- Report variance across multiple runs; do not use attention weights as explanations (Veličković et al., 2017).

**Scientific simulation / discovering dynamics**
- Build symmetries, conservation laws, and boundary conditions into the architecture or loss (Sanchez-Gonzalez et al., 2020).
- Report long-horizon rollout error curves, not only one-step error (Sanchez-Gonzalez et al., 2020).
- Use symbolic regression to compress the network into readable expressions, then compare with domain mechanisms (Cranmer et al., 2020).
- Extrapolation tests: new initial conditions, parameter regimes, boundary conditions [Experience].
- When the graph is unknown, reconstruct the network first and report assumptions and uncertainty (Peixoto, 2019).

**Reviewing**
- How is the graph constructed? Do edges come from labels or future information (leakage)? [Experience]
- Are baselines, tuning budgets, and variance comparable? [Experience]
- Do generalization claims exceed the evidence (Hamilton et al., 2017; Sanchez-Gonzalez et al., 2020).
- Are attention/hidden weights treated as mechanistic explanations (Veličković et al., 2017).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| GNNs can learn any graph | The expressivity ceiling of message-passing GNNs is the 1-WL test | (Xu et al., 2018) |
| The deeper the layers, the better | Over-smoothing limits depth; classic GCNs have few layers | (Kipf & Welling, 2016) |
| Attention weights are the importance / causal role of neighbors | Attention weights are not necessarily interpretable causal importance | (Veličković et al., 2017) |
| GNN simulators can replace traditional physics engines | Long-horizon error accumulates; cross-condition generalization remains to be verified | (Sanchez-Gonzalez et al., 2020) |
| If the model fits the trajectory, it has discovered physical laws | Symbolic regression relies on prior inductive bias; high-dimensional noisy data remain to be verified | (Cranmer et al., 2020) |
| GraphSAGE can generalize to any new graph | The inductive setting covers nodes and graphs unseen in training; out-of-distribution conditions need separate testing | (Hamilton et al., 2017) |
| GCN is the starting point of graph neural networks | The earliest GNN used recursive propagation and fixed-point iteration | (Scarselli et al., 2009) |
| Graph convolution is the only GNN route | Spectral and spatial methods coexist, with many variants | (Wu et al., 2021) |
| The system is a network, so a GNN is naturally suitable | Whether relations carry information, where the graph comes from, and whether it is many-body all need separate argument | (Battaglia et al., 2018; Battiston et al., 2020) |
| A graph inferred by a GNN is the real structure | Network reconstruction relies on stochastic block models and Markov assumptions | (Peixoto, 2019) |

## Controversies and frontier

- **Expressivity and performance** (frontier): the 1-WL ceiling is a theoretical result (Xu et al., 2018); breaking past it with higher-order structures, positional features, and so on is still being explored, with no settled conclusion [Experience].
- **Learned simulators vs. numerical solvers** (frontier, preliminary evidence): Sanchez-Gonzalez et al. (2020) demonstrate a speed advantage; but there is no consensus on long-horizon stability, physical consistency, and error bounds.
- **GNNs + symbolic regression** (preliminary evidence): Cranmer et al. (2020) rely on prior inductive bias; whether they apply to high-dimensional, noisy, non-conservative systems remains to be verified.
- **Unknown graph structure** (frontier): reconstruct-then-learn (Peixoto, 2019) rests on strong assumptions; joint learning with the representation is a direction, but there is no standard practice [Experience].
- **Homophily assumption** (contested): most GNNs assume connected nodes are similar; on graphs with heterophilous connections, standard GNNs may not outperform simple baselines [Experience].
- **Many-body / higher-order relations** (frontier): whether pairwise graphs suffice to characterize group effects — the higher-order network review argues they do not (Battiston et al., 2020).

## Citation boundaries

- Scarselli et al. (2009): the earliest GNN model is computationally expensive and hard to train deep; do not use it as a performance baseline for modern GCNs.
- Kipf & Welling (2016): registered per the arXiv 2016 version (ICLR 2017), year given as 2016; classic GCNs have few layers, and over-smoothing limits depth.
- Veličković et al. (2017): registered per the arXiv 2017 version (ICLR 2018); attention weights are not necessarily interpretable causal importance.
- Hamilton et al. (2017): NeurIPS 2017; neighbor sampling loses some structural information.
- Xu et al. (2018): registered per the arXiv 2018 version (ICLR 2019); the theory assumes idealized aggregation and countable node features, which does not mean practice must fail to distinguish.
- Battaglia et al. (2018): a position review lacking experimental comparison on unified benchmarks.
- Wu et al. (2021): the review covers work up to 2020 and does not include the latest architectures.
- Sanchez-Gonzalez et al. (2020): long-horizon rollout error accumulates; generalization to different physical conditions needs verification.
- Cranmer et al. (2020): relies on prior inductive bias; applicability to high-dimensional noisy data remains to be verified.
- Peixoto (2019): assumes the generative process follows a specific stochastic block model and continuous-time Markov dynamics.
- Battiston et al. (2020): definitions of higher-order structure and data reconstruction are still developing, and conclusions depend on the representation used.
