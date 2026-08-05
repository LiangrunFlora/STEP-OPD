<h1 align="center">STEP-OPD</h1>
<p align="center"><b>Rethinking Output Targets and Internal Dynamics<br>in On-Policy Distillation for Diffusion Models</b></p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Paper-Coming%20Soon-red?logo=arxiv" alt="Paper"></a>
  &nbsp;
  <a href="https://github.com/LiangrunFlora/STEP-OPD"><img src="https://img.shields.io/badge/Code-Coming%20Soon-9E95B7?logo=github" alt="Code"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License">
  &nbsp;
  <img src="https://img.shields.io/badge/Base%20Model-SD3.5--Medium-orange" alt="Base Model">
</p>

<p align="center">
  <i>Code and pretrained checkpoints will be open-sourced soon. This repository currently hosts the project page and paper materials.</i>
</p>

<details>
<summary><b>中文简介</b></summary>

<br>

**STEP-OPD** 面向扩散 / 流匹配模型的多任务 On-Policy Distillation（OPD）。现有 OPD 主要让学生匹配教师输出速度场，因而教师成为优化上界，同时缺少对网络内部表征演化的约束。

本方法提出两个关键组件：

1. **Output Extrapolation（输出外推）**：利用「任务教师 − 共享基座」的速度差构造超越教师的学习目标；  
2. **Representation Change Alignment（表征变化对齐）**：对齐学生与教师在相邻 Transformer block 之间表征变化的方向与幅度。

在构图对齐（GenEval）、文字渲染（OCR）与人类偏好指标上，STEP-OPD 稳定优于 DiffusionOPD / DanceOPD，并将 DiffusionOPD 的 GenEval 从 **0.927 提升到 0.961**；统一学生可在三类能力上超过对应单任务教师。

> **代码与模型权重将尽快开源**，当前仓库仅提供论文介绍与项目主页材料，训练代码暂不上传。

</details>

<p align="center">
  <img src="assets/teaser.png" alt="STEP-OPD teaser" width="92%">
</p>
<p align="center">
  <em>Figure 1. Motivation and overview. Output extrapolation moves the learning target beyond teacher matching, while representation change alignment (RCA) improves GenEval / OCR without changing the output target. Together, STEP-OPD achieves the strongest overall capability profile.</em>
</p>

---

## 🔥 Highlights

- **Beyond-teacher output targets.** Standard OPD optimizes the student only to match the teacher velocity, so the teacher is an upper bound. STEP-OPD constructs a **task-specific extrapolated target** from the teacher–base velocity difference.
- **Internal representation dynamics.** Output matching alone leaves blockwise representation evolution underconstrained. We add **Representation Change Alignment (RCA)** to match both the *direction* and *magnitude* of inter-layer hidden-state changes.
- **Unified multi-task student.** One student consolidates compositional alignment (GenEval), text rendering (OCR), and human preference into a single model.
- **Consistent gains over OPD baselines.** Applied on top of DiffusionOPD / DanceOPD, STEP-OPD improves all three capability groups and can **surpass the corresponding single-task teachers**.

---

## ✨ Abstract

On-policy distillation (OPD) is effective for consolidating multiple task-specialized image generation models into a single student. However, existing OPD methods mainly match the teacher’s output velocity, making the teacher the upper limit of the optimization objective, while leaving the student’s blockwise representation evolution underconstrained.

We propose **STEP-OPD**, an on-policy distillation framework that:

1. **extends the learning target beyond the teacher** via task-specific **Output Extrapolation (OE)**; and  
2. **constrains internal representation evolution** via **Representation Change Alignment (RCA)**.

Instead of treating each task teacher as the final target, we use the velocity difference between the task teacher and the shared base model as an improvement direction, and add a scaled version of this difference to the teacher velocity. We further align the direction and magnitude of representation changes between student and teacher across Transformer blocks, so the student learns *how* representations are progressively transformed.

Experiments on compositional alignment, text rendering, and human preference show consistent improvements over standard OPD methods. In particular, STEP-OPD raises the GenEval score of DiffusionOPD from **0.927 → 0.961**, while also improving OCR and all preference-based metrics. The unified student surpasses the corresponding single-task teachers across all three capability groups.

---

## 🧠 Method Overview

<p align="center">
  <img src="assets/method.png" alt="STEP-OPD method overview" width="95%">
</p>
<p align="center">
  <em>Figure 2. Overview of STEP-OPD. Left: Representation Change Alignment matches inter-block hidden-state updates between the routed teacher and the student. Right: Task-specific Output Extrapolation constructs a beyond-teacher velocity target from the teacher–base difference.</em>
</p>

### 1) Task-Specific Output Extrapolation (OE)

Each task teacher is obtained by post-training the same base model. Their velocity difference therefore encodes a task-specific improvement direction:

$$
\tilde{v}_{k,i}^{(s)} = v_{T_k,i} + \alpha_k^{(s)}\,(v_{T_k,i}-v_{B,i})
= v_{B,i} + (1+\alpha_k^{(s)})\,(v_{T_k,i}-v_{B,i})
$$

- When \(\alpha_k^{(s)}=0\), the target reduces to standard OPD (teacher matching).
- When \(\alpha_k^{(s)}>0\), the target moves **beyond the teacher** along the base→teacher direction.
- We use **task-specific coefficients** and a short linear warm-up so the student is not pushed too aggressively early in training.

In our main setting: \(\alpha_G=0.01\), \(\alpha_O=0.06\), \(\alpha_A=0.20\) for GenEval / OCR / Aesthetic.

### 2) Representation Change Alignment (RCA)

For adjacent Transformer block pairs, define the inter-layer hidden-state change:

$$
\Delta h_{M,i}^{p} = h_{M,i}^{l_1}-h_{M,i}^{l_0},\quad M\in\{S_\theta,T_k\}
$$

We align both:

- **Direction:** token-wise RMS-normalized change direction (MSE)
- **Magnitude:** log-RMS of the change (to match update scale)

Importantly, RCA matches the **teacher’s internal dynamics** (not an extrapolated hidden target), while the output objective is free to move beyond the teacher.

### 3) Final Objective

$$
\mathcal{L}^{\rho}=\mathcal{L}_{\mathrm{out}}^{\rho}+\lambda_h\,\mathcal{L}_{\mathrm{hidden}}^{\rho}
$$

with \(\lambda_h=0.005\) and magnitude weight \(\beta=0.1\) in our main experiments.

---

## 📊 Main Results

All results below are at **512×512** on SD3.5-Medium, following the DiffusionOPD evaluation protocol.

### Quantitative Comparison

| Method | GenEval ↑ | OCR ↑ | PickScore ↑ | Aesthetic ↑ | HPSv2.1 ↑ | ImageReward ↑ |
|---|---:|---:|---:|---:|---:|---:|
| SD3.5-M + GenEval Teacher | 0.935 | 0.401 | 22.069 | 5.247 | 0.249 | 0.614 |
| SD3.5-M + OCR Teacher | 0.527 | **0.938** | 22.282 | 5.256 | 0.272 | 0.918 |
| SD3.5-M + Aes Teacher | 0.486 | 0.576 | 24.031 | 6.220 | 0.346 | 1.504 |
| Flow-GRPO | 0.943 | 0.924 | 23.500 | 5.922 | 0.321 | 1.346 |
| DiffusionNFT | 0.940 | 0.910 | 23.800 | 6.010 | 0.331 | 1.490 |
| DanceOPD | 0.916 | 0.943 | 23.836 | 6.159 | 0.328 | 1.423 |
| **DanceOPD + STEP-OPD** | 0.944 | 0.957 | 23.994 | 6.297 | 0.344 | 1.518 |
| DiffusionOPD | 0.927 | 0.941 | 23.941 | 6.208 | 0.340 | 1.503 |
| **DiffusionOPD + STEP-OPD (Ours)** | **0.961** | 0.946 | **24.053** | **6.321** | **0.349** | **1.533** |

**Takeaways**

- STEP-OPD consistently improves both DanceOPD and DiffusionOPD.
- The DiffusionOPD-based student surpasses the corresponding single-task teachers on **all three capability groups**.
- Beyond-teacher learning is not accidental: OE provides the optimization target for further improvement; RCA supplies complementary internal guidance.

<p align="center">
  <img src="assets/radar.png" alt="Capability radar chart" width="70%">
</p>
<p align="center">
  <em>Capability radar: the unified STEP-OPD student covers GenEval, OCR, and preference metrics more evenly than single-task teachers or standard DiffusionOPD.</em>
</p>

### Component Ablation (on DiffusionOPD)

| Setting | GenEval | OCR | PickScore | Aesthetic | HPSv2.1 | ImageReward |
|---|---:|---:|---:|---:|---:|---:|
| DiffusionOPD | 0.927 | 0.941 | 23.941 | 6.208 | 0.340 | 1.503 |
| + RCA only | 0.959 | 0.944 | 23.980 | 6.217 | 0.343 | 1.516 |
| + OE only | 0.957 | 0.943 | 24.046 | 6.312 | 0.348 | 1.530 |
| **+ STEP-OPD (OE + RCA)** | **0.961** | **0.946** | **24.053** | **6.321** | **0.349** | **1.533** |

- **RCA** mainly boosts compositional / text-rendering transfer.
- **OE** brings larger gains on preference metrics and enables beyond-teacher behavior.
- Combining both yields the best overall trade-off.

### Representation Change Gap

<p align="center">
  <img src="assets/rca_gap.png" alt="RCA reduces representation change gap" width="88%">
</p>
<p align="center">
  <em>Adding RCA substantially reduces the student–teacher representation-change gap (median paired relative reductions of 96.4% / 74.2% / 63.5% on GenEval / OCR / Aesthetic).</em>
</p>

---

## 🖼️ Qualitative Comparison

Columns (left → right): **SD3.5-M · GenEval Teacher · OCR Teacher · Aesthetic Teacher · DiffusionOPD · STEP-OPD (Ours)**

<p align="center">
  <img src="assets/qualitative.jpg" alt="Qualitative comparison" width="98%">
</p>

<p align="center">
  <img src="assets/qual_row0.jpg" alt="Text rendering example" width="98%"><br>
  <img src="assets/qual_row2.jpg" alt="Compositional example" width="98%"><br>
  <img src="assets/qual_row4.jpg" alt="Preference example" width="98%">
</p>

STEP-OPD consolidates specialized strengths into one student: more accurate prompt adherence and text rendering, while preserving strong visual quality.

---

## 🛠️ Code & Checkpoints

> **Status: coming soon.**  
> We are cleaning the training / evaluation code and preparing release checkpoints. The full implementation will be open-sourced in this repository.

Planned release contents:

- Training code for STEP-OPD on SD3.5-Medium (LoRA)
- Evaluation scripts for GenEval / OCR / PickScore / Aesthetic / HPSv2.1 / ImageReward
- Configs for DiffusionOPD + STEP-OPD and DanceOPD + STEP-OPD
- Selected student checkpoints and qualitative demos

### Expected Environment (preview)

```bash
# will be available after code release
git clone https://github.com/LiangrunFlora/STEP-OPD.git
cd STEP-OPD

conda create -n step-opd python=3.10 -y
conda activate step-opd
pip install -e .
```

### Expected High-Level Recipe (preview)

1. Prepare the shared base model (**SD3.5-Medium**) and three task-specific teachers (GenEval / OCR / Aesthetic).
2. Initialize the student from the base model (LoRA).
3. Roll out on-policy denoising trajectories with the current student.
4. For each task:
   - build the **extrapolated output target** with task-specific \(\alpha_k\);
   - compute **RCA** losses on selected adjacent block pairs;
   - accumulate OPD losses across tasks and update the student.

Detailed scripts, hyperparameters, and data preparation will be documented upon release.

---

## 📁 Repository Structure (preview)

```text
STEP-OPD/
├── assets/                 # figures used in this README
├── README.md               # project page (this file)
├── LICENSE
└── (code coming soon)
    ├── config/
    ├── flow_grpo/          # training / distillation / rewards
    ├── scripts/            # train & eval entrypoints
    └── ...
```

---

## 🔖 Citation

If you find this work useful, please cite:

```bibtex
@article{step-opd,
  title   = {STEP-OPD: Rethinking Output Targets and Internal Dynamics in On-Policy Distillation for Diffusion Models},
  author  = {Anonymous},
  journal = {Under review},
  year    = {2026}
}
```

> Author list and venue information will be updated after the review process.

---

## 🔗 Related Work

STEP-OPD builds on and compares with recent on-policy distillation methods for diffusion / flow models:

- [DiffusionOPD](https://github.com/ali-vilab/DiffusionOPD) — unified perspective of OPD in diffusion models
- DanceOPD — on-policy generative field distillation
- Flow-OPD / Flow-GRPO / DiffusionNFT — related flow / RL post-training baselines

---

## 📮 Contact & Updates

- GitHub Issues in this repository (preferred after code release)
- Paper / arXiv / model links will be added here once available

**Stay tuned — code and models will be released soon.** 🚀

---

## 📄 License

This project will be released under the [Apache License 2.0](LICENSE).
