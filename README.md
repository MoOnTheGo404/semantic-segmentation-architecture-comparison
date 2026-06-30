# Semantic Segmentation Architecture Comparison

A deep learning computer vision project comparing semantic segmentation architectures on the Pascal VOC dataset.

## Overview

This project compares multiple semantic segmentation approaches for pixel-level image classification. The goal was to evaluate how different architecture choices affect segmentation quality, data efficiency, and training behavior.

The project focused on FCN-style segmentation, U-Net-style segmentation, and DeepLab-style segmentation using PyTorch, transfer learning, data augmentation, GPU acceleration, and mIoU-based evaluation.

## Motivation

Semantic segmentation is an important computer vision task where each pixel in an image is assigned a class label. Unlike image classification, segmentation requires both object recognition and spatial localization.

This project was designed to explore:

- How different segmentation architectures perform on the same dataset
- How transfer learning affects segmentation performance
- How data size affects model quality
- What types of visual errors appear in pixel-level predictions

## Dataset

This project used the Pascal VOC 2012 semantic segmentation dataset, which contains images labeled across 21 classes including background.

Raw data is not included in this repository due to size and licensing considerations. See `data/README.md` for dataset setup notes.

## Models Compared

The project compared segmentation architectures including:

- FCN-style model with VGG-based feature extraction
- U-Net-style model with ResNet-style encoder
- DeepLab-style model using dilated convolutions and ASPP-style context aggregation

## Training Pipeline

The training pipeline included:

- Image and mask preprocessing
- Data augmentation
- Transfer learning with pretrained encoders
- Cross-entropy loss
- Mixed precision training
- GPU acceleration
- Training on different dataset subset sizes
- Model evaluation using pixel-level metrics and mIoU

## Experiments

Experiments included:

- Architecture comparison
- Data efficiency testing using different training subset sizes
- Transfer learning analysis
- Visual comparison of predicted segmentation masks
- Error analysis across object boundaries and small objects

## Evaluation

Models were evaluated using:

- Mean Intersection over Union (mIoU)
- Pixel-level prediction quality
- Validation performance
- Qualitative mask visualization
- Comparison across training subset sizes

## Key Findings

- Architecture choice significantly affected segmentation quality.
- Transfer learning improved performance and training stability.
- DeepLab-style context aggregation helped with larger scene understanding.
- Smaller objects and object boundaries remained challenging.
- Increasing training data improved mask consistency and generalization.

## Tech Stack

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Google Colab / GPU runtime
- Pascal VOC 2012

## Repository Structure

```text
semantic-segmentation-architecture-comparison/
├── README.md
├── requirements.txt
├── notebooks/
├── reports/
├── figures/
└── data/