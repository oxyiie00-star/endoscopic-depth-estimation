# Monocular Endoscopic Depth Estimation

**Reproduction and exploratory depth-range correction using Depth Anything V2 Small**

## Overview

This project investigates monocular depth estimation from endoscopic RGB images using the C3VD dataset. It reproduces a constant-median-depth baseline and evaluates a pretrained Depth Anything V2 Small model after development-set inverse-depth calibration. An exploratory linear post-processing correction is then tested to reduce systematic depth overestimation in deeper regions.

This is an independently implemented **reproduction of a team course project**. The pretrained network and its weights were developed by the Depth Anything V2 authors; the underlying dataset was created by its original authors. The work is not a new neural-network architecture or a model trained from scratch.

## Methods

1. **Baseline:** Calculate the median valid depth across 61 development frames and use it as a constant prediction (17.25948 mm).
2. **Inference:** Run the pretrained Depth Anything V2 Small (ViT-S) on RGB images with `input_size=518`.
3. **Calibration:** Fit an affine mapping from raw model output to inverse metric depth using development frames only, then convert to millimetres with bounded inverse-depth values.
4. **Evaluation:** Compute frame-level AbsRel, RMSE (mm), and delta accuracy at 1.25, then average equally across the 103 test frames. Ground-truth codes 0 and 65535 are excluded.
5. **Exploratory correction:** Compare 12 combinations of reference depth (10, 20, 30, 40 mm) and compression factor (0.80, 0.90, 0.95) on the development set. Select the lowest development AbsRel, then evaluate on the test sequence.

The correction is:

```text
corrected_depth = clip(d0 + alpha * (original_depth - d0), 1e-6, 100)
```

The selected parameters are `d0 = 10 mm` and `alpha = 0.80`.

## Reproduced results

| Method | AbsRel ↓ | RMSE (mm) ↓ | Delta < 1.25 ↑ |
|---|---:|---:|---:|
| Constant-median baseline | 0.549902 | 17.691578 | 0.275154 |
| Depth Anything V2 Small, calibrated | 0.296940 | 13.080432 | 0.391454 |
| Linear depth-range correction | 0.288798 | 9.336481 | 0.356284 |

The correction reduces RMSE by approximately **28.6%** relative to the calibrated model and slightly improves AbsRel, but decreases delta accuracy. A global value adjustment cannot directly repair spatial boundary errors. The correction was designed after the initial test results had been viewed, so its evaluation should be interpreted as **exploratory**, not as confirmation on a wholly untouched test set.

## Dataset and model

- **Dataset:** C3VD, with development sequence `trans_t1_a` (61 frames) and test sequence `trans_t2_b` (103 frames). Each frame requires an RGB `*_color.png` image and a ground-truth `*_depth.tiff` map.
- **Pretrained model:** Depth Anything V2 Small (ViT-S), with the official `depth_anything_v2_vits.pth` checkpoint.
- **Model implementation:** The current notebook imports the Depth Anything V2 source from `PartC_final_v03/core/third_party/Depth-Anything-V2`. This is a dependency of the original team handoff, **not** code authored for this reproduction.

Dataset images and pretrained checkpoint files are **not included** in this README or intended for upload to the public repository. Obtain them from their official sources subject to the applicable licenses and terms.

## Current notebook layout

The notebook currently expects the following **working-directory structure**:

```text
Endoscopic_Depth_Estimation/
├── data/
│   ├── trans_t1_a/
│   └── trans_t2_b/
├── checkpoints/
│   └── depth_anything_v2_vits.pth
├── PartC_final_v03/
│   └── core/third_party/Depth-Anything-V2/
└── reproduction/
    ├── notebooks/
    │   └── Endoscopic_Depth_Estimation_Clean.ipynb
    ├── outputs/
    ├── figures/
    └── requirements.txt
```

The `PartC_final_v03` dependency above is the existing team handoff structure. **Before publishing a standalone GitHub repository**, the model source dependency and notebook paths must be reorganized or documented with a reproducible official installation method. Do not publish the team's code without permission.

## Running the notebook

### Google Colab

1. Prepare the working-directory structure above in Google Drive.
2. Open `Endoscopic_Depth_Estimation_Clean.ipynb` in Colab and select a GPU runtime if available.
3. Run the notebook from top to bottom. The setup cell mounts Drive and defaults to `/content/drive/MyDrive/Endoscopic_Depth_Estimation`.
4. Predictions, metrics, and figures are written under `reproduction/outputs/` and `reproduction/figures/`.

### Local Python / Jupyter

1. Install a compatible Python environment and the dependencies listed in `reproduction/requirements.txt`. PyTorch installation may differ between macOS, CPU, and CUDA environments.
2. Prepare the same directory structure locally, including the official model source and checkpoint.
3. Launch Jupyter with the project root as the working directory, **or** set the environment variable `ENDOSCOPIC_PROJECT_DIR` to its absolute path.
4. Open the notebook and run cells in order. Device selection prefers CUDA, then Apple MPS where available, otherwise CPU.

**Status:** The full experiment has been run successfully in Colab. The notebook has not yet been validated end-to-end on a local Mac, and dependencies have not yet been pinned to a tested cross-platform lockfile.

## Outputs

The reproduction saves per-frame and summary CSV metrics, calibration parameters, original and corrected depth arrays, and visual comparisons for test frames `0058`, `0066`, `0064`, and `0090`. Large prediction arrays should remain outside a public Git repository.

## Attribution and scope

This work builds on a BN5211 group course project. The independently implemented reproduction covers the baseline, inference, calibration, evaluation, and depth-range correction workflow. The original project and experiment design involved multiple team members; the team contribution should be acknowledged in any public release. Check team permissions and third-party licenses before publishing code, dataset samples, or derived figures.

**External resources:**

- [Depth Anything V2 — official repository](https://github.com/DepthAnything/Depth-Anything-V2)
- [Depth Anything V2 Small — pretrained checkpoint](https://huggingface.co/depth-anything/Depth-Anything-V2-Small)

Add the exact C3VD dataset citation and license information from the dataset's official documentation before public release.
