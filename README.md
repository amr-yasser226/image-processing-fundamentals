# Image Processing Fundamentals

Spatial-domain image processing techniques implemented in Python with OpenCV. This project covers core operations including brightness and contrast adjustment, histogram equalization, adaptive contrast enhancement, spatial filtering, and thresholding methods.

---

## Table of Contents

- [Overview](#overview)
- [Techniques Implemented](#techniques-implemented)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Usage](#usage)
- [Sample Results](#sample-results)
- [References](#references)

---

## Overview

This project demonstrates fundamental spatial-domain image processing operations commonly used as preprocessing steps in computer vision pipelines. Each technique is implemented from first principles using OpenCV and NumPy, with side-by-side visual comparisons to illustrate the effect of different parameters and approaches.

**Course**: Computer Vision (DSAI 352) -- Zewail City University of Science and Technology

---

## Techniques Implemented

### Brightness and Contrast Adjustment
- Linear intensity transformation using `cv2.convertScaleAbs()`
- Alpha (contrast) and beta (brightness) parameter tuning
- Visual comparison of original vs. adjusted outputs

### Histogram Equalization
- Global histogram equalization for contrast enhancement
- Before/after histogram distribution analysis
- Demonstration on grayscale images with poor contrast

### CLAHE (Contrast Limited Adaptive Histogram Equalization)
- Tile-based local histogram equalization with clip limit
- Comparison against global histogram equalization
- Parameter analysis: clip limit and tile grid size effects

### Gaussian Filtering
- Gaussian blur with multiple kernel sizes: 3x3, 5x5, 7x7, 11x11, 15x15
- Demonstration of the smoothing vs. detail-preservation trade-off
- Visual comparison across all kernel configurations

### Median Filtering
- Salt-and-pepper noise injection and removal
- Median filter as the optimal denoiser for impulse noise
- Kernel size comparison for noise suppression effectiveness

### Sharpening
- Laplacian-based sharpening kernel (3x3)
- Convolution-based edge enhancement using `cv2.filter2D()`
- Before/after comparison on blurred input images

### Thresholding
- Global fixed-value thresholding
- Otsu's automatic threshold selection (inter-class variance maximization)
- Adaptive mean thresholding (local neighborhood-based)
- Adaptive Gaussian thresholding (weighted local neighborhood)
- Side-by-side comparison of all four methods

---

## Project Structure

```
image-processing-fundamentals/
├── README.md
├── .gitignore
├── notebook/
│   └── image_processing_fundamentals.ipynb
└── assets/
    ├── brightness_contrast_sample.jpg
    ├── histogram_equalization_input.jpg
    ├── histogram_equalized_sample.jpg
    ├── noise_sample.jpeg
    ├── sharpening_sample.jpeg
    └── threshold_sample.jpeg
```

---

## Requirements

- Python 3.8+
- OpenCV (`opencv-python`)
- NumPy
- Matplotlib

Install dependencies:

```bash
pip install opencv-python numpy matplotlib
```

---

## Usage

Open the notebook in Jupyter or Google Colab:

```bash
cd notebook/
jupyter notebook image_processing_fundamentals.ipynb
```

All image paths are configured relative to the `assets/` directory. When running locally, ensure the working directory is set to `notebook/`.

---

## Sample Results

| Technique | Input | Output |
|-----------|-------|--------|
| Histogram Equalization | Low-contrast grayscale image | Full dynamic range utilization |
| CLAHE | Unevenly illuminated image | Locally adaptive contrast enhancement |
| Gaussian Blur (15x15) | Original image | Smoothed with large-kernel averaging |
| Median Filter (5x5) | Salt-and-pepper noise | Clean image with preserved edges |
| Adaptive Thresholding | Variable-brightness document | Locally binarized with clean text |

---

## References

- Gonzalez, R. C. and Woods, R. E. *Digital Image Processing*, 4th Edition. Pearson, 2018.
- OpenCV Documentation: [Image Processing Tutorials](https://docs.opencv.org/4.x/d2/d96/tutorial_py_table_of_contents_imgproc.html)
- Zuiderveld, K. "Contrast Limited Adaptive Histogram Equalization." *Graphics Gems IV*, pp. 474-485, 1994.
