
# Single-Molecule Localization in Fluorescence Microscopy

## Overview
This project investigates the effect of Gaussian noise on
single-molecule localization accuracy in simulated fluorescence
microscopy images.

## Objectives
- Generate synthetic fluorescent spots using a 2D Gaussian PSF.
- Implement intensity-weighted centroid estimation.
- Implement 2D Gaussian fitting.
- Compare localization accuracy under different noise conditions.

## Methodology
1. Generate a synthetic fluorescent spot.
2. Add Gaussian noise at different intensity levels.
3. Estimate molecule positions using both localization methods.
4. Calculate Euclidean localization error.
5. Conduct repeated experiments and statistical analysis.

## Experimental Setup
- Image size: 31 x 31 pixels
- True molecule position: (15.4, 14.7)
- PSF sigma: 2 pixels
- Noise levels: 0, 5, 10, 20, 30, 50
- Trials per noise level: 50
- Total simulated trials: 300

## Experimental Findings
- Localization error increased with increasing noise.
- Gaussian fitting achieved lower mean localization error
  across the tested nonzero noise levels.
- Gaussian fitting reduced mean localization error by
  approximately 25% to 58%.
- Both methods achieved subpixel mean localization accuracy.

## Limitations
The experiment uses synthetic images, a simplified Gaussian
PSF, a fixed molecule position and additive Gaussian noise.
Results may differ for real fluorescence microscopy images.

## Technologies
- Python
- NumPy
- SciPy
- Pandas
- Matplotlib
- Google Colab

## Project Status
Completed initial simulation and comparative analysis.
