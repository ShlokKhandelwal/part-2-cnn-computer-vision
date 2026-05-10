# Part 2: Computer Vision Problem Formulation and CNN Prototype

## Overview
CNN-based image classifier to detect surface defects in manufactured products.

## Dataset
Source: [Masai Module 5 Dataset](https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing)
4 classes: normal, dent, scratch, stain | 480 images (120 per class)

## Results
- Test Accuracy: 98.96%
- F1-Score: 0.99 across all classes

## CNN Concepts

**What is convolution?** A convolution applies a small filter across the image to detect features like edges, textures, and shapes. Each filter learns to respond to a specific visual pattern.

**Why is pooling used?** Pooling reduces the spatial dimensions of feature maps, decreasing computation and making the model more robust to small shifts in the image.

**Why is ReLU used?** ReLU introduces non-linearity by outputting zero for negative values. This allows the network to learn complex patterns while being computationally efficient.

**Why CNNs over regular networks?** CNNs use shared weights through convolution, dramatically reducing parameters. They also preserve spatial relationships between pixels, which regular networks ignore by flattening images.

## Business Use Case: Manufacturing Quality Control
This CNN can be deployed on a production line to automatically inspect products for surface defects. A camera captures images of each product; the model classifies them as normal or defective (dent/scratch/stain). This reduces manual inspection costs and improves detection speed and consistency.

## Requirements
See requirements.txt
