# Network-Induced Bottlenecks in Distributed AI Safety Oversight

**Sidhant Mohanty** · December 2026

[![Read the mathematical report](https://img.shields.io/badge/Report-PDF-19354f)](report.pdf)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ImperatorAvrelianvs/ai-oversight-networks/blob/main/oversight_networks.ipynb)
[![Code licence: MIT](https://img.shields.io/badge/Code%20licence-MIT-187462.svg)](LICENSE)

## Motivation

Suppose a network of AI safety evaluation institutions receives 30 requests per unit time and has an aggregate capacity of 50. Is that sufficient? Well, not necessarily: spare capacity at one institution does little good if the referral structure sends a disproportionate number of evaluations to another.

This project studies a deliberately simple instance of that problem using undergraduate queueing theory and network science. We borrow a quantity from Cantwell, Kirkley and Newman's work on the generalised friendship paradox and interpret it as the multiplier of the incoming evaluation workload. We then ask how far the network topology constrains stability, and how reallocating a fixed service budget might alleviate the resulting bottlenecks.

This is a mathematical and computational case study in technical AI governance, **not an empirical assessment of existing AI safety institutions**.

<p align="center">
  <img src="previews/network_topologies.png" alt="Four seeded 50-node networks: regular, Erdős–Rényi, Barabási–Albert and star, with nonstationary queues marked in burgundy" width="780">
</p>

*The four experimental graphs at 60% aggregate utilisation and uniform service capacity. Node area increases with the logarithm of the workload multiplier; burgundy denotes a nonstationary queue.*

## Mathematical model

Let a connected, undirected graph have $n$ nodes, adjacency matrix $A$ and node degrees $k_i$. Each institution generates independent Poisson requests at rate $\lambda$, refers each request to a uniformly chosen neighbour, and processes incoming requests through an M/M/1 queue with service rate $\mu_i$. Each completed request leaves the system.

The network quantity (borrowed from [Cantwell et al., 2021, arXiv version, Eqs. (6)–(7)](https://arxiv.org/abs/2012.03991)) and the resulting arrival rate are

```math
\kappa_i=\sum_j\frac{A_{ij}}{k_j},\qquad \lambda_i=\lambda\kappa_i.
```

The second identity follows from Poisson splitting and superposition. The queue at node $i$ is stationary only if $\lambda_i<\mu_i$; its stationary mean sojourn time is $W_i=(\mu_i-\lambda_i)^{-1}$.

The [report](report.pdf) proves three propositions:

1. **Conservation of workload:** $\sum_i\kappa_i=n$, hence $\sum_i\lambda_i=n\lambda$. The network identity is due to Cantwell et al.
2. **Network-dependent stability:** with uniform service rate $\mu$, all queues are stationary if and only if $\lambda/\mu<1/\max_i\kappa_i$.
3. **Minimax allocation:** given total service budget $B>n\lambda$, the unique allocation minimising the worst institutional mean sojourn time is

```math
\mu_{i}^{\ast}=\lambda\kappa_{i}+\frac{B-n\lambda}{n},\qquad W_{\max}^{\ast}=\frac{n}{B-n\lambda}.
```

Notice that this equalises residual capacity, not utilisation. Nor does it necessarily minimise the request-weighted mean delay; the report discusses Kleinrock's classical square-root allocation for that alternative objective. The propositions are elementary deductions within the stated model, not claims of novel general queueing theory.

<p align="center">
  <img src="previews/same_degree.png" alt="Two degree-two nodes in the same Barabási–Albert network have incoming arrival rates differing by a factor of 5.89" width="740">
</p>

*Degree alone is insufficient: two degree-two institutions can receive quite different workloads because their neighbours have different degrees.*

## Computational results

The notebook constructs four seeded 50-node graphs and simulates individual Poisson arrivals, uniform referrals and independent exponential service times. It compares three policies at identical aggregate demand and capacity: uniform, degree-proportional and workload-informed (equal slack).

| Network | Edges | Maximum workload multiplier | Critical aggregate utilisation under uniform capacity |
|---|---:|---:|---:|
| 4-regular | 100 | 1.000 | 100.00% |
| Erdős–Rényi | 100 | 2.393 | 41.79% |
| Barabási–Albert | 96 | 9.579 | 10.44% |
| Star | 49 | 49.000 | 2.04% |

Stationarity requires utilisation **strictly below** the corresponding threshold. These numbers refer to the seeded examples rather than entire graph ensembles.

- The simulated request-weighted mean sojourn times differ from their analytical predictions by less than 1% in the four validation runs (220,000 arrivals per graph; first 20,000 discarded). These runs use different arrival rates to hold the maximum local utilisation at 0.65.
- At $B=50$ and $\lambda=0.60$, equal-slack allocation ensures stability on all four networks and yields a worst institutional mean sojourn time of 2.5 time units. On the seeded BA graph, degree-proportional allocation yields 8.276 time units, a 69.8% reduction when switching to equal slack. Its request-weighted mean delay is slightly lower (2.478 vs. 2.500), however.
- Across 100 connected ER and 100 BA realisations at the same aggregate load, uniform allocation is stable on 0/100 of each; degree-proportional allocation on 21/100 ER and 100/100 BA graphs; and equal-slack allocation on 100/100 of each. The last result is guaranteed analytically, not inferred from the sample.

<p align="center">
  <img src="previews/capacity_allocation.png" alt="Three allocations on the same BA network, showing equal residual service capacity in the workload-informed case" width="900">
</p>

*Same referral graph, same service budget: the policies redistribute capacity differently. For equal slack, every residual service capacity is 0.4.*

See the [numerical results](results/) and [report](report.pdf) for the finite-horizon backlog experiments, sensitivity analysis and full discussion.

## Reproduce the project

No external dataset, GPU, API key or model download is required.

**Colab:** use the badge above once the public repository is available, or download [`oversight_networks.ipynb`](oversight_networks.ipynb) and upload it to [Google Colab](https://colab.research.google.com/). Run all cells. For exact reproduction of the seeded graphs, use the package versions in [`requirements.txt`](requirements.txt); if necessary, install them in an initial cell and restart the runtime before running the notebook.

**Locally:** from the repository root, in a Python 3.13 environment (the recorded notebook runtime), run:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook oversight_networks.ipynb
```

Run all cells from top to bottom. The notebook regenerates the computational PDFs in `figures/` and CSV data in `results/`. The baseline seed is 42; additional backlog runs use seeds 43–50, and the graph sensitivity experiments use seeds 0–99 per ensemble. ER graphs are conditioned on connectivity.

**LaTeX:** the native TikZ sources are supplied, and can be regenerated with `python make_tikz_figures.py`. Compile `main.tex` twice with pdfLaTeX, or upload the repository contents to Overleaf and compile `main.tex`. See [`BUILD.md`](BUILD.md) for details. The report's bibliography is embedded in `main.tex`, so a separate BibTeX run is unnecessary.

## Repository guide

| File or directory | Contents |
|---|---|
| [`report.pdf`](report.pdf) | Mathematical report, proofs, literature review and results |
| [`oversight_networks.ipynb`](oversight_networks.ipynb) | Executed notebook, simulations and sensitivity checks |
| [`main.tex`](main.tex), [`references.bib`](references.bib) | LaTeX source and bibliographic metadata |
| [`make_tikz_figures.py`](make_tikz_figures.py), [`tikz/`](tikz/) | Native vector diagram generation and sources |
| [`figures/`](figures/) | Five computational plots (vector PDF) |
| [`results/`](results/) | Eight CSV exports from the notebook |
| [`previews/`](previews/) | PNG renders of the three native TikZ diagrams for this README |
| [`BUILD.md`](BUILD.md) | Detailed reproduction and compilation instructions |

## Scope and limitations

All results are conditional on the stylised assumptions of homogeneous independent Poisson request generation, one-step uniform referrals, exponential service, fixed topology and continuously reallocatable service rates. In practice, legal mandates, expertise, priorities and staffing constraints may prevent capacity from being transferred freely. Queue stability is not a measure of evaluation quality or regulatory effectiveness. The star is deliberately extreme and is not a density-controlled comparison with the other three graphs.

## Citation and attribution

If you use this project, please cite the report:

```bibtex
@misc{mohanty2026oversight,
  author = {Mohanty, Sidhant},
  title = {Network-Induced Bottlenecks in Distributed AI Safety Oversight},
  year = {2026},
  month = dec,
  note = {Technical report and reproducible computational case study}
}
```

The principal network-theoretic inspiration is G. T. Cantwell, A. Kirkley and M. E. J. Newman, [The friendship paradox in real and model networks](https://doi.org/10.1093/comnet/cnab011), *Journal of Complex Networks* 9(2), cnab011 (2021). Cantwell et al. introduce the network quantity and its conservation identity, not the queueing application. Additional references on AI evaluation, network congestion and classical capacity assignment appear in the report.

## Licence

The project code (including the notebook's code cells and figure-generation script) is released under the [MIT licence](LICENSE). The report, prose and figures are credited to Sidhant Mohanty and are not separately licensed under MIT by this notice. Third-party works remain subject to their respective licences.
