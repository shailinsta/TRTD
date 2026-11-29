# Geodesic SPD-Manifold Trust Assessment and Mixture Modeling for Drift-Adaptive Federated Zero-Trust Intrusion Detection

**Research code for drift-adaptive continuous verification in federated network intrusion detection.**

TRTD is a research framework that investigates continuous Zero-Trust verification under changing network traffic conditions. It represents network behaviour using Symmetric Positive-Definite (SPD) covariance matrices and evaluates behavioural changes using Riemannian geometry.

The framework studies how geometric distance, temporal behavioural changes, federated learning, and adaptive trust thresholds can support continuous intrusion detection under concept drift.

**Main implementation:** [`TRTD_v6.ipynb`](TRTD_v6.ipynb)

The notebook contains the complete experimental pipeline, including:

- Dataset loading and preprocessing
- SPD manifold geometry
- Federated client/server updates
- Concept drift simulation
- Privacy accounting
- Detector variants and federated baselines
- Performance evaluation
- Statistical analysis
- Figure and table generation

> **Research scope:** Experiments use simulated concept drift on publicly available intrusion-detection datasets. They do not establish performance on live production network traffic.

---

## Table of Contents

- [Research Objectives](#research-objectives)
- [Methods](#methods)
- [Datasets](#datasets)
- [Experimental Setup](#experimental-setup)
- [Installation](#installation)
- [Running the Notebook](#running-the-notebook)
- [Data and Output Directories](#data-and-output-directories)
- [Smoke Test and Full Experiments](#smoke-test-and-full-experiments)
- [Experimental Results](#experimental-results)
- [Generated Outputs](#generated-outputs)
- [Reproducibility](#reproducibility)
- [Limitations](#limitations)
- [Citation](#citation)
- [Contact](#contact)

---

## Research Objectives

The experiments investigate the following research questions:

1. How can continuous session verification be maintained under changing network conditions?
2. What contributions do Riemannian geometric distance, temporal residuals, and adaptive thresholds make to intrusion detection?
3. How effectively can federated detection operate across heterogeneous network clients?
4. What is the impact of low-rank communication and Gaussian privacy noise on detection performance?
5. How does TRTD compare with label-free federated anomaly-detection baselines?
6. Can row-level trust estimation improve detection through the TRTD-R extension?

## Methods

The repository evaluates two related methods.

### 1. TRTD v2

TRTD v2 is a session-level detection method combining:

- Affine-Invariant Riemannian Distance (AIRM)
- Outward temporal deformation residual
- Drift-adaptive decision threshold

It evaluates deviations from a benign behavioural reference while incorporating temporal information about changes in network behaviour.

### 2. TRTD-R

TRTD-R is a refined row-level method based on a federated mixture of Gaussian components with SPD covariance matrices.

Its main components include:

- Federated Gaussian mixture modelling
- SPD covariance matrices
- Row-level likelihood evidence
- Geodesic state tracking
- Peer-reference trust calibration
- Adaptive decision thresholds

TRTD-R uses row-level evidence and a peer reference to reduce false isolation during common drift.

### Federated Baselines

The notebook also implements the following label-free federated anomaly-detection baselines:

| Baseline | Description |
|---|---|
| Fed-Mahalanobis | Federated Mahalanobis-distance-based detection |
| Fed-IsolationForest | Federated Isolation Forest detection |
| Fed-Autoencoder | Federated reconstruction-based anomaly detection |

**Important methodological distinction:** TRTD v2 and TRTD-R are separate methods. The TRTD-R headline verifier does not use the parallel-transported temporal residual as its trust-score evidence. Temporal information enters through geodesic state tracking and the adaptive threshold.

---

## Datasets

The default experimental configuration uses four publicly available intrusion-detection datasets.

| Dataset | Domain | Source |
|---|---|---|
| UNSW-NB15 | Network intrusion detection | [Dataset files](https://github.com/Nir-J/ML-Projects/tree/master/UNSW-Network_Packet_Classification) |
| NF-CSE-CIC-IDS2018 | Network intrusion detection | [Kaggle](https://www.kaggle.com/datasets/dhoogla/nfcsecicids2018v2) |
| CIDDS-001 | Cloud network intrusion detection | [Kaggle](https://www.kaggle.com/datasets/dhoogla/cidds001) |
| Edge-IIoTset | IoT/IIoT cybersecurity | [Kaggle](https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot) |

### Dataset Retrieval

The notebook supports automatic dataset retrieval:

- UNSW-NB15 CSV files are downloaded directly.
- Kaggle-hosted datasets are retrieved using `kagglehub`.
- Existing local dataset files are reused when available.

If automatic retrieval fails, download the required files from the linked sources and place them under the configured data directory.

Dataset access and usage remain subject to the respective providers' terms and licenses.

---

## Experimental Setup

The default configuration includes the following settings:

| Parameter | Value |
|---|---:|
| Federated clients | 10 |
| Warm-up rounds | 3 |
| Scored rounds | 24 |
| Rows per window | 80 |
| Feature dimension | 16 |
| Low-rank update rank | 6 |
| Clipping norm | 1.0 |
| Default noise multiplier | 0.15 |
| Random seeds | 10 |
| Drift scenarios | 4 |

### Simulated Drift Scenarios

The experiments evaluate four concept-drift regimes:

| Drift Regime | Description |
|---|---|
| Abrupt | Sudden changes in network traffic distribution |
| Gradual | Progressive changes in network traffic distribution |
| Recurring | Previously observed traffic distributions reappear |
| Stealth | Distance-matched behavioural changes designed to challenge instantaneous geometric detection |

### Experimental Protocol

- Preprocessing parameters are fitted using training data.
- Calibration uses benign warm-up sessions.
- Labels are used for evaluation rather than as detector input.
- The notebook's `CONFIG` dictionary is the source of experimental settings.
- The configuration is exported as `config.json` together with a configuration hash.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/shailinsta/TRTD.git
cd TRTD
```

### 2. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required Python packages:

```bash
pip install numpy pandas scipy scikit-learn matplotlib jupyter pyarrow kagglehub
```

### Dependencies

| Package | Purpose |
|---|---|
| Python | Main programming environment |
| NumPy | Numerical computations |
| Pandas | Dataset processing |
| SciPy | Scientific computing |
| Scikit-learn | Machine learning and preprocessing |
| Matplotlib | Experimental visualizations |
| Jupyter | Notebook execution |
| PyArrow | Parquet dataset support |
| KaggleHub | Kaggle dataset retrieval |

For Kaggle-hosted datasets, configure your Kaggle credentials before executing the notebook.

---

## Running the Notebook

The primary experimental implementation is:

[`TRTD_v6.ipynb`](TRTD_v6.ipynb)

### Option 1: Google Colab

1. Open `TRTD_v6.ipynb` in Google Colab.
2. Execute the notebook cells sequentially.
3. Allow Google Drive access if persistent result storage is required.
4. If Google Drive is unavailable, the notebook continues using temporary Colab runtime storage.
5. Download `TRTD_results.zip` before the runtime ends if results are stored only in temporary storage.

### Option 2: Local Jupyter Notebook

Start Jupyter from the repository directory:

```bash
jupyter notebook TRTD_v6.ipynb
```

Execute the notebook cells in order.

The notebook creates the required data and output directories automatically.

---

## Data and Output Directories

By default, the notebook uses:

| Directory | Purpose |
|---|---|
| `TRTD_data/` | Downloaded and processed datasets |
| `TRTD_final_v6/` | Experimental outputs |

You can override these locations using environment variables.

**Linux / macOS**

```bash
export TRTD_DATA_DIR="/path/to/TRTD_data"
export TRTD_OUT_DIR="/path/to/TRTD_results"
```

**Windows PowerShell**

```powershell
$env:TRTD_DATA_DIR="D:\TRTD_data"
$env:TRTD_OUT_DIR="D:\TRTD_results"
```

---

## Smoke Test and Full Experiments

The notebook includes a smoke-test mode for checking whether the experimental pipeline executes correctly.

### Smoke Test

Enable smoke-test mode by setting:

```python
SMOKE_TEST = True
```

Alternatively, set the environment variable:

```bash
TRTD_SMOKE_TEST=1
```

Smoke-test mode uses synthetic data to verify pipeline execution.

> **Warning:** Smoke-test outputs are watermarked and must not be used as research findings, manuscript results, or submission evidence.

### Full Experiments

For the complete experimental campaign, keep:

```python
SMOKE_TEST = False
```

This is the default setting.

The notebook attempts to load the configured real datasets. If a dataset is unavailable, it reports the failure and skips that dataset rather than silently replacing missing real data with synthetic data.

### Verification Before Reporting Results

Before reporting experimental findings, verify that:

- All four datasets were successfully loaded.
- The experimental campaign completed.
- The configuration hash was recorded.
- The final output reports `SYNTHETIC numbers: False`.

---

## Experimental Results

The corrected manuscript reports results from the TRTD v6 experimental campaign using:

- 4 datasets
- 4 simulated drift regimes
- 10 confirmatory random seeds
- 3,880 recorded experimental runs

**Configuration hash:** `302aa743a2c2`

### Selected Findings

#### Full TRTD v2

The manuscript reports an overall mean Matthews Correlation Coefficient (MCC) of:

**0.346**

#### TRTD v2 Ablation Study

| Method | Overall MCC |
|---|---:|
| Full TRTD v2 | 0.346 |
| Distance-only | 0.375 |

Although distance-only achieves a higher overall MCC, the temporal residual improves performance under distance-matched stealth drift.

| Method | Stealth MCC |
|---|---:|
| Full TRTD v2 | 0.271 |
| Distance-only | 0.167 |

This indicates that temporal information provides additional detection value in the specifically evaluated stealth-drift scenario, although it does not improve overall MCC.

#### TRTD-R

The manuscript reports:

| Metric | Result |
|---|---:|
| Overall MCC | 0.816 ± 0.013 |
| Stealth MCC | 0.587 ± 0.038 |

#### Federated Baseline Comparison

| Method | Mean MCC |
|---|---:|
| Fed-Mahalanobis | 0.625 |
| Fed-IsolationForest | 0.750 |
| Fed-Autoencoder | 0.763 |
| **TRTD-R** | **0.816 ± 0.013** |

In this headline comparison, the baselines receive no privacy noise and TRTD-R is also evaluated without noise.

#### Privacy Analysis

For Full TRTD v2, the manuscript reports:

| Parameter | Value |
|---|---:|
| Noise multiplier (σ) | 1.0 |
| Privacy budget (ε) | 37 |
| Privacy parameter (δ) | 10⁻⁵ |
| Releases per client | 27 |

These findings should be interpreted alongside the experimental conditions and limitations described in the manuscript.

In particular:

- All concept drift is simulated.
- The stealth scenario is constructed to match the instantaneous distance signal.
- The privacy accountant's guarantee depends on the specified adjacency and participation assumptions.
- TRTD-R's headline baseline comparison is conducted without privacy noise.

---

## Generated Outputs

The notebook writes experimental results to the configured output directory.

The expected output structure is:

```text
TRTD_final_v6/
│
├── tables/
│   ├── *.csv
│   └── all_tables.xlsx
│
├── figures/
│   └── *.png
│
├── cache/
│
├── config.json
├── environment.json
├── runs.jsonl
│
└── TRTD_results.zip
```

### Output Description

| File / Directory | Description |
|---|---|
| `tables/` | Generated experimental tables |
| `figures/` | Generated figures saved at 200 DPI |
| `cache/` | Processed dataset files |
| `config.json` | Experiment configuration and hash |
| `environment.json` | Software and runtime environment details |
| `runs.jsonl` | Run-level records and experiment-resume information |
| `TRTD_results.zip` | Packaged experimental tables, figures, and metadata |

---

## Reproducibility

To reproduce the reported experimental campaign:

1. Use the committed `TRTD_v6.ipynb` and record its version.
2. Keep `SMOKE_TEST = False`.
3. Preserve `config.json`, `environment.json`, and `runs.jsonl`.
4. Record dataset versions and any manual download steps.
5. Keep the random seed list and experimental configuration unchanged.
6. Verify that all expected datasets were successfully loaded.
7. Confirm that the complete experimental campaign finished.
8. Report mean and standard deviation over seeds as defined by the notebook's tables and figures.
9. Do not use smoke-test results as experimental evidence.

### Statistical Analysis

For paired comparisons, the random seed is the unit of replication.

The notebook reports:

- Paired differences
- Exact sign-flip permutation tests
- Bootstrap confidence intervals over seeds
- Holm-adjusted p-values

Friedman and Nemenyi analyses over dataset-by-drift cells are treated as descriptive analyses.

---

## Limitations

The current experimental evaluation has the following limitations:

1. Concept drift is simulated; live network traffic is not evaluated.
2. The impact of detection decisions on service availability and user experience is not measured.
3. Scalability beyond the evaluated client and update settings remains to be established.
4. The distance-matched stealth scenario is designed around the distance signal and may favour temporal-residual methods.
5. Privacy guarantees must be interpreted under the notebook's specified add/remove client-round adjacency, clipping, release-count, and no-subsampling assumptions.
6. TRTD-R's headline baseline comparison is conducted without privacy noise and should not be interpreted as a private-method comparison.

---

## Citation

The associated research manuscript is titled:

**Temporal Riemannian Trust Assessment for Drift-Adaptive Continuous Verification in Federated Intrusion Detection.**

Please cite the manuscript and this repository when using this work.


---

## Contact

For questions regarding the implementation, experimental methodology, or research findings, please open an issue in this repository:

[https://github.com/shailinsta/TRTD](https://github.com/shailinsta/TRTD)

---

**Repository:** [shailinsta/TRTD](https://github.com/shailinsta/TRTD)  
**Main Implementation:** `TRTD_v6.ipynb`  
**Research Area:** Federated Learning · Riemannian Geometry · Concept Drift · Intrusion Detection · Zero-Trust Security
