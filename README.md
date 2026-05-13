# Wavelet-Based Image Denoising and Reconstruction

## Overview

This project implements image processing techniques including image visualization, wavelet decomposition, image reconstruction, and denoising using Haar Wavelet Transforms.

The system focuses on preserving image quality while reducing noise through adaptive thresholding techniques.

---

## Features

- Read and display PGM grayscale images
- Multi-level Haar Wavelet Decomposition
- Inverse Wavelet Reconstruction
- Adaptive image denoising using soft thresholding
- Comparison with Mean, Median and BayesShrink filters

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- SciPy

---

## Performance Metrics

### Reconstruction
- MSE: 0.0108

### Denoising
- MSE: 0.0099
- SSIM: 0.7894

---

## Files

- `wavelet_image_denoising.ipynb` → Main implementation notebook
- `report.pdf` → Technical report
- `data/` → Input image datasets

---

## Future Improvements

- Support for additional wavelet families
- Color image denoising
- GUI integration
- Real-time image processing
