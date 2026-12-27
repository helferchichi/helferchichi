# Hafedh El Ferchichi


I study how to make sequential decisions from noisy feedback under constraints. I completed a PhD in applied mathematics and machine learning at ENSAE Paris, Institut Polytechnique de Paris (2025), and trained in the MVA program at ENS Paris-Saclay.

[LinkedIn](https://www.linkedin.com/in/hafedh-el-ferchichi-248b16137/) · [PhD thesis listing at Inria](https://radar.inria.fr/report/2025/argo/index.html#:~:text=Learning%20Structured)

## Start here

| Project | Research question | Code and experiments |
| --- | --- | --- |
| [Active ranking from noisy comparisons](https://github.com/helferchichi/active-ranking-noisy-comparisons) | How can you recover a ranking when comparisons are noisy and every participant must be paired each round? | My first-author ICML paper studies the matching constraint. The repository evaluates a practical sorting-network proxy on pairwise ranking tasks. |
| [Sorting networks below 64](https://github.com/helferchichi/sorting-networks-below-64) | How many parallel rounds suffice to sort n inputs if every comparison pair is fixed in advance? | The Lean 4 proofs give [15 log₂ n up to 268,435,456 inputs](https://github.com/helferchichi/sorting-networks-below-64#depth-bounds-by-input-size) and 194.45 log₂ n for every n ≥ 1. For sufficiently large n, [63.8681 log₂ n suffices](https://github.com/helferchichi/sorting-networks-below-64/blob/main/Sorting-networks-separated-compression.md#sixteen-explicit-pairs). |
| [Revenue-constrained contextual bandits](https://github.com/helferchichi/revenue-constrained-bandits) | How does enforcing minimum revenue per arm change the cost of learning a good allocation? | Python simulations compare the regret and constraint violations of optimistic and pessimistic LP policies from our ICLR paper. |
| [Wasserstein methods for experimental design](https://github.com/helferchichi/wasserstein-optimal-experimental-design) | When does particle gradient flow get stuck in a suboptimal design? | Numerical experiments from my Oxford research internship and later extensions compare methods against analytical optima. |

## Selected publications

- **ICML 2024** · [Active Ranking and Matchmaking, with Perfect Matchings](https://proceedings.mlr.press/v235/ferchichi24a.html) · H. El Ferchichi, M. Lerasle, V. Perchet
- **AISTATS 2026** · [Contextual Ranking and Matching. Optimal Regret under LST](https://proceedings.mlr.press/v300/el-ferchichi26a.html) · H. El Ferchichi, V. Perchet, M. Lerasle
- **ICLR 2026** · [Contextual Multi-Armed Bandits with Minimum Aggregated Revenue Constraints](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f835e09c1c31020a55e6c26ee60086b9-Abstract-Conference.html) · A. Ben Yahmed, H. El Ferchichi, M. Abeille, V. Perchet
- **Stochastic Processes and their Applications, 2022** · [Equilibrium in a large Lotka–Volterra system with pairwise correlated interactions](https://doi.org/10.1016/j.spa.2022.08.004) · M. Clenet, H. El Ferchichi, J. Najim

**PhD thesis (2025)** · *Learning Structured Rankings and Matchings in Stochastic Bandit Models*

<details>
<summary>More research code and coursework</summary>

- **Probability and simulation** · [Optimal stopping and prophet inequalities](https://github.com/helferchichi/optimal-stopping-prophet-inequalities) · [Monte Carlo, queueing and regression](https://github.com/helferchichi/monte-carlo-queueing-and-regression) · [Monte Carlo methods](https://github.com/helferchichi/l3-statistics-monte-carlo)
- **Optimization and statistical learning** · [Stochastic gradient and SAG](https://github.com/helferchichi/stochastic-gradient-and-sag) · [Matrix completion and compressed sensing](https://github.com/helferchichi/compressed-sensing-matrix-completion) · [Numerical optimization](https://github.com/helferchichi/m1-numerical-optimization) · [First-order regression](https://github.com/helferchichi/m1-first-order-regression)
- **Machine learning** · [MVA reinforcement learning](https://github.com/helferchichi/mva-reinforcement-learning) · [Probabilistic graphical models](https://github.com/helferchichi/m1-probabilistic-graphical-models)
- **Scientific computing** · [Stochastic LDDMM shape matching](https://github.com/helferchichi/stochastic-lddmm-shape-matching) · [Landmark dynamics](https://github.com/helferchichi/l3-landmark-dynamics) · [Traffic flow PDEs](https://github.com/helferchichi/l3-traffic-flow-pde)

</details>
