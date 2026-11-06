# Fern 🌿

### Forecasting, shaped by geometry.

**ICML 2026 · Single author: Qilin Wang**

**[▶ Interactive research page](https://fern-forecasting.netlify.app/research/)** · **[📄 Paper](https://proceedings.mlr.press/v306/wang26ax.html)** · **[🧪 Reproduce & inspect](docs/reproducibility.md)**

<a href="https://fern-forecasting.netlify.app/research/#real-fern">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/lorenz-forecast-still.png">
  <img src="assets/lorenz-forecast.gif" alt="Real saved Lorenz-63 predictions from a later NLL plus Huber checkpoint: ochre truth, blue point forecast and 32 sample paths" width="1000">
</picture>
</a>

**Real saved forecasts. 192 steps. 32 sample paths.**<br>
The GIF replays a **later NLL + Huber checkpoint**; the ICML results below use **Huber point forecasts**. [Play, rotate & inspect →](https://fern-forecasting.netlify.app/research/#real-fern)

### 📊 Published ICML results

- **45.6× MSE ratio.** Rössler with a parameter shift: Fern **0.036**, best other model ModernTCN **1.64**. 336 past → 336 future steps; two-seed means. [Table 2](https://proceedings.mlr.press/v306/wang26ax.html).
- **293-step effective prediction time.** Lorenz‑63, 720-step forecast: **293.46 ± 14.90 steps**, mean ± s.e. across four seeds. PatchTST: 254.76; TimeMixer: 247.14. [Table 15](https://proceedings.mlr.press/v306/wang26ax.html).

TimeMixer/PatchTST have lower MSE in that 720-step setting. Chua and some switching systems remain weak spots. [Full comparisons →](https://fern-forecasting.netlify.app/research/details/#evidence)

### 🪞 Learn the spectrum. Skip the eigendecomposition.

History → shift + orthogonal directions + nonnegative stretches → future blocks.<br>
**Householder reflections:** apply the map in **O(Rn)**. Read stretching, spectral radius and volume change directly. [See the geometry →](https://fern-forecasting.netlify.app/research/#idea)

**Two research tracks:** [ICML](https://proceedings.mlr.press/v306/wang26ax.html) — Huber point forecasts and geometric diagnostics. [Noise Titration preprint](https://arxiv.org/abs/2603.22219) — likelihood-trained distributions and calibration.

Original Fern model, training code and paper by **Qilin Wang**. This README and visualization were prepared with AI assistance under his direction.

[Artifact & protocol notes](docs/reproducibility.md) · [Visual provenance](assets/README.md) · [中文研究页](https://fern-forecasting.netlify.app/zh/research/)
