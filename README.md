# Hafedh El Ferchichi

**Quantitative Researcher & Machine Learning PhD** — **Online Learning, Bandits & Optimization**  
PhD in Applied Mathematics / Machine Learning ([ENSAE Paris, Institut Polytechnique de Paris](https://www.ensae.fr/), 2025) · CREST · MVA (ENS Paris-Saclay)

---

## Research Focus

I work on sequential decision-making under uncertainty, structured preference learning, constrained optimization, and measure-valued numerical methods:

- **Publications**
  - **ICLR 2026** — *Contextual Multi-Armed Bandits with Minimum Aggregated Revenue Constraints* (A. Ben Yahmed, H. El Ferchichi, M. Abeille, V. Perchet · preprint: *Multi-Armed Bandits with Minimum Aggregated Revenue Constraints*, [arXiv:2510.12523](https://arxiv.org/abs/2510.12523))
  - **ICML 2024** — *Active Ranking and Matchmaking, with Perfect Matchings* (H. El Ferchichi, M. Lerasle, V. Perchet · [PMLR v235:13460–13480](https://proceedings.mlr.press/v235/ferchichi24a.html))
- **PhD Thesis (2025)** — *Learning Structured Rankings and Matchings in Stochastic Bandit Models*, ENSAE Paris, Institut Polytechnique de Paris

---

## Public Repositories

### 1. Research & Sequential Decision-Making

| Repository | Scope | Key Methods |
| :--- | :--- | :--- |
| [**revenue-constrained-bandits**](https://github.com/helferchichi/revenue-constrained-bandits) | ICLR 2026 / PhD Thesis Ch. 4 (`MAB-ARC`) | `OLP`, `OPLP`, Slater margin ($\gamma^\star$), HiGHS & CVXPY KKT LP duality |
| [**active-ranking-noisy-comparisons**](https://github.com/helferchichi/active-ranking-noisy-comparisons) | ICML 2024 & MVA noisy comparison benchmarks | Cascading AKS, Ren–Liu–Shroff iterative insertion, `lil'UCB`, Bradley–Terry SGD |
| [**optimal-stopping-prophet-inequalities**](https://github.com/helferchichi/optimal-stopping-prophet-inequalities) | I.I.D. prophet inequalities (Hill & Kertz, 1982; Correa et al., 2017, 2021) | Backward DP, extremal indifference laws, blind-offer ODE, concave revenue curves |

### 2. Research Internships & Mathematical Computing

| Repository | Context | Key Methods |
| :--- | :--- | :--- |
| [**wasserstein-optimal-experimental-design**](https://github.com/helferchichi/wasserstein-optimal-experimental-design) | M1 research internship (Dept. of Statistics, University of Oxford) | Wasserstein GF, SA-WGF, Wasserstein–Fisher–Rao birth–death & replicator, Fedorov–Wynn, PSO, Bayesian EIG |
| [**stochastic-lddmm-shape-matching**](https://github.com/helferchichi/stochastic-lddmm-shape-matching) | LDDMM internship & MVA shape analysis (`float64` PyTorch) | Analytic Hamiltonian shooting, RKHS kernel MMD matching, Langevin shape dynamics, MAP Brownian forcing |
| [**l3-landmark-dynamics**](https://github.com/helferchichi/l3-landmark-dynamics) | L3 research internship notebooks | Hamiltonian shooting, discrete adjoint sensitivity, stochastic landmark ensembles |

### 3. Statistical Learning, Optimization & Quantitative Packages

| Repository | Coursework | Highlights |
| :--- | :--- | :--- |
| [**mva-reinforcement-learning**](https://github.com/helferchichi/mva-reinforcement-learning) | MVA Reinforcement Learning (2021–2022) | Policy/Value Iteration, Linear FQI, Double/Dueling DQN & REINFORCE with UCB selection, `LinUCB` & `LEADER` |
| [**compressed-sensing-matrix-completion**](https://github.com/helferchichi/compressed-sensing-matrix-completion) | ENSAE / M1 Compressed Sensing (2019–2020) | Basis Pursuit LP, ISTA, OMP, Donoho–Tanner phase transitions, nuclear-norm SDP, Soft-Impute SVT |
| [**stochastic-gradient-and-sag**](https://github.com/helferchichi/stochastic-gradient-and-sag) | M1 Statistics & Optimization (2019–2020) | Overflow-safe logistic/squared ERM, Batch GD generalization, Polyak–Ruppert SGD, vectorized SAG |
| [**monte-carlo-queueing-and-regression**](https://github.com/helferchichi/monte-carlo-queueing-and-regression) | M1 Statistics (2019–2020) | Erlang-2 queue with balking, Michael–Schucany–Haas Inverse-Gaussian spend, Galton (1886) OLS diagnostics, risk trade-offs |

### 4. Foundational L3 & M1 Coursework Notebooks

- [**m1-probabilistic-graphical-models**](https://github.com/helferchichi/m1-probabilistic-graphical-models) — LDA/QDA/logistic classification, EM mixtures, chain/Ising sum-product inference, and Bayesian probit regression (Gibbs vs. mean-field VI).
- [**m1-numerical-optimization**](https://github.com/helferchichi/m1-numerical-optimization) — Line search, BFGS, projected/penalty/augmented-Lagrangian methods, and ISTA/SVT practicals.
- [**m1-first-order-regression**](https://github.com/helferchichi/m1-first-order-regression) — Benchmark of six first-order solvers on ridge-regularized linear and logistic regression.
- [**l3-traffic-flow-pde**](https://github.com/helferchichi/l3-traffic-flow-pde) — Conservation-law traffic modeling, shock/rarefaction Riemann problems, and finite-volume schemes.
- [**l3-statistics-monte-carlo**](https://github.com/helferchichi/l3-statistics-monte-carlo) — Inverse transform, Box–Muller, rejection sampling, and Monte Carlo variance reduction.
