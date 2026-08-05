<div align="center">

# STEP-OPD

**Rethinking Output Targets and Internal Dynamics  
in On-Policy Distillation for Diffusion Models**

[![Paper](https://img.shields.io/badge/Paper-Coming%20Soon-b31b1b?logo=arxiv&logoColor=white)](#)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-9E95B7?logo=github&logoColor=white)](https://github.com/LiangrunFlora/STEP-OPD)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Model](https://img.shields.io/badge/Base-SD3.5%20Medium-orange)](#)

<img src="assets/teaser.png" width="88%" alt="Teaser">

<sub>Left: beyond-teacher target via output extrapolation. Right: unified student covers GenEval / OCR / preference.</sub>

</div>

<br>

> **Code & checkpoints coming soon.** This repo currently hosts the project page only.

---

## Highlights

| | |
|---|---|
| **Output Extrapolation (OE)** | Build a *beyond-teacher* velocity target from the teacher−base difference |
| **Representation Change Alignment (RCA)** | Align inter-block hidden-state **direction** & **magnitude** |
| **Unified student** | One model for composition (GenEval), text (OCR), and preference |
| **Strong results** | DiffusionOPD GenEval **0.927 → 0.961**; surpasses single-task teachers |

<details>
<summary><b>中文简介</b></summary>

<br>

STEP-OPD 面向扩散/流模型的多任务 On-Policy Distillation：

1. **输出外推 (OE)**：用「教师 − 基座」速度差构造超越教师的目标  
2. **表征变化对齐 (RCA)**：对齐相邻 block 表征变化的方向与幅度  

GenEval：**0.927 → 0.961**；统一学生在三类能力上均可超过对应单任务教师。代码与权重将尽快开源。

</details>

---

## Method

<div align="center">
<img src="assets/method.png" width="100%" alt="Method overview">
<br>
<sub><b>Left:</b> RCA on inter-block hidden changes &nbsp;·&nbsp; <b>Right:</b> task-specific output extrapolation</sub>
</div>

<br>

**Output Extrapolation**

```text
ṽ = v_T + α (v_T − v_B)
```

- `α = 0` → standard OPD (teacher matching)  
- `α > 0` → target moves beyond the teacher  
- Main setting: `α_G=0.01`, `α_O=0.06`, `α_A=0.20`

**Representation Change Alignment**

- Align token-wise *direction* (RMS-normalized MSE) and *magnitude* (log-RMS) of `Δh` across adjacent blocks  
- Final loss: `L = L_out + λ_h L_hidden` (`λ_h=0.005`, `β=0.1`)

---

## Results

*SD3.5-Medium · 512×512 · same protocol as DiffusionOPD*

### Main comparison

| Method | GenEval | OCR | PickScore | Aes. | HPS | ImgRwd |
|:--|--:|--:|--:|--:|--:|--:|
| GenEval Teacher | 0.935 | 0.401 | 22.07 | 5.25 | 0.249 | 0.61 |
| OCR Teacher | 0.527 | 0.938 | 22.28 | 5.26 | 0.272 | 0.92 |
| Aes Teacher | 0.486 | 0.576 | 24.03 | 6.22 | 0.346 | 1.50 |
| DanceOPD | 0.916 | 0.943 | 23.84 | 6.16 | 0.328 | 1.42 |
| **+ STEP-OPD** | 0.944 | **0.957** | 23.99 | 6.30 | 0.344 | 1.52 |
| DiffusionOPD | 0.927 | 0.941 | 23.94 | 6.21 | 0.340 | 1.50 |
| **+ STEP-OPD (Ours)** | **0.961** | 0.946 | **24.05** | **6.32** | **0.349** | **1.53** |

<div align="center">
<img src="assets/radar.png" width="55%" alt="Radar chart">
</div>

### Ablation (on DiffusionOPD)

| Setting | GenEval | OCR | PickScore | Aes. | HPS | ImgRwd |
|:--|--:|--:|--:|--:|--:|--:|
| DiffusionOPD | 0.927 | 0.941 | 23.94 | 6.21 | 0.340 | 1.50 |
| + RCA | 0.959 | 0.944 | 23.98 | 6.22 | 0.343 | 1.52 |
| + OE | 0.957 | 0.943 | 24.05 | 6.31 | 0.348 | 1.53 |
| **+ OE + RCA** | **0.961** | **0.946** | **24.05** | **6.32** | **0.349** | **1.53** |

- **RCA** → composition / text transfer  
- **OE** → preference metrics & beyond-teacher gains  

<div align="center">
<img src="assets/rca_gap.png" width="85%" alt="RCA gap">
<br>
<sub>RCA reduces student–teacher representation-change gap (median ↓96% / 74% / 64% on GenEval / OCR / Aesthetic)</sub>
</div>

---

## Qualitative

<div align="center">
<img src="assets/qualitative.jpg" width="100%" alt="Qualitative comparison">
<br>
<sub>Columns: SD3.5-M · GenEval T. · OCR T. · Aes T. · DiffusionOPD · <b>STEP-OPD</b></sub>
</div>

---

## Code Release

🚧 **Coming soon** — training / eval code and checkpoints will be open-sourced here.

Planned contents:
- STEP-OPD training on SD3.5-M (LoRA)
- Eval: GenEval · OCR · PickScore · Aesthetic · HPSv2.1 · ImageReward
- Configs for DiffusionOPD / DanceOPD + STEP-OPD

```bash
# after release
git clone https://github.com/LiangrunFlora/STEP-OPD.git
cd STEP-OPD && pip install -e .
```

---

## Citation

```bibtex
@article{step-opd,
  title  = {STEP-OPD: Rethinking Output Targets and Internal Dynamics in On-Policy Distillation for Diffusion Models},
  author = {Anonymous},
  year   = {2026},
  note   = {Under review}
}
```

---

## Related

[DiffusionOPD](https://github.com/ali-vilab/DiffusionOPD) · DanceOPD · Flow-OPD · Flow-GRPO · DiffusionNFT

## License

[Apache License 2.0](LICENSE)
