# PWP_Real_World_Project
# Satellite Cloud Removal Pipeline

This project provides an automated, Python-based pipeline designed to remove clouds, atmospheric haze, and cloud shadows from satellite imagery. It leverages classical Computer Vision dehazing techniques combined with modern Deep Learning-based inpainting using LaMa (Resolution-robust Large Mask Inpainting).

## Features
- **Atmospheric Haze & Thin Cloud Dehazing**: Uses a modified Dark Channel Prior (DCP) algorithm to clean up semi-transparent clouds without modifying clear terrain underneath.
- **Heuristic Mask Generation**: Detects thick clouds and associated shadows using HSV-color space and Haze-Optimized Transforms (HOT).
- **High-Quality Deep Inpainting**: Replaces thick clouds and shadows using the robust Simple-LaMa model to realistically fill in missing ground data.
- **Colab Optimized**: Supports direct file upload, visual comparisons (Original, Mask, and Final side-by-side), and download capabilities within Google Colab.

## Project Architecture
1. **Dehazing**: Thin cloud layer reduction utilizing a localized dark channel transmission estimation and smooth blending to retain natural terrain contrast.
2. **Masking**: Dual-thresholding combining standard HSV limits with a Haze-Optimized Transform metric to accurately outline bright clouds and their neighboring cast shadows.
3. **Inpainting**: Fast inpainting utilizing LaMa on the identified masks, blended softly back onto the dehazed base using a Gaussian-blurred alpha-mask.

## Installation
Install all necessary dependencies by running:
```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install opencv-python pillow numpy fire
pip install --no-deps simple-lama-inpainting
Usage
Run the pipeline directly in your Jupyter or Colab notebook:

Execute the processing script cell.
Upload a cloudy satellite image when prompted.
The pipeline will automatically generate a cloud-free output and display a side-by-side preview containing: [Original Image | Cloud & Shadow Mask | Final Output].
The resulting cloudless image will be saved on disk with the suffix _cloudless.png.
