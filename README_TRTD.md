# TRTD --- Temporal Riemannian Trust Deformation

**Temporal Riemannian Trust Deformation for Continuous Zero-Trust
Verification under Simulated Drift in Federated Intrusion Detection**

TRTD is a research framework for continuous Zero-Trust verification in
federated network intrusion detection under simulated concept drift. The
implementation models network behaviour using symmetric
positive-definite (SPD) covariance states and combines geometric
distance, temporal deformation evidence, and a drift-adaptive decision
threshold.

The main experimental implementation is the self-contained Jupyter
notebook **`TRTD_v6.ipynb`**. It downloads and loads the datasets,
implements the SPD geometry, Rényi differential privacy (RDP)
accountant, federated client/server/verifier, non-IID client
partitioning, drift simulator, baselines, TRTD-R extension, evaluation
campaign, statistical tests, and paper figures/tables.

> **Reproducibility warning:** The notebook's full experiment mode uses
> real datasets. Missing datasets are skipped and reported; they are not
> replaced with synthetic data. Synthetic data is used only when
> `SMOKE_TEST=True`, and those outputs are explicitly watermarked and
> must not be reported as paper results.

------------------------------------------------------------------------

## Contents

-   [Research overview](#research-overview)
-   [Methodology](#methodology)
-   [TRTD-R extension](#trtd-r-extension)
-   [Datasets](#datasets)
-   [Experimental protocol](#experimental-protocol)
-   [Repository files](#repository-files)
-   [Requirements and setup](#requirements-and-setup)
-   [Running the notebook](#running-the-notebook)
-   [Configuration reference](#configuration-reference)
-   [Baselines and ablations](#baselines-and-ablations)
-   [Metrics and statistical
    analysis](#metrics-and-statistical-analysis)
-   [Generated outputs](#generated-outputs)
-   [Reproducibility checklist](#reproducibility-checklist)
-   [Citation](#citation)

## Research overview

TRTD addresses the problem of continuous verification when federated
network traffic changes over time. The central design uses an SPD
covariance state to represent benign network behaviour. Clients produce
local covariance updates; a server aggregates tangent-space updates and
moves the global state on the SPD manifold. A verifier scores sessions
using their geometric deviation and temporal behaviour.

The v2 method used in the v6 notebook differs from the manuscript's
earlier v1 configuration in three pre-specified design choices:

1.  **Outward temporal residual:**\
    \[ R_t\^+ =
    `\max`{=tex}`\left`{=tex}(0,`\frac{\langle U_t-\Gamma(U_{t-1}),U_t\rangle_{P_t}}{\|U_t\|_{P_t}}`{=tex}`\right`{=tex})
    \]
2.  **Drift-adaptive threshold:**\
    \[ `\theta`{=tex}\_t = `\theta`{=tex}\_0-`\eta `{=tex}V_t \] This
    relaxes the threshold during legitimate drift.
3.  **Privacy in normal coordinates:** clipping and Gaussian noise are
    applied in normal coordinates at the reference SPD state.

The notebook retains settings to reproduce the earlier manuscript v1
choices: `residual_mode='full'`, `threshold_direction='tighten'`,
`clip_space='ambient'`, and `velocity='frobenius'`.

## Methodology

### SPD geometry

The implementation uses the affine-invariant metric on the manifold of
SPD matrices. It includes matrix logarithm/exponential maps,
affine-invariant distance, and a congruence-based transport-like map.

The notebook explicitly notes that its `congruence_transport` map equals
Levi-Civita parallel transport only when the two SPD states commute. The
paper therefore describes it as a **transport-like map**, not
unrestricted exact parallel transport.

### Federated client

Each client: 1. Fits a Ledoit--Wolf whitening scaler on its own benign
warm-up windows and freezes it. 2. Computes a session/window covariance.
3. Maps the covariance into tangent/normal coordinates at the public SPD
reference state. 4. Clips the update to Frobenius norm (C). 5. Adds
Gaussian noise with standard deviation (`\sigma `{=tex}C). 6.
Symmetrises and applies rank-(r) eigen-truncation (or transmits a
full-rank symmetric update).

Noise is added before rank truncation. Symmetrisation and truncation are
post-processing.

### Federated server

The server computes a sample-weighted tangent average, updates the
global SPD state with the exponential map, and estimates behavioural
velocity using affine-invariant distance:

\[ V_t=d\_{`\mathrm{AI}`{=tex}}(P\_{t-1},P_t) \]

The v2 threshold is:

\[ `\theta`{=tex}\_t=`\theta`{=tex}\_0-`\eta `{=tex}V_t \]

A numerical eigenvalue guard is applied before the exponential map.

### Verifier and decisions

The verifier combines: - Normalised affine-invariant distance
(D_t=d\_{`\mathrm{AI}`{=tex}}(P_t,S_t)/`\sqrt `{=tex}d). - Outward
temporal residual (R_t\^+). - Drift velocity (V_t). - The client's
previous decision (C_t).

The trust score is:

\[
`\tau`{=tex}=`\operatorname{sigmoid}`{=tex}(b-`\alpha `{=tex}D_z-`\beta `{=tex}R_z+`\gamma `{=tex}V_t+`\delta `{=tex}C_t)
\]

The verifier calibrates on benign warm-up sessions. Its per-round
baseline is updated using an EMA of the round median and scaled MAD,
independent of the decisions made in that round.

The decision policy is: - **ALLOW** if
(`\tau`{=tex}\>`\theta`{=tex}\_t) - **STEP-UP** if
(`\theta`{=tex}\_t-`\Delta`{=tex}`\leq`{=tex}`\tau`{=tex}`\leq`{=tex}`\theta`{=tex}\_t) -
**ISOLATE** otherwise

For MCC, a session is counted as flagged if its decision is STEP-UP or
ISOLATE.

## TRTD-R extension

TRTD-R extends the session-covariance design to row-level trust over a
federated mixture of SPD states.

The notebook describes two motivations: - Aggregating an entire session
into one covariance can discard row-level attack evidence. - A single
SPD state may not represent multi-modal benign traffic.

TRTD-R uses a mixture of Gaussian components with SPD covariances,
means, and weights, learned through federated EM. Clients release
clipped and noised sufficient statistics. The server tracks component
covariance states along affine-invariant geodesics. Row-level negative
log-likelihood provides session evidence, while the temporal deformation
residual is computed from the mixture's second-moment state.

The v6 notebook also includes TRTD-R design variants, including compact
central-DP configurations, alternative evidence aggregation,
peer-reference ablations, second-view ablations, component-count
variants, and geodesic-tracking variants. See `TRTDR_VARIANTS` in the
notebook for the exact names and overrides.

## Datasets

The default v6 configuration uses four datasets:

  -----------------------------------------------------------------------
  Dataset                             Source/format noted in notebook
  ----------------------------------- -----------------------------------
  **UNSW-NB15**                       Official training and testing CSV
                                      files

  **NF-CSE-CIC-IDS2018 v2**           Kaggle mirror by `dhoogla`, Parquet

  **CIDDS-001**                       OpenStack dataset; Kaggle mirror by
                                      `dhoogla`, Parquet

  **Edge-IIoTset**                    Kaggle dataset by Ferrag et al.;
                                      `DNN-EdgeIIoT-dataset.csv`
  -----------------------------------------------------------------------

NF-ToN-IoT v2 is not in the default v2.1-and-later four-dataset
configuration, but its loader remains in the notebook and it can be
re-enabled through `CONFIG['datasets']`.

The notebook downloads: - UNSW-NB15 official train/test CSVs using
direct URLs. - NF-CSE-CIC-IDS2018 v2 and CIDDS-001 Parquet files from
Kaggle mirrors. - Only the selected DNN CSV from Edge-IIoTset
(approximately 1.2 GB), not the full approximately 15 GB archive.

Kaggle public datasets are fetched with `kagglehub`. If credentials are
requested, use a Kaggle API token or download the files manually into
`DATA_DIR`. Existing files are reused.

### Preprocessing and data splits

Preprocessing is fitted on the training partition only. The notebook's
pipeline includes identifier removal, derived CIDDS flow ratios, numeric
coercion, train-derived one-hot encoding, median imputation,
constant-column removal, skew-based `log1p`, train-quantile
winsorisation, and ANOVA F-score feature selection with a correlation
redundancy filter. The selected feature dimension is (d=16).

UNSW-NB15 uses its official train/test split. The other datasets use a
fixed stratified 70/30 split controlled by `split_seed`. Random
experiment seeds change federation sampling, drift draws, and noise, not
the data split.

For legitimate drift simulation, benign training traffic is divided into
two covariate regimes (A/B) using the median of the first principal
component. Their proportions shift from 20% to 80% regime B.

## Experimental protocol

### Federated setup

The default protocol uses: - 10 clients. - 3 warm-up rounds. - 24 scored
rounds. - 80 rows per window. - Feature dimension 16. - Low-rank update
rank 6. - Clipping bound (C=1.0). - Default noise multiplier
(`\sigma=0.15`{=tex}).

Client attack-category mixtures are sampled from a Dirichlet
distribution with (`\alpha=0.5`{=tex}), creating label-skew non-IID
clients. A two-state Markov process models client compromise. Labels are
used for evaluation, not as detector input.

For each dataset, drift regime, and seed, the stream is generated once
and reused by all variants. This paired design gives variants identical
windows and noise draws.

### Drift regimes

Four drift scenarios are simulated:

-   **Abrupt:** a step change in the attack mixture and benign regime
    proportions.
-   **Gradual:** a linear ramp over the configured ramp period.
-   **Recurring:** alternating blocks of old and new regimes.
-   **Stealth:** gradual change combined with a distance-matched attack
    using benign-like attack rows and temporal rotation among attack
    categories.

The default change point is one-third of the 24 scored rounds (round 8).
The stealth setting is `geodesic_matched`; `low_and_slow` is available
as an alternative.

Warm-up and calibration use benign training rows with the pre-change
composition. Scored windows use the test partition. In each round, a
client's update window and session window contain disjoint rows.

## Repository files

The main entry point is:

``` text
TRTD/
├── README.md
├── requirements.txt
├── TRTD_v6.ipynb
├── figures/
├── tables/
└── zenodo (1).json
```

The notebook writes experiment outputs to its configured output
directory. The `figures/`, `tables/`, and Zenodo metadata files in the
repository are tracked project assets; the runtime output directory is
separately configured.

## Requirements and setup

The notebook imports: - Python standard library modules. - NumPy -
pandas - Matplotlib - SciPy - scikit-learn

It attempts to import `pyarrow` for Parquet support and installs/uses
`kagglehub` for Kaggle dataset retrieval when running the full
experiment. The repository also provides `requirements.txt`; install
dependencies from that file to use the repository's declared
environment.

``` bash
git clone https://github.com/shailinsta/TRTD.git
cd TRTD

python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
```

If needed, install the optional data-access/Parquet packages:

``` bash
pip install kagglehub pyarrow
```

The notebook is designed for Google Colab and can also be run in a local
Jupyter environment.

## Running the notebook

### Google Colab

1.  Open `TRTD_v6.ipynb` in Google Colab.
2.  Run the notebook cells in order.
3.  Allow Google Drive access if you want persistent storage.
4.  If Drive cannot be mounted, the notebook falls back to `/content`.
5.  At the end, download `TRTD_results.zip` before the Colab runtime
    ends if results were written to the temporary VM.

In Colab, the default output location is `MyDrive/TRTD_final_v6` when
Drive is mounted.

### Local Jupyter

``` bash
jupyter notebook TRTD_v6.ipynb
```

Run cells from top to bottom. Set `TRTD_DATA_DIR` and `TRTD_OUT_DIR` if
you want to control where raw datasets and experiment outputs are
stored.

### Smoke test

Set:

``` python
SMOKE_TEST = True
```

or set the environment variable:

``` bash
TRTD_SMOKE_TEST=1
```

Smoke-test mode uses synthetic data, fewer seeds, smaller data caps, and
reduced settings to check that the pipeline executes. It writes to
`SMOKE_TEST_NOT_FOR_PAPER` and watermarks generated figures.

**Never use smoke-test output as experimental evidence or as results in
a paper, thesis, or report.**

### Full experiment

Set `SMOKE_TEST = False` (the notebook default), then execute all cells.
The notebook downloads/loads the configured real datasets and runs the
experiment campaign. If a dataset cannot be loaded, it is skipped and
the failure is reported; the notebook does not silently substitute
synthetic data.

## Configuration reference

`CONFIG` in notebook section **0c** is the single source of experiment
protocol constants. It is exported to `config.json`. Selected defaults
are:

  Parameter                                                            Default
  ----------------------------------- ----------------------------------------
  Version                                                           `TRTD-6.0`
  Datasets                                                      4 listed above
  Drift types                              abrupt, gradual, recurring, stealth
  Clients (`K`)                                                             10
  Warm-up rounds                                                             3
  Scored rounds                                                             24
  Window size                                                               80
  Feature dimension (`d`)                                                   16
  Rank                                                                       6
  Clipping bound (`clip_C`)                                                1.0
  Noise multiplier (`sigma`)                                              0.15
  Initial threshold (`theta0`)                                            0.55
  Threshold adaptation rate (`eta`)                                       0.12
  Calibration quantile                                                    0.95
  EMA rate                                                                0.05
  ECE bins                                                                  10
  RDP delta                                                         (10\^{-5})
  Seeds                                 53, 59, 61, 67, 71, 73, 79, 83, 89, 97

The privacy sweep uses (`\sigma`{=tex}`\in`{=tex}{0, 0.05, 0.15, 0.30,
0.50, 0.75, 1.0, 1.5, 2.0, 3.0, 5.0}) under abrupt drift.

Other settings include the Dirichlet concentration, compromise
transition probabilities, attack-share ranges, stealth settings,
preprocessing caps, baseline hyperparameters, TRTD-R parameters,
bootstrap repetitions, and significance level. Consult the complete
`CONFIG` dictionary and generated `config.json` for the full protocol.

Environment-variable overrides: - `TRTD_DATA_DIR` --- raw data
directory. - `TRTD_OUT_DIR` --- experiment output directory. -
`TRTD_SMOKE_TEST=1` --- enables smoke-test mode.

## Baselines and ablations

### TRTD v2 ablations

The six core variants are:

  Variant                  Change from the full configuration
  ------------------------ ----------------------------------------------
  **Full TRTD**            Complete v2 configuration
  **Distance-only**        `beta=0.0`; distance with adaptive threshold
  **Fixed threshold**      `eta=0.0`; distance plus temporal residual
  **Full-rank**            `rank='full'`
  **No noise**             `sigma=0.0`
  **Distance (fixed θ)**   `beta=0.0`, `eta=0.0`

The cumulative ablation includes two build-up orders: - Distance (fixed
θ) → Fixed threshold (+ temporal residual) → Full TRTD (+ adaptive
threshold). - Distance (fixed θ) → Distance-only (+ adaptive threshold)
→ Full TRTD (+ temporal residual).

### Label-free federated baselines

The notebook implements: - **Fed-Mahalanobis:** federated mean and
second-moment statistics; session score from squared Mahalanobis
distance. - **Fed-IsolationForest:** client isolation forests combined
as an ensemble of the latest client models. - **Fed-Autoencoder:** a
(d`\rightarrow8`{=tex}`\rightarrow `{=tex}d) tanh autoencoder trained
locally and aggregated using FedAvg.

The baselines use the same streams, clients, warm-up windows,
update/session windows, per-client scaler, and calibration setup. The
notebook explicitly notes that these baselines receive **no privacy
noise**, which favours them in comparisons. They should be compared with
both the private Full TRTD and the No-noise TRTD variant.

### TRTD-R variants

TRTD-R and its ablations are listed in `TRTDR_VARIANTS` in section 0c of
the notebook. The default configuration includes automatic mixture
component selection, soft-90 row aggregation, geodesic tracking, a
second single-Gaussianised view, peer reference, and central-DP
variants.

## Privacy accounting

The notebook implements an RDP accountant for Gaussian releases in
tangent/normal coordinates. Each client release is clipped to Frobenius
norm (C), with Gaussian noise standard deviation (`\sigma `{=tex}C). The
stated adjacency is add/remove one client-round update with L2
sensitivity (C).

The accountant is stepped once per client per round, with all clients
participating and no subsampling. The default (`\delta`{=tex}) is
(10\^{-5}); (`\sigma=0`{=tex}) yields (`\epsilon`{=tex}=`\infty`{=tex}).
The notebook documents the RDP order calculation and conversion to
((`\epsilon`{=tex},`\delta`{=tex}))-DP. Interpret privacy claims under
the stated adjacency and participation assumptions.

## Metrics and statistical analysis

The notebook reports: - MCC, balanced accuracy, accuracy, precision,
recall, and F1. - False-isolation rate (FIR) for benign sessions. -
Recovery latency after drift. - Detection delay and detection rate over
attack episodes. - Pre-drift and post-drift MCC. - Expected Calibration
Error (ECE), maximum calibration error (MCE), and Brier score. -
Policy-transition rate. - Privacy budget (`\epsilon`{=tex}). - Runtime
and communication cost (values/bytes per client update).

Trust-score calibration treats (`\tau`{=tex}) as the estimated
probability that a session is benign. ECE uses 10 equal-width bins.

### Statistical testing

The seed is the unit of replication for primary inference. Variant
comparisons are paired on dataset, drift, and seed. The notebook
reports: - Mean paired difference. - Exact two-sided sign-flip
permutation p-value over all (2\^{10}) sign patterns. - Bootstrap 95%
confidence interval over seeds. - Cohen's (d_z). - Holm correction
across the specified comparison family.

Friedman and Nemenyi analyses over dataset-by-drift cell means are
labelled descriptive; those cells are conditions, not independent seed
replicates.

## Generated outputs

The notebook writes to `OUT_DIR`:

``` text
OUT_DIR/
├── tables/
│   ├── *.csv
│   └── all_tables.xlsx
├── figures/
│   └── *.png
├── cache/
├── config.json
├── environment.json
├── runs.jsonl
└── TRTD_results.zip
```

-   `tables/`: generated CSV result tables and combined Excel workbook.
-   `figures/`: generated paper figures (saved at 200 dpi).
-   `cache/`: processed dataset cache.
-   `config.json`: complete experiment configuration and hash.
-   `environment.json`: Python, library, platform, CPU, and memory
    metadata.
-   `runs.jsonl`: run-level records used for resuming and aggregation.
-   `TRTD_results.zip`: packaged tables, figures, and run metadata.

The campaign is resumable. Each completed run is appended to
`runs.jsonl` with the configuration hash; completed runs for the same
configuration are skipped on a subsequent execution.

## Reproducibility checklist

Before reporting results:

1.  Confirm `SMOKE_TEST=False`.
2.  Confirm all four configured datasets loaded successfully.
3.  Preserve `config.json`, including its configuration hash.
4.  Preserve `environment.json` and `runs.jsonl`.
5.  Record dataset versions and any manual download steps.
6.  Keep the declared seed list and protocol settings unchanged.
7.  Use real-data run outputs only; exclude smoke-test outputs.
8.  Distinguish TRTD v2 from TRTD-R in every table and figure caption.
9.  Report mean and standard deviation over seeds as defined by the
    corresponding table/figure.
10. Do not treat dataset-by-drift cells as independent seed replicates
    in inferential tests.

## Citation

The notebook identifies the associated paper as:

``` text
Temporal Riemannian Trust Deformation for Continuous Zero-Trust Verification
under Simulated Drift in Federated Intrusion Detection.
```

Add the final author list, publication venue, year, DOI, or archival
identifier from the published manuscript or repository metadata before
citing this work formally.

## Data and third-party resources

The datasets are obtained from their respective providers (including
UNSW-NB15, Kaggle-hosted NF-CSE-CIC-IDS2018 v2, CIDDS-001, and
Edge-IIoTset). Dataset access and redistribution are subject to the
providers' terms and licenses. Users are responsible for complying with
those terms.

The notebook and its generated outputs are research artifacts. Check the
repository's current license and associated paper for code reuse,
redistribution, and citation requirements.
