---
layout: project
title: Remote Sensing Scene Classification
permalink: /projects/Remote-Sensing-Scene-Classification/
description: An end-to-end PyTorch and FastAPI deep learning pipeline for classifying satellite land-use and land-cover scenes on NWPU-RESISC45 with ResNet, EfficientNet, custom residual CNNs, and Grad-CAM explainability.
tech: [PyTorch, Docker, CNN architectures]
github_url: https://github.com/skandanyal/Remote-Sensing-Scene-Classification
date: 2026-09-15
order: 4
writeup: true
---

## Overview

**Remote Sensing Scene Classification** is an end-to-end computer vision pipeline for classifying land-use and land-cover (LULC) scenes from high-resolution satellite imagery using the **NWPU-RESISC45** benchmark dataset.

## Models & Pipeline

- **CNN Architectures:** PyTorch implementations of **ResNet-50**, **EfficientNet-B0**, **ResNet-18**, and a **Custom CNN** with explicit residual skip connections, batch normalization, and dropout.
- **Config-Driven Training:** Centralized YAML configuration (`configs/config.yml`) managing dataset splits, augmentations, hyperparameters, `.pth` checkpoints, and per-epoch `.json` history logs.
- **Grad-CAM Explainability:** Visual attention heatmaps highlighting the satellite image regions driving each classification.

## Serving & Deployment

- **FastAPI Inference Backend:** REST endpoints (`/health`, `/api/v1/models`, `/api/v1/predict`, `/api/v1/explain`, `/api/v1/predict_dual`) for single-model inference, Base64 Grad-CAM overlays, and side-by-side ResNet-50 vs. EfficientNet-B0 comparison.
- **Web Interface & Docker:** Lightweight web frontend served directly by FastAPI, packaged with a `Dockerfile` and automated `pytest` unit/integration tests.
