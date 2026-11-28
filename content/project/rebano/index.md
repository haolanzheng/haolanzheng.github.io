---
title: "Reduced Basis Neural Operator (ReBaNO)"
date: 2025-10-06
external_link: ""
summary: "A label-free, reduced basis-driven neural operator that mitigates out-of-distribution generalization gaps and achieves discretization invariance."
authors: ["Haolan Zheng", "Yanlai Chen", "Jiequn Han", "Yue Yu"]

featured: false
draft: false

# Featured image
image:
  filename: 'featured.png'
  caption: 'ReBaNO: physics-based coefficient map and linear synthesis map.'
  focal_point: "Smart"
  preview_only: false

# Links
url_code: "https://github.com/haolanzheng/rebano"
url_pdf: ""
url_slides: ""
url_video: ""
---

## Abstract

We propose a novel label-free operator learning algorithm, the Reduced Basis Neural Operator (ReBaNO), to solve a group of PDEs with multiple distinct inputs. Inspired by the Reduced Basis Method and the recently introduced Generative Pre-Trained Physics-Informed Neural Networks, ReBaNO relies on a mathematically rigorous greedy algorithm to build its network structure offline adaptively from the ground up. Knowledge distillation via task-specific activation function allows ReBaNO to have a compact architecture requiring low computational cost online while embedding physics. In comparison to state-of-the-art operator learning algorithms such as PCA-Net, DeepONet, FNO, and CNO, numerical results demonstrate that ReBaNO significantly outperforms them in terms of eliminating/shrinking the generalization gap for both in- and out-of-distribution tests and achieving strict discretization invariance.

![ReBaNO: physics-based coefficient map and linear synthesis map](featured.png)

## Key Features

- **OOD generalization**: Poisson, Darcy, and Navier–Stokes benchmarks show smaller out-of-distribution generalization gaps than PCA-Net, DeepONet, FNO, and CNO, measured by test-to-training error ratios.
- **Discretization invariance**: Poisson resolution-transfer tests show nearly constant errors across input grids without retraining the continuous neural basis functions.
- **Label-free learning**: No external input–output solution labels are required; the governing PDE drives offline basis construction and online coefficient determination.
- **Adaptive reduced basis**: Residual-driven greedy selection builds a compact basis of representative full-order PINN solutions offline.
- **Physics-informed online inference**: For each new input, a physics-based coefficient map determines the reduced coefficients through residual minimization; a linear synthesis map reconstructs the solution.

## Publications

### Preprints
- Haolan Zheng, Yanlai Chen, Jiequn Han, and Yue Yu. [ReBaNO: Reduced Basis Neural Operator Mitigating Generalization Gaps and Achieving Discretization Invariance](https://arxiv.org/abs/2509.09611). *arXiv preprint*, 2025.

## Code and Resources

- [GitHub Repository](https://github.com/haolanzheng/rebano)
- [arXiv Paper](https://doi.org/10.48550/arXiv.2509.09611)
