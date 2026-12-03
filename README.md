# naPINN: Noise-Adaptive Physics-Informed Neural Networks

**Recovering physics from corrupted measurements**

[Hankyeol Kim](https://uye01.github.io/) and [Pilsung Kang](https://dsba.snu.ac.kr/professor/)<sup>†</sup> · Department of Industrial Engineering, Seoul National University

[![arXiv](https://img.shields.io/badge/arXiv-2602.02547-b31b1b.svg)](https://arxiv.org/abs/2602.02547)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

<p align="center">
  <img src="./assets/framework.png" width="100%" alt="The naPINN framework">
</p>

## TL;DR

Inverse PINNs recover a field and an unknown PDE coefficient from sparse sensor data, but the usual squared data loss gives the largest gradients to the worst measurements. A few faulty sensors are enough to bias the recovered physics.

naPINN learns **which measurements to trust while it trains**:

- It learns the distribution of measurement residuals online, with no assumed noise family.
- A trainable gate turns each residual's learned likelihood into an inclusion weight.
- A rejection cost stops the gate from discarding everything.

On three simulated PDE benchmarks, naPINN roughly halves the error of the best robust loss. On real particle image velocimetry (PIV) with only an approximate governing equation, it has the lowest error of every method we tested.

## Method

Let $r_i = y_i - \hat u_\theta(\mathbf{x}_i, t_i)$ be the residual of measurement $i$.

**1. Residual density.** Residuals are normalised by a running scale, $\tilde r_i = r_i / \sigma_{\mathrm{run}}$, and a one-dimensional energy-based model $\phi$ is fitted to them. It returns a log-density $\ell_\phi(\tilde r_i)$, so a low value marks an atypical residual. The estimator sees *detached* residuals, which keeps its fit outside the PINN optimisation.

**2. Reliability gate.** Log-densities are standardised within each minibatch and passed through a sigmoid whose cutoff $\tau$ and steepness $a$ are both trained:

```math
g_i = \mathrm{sigmoid}\big(a\,(z_i + \tau)\big), \qquad z_i = \frac{\ell_\phi(\tilde r_i) - \mu_\ell}{\sigma_\ell}
```

**3. Objective.** The gate weights an ordinary reconstruction loss, and a rejection cost prices every exclusion:

```math
\mathcal{L} = w_{\mathrm{PDE}}\,\mathcal{L}_{\mathrm{PDE}} + \frac{1}{N_d}\sum_{i=1}^{N_d} g_i\, r_i^2 + \lambda_{\mathrm{rej}}\,\frac{1}{N_d}\sum_{i=1}^{N_d} (1 - g_i)
```

**Training schedule.** 5,000 PINN warm-up updates, a one-off 5,000-step estimator initialisation, then 25,000 joint updates. The PINN receives the same 30,000 updates as every baseline, and the estimator stage adds 3–4% wall clock.

**How this differs from PINN-EBM.** The closest prior work, [PINN-EBM](https://proceedings.mlr.press/v242/pilar24a.html) (Pilar & Wahlström, 2024), uses the learned negative log-likelihood *as* the data loss and backpropagates it into the PINN. naPINN uses the density only to decide which measurements count. The two behave similarly when the governing equation is exact and diverge when it is not (see below).

## Results

### Main comparison

Held-out field rMAE, lower is better, mean over seeds 40–42. Simulated benchmarks use 15% gross outliers on top of a four-component Gaussian-mixture background.

| Method | Allen–Cahn | Burgers | λ–ω | Real PIV, 10% | Real PIV, 15% |
| --- | :---: | :---: | :---: | :---: | :---: |
| *Fixed data loss* | | | | | |
| PINN (MSE) | 0.860 | 0.577 | 0.427 | 0.406 | 0.574 |
| B-PINN, mean-field VI * | 0.885 | 0.592 | 0.490 | — | — |
| LAD-PINN | 0.357 | 0.244 | 0.198 | 0.246 | 0.270 |
| OrPINN (q = 2.9) | 0.285 | 0.190 | 0.137 | 0.214 | 0.231 |
| *Learned residual density* | | | | | |
| PINN-EBM | 0.153 | **0.077** | 0.082 | 0.224 | 0.336 |
| **naPINN (ours)** | **0.092** | 0.082 | **0.071** | **0.155** | **0.160** |

\* From the earlier ten-trial runs; not run on PIV.

The fixed-loss baselines on the simulated benchmarks were additionally given naPINN's full elapsed time, which buys them 37,561–53,494 updates instead of 30,000, so the compute control favours them.

- **Simulated benchmarks (exact PDE).** Both learned-density methods sit far below every fixed loss. Between the two there is no clear winner: naPINN is lower on Allen–Cahn and λ–ω, PINN-EBM on Burgers.
- **Real PIV (nominal PDE).** The order changes. naPINN reaches 0.155 / 0.160 against PINN-EBM's 0.224 / 0.336, and is lowest on every seed taken separately.

### Robustness as corruption increases

<p align="center">
  <img src="./assets/ratio_curve.png" width="100%" alt="Field rMSE against outlier ratio">
</p>

Field rMSE against outlier ratio, mean ± one standard deviation over ten independent trials. Fixed robust losses degrade steadily with severity, while naPINN stays close to flat from 5% to 15%.

### Real measurements under a nominal PDE

The real-data test uses time-resolved PIV from the [RealPDEBench](https://openreview.net/forum?id=y3oHMcoItR) Cylinder release (Hu et al., ICLR 2026).

- **Training data**: 200 frames from 192 irregularly placed sensors, 38,400 velocity vectors. Only these are corrupted.
- **Evaluation**: 1,549,400 untouched held-out vectors at 7,747 locations disjoint from the training sensors.
- **Physics**: a nominal 2D incompressible Navier–Stokes residual with a latent pressure field, which only approximates the real flow.

At 10% / 15% corrupted rows, the gate excludes 98.99% / 99.23% of the injected gross components and 2.95% / 4.23% of the background-only ones. In a further 144-run matrix over three more RealPDEBench scenarios (Controlled Cylinder, FSI, Foil), naPINN has the lowest mean rMAE in all six dataset–severity conditions and the lowest mean rMSE in four of six. OrPINN (q = 2.9) has the lowest rMSE on FSI at both severities.

### What the gate learns

<p align="center">
  <img src="./assets/noise_pdf.png" width="49%" alt="Learned residual density">
  <img src="./assets/gate.png" width="49%" alt="Trained reliability gate">
</p>

**Left.** The learned residual density starts as a smooth fit and resolves the asymmetric injected mixture as the field improves. **Right.** The trained gate on Allen–Cahn at 10% corruption is a sharp inclusion decision: it rejects 2,209 of 2,250 corrupted measurements (98.2%) and 152 of 20,250 clean ones (0.75%). Corruption labels are used only for this diagnosis, never for training.

<p align="center">
  <img src="./assets/gate_params.png" width="60%" alt="Gate cutoff and steepness during joint training">
</p>

The two gate parameters over the joint phase on the λ–ω benchmark, at three corruption levels. The cutoff $\tau$ settles within a few thousand updates, at a lower value the heavier the corruption. This is the adaptivity a fixed threshold lacks. The steepness $a$ keeps rising, so the gate sharpens from a soft weighting into a near-hard inclusion decision as the residual density becomes more reliable.

### Choosing the rejection cost

<p align="center">
  <img src="./assets/rej_cost.png" width="60%" alt="Sensitivity to the rejection cost">
</p>

Held-out rMAE and rMSE against $\lambda_{\mathrm{rej}}$ on Allen–Cahn at 15% outliers. Accuracy is insensitive between 0.1 and 0.8, so the default of 0.5 needs no tuning. The failure is one-sided: from 0.9 upward, excluding a measurement costs so much that the gate stops rejecting outliers at all. Removing the term altogether ($\lambda_{\mathrm{rej}} = 0$, not plotted) also degrades accuracy.

### Is this just outlier screening?

Field rMAE at 15% corruption, seeds 40–42. The three pre-training screens had their thresholds tuned against true corruption labels.

| Approach | Allen–Cahn | Burgers | λ–ω |
| --- | :---: | :---: | :---: |
| Global z-score screen, then MSE-PINN | 0.449 | 0.207 | 0.156 |
| Global MAD screen, then MSE-PINN | 0.321 | 0.161 | 0.096 |
| Neighbourhood-median screen, then MSE-PINN | 0.152 | 0.121 | 0.083 |
| Fixed-quantile screen during training | 0.509 | 0.373 | 0.237 |
| Learnable residual threshold | 0.244 | 0.345 | 0.148 |
| Two-stage MAD-PINN | 0.344 | 0.242 | 0.127 |
| naPINN with the gate frozen | 0.675 | 0.514 | 0.351 |
| **naPINN** | **0.092** | **0.082** | **0.071** |

Freezing the gate while keeping the learned density drops corrupted-measurement rejection from about 99% to 21–28%. The density alone is not enough; learning the inclusion boundary is what makes it work.

### PDE coefficient recovery

Mean absolute error of the learned coefficient at 15% corruption, seeds 40–42.

| PDE (true value) | MSE | LAD | OrPINN (q = 2.9) | PINN-EBM | naPINN |
| --- | :---: | :---: | :---: | :---: | :---: |
| Allen–Cahn (ε = 0.3) | 0.00355 | 0.00312 | 0.00321 | 0.00295 | **0.00275** |
| Burgers (ν = 0.01) | 0.00566 | 0.00181 | 0.00123 | **0.00105** | 0.00172 |
| λ–ω (β = 1.0) | 0.328 | 0.0837 | 0.0523 | 0.0104 | **0.0101** |

### Qualitative reconstructions

<p align="center">
  <img src="./assets/qualitative.png" width="100%" alt="Qualitative reconstructions">
</p>

Reference field, naPINN, a standard PINN and their absolute errors at two time slices per benchmark. naPINN keeps the Allen–Cahn interface, the Burgers shock and the λ–ω spiral, where the ungated PINN develops broad amplitude errors and an error ridge along the shock.

## Videos

naPINN predictions under 15% gross outliers.

**2D Allen–Cahn**

<p align="center">
  <img src="./assets/naPINN_allencahn_15.gif" width="60%" alt="Allen–Cahn">
</p>

**2D Burgers** (u, v)

<p align="center">
  <img src="./assets/naPINN_burgers_u_15.gif" width="49%" alt="Burgers u">
  <img src="./assets/naPINN_burgers_v_15.gif" width="49%" alt="Burgers v">
</p>

**2D λ–ω reaction–diffusion** (u, v)

<p align="center">
  <img src="./assets/naPINN_lambdaomega_u_15.gif" width="49%" alt="lambda-omega u">
  <img src="./assets/naPINN_lambdaomega_v_15.gif" width="49%" alt="lambda-omega v">
</p>

## Limitations

- The simulated and real-data settings differ in more than model fidelity (data source, sensor geometry, evaluation target), so the reversal between naPINN and PINN-EBM is an empirical association, not an isolated mechanism.
- Real-PIV evidence covers one physics family, three seeds and a fixed Reynolds number.
- Under Laplace and Gaussian background noise, an L1 reconstruction loss inside the same gate works best. The gate is modular, not a replacement for every modelling choice.

## Running the code

**Requirements.** Python 3 with PyTorch, NumPy, SciPy, scikit-learn, PyYAML, Matplotlib, seaborn, tqdm, imageio and imageio-ffmpeg. `wandb` is only needed for the general `pinnlab.train` entry point.

**Data.** Allen–Cahn uses an analytical reference and needs no data. Generate the Burgers and λ–ω reference solutions once:

```bash
bash scripts/simulation/burgers_3.sh
bash scripts/simulation/lambdaomega.sh
```

**Train naPINN** on a simulated benchmark:

```bash
python -m scripts.rebuttal.run_synthetic \
  --experiment-name allencahn2d \
  --experiment-config configs/rebuttal/allencahn2d.yaml \
  --method napinn \
  --seed 40 \
  --device cuda:0 \
  --noise-kind 4G \
  --outlier-ratio 0.15 \
  --output-root outputs/synthetic
```

- `--experiment-name` takes `allencahn2d`, `burgers2d` or `lambdaomega2d`, each paired with `configs/rebuttal/<name>.yaml`.
- `--method` takes `napinn`, `mse`, `lad`, `orpinn_q19`, `orpinn_q29`, `pinn_ebm`, `napinn_lad`, `napinn_q29`, `quantile` or `threshold`.
- Each run writes `metrics.json` with field rMAE / rMSE, the coefficient error and gate diagnostics.

**Reproduce the simulated comparison.** The queue runs 162 jobs: three benchmarks × six methods (`napinn`, `pinn_ebm`, `lad`, `orpinn_q29`, `mse`, `orpinn_q19`) × outlier ratios 5 / 10 / 15% × seeds 40–42. Finished runs are skipped on restart; delete the directory of a run that was interrupted midway, since the runner refuses to overwrite a partial one.

```bash
# 1. Train. Use --num-shards N with --shard-index 0..N-1 to spread the jobs over N GPUs.
python -m scripts.rebuttal.run_synthetic_queue \
  --gpu 0 --shard-index 0 --num-shards 1 \
  --output-root outputs/synthetic

# 2. Aggregate mean and standard deviation over seeds for every benchmark, method and ratio.
python -m analysis.aggregate_rebuttal_synthetic \
  --input-root outputs/synthetic \
  --output-json outputs/synthetic/summary.json \
  --output-csv outputs/synthetic/summary.csv
```

`summary.csv` has one row per benchmark, method and outlier ratio, with `field_rMAE_mean`, `field_rMSE_mean`, `pde_parameter_absolute_error_mean` and the gate's rejection rates. This queue produces the naPINN row of the main table. The fixed-loss rows come from the equal-elapsed-time variant, `scripts/rebuttal/run_synthetic_wallclock_queue.py`, which first measures naPINN's wall clock on a reserved GPU and then gives each baseline the same number of seconds. The queue runs PINN-EBM at $w_{\mathrm{PDE}} = 1$, whereas the table reports it from a separate campaign in which its PDE weight was swept over {1, 10, 50} (`scripts/rebuttal/run_synthetic_pinn_ebm_weight_queue.py`), so its values from this queue will not match the table.

**Compute.** Measured on a single NVIDIA RTX A6000 at 15% corruption:

| Benchmark | PINN (s / update) | naPINN (s / update) | naPINN, full run |
| --- | :---: | :---: | :---: |
| Allen–Cahn | 0.0356 | 0.0397 | 1,265 s |
| Burgers | 0.0423 | 0.0478 | 1,201 s |
| λ–ω | 0.0458 | 0.0472 | 1,308 s |

A full naPINN run therefore takes 20–22 minutes on a reserved GPU, including the one-off estimator initialisation of 46–49 s.

**Real PIV.** `scripts/rebuttal/prepare_realpdebench_cylinder.py` extracts the PIV window from the RealPDEBench release (CC BY-NC 4.0), and `scripts/rebuttal/run_realpdebench.py` trains on it with the method configs in `configs/experiment/realpdebench_cylinder_*.yaml`.

## Repository layout

| Path | Contents |
| --- | --- |
| `pinnlab/` | Core library: training loop, PDE experiments, models, noise injection, density estimators and gates (`pinnlab/utils/ebm.py`) |
| `configs/` | Model and experiment configurations |
| `scripts/` | Launchers for simulated benchmarks, real PIV and data generation |
| `analysis/` | Aggregation, checkpoint evaluation and figure scripts |
| `tests/` | Tests for the runners and aggregation |
| `assets/` | Figures and videos shown on this page |

## License

The code is released under the [MIT License](./LICENSE). The RealPDEBench measurements are not part of this repository and remain under their own CC BY-NC 4.0 licence.

## Citation

```bibtex
@article{kim2026napinn,
  title   = {naPINN: Noise-Adaptive Physics-Informed Neural Networks for Recovering Physics from Corrupted Measurements},
  author  = {Kim, Hankyeol and Kang, Pilsung},
  journal = {arXiv preprint arXiv:2602.02547},
  year    = {2026}
}
```

## Contact

Hankyeol Kim · [hankyeol@snu.ac.kr](mailto:hankyeol@snu.ac.kr)
