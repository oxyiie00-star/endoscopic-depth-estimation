# Monocular Endoscopic Depth Estimation

**Depth Anything V2 Small | Model Reproduction | Depth Calibration | Error Analysis**

## Overview

This project reproduces a monocular endoscopic depth estimation workflow using the C3VD dataset and a pretrained Depth Anything V2 Small model.

The project includes a constant-median-depth baseline, inverse-depth calibration, quantitative evaluation, and an exploratory depth-range correction experiment.

The implementation was independently reproduced in Python and PyTorch based on a BN5211 team course project. The original model architecture, pretrained weights, and dataset were developed by their respective authors.

## Methodology

The experimental pipeline consists of five main components:

1. **Baseline:** Compute the median valid depth from 61 development frames and use it as a constant prediction.
2. **Model Inference:** Generate depth predictions from RGB endoscopic images using pretrained Depth Anything V2 Small (ViT-S), with an input size of 518.
3. **Depth Calibration:** Fit an affine inverse-depth mapping using development data only, converting model outputs into metric depth in millimetres.
4. **Evaluation:** Evaluate predictions using AbsRel, RMSE, and δ1.25, averaging frame-level results across 103 test images.
5. **Depth-range Correction:** Analyze depth-dependent prediction bias and evaluate a linear post-processing correction.

Ground-truth codes 0 and 65535 are excluded from evaluation.

## Depth-range Correction

Development-set analysis identified systematic depth overestimation in deeper regions, particularly between 40 and 80 mm.

A linear correction was applied:

```python
corrected_depth = np.clip(
    d0 + alpha * (original_depth - d0),
    1e-6,
    100.0
)
```

Twelve parameter combinations were evaluated on the development set:

- Reference depth: 10, 20, 30, 40 mm
- Compression factor: 0.80, 0.90, 0.95

The configuration with the lowest development AbsRel was selected:

**Reference depth = 10 mm; compression factor = 0.80.**

## Experimental Results

| Method | AbsRel ↓ | RMSE (mm) ↓ | δ1.25 ↑ |
|---|---:|---:|---:|
| Constant-Median Baseline | 0.549902 | 17.691578 | 0.275154 |
| Depth Anything V2 Small | 0.296940 | 13.080432 | 0.391454 |
| Depth-range Correction | **0.288798** | **9.336481** | 0.356284 |

Compared with the calibrated pretrained model, depth-range correction:

- Reduced RMSE by approximately **28.6%**.
- Reduced AbsRel by approximately **2.7%**.
- Decreased δ1.25 from 39.15% to 35.63%.

The correction reduced some large depth errors but did not consistently improve relative accuracy or spatial boundary predictions.

Because the correction experiment was designed after initial test results had been examined, its findings are considered exploratory.

## Performance Comparison

### RMSE

![RMSE comparison](figures/RMSE_mm_comparison.png)

### AbsRel

![AbsRel comparison](figures/AbsRel_comparison.png)

### Delta Accuracy

![Delta accuracy comparison](figures/delta_1_25_comparison.png)

## Technologies

- Python
- PyTorch
- NumPy
- OpenCV
- Pandas
- Matplotlib
- Depth Anything V2 Small (ViT-S)
- Google Colab / Jupyter Notebook

## Repository Structure

```text
endoscopic-depth-estimation/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    └── Endoscopic_Depth_Estimation.ipynb
```

The repository contains the reproduction notebook and project documentation. Original datasets, pretrained weights, and large generated predictions are not included.

## Dataset and Model Setup

The notebook expects a project working directory containing:

```text
Endoscopic_Depth_Estimation/
├── data/
│   ├── trans_t1_a/
│   └── trans_t2_b/
├── checkpoints/
│   └── depth_anything_v2_vits.pth
└── reproduction/
    ├── notebooks/
    ├── outputs/
    ├── figures/
    ├── third_party/
    └── requirements.txt
```

The C3VD sequences contain 61 development frames and 103 test frames. Each frame requires paired RGB and ground-truth depth files.

The notebook can obtain the official Depth Anything V2 source code from its GitHub repository when the expected source directory is absent. The official Small checkpoint must be downloaded separately.

## Running the Project

### Google Colab

1. Prepare the dataset and pretrained checkpoint in Google Drive using the directory structure above.
2. Open `notebooks/Endoscopic_Depth_Estimation.ipynb` in Google Colab.
3. Select a GPU runtime if available.
4. Run all cells in order.
5. Find the generated predictions, evaluation tables, and figures under the `reproduction` directory.

The notebook defaults to the Google Drive project path:

`/content/drive/MyDrive/Endoscopic_Depth_Estimation`

### Local Python / Jupyter

1. Install a compatible Python environment and the dependencies in `requirements.txt`.
2. Prepare the same project working-directory structure locally.
3. Set `ENDOSCOPIC_PROJECT_DIR` to the absolute path of the working directory, or launch Jupyter from that directory.
4. Run the notebook in order.

The device-selection logic supports CUDA, Apple MPS where available, and CPU.

**Validation status:** The final notebook has completed an end-to-end reproduction in Google Colab with matching experimental results. Full local execution on macOS has not yet been verified.

## Outputs and Visual Analysis

The reproduction generates:

- Baseline and model evaluation CSV files
- Inverse-depth calibration parameters
- Raw and metric-depth prediction arrays
- Depth-range correction parameter comparisons
- Original versus corrected test metrics
- Representative visualizations for Frames 0058, 0066, 0064, and 0090

Generated data and large prediction arrays are excluded from the GitHub repository.

## Attribution

This project is an independent implementation and reproduction of a workflow originally developed in a BN5211 team course project.

The original team contributed to the project design, model evaluation, and experimental analysis. The reproduction does not claim authorship of the pretrained Depth Anything V2 architecture, its weights, or the C3VD dataset.

## References and External Resources

- [Depth Anything V2 — Official GitHub Repository](https://github.com/DepthAnything/Depth-Anything-V2)
- [Depth Anything V2 Small — Pretrained Checkpoint](https://huggingface.co/depth-anything/Depth-Anything-V2-Small)
- C3VD dataset — official citation and licensing details to be added after verification.

Dataset files, model weights, and third-party code remain subject to their respective licenses and usage terms.
