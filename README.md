TRTD: Temporal Riemannian Trust Deformation

Research code for drift-adaptive continuous verification in federated network intrusion detection.

This repository contains the implementation and experimental notebook for TRTD, a framework that studies continuous Zero-Trust verification when network traffic changes over time. It represents network behaviour using symmetric positive-definite (SPD) covariance matrices and evaluates changes in behaviour using Riemannian geometry.

The main implementation is [TRTD_v6.ipynb](TRTD_v6.ipynb). The notebook includes data loading and preprocessing, SPD geometry, federated client/server updates, drift simulation, privacy accounting, detector variants, baselines, evaluation, statistical analysis, and figure/table generation.



Scope: The experiments use simulated concept drift on public intrusion-detection datasets. They do not establish performance on live production traffic.

Research objectives

The experiments investigate:





Continuous session verification under changing network conditions.



The contribution of geometric distance, temporal residuals, and adaptive thresholds.



Federated detection across heterogeneous clients.



The effect of low-rank communication and Gaussian privacy noise.



Comparison with label-free federated anomaly-detection baselines.



Row-level trust estimation using the TRTD-R extension.

Methods

The repository evaluates two related methods:





TRTD v2: A session-level method that combines affine-invariant Riemannian distance, an outward temporal residual, and a drift-adaptive decision threshold.



TRTD-R: A refined row-level method based on a federated mixture of Gaussian components with SPD covariance matrices. It uses row-level likelihood evidence and a peer reference to reduce false isolation during common drift.

The notebook also implements the following label-free federated baselines:





Fed-Mahalanobis



Fed-IsolationForest



Fed-Autoencoder

TRTD v2 and TRTD-R are distinct methods. In particular, the TRTD-R headline verifier does not use the parallel-transported temporal residual as its trust-score evidence; temporal information enters through geodesic state tracking and the adaptive threshold.

Datasets

The default experiment configuration uses four public datasets:







Dataset



Source





UNSW-NB15



UNSW-NB15 dataset





NF-CSE-CIC-IDS2018



Kaggle dataset mirror





CIDDS-001



Kaggle dataset mirror





Edge-IIoTset



Kaggle dataset

The notebook downloads the UNSW-NB15 CSV files and retrieves the Kaggle-hosted datasets with kagglehub. Existing local dataset files are reused. If automatic retrieval fails, download the required files from the linked sources and place them under the configured data directory.

Dataset access and use remain subject to each provider's terms and license.

Experimental setup

The default configuration in the notebook includes:







Setting



Value





Federated clients



10





Warm-up rounds



3





Scored rounds



24





Rows per window



80





Feature dimension



16





Low-rank update rank



6





Clipping norm



1.0





Default noise multiplier



0.15





Random seeds



10





Drift scenarios



Abrupt, gradual, recurring, stealth

The four drift scenarios are simulated in the notebook. Preprocessing is fitted using training data, calibration uses benign warm-up sessions, and labels are used for evaluation rather than as detector input.

The notebook's CONFIG dictionary is the source of the experiment settings. It is exported as config.json together with a configuration hash.

Installation

Clone the repository:

git clone https://github.com/shailinsta/TRTD.git
cd TRTD

Install the main Python dependencies:

python -m pip install --upgrade pip
pip install numpy pandas scipy scikit-learn matplotlib jupyter pyarrow kagglehub

The notebook uses Python, NumPy, pandas, SciPy, scikit-learn, and Matplotlib. pyarrow is used for Parquet data, and kagglehub is used to retrieve Kaggle datasets.

Running the notebook

Google Colab





Open TRTD_v6.ipynb in Google Colab.



Run the notebook cells in order.



Allow Google Drive access if you want results saved persistently.



If Google Drive is unavailable, the notebook continues using the Colab runtime storage.



Download TRTD_results.zip before the runtime ends if results are stored only on the temporary runtime.

Local Jupyter

Start Jupyter from the repository directory:

jupyter notebook TRTD_v6.ipynb

Run the cells in order. The notebook creates its data and output directories automatically.

Data and output directories

By default, the notebook uses TRTD_data for datasets and TRTD_final_v6 for outputs. You can override these locations with environment variables:

# Linux / macOS
export TRTD_DATA_DIR="/path/to/TRTD_data"
export TRTD_OUT_DIR="/path/to/TRTD_results"

# Windows PowerShell
$env:TRTD_DATA_DIR="D:\TRTD_data"
$env:TRTD_OUT_DIR="D:\TRTD_results"

Smoke test and full experiments

The notebook includes a smoke-test mode to check that the pipeline runs.

To enable it, set SMOKE_TEST = True in the notebook or set:

TRTD_SMOKE_TEST=1

Smoke-test mode uses synthetic data. Its outputs are watermarked and must not be used as research findings, paper results, or submission evidence.

For the full experiment, keep SMOKE_TEST = False (the default). The notebook attempts to load the configured real datasets. If a dataset is unavailable, it reports the failure and skips that dataset; it does not silently replace missing real data with synthetic data.

Before reporting results, check the final notebook status and confirm that:





All four datasets were loaded.



The campaign completed.



The configuration hash is recorded.



The output reports SYNTHETIC numbers: False.

Results

The corrected manuscript reports results from the v6 campaign using four datasets, four simulated drift regimes, and ten confirmatory seeds (3,880 recorded runs; configuration hash 302aa743a2c2).

Selected findings reported in the manuscript:





Full TRTD v2: Mean MCC of 0.346 across datasets and drift regimes.



TRTD v2 ablation: Distance-only achieves a higher overall MCC (0.375) than Full TRTD v2 (0.346). The temporal residual improves MCC under distance-matched stealth drift (0.271 versus 0.167 for distance-only), but does not improve overall MCC.



TRTD-R: Mean MCC of 0.816 ± 0.013, with 0.587 ± 0.038 under stealth drift.



Baseline comparison: The manuscript reports mean MCC values of 0.625 for Fed-Mahalanobis, 0.750 for Fed-IsolationForest, and 0.763 for Fed-Autoencoder. In this headline comparison, the baselines receive no privacy noise and TRTD-R is also evaluated without noise.



Privacy analysis: For Full TRTD v2, the manuscript reports an accountant value of ε = 37 per client at noise multiplier σ = 1, after 27 releases with δ = 10⁻⁵.

These results should be interpreted with the experimental conditions and limitations described in the manuscript. In particular, all drift is simulated, the stealth scenario is constructed to match the distance signal, and the privacy accountant's guarantee depends on its stated adjacency and participation assumptions.

Generated outputs

The notebook writes results to the configured output directory. Main outputs include:

TRTD_final_v6/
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





tables/ contains generated experiment tables.



figures/ contains generated figures (saved at 200 dpi).



cache/ stores processed dataset files.



config.json records the experiment configuration and hash.



environment.json records software and runtime environment details.



runs.jsonl stores run-level records and supports resuming completed runs.



TRTD_results.zip packages the tables, figures, and run metadata.

Reproducibility

For reproducible experiments:





Use the committed TRTD_v6.ipynb and record its version.



Keep SMOKE_TEST=False.



Preserve config.json, environment.json, and runs.jsonl.



Record the dataset versions and any manual download steps.



Keep the random seed list and configuration unchanged when reproducing the reported campaign.



Confirm that all expected datasets loaded and that the campaign completed.



Report mean and standard deviation over seeds as defined by the notebook's tables and figures.



Do not treat smoke-test results as experimental evidence.

For paired comparisons, the seed is the unit of replication. The notebook reports paired differences, exact sign-flip permutation tests, bootstrap confidence intervals over seeds, and Holm-adjusted p-values. Friedman and Nemenyi analyses over dataset-by-drift cells are treated as descriptive.

Limitations





Drift is simulated; live network traffic is not evaluated.



The effect of detection decisions on service availability and user experience is not measured.



Scalability beyond the evaluated client and update settings remains to be established.



The distance-matched stealth scenario is designed around the distance signal and may favour temporal-residual methods.



Privacy guarantees should be interpreted under the notebook's specified add/remove client-round adjacency, clipping, release count, and no-subsampling assumptions.



TRTD-R's headline baseline comparison is conducted without privacy noise; it should not be interpreted as a private-method comparison.

Citation

The associated manuscript is titled:

Temporal Riemannian Trust Assessment for Drift-Adaptive Continuous Verification in Federated Intrusion Detection.

Please cite the manuscript and this repository when using the work. Add the final author list, publication venue, year, DOI, and repository release/tag when those details are confirmed.

Contact

For questions about the implementation or research, please open an issue in this repository.
