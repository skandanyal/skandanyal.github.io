---
layout: project
title: EdgeStream
permalink: /projects/EdgeStream/
description: An asynchronous, high-throughput C++20 edge video analytics engine featuring a bounded drop-oldest ring buffer, 3-tier TensorRT/CUDA/CPU fallback inference, greedy IoU multi-object tracking, and microsecond SQLite3 telemetry.
tech: [C++20, Systems programming, YOLO, OpenCV, ONNXRuntime, TensorRT, SQLite3]
github_url: https://github.com/skandanyal/EdgeStream
date: 2026-11-15
order: 3
writeup: true
---

## Overview

**EdgeStream** is an asynchronous edge video analytics and inference engine written in modern **C++20**. Designed for memory-constrained hardware, it decouples camera-rate video ingestion from GPU-accelerated tensor inference, multi-object tracking, and polygon zone compliance monitoring.

## Core Architecture

- **Lossy Bounded Ring Buffer:** Pre-allocated `RingBuffer<cv::Mat>` with an atomic drop-oldest eviction policy so live feeds never stall or cause unbounded memory growth.
- **3-Tier Fallback Inference:** Automatically routes execution across **Native TensorRT 11 (`.engine`)** $\rightarrow$ **ONNX Runtime (CUDA EP)** $\rightarrow$ **ONNX on CPU (OpenCV DNN / ORT CPU)**.
- **Tracking & Geofencing:** Greedy IoU multi-object tracker with 3-frame occlusion coasting and dual-anchor (footpoint + centroid) polygon dwell-time monitoring with a 0.75 s grace window.
- **Telemetry:** Microsecond-precision throughput, queue depth, frame drops, and latency logged to an embedded **SQLite3** database.

## Empirical Benchmarks (1080p @ 30 FPS)

Measured on an AMD Ryzen 5 6600H + NVIDIA RTX 3050 Laptop GPU (4 GB VRAM, Ampere `sm_86`) with a 50-frame ring buffer:

| Setup              | Backend     | Precision | Avg FPS | Peak FPS | Avg Queue Depth |
| :----------------- | :---------- | :-------- | :------ | :------- | :-------------- |
| YOLOv8n (uncapped) | TensorRT 11 | FP16      | 38.36   | 54.85    | 40.03 / 50      |
| YOLOv8s (uncapped) | TensorRT 11 | FP16      | 30.83   | 39.24    | 36.86 / 50      |
| YOLOv8n (paced)    | GPU (CUDA)  | FP16      | 30.77   | 47.72    | 3.83 / 50       |
| YOLOv8s (paced)    | GPU (CUDA)  | FP32      | 30.11   | 36.07    | 9.67 / 50       |
| YOLOv8n            | CPU         | FP32      | 12.24   | 30.00    | 45.53 / 50      |

## Verification

Covered by **16 automated GoogleTest cases** across 6 suites (`DetectorTest`, `RingBufferConcurrencyTest`, `RingBufferTest`, `TrackerTest`, `ZoneMonitorTest`, and `DatabaseTest`).
