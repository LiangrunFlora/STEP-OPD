<div align="center">

# 🚀 STEP-OPD

### Rethinking Output Targets and Internal Dynamics  
### in On-Policy Distillation for Diffusion Models

<br>

[![Paper](https://img.shields.io/badge/📄_Paper-Coming_Soon-b31b1b?style=for-the-badge)](#)
[![Code](https://img.shields.io/badge/💻_Code-Coming_Soon-24292f?style=for-the-badge&logo=github)](https://github.com/LiangrunFlora/STEP-OPD)
[![License](https://img.shields.io/badge/📜_License-Apache_2.0-blue?style=for-the-badge)](LICENSE)
[![Model](https://img.shields.io/badge/🎨_Base-SD3.5_Medium-orange?style=for-the-badge)](#)

<br>

<img src="assets/teaser.png" width="90%" alt="Teaser">

<p>
  <sub>
    ⬅️ <b>Beyond-teacher</b> target via output extrapolation &nbsp;·&nbsp;
    ➡️ Unified student covers <b>GenEval / OCR / Preference</b>
  </sub>
</p>

</div>

---

> ⏳ **Code & checkpoints coming soon** — this repo currently hosts the project page only.

<details>
<summary>🇨🇳 <b>中文简介</b></summary>

<br>

STEP-OPD 面向扩散 / 流模型的多任务 On-Policy Distillation：

| 组件 | 作用 |
|:--|:--|
| 🎯 **输出外推 (OE)** | 用「教师 − 基座」速度差，构造**超越教师**的学习目标 |
| 🔗 **表征变化对齐 (RCA)** | 对齐相邻 block 表征变化的**方向**与**幅度** |

- GenEval：**0.927 → 0.961**
- 统一学生在三类能力上均可超过对应单任务教师
- 代码与权重将尽快开源

</details>

---

## ✨ Highlights

|  | 内容 |
|:--|:--|
| 🎯 **Output Extrapolation** | 从 teacher−base 差分构造 *beyond-teacher* 速度目标 |
| 🔗 **RCA** | 对齐相邻 block 隐状态变化的 **direction** & **magnitude** |
| 🧩 **Unified Student** | 同时覆盖构图 / 文字渲染 / 人类偏好 |
| 📈 **Strong Gains** | DiffusionOPD GenEval **0.927 → 0.961**，并超过单任务教师 |

---

## 🧠 Method

<div align="center">
  <img src="assets/method.png" width="100%" alt="Method overview">
  <p>
    <sub>
      🧊 <b>Left</b>: Representation Change Alignment &nbsp;|&nbsp;
      🔥 <b>Right</b>: Task-specific Output Extrapolation
    </sub>
  </p>
</div>

<br>

### 🎯 Output Extrapolation (OE)

```text
ṽ  =  v_T  +  α · (v_T − v_B)
```

| α | 含义 |
|:--:|:--|
| `α = 0` | 退化为标准 OPD（teacher matching） |
| `α > 0` | 目标沿 base→teacher 方向**外推** |

**主实验系数：** `α_G = 0.01` · `α_O = 0.06` · `α_A = 0.20`

<br>

### 🔗 Representation Change Alignment (RCA)

- 对齐相邻 Transformer block 的 `Δh`：**方向**（token-wise RMS-norm MSE）+ **幅度**（log-RMS）
- 总损失：

```text
L  =  L_out  +  λ_h · L_hidden
```

`λ_h = 0.005` · magnitude weight `β = 0.1`

---

## 📊 Results

<p align="center">
  <sub>⚙️ SD3.5-Medium · 512×512 · 与 DiffusionOPD 相同评测协议</sub>
</p>

### 🏆 Main Comparison

| Method | GenEval ↑ | OCR ↑ | PickScore ↑ | Aes. ↑ | HPS ↑ | ImgRwd ↑ |
|:--|--:|--:|--:|--:|--:|--:|
| GenEval Teacher | 0.935 | 0.401 | 22.07 | 5.25 | 0.249 | 0.61 |
| OCR Teacher | 0.527 | 0.938 | 22.28 | 5.26 | 0.272 | 0.92 |
| Aes Teacher | 0.486 | 0.576 | 24.03 | 6.22 | 0.346 | 1.50 |
| DanceOPD | 0.916 | 0.943 | 23.84 | 6.16 | 0.328 | 1.42 |
| **+ STEP-OPD** | 0.944 | **0.957** | 23.99 | 6.30 | 0.344 | 1.52 |
| DiffusionOPD | 0.927 | 0.941 | 23.94 | 6.21 | 0.340 | 1.50 |
| **+ STEP-OPD (Ours)** | **0.961** | 0.946 | **24.05** | **6.32** | **0.349** | **1.53** |

<div align="center">
  <img src="assets/radar.png" width="52%" alt="Capability radar">
  <p><sub>🕸️ 能力雷达：STEP-OPD（红）在六项指标上更均衡且更强</sub></p>
</div>

<br>

### 🔬 Ablation

| Setting | GenEval | OCR | PickScore | Aes. | HPS | ImgRwd |
|:--|--:|--:|--:|--:|--:|--:|
| DiffusionOPD | 0.927 | 0.941 | 23.94 | 6.21 | 0.340 | 1.50 |
| + RCA only | 0.959 | 0.944 | 23.98 | 6.22 | 0.343 | 1.52 |
| + OE only | 0.957 | 0.943 | 24.05 | 6.31 | 0.348 | 1.53 |
| **+ OE + RCA** | **0.961** | **0.946** | **24.05** | **6.32** | **0.349** | **1.53** |

| 组件 | 主要收益 |
|:--|:--|
| 🔗 **RCA** | 构图对齐 / 文字渲染 |
| 🎯 **OE** | 偏好指标 & beyond-teacher |
| ⚡ **Both** | 全面最优 |

<div align="center">
  <img src="assets/rca_gap.png" width="88%" alt="RCA gap analysis">
  <p>
    <sub>
      📉 RCA 显著缩小 student–teacher 表征变化差距
      （median ↓ <b>96% / 74% / 64%</b> on GenEval / OCR / Aesthetic）
    </sub>
  </p>
</div>

---

## 🖼️ Qualitative Results

<p align="center">
  <sub>
    列从左到右：
    <b>SD3.5-M</b> → GenEval T. → OCR T. → Aes T. → DiffusionOPD →
    <b style="color:#c0392b">STEP-OPD</b>
  </sub>
</p>

### Part 1 · 📝 Text Rendering & Composition

<div align="center">
  <img src="assets/qualitative_part1.jpg" width="100%" alt="Qualitative part 1">
</div>

<br>

### Part 2 · 🎨 Preference & Visual Quality

<div align="center">
  <img src="assets/qualitative_part2.jpg" width="100%" alt="Qualitative part 2">
</div>

---

## 🛠️ Code Release

| 状态 | 说明 |
|:--|:--|
| 🚧 **Coming Soon** | 训练 / 评测代码与 checkpoint 将在本仓库开源 |

**计划包含：**
- 🏋️ STEP-OPD training on SD3.5-M (LoRA)
- 📏 Eval：GenEval · OCR · PickScore · Aesthetic · HPSv2.1 · ImageReward
- ⚙️ Configs for DiffusionOPD / DanceOPD + STEP-OPD

```bash
# after release
git clone https://github.com/LiangrunFlora/STEP-OPD.git
cd STEP-OPD && pip install -e .
```

---

## 📚 Citation

```bibtex
@article{step-opd,
  title  = {STEP-OPD: Rethinking Output Targets and Internal Dynamics
            in On-Policy Distillation for Diffusion Models},
  author = {Anonymous},
  year   = {2026},
  note   = {Under review}
}
```

---

<div align="center">

### 🔗 Related Work

[DiffusionOPD](https://github.com/ali-vilab/DiffusionOPD)
· DanceOPD
· Flow-OPD
· Flow-GRPO
· DiffusionNFT

<br>

**📜 License:** [Apache 2.0](LICENSE)

<br>

⭐ **Star this repo** if you find STEP-OPD useful — code is on the way!

</div>
