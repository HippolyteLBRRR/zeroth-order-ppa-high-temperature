# Zeroth-order proximal point algorithms in the high-temperature regime

[![arXiv](https://img.shields.io/badge/arXiv-2605.11929-b31b1b.svg)](https://arxiv.org/abs/2605.11929)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains the code for the numerical experiments in the paper

> **Convergence of zeroth-order proximal point algorithms in the high-temperature regime**
> Emanuele Naldi, Hippolyte Labarrière, Cesare Molinari, Silvia Villa
> arXiv:2605.11929 [math.OC], 2026. <https://arxiv.org/abs/2605.11929>

The paper studies the zeroth-order proximal operator at a fixed positive temperature. In the notebook, the soft proximal operator is called **s-PO** and its Monte Carlo estimate is called **0-PO**. The proximal point iterations built on them are called **s-PPA** and **0-PPA**.

## Contents

| File | Description |
| --- | --- |
| [`zeroth_order_ppa_experiments.ipynb`](zeroth_order_ppa_experiments.ipynb) | Reproduces Figures 1–8 of the paper |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`CITATION.cff`](CITATION.cff) | Citation metadata |
| [`LICENSE`](LICENSE) | MIT license |

## Experiments

The notebook is organized into one section per figure.

| Figure | Experiment | Output file(s) in `figures/` |
| --- | --- | --- |
| 1 | Effect of the temperature on the accuracy of sampling, for $f(y)=\lvert y\rvert$ | `figure_1` |
| 2 | Stability of 0-PPA compared with zeroth-order gradient descent on a quadratic penalty | `figure_2`, `figure_2_diagnostics` |
| 3 | Effective sample size, bias and mean squared error of 0-PO | `figure_3` |
| 4 | Effective sample size along 0-PPA iterates on six benchmark functions in dimension 10 | `figure_4` |
| 5–6 | Soft Moreau envelopes and their minimum curvature for three one-dimensional objectives | `figure_5`, `figure_5_envelopes`, `figure_5_curvature` |
| 7 | Graduated 0-PPA, where $\lambda$ decreases over the run, on benchmark functions in dimension 20 | `figure_6` |
| 8 | Sampling error of 0-PO for a quadratic objective, compared with the asymptotic bound | `figure_7` |

Each figure is saved as a vector PDF and as a PNG. The benchmark functions are Sphere, Rastrigin, Griewank, Levy, Alpine N.1 and Salomon.

## Installation

The code requires Python 3.9 or later.

```bash
git clone <repository-url>
cd zeroth-order-ppa-high-temperature
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

Open the notebook and run all cells in order:

```bash
jupyter notebook zeroth_order_ppa_experiments.ipynb
```

The figures are written to `figures/`, which is created automatically. All random number generators are seeded, so the results are reproducible.

## Citation

If you use this code, please cite the paper:

```bibtex
@misc{naldi2026convergencezerothorderproximalpoint,
      title={Convergence of zeroth-order proximal point algorithms in the high-temperature regime},
      author={Emanuele Naldi and Hippolyte Labarrière and Cesare Molinari and Silvia Villa},
      year={2026},
      eprint={2605.11929},
      archivePrefix={arXiv},
      primaryClass={math.OC},
      url={https://arxiv.org/abs/2605.11929},
}
```

## License

This code is released under the [MIT License](LICENSE).
