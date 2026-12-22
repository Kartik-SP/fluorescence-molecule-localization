# Single-Molecule Localization in Fluorescence Microscopy

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kartik-SP/fluorescence-molecule-localization/blob/main/Single_Molecule_Localization.ipynb)

## Overview
This computational project investigates how additive Gaussian noise affects single-molecule localization accuracy in simulated fluorescence microscopy images. It compares intensity-weighted centroid estimation with 2D Gaussian fitting.

## Objectives
- Simulate an isolated fluorescent spot using a 2D Gaussian point spread function (PSF).
- Implement both subpixel localization methods.
- Evaluate how noise affects localization error through repeated experiments.

## Methodology
1. Generate a synthetic fluorescent spot with a known subpixel position.
2. Add zero-mean Gaussian noise without clipping the image.
3. Estimate the center using both methods on the same central 13 × 13 pixel region. The centroid uses the known background; the Gaussian fit estimates five parameters, including background.
4. Calculate Euclidean distance between the estimated and true center in pixels.
5. Compare mean error, standard deviation (SD), RMSE and failed estimates.

## Experimental Setup

| Parameter | Value |
|---|---|
| Image size | 31 × 31 pixels |
| True molecule position (x, y) | (15.4, 14.7) |
| Amplitude / background | 200 / 10 intensity units |
| PSF sigma | 2 pixels |
| Noise SD | 0, 5, 10, 20, 30, 50 intensity units |
| Trials per condition | 50 |
| Total trials / localization estimates | 300 / 600 |
| Random seed | 45 |

The zero-noise condition is a deterministic baseline. Nonzero noise conditions use independent noise realizations, paired across the two methods.

## Experimental Findings

| Noise SD | Centroid mean error (px) | Gaussian fit mean error (px) | Error reduction |
|---:|---:|---:|---:|
| 0 | 0.0064 | ≈ 0 | — |
| 5 | 0.0542 | 0.0230 | 57.5% |
| 10 | 0.1059 | 0.0531 | 49.9% |
| 20 | 0.1759 | 0.0966 | 45.1% |
| 30 | 0.2459 | 0.1571 | 36.1% |
| 50 | 0.3419 | 0.2564 | 25.0% |

![Mean localization error by noise level](results/figures/mean_error.png)

Error bars represent one standard deviation of localization error.

- Mean localization error increases with noise for both methods.
- Gaussian fitting reduces mean localization error by approximately 25–58% at nonzero noise levels.
- Both methods achieve mean subpixel accuracy in the tested simulation.
- All 600 localization estimates succeeded in this run.

## Reproduce the Experiment
1. Open [the notebook in Google Colab](https://colab.research.google.com/github/Kartik-SP/fluorescence-molecule-localization/blob/main/Single_Molecule_Localization.ipynb).
2. Select **Runtime → Run all**.
3. The notebook generates CSV files and figures under `results/`. No external dataset or GPU is needed.

For a local Jupyter environment, use Python 3.13 (the tested environment) and install the dependencies with `pip install -r requirements.txt`, then open and run the notebook. Results can differ slightly in floating-point precision across library versions.

## Results
- [Per-trial localization estimates](results/localization_results.csv)
- [Aggregated metrics](results/summary.csv)
- [Synthetic spot](results/figures/synthetic_spot.png)
- [Noise comparison](results/figures/noise_comparison.png)
- [Estimated positions](results/figures/localization.png)
- [Mean error comparison](results/figures/mean_error.png)
- [RMSE comparison](results/figures/rmse.png)

## Limitations and Future Work
The fitted Gaussian model matches the simulated PSF. The experiment uses only one isolated molecule at a fixed position and brightness, with additive Gaussian noise and approximate prior detection. The centroid assumes a known background; the Gaussian fit estimates background and starts with the simulated width. Real fluorescence images may include shot noise, PSF mismatch and multiple overlapping molecules. Future work could investigate these conditions and evaluate real microscopy images.

## Technologies
Python, NumPy, SciPy, Pandas, Matplotlib, Google Colab.

## Reference
Thompson, Larson and Webb (2002), *Precise nanometer localization analysis for individual fluorescent probes*. [DOI: 10.1016/S0006-3495(02)75618-X](https://doi.org/10.1016/S0006-3495(02)75618-X).

## Project Status
Completed initial synthetic simulation and comparative analysis.
