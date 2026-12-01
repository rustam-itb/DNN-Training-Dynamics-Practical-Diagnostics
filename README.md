# Deep Neural Networks: Training Dynamics and Practical Diagnostics

Reproducibility materials for the Fashion-MNIST case study in the book chapter **Deep Neural Networks: Training Dynamics and Practical Diagnostics**, by Rustam, Mahmoud Alsakhnini, Korhan Cengiz, and Hassan Alhuzali.

**Release status:** Pre-publication archive prepared for author review. This folder has not yet been published as a GitHub repository or deposited in Zenodo. Add the final public URL and DOI, if minted, before citing it in the manuscript.

## What is included

- `FashionMNIST_DNN_Training_Diagnostics.ipynb`: complete Python/PyTorch notebook for the baseline, learning-rate, dropout, weight-decay, and early-stopping experiments.
- `FashionMNIST_DNN_outputs/data_split.json`: exact fixed train/validation row indices (split seed 2026).
- `FashionMNIST_DNN_outputs/protocol_manifest.json`: recorded experimental protocol and data file SHA-256 hashes.
- `FashionMNIST_DNN_outputs/experiment_config.csv`: six unique experimental configurations.
- `FashionMNIST_DNN_outputs/training_history.csv`: 495 epoch records across 18 completed runs.
- `FashionMNIST_DNN_outputs/gradient_diagnostics.csv`: 39,600 sampled gradient records.
- `FashionMNIST_DNN_outputs/validation_summary.csv`, `validation_summary_aggregate.csv`, `test_summary.csv`, `confusion_matrix.csv`, `test_classification_report_seed11.csv`: outcomes used in the chapter.
- `FashionMNIST_DNN_outputs/checkpoint_metadata.csv` and `checkpoints/`: recorded checkpoint details and 18 model checkpoint files.
- `FashionMNIST_DNN_outputs/environment.json`: recorded versions, device and data checksums with the author's private local filesystem path removed.
- `figures/`: grayscale/vector-ready figures from the revised chapter.

## Dataset and directory arrangement

**The original Fashion-MNIST dataset is not redistributed**. Obtain the four original IDX files from the Fashion-MNIST project: https://github.com/zalandoresearch/fashion-mnist . Put them in a sibling directory named `Fashion MNIST`:

```
repository-root/
  FashionMNIST_DNN_Training_Diagnostics.ipynb
  FashionMNIST_DNN_outputs/    # archived results + checkpoints
  figures/                     # publication figures
  Fashion MNIST/               # LOCAL ONLY, excluded from git
    train-images-idx3-ubyte
    train-labels-idx1-ubyte
    t10k-images-idx3-ubyte
    t10k-labels-idx1-ubyte
```

Run the notebook **with the repository root as the Jupyter working directory**. It also supports the equivalent CSV dataset, but the recorded experiments used IDX. The code checks the data file hashes in the protocol record; use the same original IDX files for exact data provenance.

## Reproducing the study

1. Use Python with PyTorch, NumPy, pandas, Matplotlib, scikit-learn, and Jupyter. Recorded versions and hardware are in `FashionMNIST_DNN_outputs/environment.json`; these are provenance, not a promise of identical results on other devices.
2. Open `FashionMNIST_DNN_Training_Diagnostics.ipynb` from the repository root, where `Fashion MNIST/` is accessible.
3. Keep `RUN_MODE = 'smoke'` to check the workflow on a small subset. It writes to `FashionMNIST_DNN_outputs_smoke/`, separate from the archived results.
4. To reproduce the entire experiment, set `RUN_MODE = 'full'`. **Important:** because the archive already contains the 18 completed checkpoints, the notebook may skip these existing runs. To train from scratch, rename the existing `FashionMNIST_DNN_outputs/` folder to `FashionMNIST_DNN_outputs_archived/` before running in full mode. Preserve the archive to retain the original results.
5. The notebook records the data split, configuration, three seeds (11, 29, 47), training/validation history, sampled gradient norms, checkpoint metadata, and validation-only selection. Official test evaluation occurs only after full completion and validation-based configuration selection.

### Interpreting the results

The study compares six unique configurations over 18 full runs. The final configuration is chosen by **minimum mean validation cross-entropy across three seeds**, selecting the learning rate 0.0001 configuration. The original test data were not used for model or checkpoint selection. The archived plots and numeric tables correspond to the submitted chapter; code-generated plots may differ stylistically from the publication-ready figures.

## Privacy, authorship, and licensing

Paths identifying the author's local user account and private institutional directories have been removed from the archived metadata, and checkpoint paths are repository-relative. Raw Fashion-MNIST image files are deliberately excluded. Before public release, authors should check all files, confirm ownership of the notebook and figures, select a suitable license, and approve public distribution of model checkpoints. **No software license or repository DOI has been assigned automatically.**

## Citation

Citation metadata are in `CITATION.cff`. Once the GitHub release and/or Zenodo archive is created, add the real repository URL/DOI to this README and to Section 6.2 of the book chapter. Do not cite a prospective DOI as though it already exists.
