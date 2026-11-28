TRTD --- Temporal Riemannian Trust Deformation

Temporal Riemannian Trust Deformation for Continuous Zero-Trust
Verification under Simulated Drift in Federated Intrusion Detection

TRTD is a research framework for continuous Zero-Trust verification in
federated network intrusion detection under simulated concept drift. The
implementation models network behaviour using symmetric
positive-definite (SPD) covariance states and combines geometric
distance, temporal deformation evidence, and a drift-adaptive decision
threshold.

The main experimental implementation is the self-contained Jupyter
notebook TRTD_v6.ipynb. It downloads and loads the datasets,
implements the SPD geometry, Rényi differential privacy (RDP)
accountant, federated client/server/verifier, non-IID client
partitioning, drift simulator, baselines, TRTD-R extension, evaluation
campaign, statistical tests, and paper figures/tables.



Reproducibility warning: The notebook's full experiment mode uses
real datasets. Missing datasets are skipped and reported; they are not
replaced with synthetic data. Synthetic data is used only when
SMOKE_TEST=True, and those outputs are explicitly watermarked and
must not be reported as paper results.



Contents





Research overview



Methodology



TRTD-R extension



Datasets



Experimental protocol



Repository files



Requirements and setup



Running the notebook



Configuration reference



Baselines and ablations



Metrics and statistical
analysis



Generated outputs



Reproducibility checklist



Citation

Research overview

TRTD addresses the problem of continuous verification when federated
network traffic changes over time. The central design uses an SPD
covariance state to represent benign network behaviour. Clients produce
local covariance updates; a server aggregates tangent-space updates and
moves the global state on the SPD manifold. A verifier scores sessions
using their geometric deviation and temporal behaviour.

The v2 method used in the v6 notebook differs from the manuscript's
earlier v1 configuration in three pre-specified design choices:





Outward temporal residual:\

\[
R_t\^+ =
  `\max`{=tex}`\left`{=tex}(0,`\frac{\langle U_t-\Gamma(U_{t-1}),U_t\rangle_{P_t}}{\|U_t\|_{P_t}}`{=tex}`\right`{=tex})
\]



Drift-adaptive threshold:\

 \theta{=tex}t = \theta{=tex}0-\eta {=tex}V_t  This
  relaxes the threshold during legitimate drift.



Privacy in normal coordinates: clipping and Gaussian noise are

applied in normal coordinates at the reference SPD state.

The notebook retains settings to reproduce the earlier manuscript v1
choices: residual_mode='full', threshold_direction='tighten',
clip_space='ambient', and velocity='frobenius'.

Methodology

SPD geometry

The implementation uses the affine-invariant metric on the manifold of
SPD matrices. It includes matrix logarithm/exponential maps,
affine-invariant distance, and a congruence-based transport-like map.

The notebook explicitly notes that its congruence_transport map equals
Levi-Civita parallel transport only when the two SPD states commute. The
paper therefore describes it as a transport-like map, not
unrestricted exact parallel transport.

Federated client

Each client: 1. Fits a Ledoit--Wolf whitening scaler on its own benign
warm-up windows and freezes it. 2. Computes a session/window covariance.
3. Maps the covariance into tangent/normal coordinates at the public SPD
reference state. 4. Clips the update to Frobenius norm (C). 5. Adds
Gaussian noise with standard deviation (\sigma {=tex}C). 6.
Symmetrises and applies rank-(r) eigen-truncation (or transmits a
full-rank symmetric update).

Noise is added before rank truncation. Symmetrisation and truncation are
post-processing.

Federated server

The server computes a sample-weighted tangent average, updates the
global SPD state with the exponential map, and estimates behavioural
velocity using affine-invariant distance:

\[
V_t=d\_{`\mathrm{AI}`{=tex}}(P\_{t-1},P_t)
\]

The v2 threshold is:

\[
`\theta`{=tex}\_t=`\theta`{=tex}\_0-`\eta `{=tex}V_t
\]

A numerical eigenvalue guard is applied before the exponential map.

Verifier and decisions

The verifier combines: - Normalised affine-invariant distance
(D_t=d{\mathrm{AI}{=tex}}(P_t,S_t)/\sqrt {=tex}d). - Outward
temporal residual (R_t+). - Drift velocity (V_t). - The client's
previous decision (C_t).

The trust score is:

\[
`\tau`{=tex}=`\operatorname{sigmoid}`{=tex}(b-`\alpha `{=tex}D_z-`\beta `{=tex}R_z+`\gamma `{=tex}V_t+`\delta `{=tex}C_t)
\]

The verifier calibrates on benign warm-up sessions. Its per-round
baseline is updated using an EMA of the round median and scaled MAD,
independent of the decisions made in that round.

The decision policy is: - ALLOW if
(\tau{=tex}\theta{=tex}t) - STEP-UP if
(\theta{=tex}t-\Delta{=tex}\leq{=tex}\tau{=tex}\leq{=tex}\theta{=tex}t) -
ISOLATE otherwise

For MCC, a session is counted as flagged if its decision is STEP-UP or
ISOLATE.

TRTD-R extension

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
variants, and geodesic-tracking variants. See TRTDR_VARIANTS in the
notebook for the exact names and overrides.

Datasets

The default v6 configuration uses four datasets:



  Dataset                             Source/format noted in notebook



  UNSW-NB15                       Official training and testing CSV
                                      files

  NF-CSE-CIC-IDS2018 v2           Kaggle mirror by dhoogla, Parquet

  CIDDS-001                       OpenStack dataset; Kaggle mirror by
                                      dhoogla, Parquet

  Edge-IIoTset                    Kaggle dataset by Ferrag et al.;
                                  DNN-EdgeIIoT-dataset.csv



NF-ToN-IoT v2 is not in the default v2.1-and-later four-dataset
configuration, but its loader remains in the notebook and it can be
re-enabled through CONFIG['datasets'].

The notebook downloads: - UNSW-NB15 official train/test CSVs using
direct URLs. - NF-CSE-CIC-IDS2018 v2 and CIDDS-001 Parquet files from
Kaggle mirrors. - Only the selected DNN CSV from Edge-IIoTset
(approximately 1.2 GB), not the full approximately 15 GB archive.

Kaggle public datasets are fetched with kagglehub. If credentials are
requested, use a Kaggle API token or download the files manually into
DATA_DIR. Existing files are reused.

Preprocessing and data splits

Preprocessing is fitted on the training partition only. The notebook's
pipeline includes identifier removal, derived CIDDS flow ratios, numeric
coercion, train-derived one-hot encoding, median imputation,
constant-column removal, skew-based log1p, train-quantile
winsorisation, and ANOVA F-score feature selection with a correlation
redundancy filter. The selected feature dimension is (d=16).

UNSW-NB15 uses its official train/test split. The other datasets use a
fixed stratified 70/30 split controlled by split_seed. Random
experiment seeds change federation sampling, drift draws, and noise, not
the data split.

For legitimate drift simulation, benign training traffic is divided into
two covariate regimes (A/B) using the median of the first principal
component. Their proportions shift from 20% to 80% regime B.

Experimental protocol

Federated setup

The default protocol uses: - 10 clients. - 3 warm-up rounds. - 24 scored
rounds. - 80 rows per window. - Feature dimension 16. - Low-rank update
rank 6. - Clipping bound (C=1.0). - Default noise multiplier
(\sigma=0.15{=tex}).

Client attack-category mixtures are sampled from a Dirichlet
distribution with (\alpha=0.5{=tex}), creating label-skew non-IID
clients. A two-state Markov process models client compromise. Labels are
used for evaluation, not as detector input.

For each dataset, drift regime, and seed, the stream is generated once
and reused by all variants. This paired design gives variants identical
windows and noise draws.

Drift regimes

Four drift scenarios are simulated:





Abrupt: a step change in the attack mixture and benign regime
proportions.



Gradual: a linear ramp over the configured ramp period.



Recurring: alternating blocks of old and new regimes.



Stealth: gradual change combined with a distance-matched attack
using benign-like attack rows and temporal rotation among attack
categories.

The default change point is one-third of the 24 scored rounds (round 8).
The stealth setting is geodesic_matched; low_and_slow is available
as an alternative.

Warm-up and calibration use benign training rows with the pre-change
composition. Scored windows use the test partition. In each round, a
client's update window and session window contain disjoint rows.

Repository files

The main entry point is:

TRTD/
├── README.md
├── requirements.txt
├── TRTD_v6.ipynb
├── figures/
├── tables/

The notebook writes experiment outputs to its configured output
directory. The figures/, tables/, and Zenodo metadata files in the
repository are tracked project assets; the runtime output directory is
separately configured.

Requirements and setup

The notebook imports: - Python standard library modules. - NumPy -
pandas - Matplotlib - SciPy - scikit-learn

It attempts to import pyarrow for Parquet support and installs/uses
kagglehub for Kaggle dataset retrieval when running the full
experiment. The repository also provides requirements.txt; install
dependencies from that file to use the repository's declared
environment.

git clone https://github.com/shailinsta/TRTD.git
cd TRTD

python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt

If needed, install the optional data-access/Parquet packages:

pip install kagglehub pyarrow

The notebook is designed for Google Colab and can also be run in a local
Jupyter environment.
