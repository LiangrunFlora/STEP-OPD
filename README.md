<h1 align="center"> STEP-OPD:<br>Rethinking Output Targets and Internal Dynamics<br>in On-Policy Distillation for Diffusion Models </h1>

<div align="center">

[![arXiv](https://img.shields.io/badge/Paper%20(arXiv)-2608.04887-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.04887)
[![PDF](https://img.shields.io/badge/PDF-Download-red?logo=adobeacrobatreader&logoColor=white)](https://arxiv.org/pdf/2608.04887)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-9E95B7?logo=github&logoColor=white)](https://github.com/LiangrunFlora/STEP-OPD)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE)

</div>

<p align="center">
  <b>Qingyan Wei</b>, Guangzhao Li, Xiaobing Tu, Yinggui Wang,<br>
  Xiantao Zhang, Jinkui Ren, Xiaohong Liu, Linfeng Zhang
</p>

---

## Updates

<details open>
<summary><b>2026-08-05 &nbsp;|&nbsp; Paper Release</b></summary>

- Released the paper on arXiv: **[STEP-OPD: Rethinking Output Targets and Internal Dynamics in On-Policy Distillation for Diffusion Models](https://arxiv.org/abs/2608.04887)**.
- PDF: [https://arxiv.org/pdf/2608.04887](https://arxiv.org/pdf/2608.04887)
- Code, configs, and model checkpoints are **coming soon**.

</details>

<details>
<summary><b>Full Update History</b></summary>

| Date | Milestone |
| --- | --- |
| **2026-08-05** | Paper publicly released on [arXiv (2608.04887)](https://arxiv.org/abs/2608.04887). Project repository created. **Code: coming soon.** |

*Future updates (code release, checkpoints, demos, etc.) will be listed here in reverse chronological order.*

</details>

---

<p align="center">
  <img src="./assets/teaser.png" alt="Figure 1: Motivation and overview of STEP-OPD" width="92%">
</p>
<p align="center">
  <em>Figure 1. Motivation and overview of STEP-OPD. Output extrapolation enables beyond-teacher learning, representation change alignment improves internal capability transfer, and the unified student achieves the strongest overall multi-task profile.</em>
</p>

---

## Overview

**STEP-OPD** is an on-policy distillation (OPD) framework for multi-task diffusion and flow alignment. Existing OPD methods mainly match the teacher's **output velocity**, so the teacher becomes the upper bound of the learning objective, while the student's **block-wise representation evolution** remains underconstrained.

We address both issues with two complementary components:

| Component | What it does | Why it helps |
| --- | --- | --- |
| **Output Extrapolation (OE)** | Builds a beyond-teacher velocity target along the base-to-teacher improvement direction | Enables the student to learn *past* teacher matching |
| **Representation Change Alignment (RCA)** | Aligns the direction and magnitude of inter-block hidden-state changes | Transfers capabilities that develop progressively across layers |

**Key properties**

- **Beyond-teacher learning.** Instead of treating each task teacher as the final target, STEP-OPD uses the velocity difference between the task teacher and the shared base model as an improvement direction, and adds a scaled version of this difference to the teacher velocity.
- **Internal dynamics supervision.** We align the direction and magnitude of representation changes between consecutive Transformer blocks in the student and teacher, so the student learns *how* representations are progressively transformed.
- **OPD-framework agnostic.** STEP-OPD can be plugged into representative OPD frameworks such as [DiffusionOPD](https://github.com/ali-vilab/DiffusionOPD) and [DanceOPD](https://github.com/worldbench/DanceOPD).
- **Strong multi-domain results.** On compositional alignment (GenEval), text rendering (OCR), and human preference, STEP-OPD consistently improves standard OPD and can surpass the corresponding single-task teachers.

---

## Method

STEP-OPD keeps the standard on-policy recipe: the student rolls out its own denoising trajectory, and the routed teacher is queried at student-visited states. On top of this trajectory, we introduce two objectives.

<p align="center">
  <img src="./assets/method_overview.png" alt="Figure 2: Overview of STEP-OPD" width="96%">
</p>

### 1. Task-Specific Output Extrapolation

For task \(k\), let \(v_{T_k}\) and \(v_B\) be the velocity predictions of the task teacher and the shared base model at the same on-policy state. The extrapolated target is:

\[
\tilde{v}_{k}
=
v_{T_k}
+
\alpha_k
\bigl(v_{T_k}-v_B\bigr)
=
v_B
+
(1+\alpha_k)\bigl(v_{T_k}-v_B\bigr)
\]

- \(\alpha_k = 0\) recovers standard OPD (teacher matching).
- \(\alpha_k > 0\) moves the target **beyond the teacher** along the base-to-teacher direction.
- We use **task-specific** coefficients (e.g., GenEval / OCR / Aesthetic) with a short linear warm-up, so the student first learns the teacher field before aggressive extrapolation.

### 2. Intermediate Representation Change Alignment

Output matching only constrains the final velocity. For adjacent block pairs \(p = (l_0, l_1)\), we define the inter-layer representation change:

\[
\Delta h^{p}_{M}
=
h^{l_1}_{M} - h^{l_0}_{M},
\quad
M \in \{S_\theta, T_k\}
\]

and align both the **direction** (token-wise normalized MSE) and the **magnitude** of \(\Delta h\) between student and teacher. This transfers compositional and text-rendering capabilities that must be built progressively across blocks.

### Training Recipe (High Level)

1. Start from a shared base diffusion / flow model (e.g., SD3.5-Medium) and task-specialized teachers (GenEval / OCR / Aesthetic).
2. Roll out the current student on multi-task prompts to obtain on-policy states.
3. Query the routed teacher (and frozen base) at selected states.
4. Optimize the student with **output extrapolation loss + representation change alignment**, while keeping teachers and base frozen (typically LoRA-only student updates).

---

## Main Results

All results below are reported at \(512 \times 512\). STEP-OPD improves both DanceOPD and DiffusionOPD, and the DiffusionOPD-based variant further surpasses the corresponding single-task teachers.

### Quantitative Comparison

| Model | GenEval ↑ | OCR ↑ | PickScore ↑ | Aesthetic ↑ | HPSv2.1 ↑ | ImageReward ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SD3.5-M + CFG | 0.525 | 0.559 | 22.398 | 5.389 | 0.280 | 0.853 |
| GenEval Teacher | 0.935 | 0.401 | 22.069 | 5.247 | 0.249 | 0.614 |
| OCR Teacher | 0.527 | 0.938 | 22.282 | 5.256 | 0.272 | 0.918 |
| Aesthetic Teacher | 0.486 | 0.576 | 24.031 | 6.220 | 0.346 | 1.504 |
| Flow-GRPO | 0.943 | 0.924 | 23.500 | 5.922 | 0.321 | 1.346 |
| DiffusionNFT | 0.940 | 0.910 | 23.800 | 6.010 | 0.331 | 1.490 |
| DanceOPD | 0.916 | 0.943 | 23.836 | 6.159 | 0.328 | 1.423 |
| **+ STEP-OPD (Ours)** | **0.944** | **0.957** | **23.994** | **6.297** | **0.344** | **1.518** |
| DiffusionOPD | 0.927 | 0.941 | 23.941 | 6.208 | 0.340 | 1.503 |
| **+ STEP-OPD (Ours)** | **0.961** | **0.946** | **24.053** | **6.321** | **0.349** | **1.533** |

**Highlights**

- DiffusionOPD → STEP-OPD: GenEval **0.927 → 0.961**, with gains on OCR and all preference metrics.
- The unified student surpasses the corresponding single-task teachers on **all three** capability groups.
- Compatible with multiple OPD backends (DanceOPD / DiffusionOPD).

### Component Ablation (on DiffusionOPD)

| Model | GenEval ↑ | OCR ↑ | PickScore ↑ | Aesthetic ↑ | HPSv2.1 ↑ | ImageReward ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DiffusionOPD | 0.927 | 0.941 | 23.941 | 6.208 | 0.340 | 1.503 |
| + RCA | 0.959 | 0.944 | 23.980 | 6.217 | 0.343 | 1.516 |
| + OE | 0.957 | 0.943 | 24.046 | 6.312 | 0.348 | 1.530 |
| **+ STEP-OPD (OE + RCA)** | **0.961** | **0.946** | **24.053** | **6.321** | **0.349** | **1.533** |

- **RCA** mainly boosts compositional alignment and text rendering (GenEval, OCR).
- **OE** contributes larger gains on preference metrics while also improving GenEval / OCR.
- Combining both yields the strongest overall student.

### Qualitative Comparison

<p align="center">
  <img src="./assets/qualitative.png" alt="Figure 3: Qualitative comparison" width="98%">
</p>
<p align="center">
  <em>Compared with the base model, task teachers, and DiffusionOPD, STEP-OPD better consolidates prompt adherence, text rendering, and visual quality.</em>
</p>

---

## Code and Models

> **Coming Soon**
>
> We are preparing the training and evaluation code, configs, and checkpoints for public release.
> This repository currently hosts the project README and paper links. Please stay tuned.

**Planned release items**

- [ ] Training code for STEP-OPD (Output Extrapolation + Representation Change Alignment)
- [ ] Evaluation scripts (GenEval / OCR / preference metrics)
- [ ] Configs for multi-teacher distillation on SD3.5-Medium
- [ ] Student checkpoints and reproduction instructions

If you need early access for research collaboration, feel free to open an issue or contact the authors.

---

## Citation

If you find this work useful, please cite:

```bibtex
@article{wei2026stepopd,
  title   = {STEP-OPD: Rethinking Output Targets and Internal Dynamics in On-Policy Distillation for Diffusion Models},
  author  = {Wei, Qingyan and Li, Guangzhao and Tu, Xiaobing and Wang, Yinggui and Zhang, Xiantao and Ren, Jinkui and Liu, Xiaohong and Zhang, Linfeng},
  journal = {arXiv preprint arXiv:2608.04887},
  year    = {2026}
}
```

---

## Acknowledgement

Our work is built upon and inspired by the open-source community around diffusion / flow post-training and on-policy distillation, including:

- [DiffusionOPD](https://github.com/ali-vilab/DiffusionOPD) — a unified perspective of on-policy distillation in diffusion models
- [Flow-GRPO](https://github.com/yifan123/flow_grpo) — online RL for flow matching models
- [DanceOPD](https://github.com/worldbench/DanceOPD) — on-policy generative field distillation
- [DiffusionNFT](https://github.com/NVlabs/DiffusionNFT) — online diffusion reinforcement with the forward process

We thank the authors of these projects for releasing high-quality codebases and models that make research in this area possible.

---

## Contact

- Paper: [https://arxiv.org/abs/2608.04887](https://arxiv.org/abs/2608.04887)
- Code (coming soon): [https://github.com/LiangrunFlora/STEP-OPD](https://github.com/LiangrunFlora/STEP-OPD)

If you find STEP-OPD helpful, please consider starring this repository and citing our paper. Future updates will be posted in the [Updates](#updates) section above.
