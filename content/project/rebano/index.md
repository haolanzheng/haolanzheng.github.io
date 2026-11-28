---
title: "Reduced Basis Neural Operator (ReBaNO)"
date: 2025-10-06
external_link: ""
summary: "A label-free, physics-informed neural operator that mitigates out-of-distribution generalization gaps and achieves discretization invariance."
authors: ["Haolan Zheng", "Yanlai Chen", "Jiequn Han", "Yue Yu"]

featured: false
draft: false

# Featured image
image:
  filename: 'featured.png'
  caption: 'ReBaNO Architecture'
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

![ReBaNO Architecture](featured.png "ReBaNO Architecture")

## Key Features

- **Label-free learning**: Requires no labeled input–output solution data; representative PINN solutions are constructed offline through physics-informed optimization.
- **OOD generalization**: Substantially reduces generalization gaps relative to PCA-Net, DeepONet, FNO, and CNO in the numerical benchmarks.
- **Discretization invariance**: Maintains nearly constant errors across input resolutions in the Poisson tests without retraining the continuous neural basis functions.
- **Compact offline–online design**: Greedy selection constructs the basis offline; a nonlinear, physics-based coefficient map and linear synthesis map determine solutions for new inputs.

## Publications

### Preprints
- Zheng, H. et al. (2025) "ReBaNO: Reduced Basis Neural Operator Mitigating Generalization Gaps and Achieving Discretization Invariance." arXiv. Available at: https://doi.org/10.48550/arXiv.2509.09611.

## Code and Resources

- [GitHub Repository](https://github.com/haolanzheng/rebano)
- [arXiv Paper](https://doi.org/10.48550/arXiv.2509.09611)
