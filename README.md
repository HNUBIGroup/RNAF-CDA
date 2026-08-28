# NAF-CDA

NAF-CDA is a robust node-adaptive fusion framework for predicting circRNA–disease associations. The framework integrates multi-source circRNA and disease similarity networks, reliable negative sampling, global/local graph inference, confidence-adaptive fusion, dynamic-rank matrix completion, and similarity-based propagation smoothing.

## Overview

NAF-CDA is designed for circRNA–disease association prediction under sparse known association data. Given a circRNA–disease association matrix, the model generates prediction scores for candidate circRNA–disease pairs and evaluates the results using 5-fold cross-validation.

The main modules include:

- Adaptive multi-source similarity fusion for circRNAs and diseases
- Similarity-constrained reliable negative sampling
- Global and local graph inference
- Confidence-adaptive fusion
- Dynamic-rank matrix completion
- Similarity-based propagation smoothing

## Repository structure

```text
NAF-CDA/
├── ASKF.py                    # Adaptive similarity fusion module
├── DGI.py                     # Manifold-regularized heterogeneous graph inference
├── Global_similarity.py       # Global similarity calculation
├── Local_similarity.py        # Local KNN-based similarity normalization
├── known.py                   # Safe 5-fold data generation and negative sampling
├── RNAFCDA.py                 # Main prediction and evaluation script
├── run_ablation.py            # Script for running ablation experiments
├── data/
│   └── CircR2Disease/
│       ├── association1.txt
│       ├── circFuncSimilarity1.txt
│       ├── disease semantic similarity.txt
│       └── circSeqSimilarity.txt        # optional
└── Output/                    # Generated results
```

## Requirements

NAF-CDA was developed and evaluated using Python 3.9.13. The exact package versions used to generate the reported results are listed below:

* Python 3.9.13
* NumPy 1.24.4
* pandas 1.4.2
* SciPy 1.9.1
* scikit-learn 1.6.1

NumPy is used for numerical and matrix computations, pandas is used for tabular data processing, SciPy is used for distance calculations, and scikit-learn is used for five-fold cross-validation and performance evaluation.

The required packages can be installed using:

```bash
python -m pip install numpy==1.24.4 pandas==1.4.2 scipy==1.9.1 scikit-learn==1.6.1
```

The installed environment can be verified using:

```bash
python -c "import sys, numpy, pandas, scipy, sklearn; print('Python:', sys.version.split()[0]); print('NumPy:', numpy.__version__); print('pandas:', pandas.__version__); print('SciPy:', scipy.__version__); print('scikit-learn:', sklearn.__version__)"
```

The expected output is:

```text
Python: 3.9.13
NumPy: 1.24.4
pandas: 1.4.2
SciPy: 1.9.1
scikit-learn: 1.6.1
```

PyTorch is not required for model computation. If PyTorch is already installed, the main script only sets its random seed for consistency; otherwise, NAF-CDA can run normally without it.

### Tested computational environment

All reported NAF-CDA experiments were executed using the following computational environment:

* Operating system: Microsoft Windows, version 10.0.26200
* CPU: Intel(R) Core(TM) i5-14600KF
* System memory: 31.85 GB
* GPU: Not used


## Data preparation

## Data availability and preparation

All processed input files required to reproduce the experiments on the four benchmark datasets—CircR2Disease, CircRNADisease, Circ2Disease, and CircR2Disease2—are provided in [`data.zip`](./data.zip) in this repository. No additional dataset collection or preprocessing is required.

After cloning or downloading the repository, extract `data.zip` into the repository root.

Windows PowerShell:

```powershell
Expand-Archive -Path .\data.zip -DestinationPath . -Force
```

Linux/macOS:

```bash
unzip data.zip -d .
```

After extraction, the expected directory structure is:

```text
NAF-CDA/
├── data/
│   ├── CircR2Disease/
│   │   ├── association1.txt
│   │   ├── circFuncSimilarity1.txt
│   │   ├── disease semantic similarity.txt
│   │   └── circSeqSimilarity.txt
│   ├── CircRNADisease/
│   │   ├── association1.txt
│   │   ├── circFuncSimilarity1.txt
│   │   ├── disease semantic similarity.txt
│   │   └── circSeqSimilarity.txt
│   ├── Circ2Disease/
│   │   ├── association1.txt
│   │   ├── circFuncSimilarity1.txt
│   │   ├── disease semantic similarity.txt
│   │   └── circSeqSimilarity.txt
│   └── CircR2Disease2/
│       ├── association1.txt
│       ├── circFuncSimilarity1.txt
│       ├── disease semantic similarity.txt
│       └── circSeqSimilarity.txt
└── Output/
```

### Input-file descriptions

| File                              | Description                                                                                                                                                                                                                      |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `association1.txt`                | Binary circRNA–disease association matrix. Rows represent circRNAs and columns represent diseases. A value of 1 denotes a validated association, whereas 0 denotes an unknown pair rather than a confirmed negative association. |
| `circFuncSimilarity1.txt`         | CircRNA functional similarity matrix.                                                                                                                                                                                            |
| `disease semantic similarity.txt` | Disease semantic similarity matrix.                                                                                                                                                                                              |
| `circSeqSimilarity.txt`           | Optional circRNA sequence similarity matrix used only when `USE_BERT=True`.                                                                                                                                                      |

### Processed dataset statistics

| Dataset        | circRNAs | Diseases | Validated associations |
| -------------- | -------: | -------: | ---------------------: |
| CircR2Disease  |      585 |       88 |                    650 |
| CircRNADisease |      298 |       33 |                    270 |
| Circ2Disease   |      249 |       59 |                    310 |
| CircR2Disease2 |    2,738 |      275 |                  3,515 |

Complete experimental outputs are available from the following external folder:

* [Download complete experimental results](https://pan.quark.cn/s/70aa4f5cf592)

```

### Input files

| File | Description |
|---|---|
| `association1.txt` | Binary circRNA–disease association matrix. Rows represent circRNAs and columns represent diseases. A value of 1 indicates a known association, and 0 indicates an unknown pair. |
| `circFuncSimilarity1.txt` | circRNA functional similarity matrix. |
| `disease semantic similarity.txt` | Disease semantic similarity matrix. |
| `circSeqSimilarity.txt` | Optional circRNA sequence similarity matrix. It is used only when `USE_BERT=True`. |

## Usage

### 1. Set the dataset name

In both `known.py` and `RNAFCDA.py`, set:

```python
DATASET_NAME = "CircR2Disease"
```

To run another dataset, replace `CircR2Disease` with the target dataset folder name.

### 2. Generate safe 5-fold cross-validation data

Run:

```bash
python known.py
```

This script performs 5-fold splitting, reconstructs fold-specific similarity matrices using only training associations, selects training negative samples, and saves the generated fold files under `Output/`.

### 3. Run NAF-CDA prediction and evaluation

After running `known.py`, run:

```bash
python RNAFCDA.py
```

The script reads the generated fold files, calculates prediction scores, evaluates AUC, AUPR, Accuracy, Recall, Precision, and F1-score, and saves the results.

## Output files

The output files are saved in the `Output/` directory.

Typical output files include:

```text
Output/
├── CircR2Disease_full_5_fold_cv_safe/
│   ├── fold_1/
│   │   ├── association_train.txt
│   │   ├── circRNA_SMF-D1.txt
│   │   ├── disease_SMF-D1.txt
│   │   ├── known-D1.txt
│   │   ├── unknown-D1.txt
│   │   ├── test-known-D1.txt
│   │   └── test-unknown-D1.txt
│   └── cv_summary.txt
├── CircR2Disease_full_safe_5cv_fold_metrics.csv
├── CircR2Disease_full_safe_5cv_summary.csv
└── explain_full/
```

The final cross-validation summary is saved as:

```text
Output/<DATASET_NAME>_<ABLATION_MODE>_safe_5cv_summary.csv
```

## Ablation experiments

Ablation experiments can be controlled using the environment variable `ABLATION_MODE`.

Available modes:

| Mode | Description |
|---|---|
| `full` | Complete NAF-CDA model |
| `wo_askf` | Without adaptive similarity fusion |
| `wo_rns` | Without reliable negative sampling |
| `wo_drc` | Without dynamic-rank matrix completion and smoothing |
| `base` | Base model without ASKF, RNS, and DRC |

### Run one ablation mode

Linux/macOS:

```bash
ABLATION_MODE=wo_askf python known.py
ABLATION_MODE=wo_askf python RNAFCDA.py
```

Windows CMD:

```cmd
set ABLATION_MODE=wo_askf
python known.py
python RNAFCDA.py
```

### Run all ablation modes

```bash
python run_ablation.py
```

## Reproducibility notes

- Five-fold cross-validation partitions were generated in `known.py` using a fixed seed of 99.
- For fold `f` (`f = 1, ..., 5`), the test-negative and training-negative sampling seeds were set to `99 + 1000f + 1` and `99 + 1000f + 2`, respectively.
- The main prediction and evaluation script used a fixed seed of 2024 for Python and NumPy, and for PyTorch when it was available.
- The generated fold assignments and sampled pairs were saved under `Output/` and reused in subsequent evaluations.
- All association-dependent similarity matrices and fused networks were reconstructed independently within each fold using only the training associations.
- Association-independent functional, semantic, and sequence-similarity inputs remained fixed within each dataset snapshot.
- Reliable negative sampling was used only for training-negative selection and threshold determination.
- Test negatives were randomly selected from unknown pairs without reliable-negative-sampling filtering.
- Classification thresholds were determined from training samples and then applied directly to held-out test samples.

## Citation

If you use this code, please cite:

```text
NAF-CDA: A Robust Node-Adaptive Fusion Framework for circRNA–Disease Association Prediction.
```

## License

This project is released under the MIT License.

## Contact

For questions or issues, please open an issue in this repository.
