# CKG Reasoner — Computational Reproducibility Package

## 1. Article Information

**Title:** Knowledge-Grounded Clinical Diagnostic Reasoning without
Outcome-Label Training: A Symbolic–Probabilistic Framework

**Authors:** Surajit Das, Debopam Sil, Kingsuk Sarkar

**Corresponding author:** Surajit Das

**Email:** mr.surajitdas@gmail.com

**Original software repository:**
https://github.com/anpub01/CKG_REASONER

## 2. Purpose of the Package

This supplementary material provides the computational
reproducibility package associated with the manuscript.

It contains the frozen CKG Reasoner implementation,
disease-specific knowledge representations, executable
experimental scripts, dataset mapping documentation,
aggregate experimental results, and numerical verification
tests.

The package enables researchers to inspect the reasoning
architecture and reproduce the reported computational
experiments after obtaining the required source datasets.

## 3. Package Structure

```text
CKG_Reproducibility/
|
|-- README.md
|-- VERIFICATION_SUMMARY.md
|-- V3_EXTENSION_PROTOCOL.md
|-- environment.txt
|-- requirements.txt
|
|-- reasoner/
|   |-- Frozen CKG Reasoner implementation
|   |-- Disease-specific knowledge representations
|   |-- Schema mappings
|   |-- Implementation documentation
|
|-- data/
|   |-- manifest.json
|   |-- data_dictionary.csv
|
|-- expected/
|-- archived_results/
|-- runs/
|-- extension_results/
|-- tests/
|
|-- reproduce.py
|-- run_all.py
|-- run_extensions.py
|-- supervised_logistic.py
|-- verify_matched.py
|-- extension_validation.py
|-- extension_acquisition.py
|-- plot_extensions.py
```

## 4. System Requirements

The experiments were executed using Python 3.12.16.

The recorded software environment is provided in
`environment.txt`, and the required Python dependencies
are specified in `requirements.txt`.

The main dependencies include:

- NumPy
- pandas
- scikit-learn
- SciPy
- PyYAML
- Matplotlib
- joblib
- threadpoolctl

For maximum reproducibility, use the recorded Python
version and the pinned dependency versions.

## 5. Installation

### Step 1: Extract the supplementary archive

Extract `ESM_1.zip` and navigate to the extracted
`CKG_Reproducibility` directory.

```bash
cd CKG_Reproducibility
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment.

For Windows:

```bash
.venv\Scripts\activate
```

For Linux or macOS:

```bash
source .venv/bin/activate
```

### Step 3: Install the dependencies

```bash
python -m pip install -r requirements.txt
```

The experimental scripts use the bundled CKG Reasoner
implementation. No separate installation of the original
GitHub repository is required.

## 6. Dataset Acquisition and Preparation

The evaluation uses six retrospective clinical cohorts,
comprising a total of 11,289 records.

| ID | Target disease | Records | Data source |
|----|----------------|---------|-------------|
| A | Dengue | 1,000 | Kaggle |
| B | Dengue | 1,523 | Mendeley Data |
| C | Malaria | 2,190 | Mendeley Data |
| D | Influenza | 4,569 | Dryad |
| E | Dengue | 989 | Kaggle |
| F | Dengue | 1,018 | Mendeley Data |

### Dataset links

**Dataset A:**

https://www.kaggle.com/datasets/kawsarahmad/dengue-dataset-bangladesh

**Dataset B:**

https://doi.org/10.17632/6fsrsk3mb8.2

**Dataset C:**

https://doi.org/10.17632/t8n3z7s89h.4

**Dataset D:**

https://doi.org/10.5061/dryad.t7n48

**Dataset E:**

https://www.kaggle.com/datasets/aravind3505/dengue-detection-dataset-clinical-data

**Dataset F:**

https://doi.org/10.17632/673swz9tb4.1

### Expected input filenames

Place the prepared dataset snapshots inside the `data/`
directory with the following filenames:

```text
data/
|-- 5_kaggle_bangladesh_Dengue.csv
|-- C2_D4_Dengue_Hematological_1523.csv
|-- C3_M1_Malaria_Bangladesh_2190.csv
|-- C4_I1_Thailand_Influenza_4569.csv
|-- Dengue_diseases_dataset.csv
|-- Dengue_clinical_dataset.csv
|-- manifest.json
|-- data_dictionary.csv
```

The `data/manifest.json` file contains:

- Original dataset URLs.
- Expected input filenames.
- Expected record counts.
- SHA-256 checksums of the exact experimental snapshots.

The `data/data_dictionary.csv` file provides
dataset-variable and mapping information.

The public dataset downloads may differ from the exact
experimental input snapshots in preprocessing, column
naming or file representation. Renaming a downloaded
file alone does not establish equivalence.

Exact numerical reproduction requires matching the
SHA-256 checksums and expected record counts.

If the exact input snapshots cannot be reconstructed
from the public sources, please contact the corresponding
author, subject to the applicable data redistribution
permissions.

## 7. Reproducing the Primary Experiments

After installing the required dependencies and preparing
all six datasets, execute:

```bash
python run_all.py
```

This command runs the primary computational reproduction
workflow, including:

1. Knowledge-grounded diagnostic reasoning.
2. Candidate-specific evidence activation.
3. Supporting and contradictory evidence accumulation.
4. Missing-aware canonical evidence normalization.
5. Disease-profile similarity calculation.
6. Diagnostic Evidence Coverage calculation.
7. Outcome-label-independent K-means assignment.
8. Computation of retrospective evaluation metrics.
9. Core component ablation and bootstrap analyses.
10. Reconstructed supervised logistic-regression analyses.
11. Matched comparator numerical verification.

The primary experiment uses the standardized
four-coordinate representation:

```text
S0 = [P_evidence, r, c, Confidence_Score]
```

The number of K-means clusters is fixed at K = 2.

The medical knowledge and reasoning parameters are not
fitted to the cohort outcome labels. However, the
retrospective K-means assignment stage estimates its
centroids from the derived evidence coordinates.

Reference outcome labels are used for retrospective
evaluation rather than knowledge-grounded scoring.

The reconstructed logistic-regression estimates are
provided separately and are not claimed to reproduce
the historical logistic-regression results in the
manuscript.

## 8. Reproducing Individual Cohorts

To execute the primary reproduction script independently:

```bash
python reproduce.py
```

To evaluate only Dataset A:

```bash
python reproduce.py --cohorts A
```

To evaluate multiple selected datasets:

```bash
python reproduce.py --cohorts A D
```

To execute all six cohorts explicitly:

```bash
python reproduce.py --cohorts A B C D E F
```

Generated primary results are written to the `runs/`
directory by default.

## 9. Reproducing the Extended Experiments

After completing the primary reproduction workflow,
execute:

```bash
python run_extensions.py
```

This command runs the additional retrospective validation
experiments described in the manuscript:

- Twelve directed dengue source-to-target transport tests.
- Held-out within-cohort assignment.
- Fixed-rule diagnostic assignment.
- Selective assignment and risk–coverage analysis.
- Masked-evidence acquisition simulation.
- Generation of risk–coverage plots.

The extension protocol is described in
`V3_EXTENSION_PROTOCOL.md`.

Generated results are stored in `extension_results/`.

## 10. Running Individual Analyses

The individual analytical scripts can also be executed
separately.

### Supervised logistic-regression analysis

```bash
python supervised_logistic.py
```

### Matched comparator verification

```bash
python verify_matched.py
```

### Extended validation

```bash
python extension_validation.py
```

### Masked-evidence acquisition simulation

```bash
python extension_acquisition.py
```

### Risk–coverage figure generation

```bash
python plot_extensions.py
```

Run prerequisite experiments before executing dependent
scripts. The recommended execution order is `run_all.py`
followed by `run_extensions.py`.

## 11. Software Verification

To run the included reconstruction and smoke tests:

```bash
python -m unittest discover -s tests -v
```

The package contains the recorded verification outcomes
in `VERIFICATION_SUMMARY.md` and the corresponding
numerical verification files.

The recorded verification includes:

- Six dataset checksum and record-count checks.
- 462 primary numerical fixture checks.
- 63 matched comparator metric checks.
- Four reconstruction and smoke tests.

These verification results were recorded during the
package preparation. They do not constitute independent
third-party replication.

## 12. Main Experimental Outputs

| Output file | Description |
|-------------|-------------|
| `runs/main_results.csv` | Primary six-cohort evaluation results |
| `runs/verification.csv` | Numerical fixture verification |
| `runs/matched_verification.csv` | Matched comparator verification |
| `runs/logistic/logistic_results.csv` | Reconstructed logistic-regression results |
| `extension_results/transport.csv` | Cross-cohort transport results |
| `extension_results/holdout.csv` | Held-out assignment results |
| `extension_results/fixed_rule.csv` | Fixed-rule evaluation |
| `extension_results/selective.csv` | Selective prediction results |
| `extension_results/acquisition_summary.csv` | Evidence acquisition results by cohort |
| `extension_results/acquisition_pooled.csv` | Pooled evidence acquisition results |
| `extension_results/frozen_models.json` | Frozen assignment configurations |
| `extension_results/risk_coverage.pdf` | Risk–coverage visualization |

The `expected/` directory provides numerical reference
fixtures, while `archived_results/` contains previously
recorded ablation and robustness analyses.

## 13. Data Protection and Availability

This supplementary package deliberately excludes the
raw patient-level datasets and patient-specific inference
outputs to respect the applicable data redistribution
conditions.

Data source identifiers, checksums, schema documentation,
computational code and aggregate experimental results
are supplied instead.

The scripts may regenerate patient-level outputs locally
when executed with the appropriate input datasets.
Such outputs should not be redistributed without
appropriate authorization.

## 14. Scope and Limitations

The package supports computational reproduction of the
implemented retrospective reasoning and evaluation
procedures.

It does not establish:

- Prospective clinical validity.
- Clinical deployment readiness.
- Calibrated diagnostic probabilities.
- Comparative predictive superiority.
- Validated clinical abstention thresholds.
- Clinical effectiveness of an interactive diagnostic policy.
- Validated FOL/LLM-generated clinical explanations.

The FOL-compatible explanation interfaces and proposed
LLM verbalization workflow should be distinguished from
the experimentally evaluated computational pipeline.

The supplementary archive has not been independently
rerun against newly downloaded source datasets.

## 15. Citation and Contact

Researchers using this package should cite the associated
manuscript and acknowledge the original dataset sources.

The original CKG Reasoner project is available at:

https://github.com/anpub01/CKG_REASONER

For questions concerning the implementation, dataset
preparation or reproducibility, please contact:

Surajit Das
Corresponding Author
Independent Researcher
Kolkata, India
Email: mr.surajitdas@gmail.com
