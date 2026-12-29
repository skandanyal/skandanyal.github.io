---
layout: project
title: EdgeStream
permalink: /projects/EdgeStream/
description: An asynchronous, high-throughput C++20 edge video analytics engine featuring a bounded drop-oldest ring buffer, 3-tier TensorRT/CUDA/CPU fallback inference (YOLOv8 & RT-DETR-l), ByteTrack + 8-state Kalman Filter tracking, and async SQLite3 WAL telemetry.
tech: [C++20, Systems programming, YOLO, RT-DETR, ByteTrack, OpenCV, ONNXRuntime, TensorRT, SQLite3]
github_url: https://github.com/skandanyal/EdgeStream
date: 2026-11-15
order: 3
writeup: true
math: true
---

## Overview

**EdgeStream** is an asynchronous edge video analytics and inference engine written in modern **C++20**. Designed for memory-constrained hardware, it decouples camera-rate video ingestion from GPU-accelerated tensor inference (**YOLOv8** and NMS-free **RT-DETR-l**), **ByteTrack + 8-state Kalman Filter** multi-object tracking, and stream-time polygon zone compliance monitoring.

## Core Architecture

- **Lossy Bounded Ring Buffer:** Pre-allocated `RingBuffer<FramePacket>` (50-frame capacity) with an atomic drop-oldest eviction policy and monotonic stream timestamps (`stream_time_sec`) so live feeds never stall or cause unbounded memory growth.
- **3-Tier Fallback Inference:** Automatically routes execution across **Native TensorRT 11 (`.engine`, `enqueueV3`)** $\rightarrow$ **ONNX Runtime (CUDA EP)** $\rightarrow$ **ONNX on CPU (OpenCV DNN / ORT CPU)**, with architecture-aware postprocessing for YOLOv8 (NMS) and RT-DETR-l (NMS-free).
- **ByteTrack & Stream-Time Geofencing:** Two-stage **ByteTrack + 8-state Kalman Filter** (`BYTETRACK`, with legacy greedy `IOU` selectable) recovering occluded targets from low-confidence detections, paired with dual-anchor (footpoint + centroid) polygon dwell-time monitoring and a 0.75 s grace window driven by stream PTS.
- **Async SQLite3 WAL Telemetry:** Dedicated writer thread draining batches ($\le 30$ rows) via prepared `sqlite3_stmt` transactions in WAL mode to record throughput, queue depth, frame drops, and latency without blocking the inference loop.

## Empirical Benchmarks (1080p @ 30 FPS)

Measured on an AMD Ryzen 5 6600H (6C/12T, 8 GB DDR5) + NVIDIA RTX 3050 Laptop GPU (4 GB VRAM, Ampere `sm_86`, CUDA 13.3, TensorRT 11.0, ONNX Runtime 1.31) with a 50-frame ring buffer:

### Dense Multi-Target (`traffic2_30fps.mp4`)

![Dense Multi-Target Throughput]({{ '/assets/edgestream/edgestream_throughput_dense.png' | relative_url }})
*Average throughput (FPS) across TensorRT FP16 (uncapped & paced), ONNX CUDA EP, and CPU fallback backends on `traffic2_30fps.mp4`.*

| Setup                              | Backend    | Precision | Avg FPS | Peak FPS | Avg Queue Depth | Dropped |
| :--------------------------------- | :--------- | :-------- | :------ | :------- | :-------------- | :------ |
| YOLOv8n + ByteTrack (uncapped)     | TensorRT   | FP16      | 79.40   | 120.00   | 46.30 / 50      | 980     |
| YOLOv8s + ByteTrack (uncapped)     | TensorRT   | FP16      | 53.93   | 75.13    | 43.39 / 50      | 1,132   |
| RT-DETR-l + ByteTrack (uncapped)   | TensorRT   | FP16      | 26.94   | 38.58    | 39.10 / 50      | 1,208   |
| YOLOv8n + ByteTrack (paced)        | TensorRT   | FP16      | 28.44   | 120.00   | 0.02 / 50       | 0       |
| YOLOv8s + ByteTrack (paced)        | TensorRT   | FP16      | 28.56   | 76.15    | 0.10 / 50       | 0       |
| RT-DETR-l + ByteTrack (paced)      | TensorRT   | FP16      | 28.44   | 43.69    | 0.08 / 50       | 0       |
| YOLOv8n + ByteTrack (paced)        | GPU (CUDA) | FP16      | 29.70   | 117.12   | 0.24 / 50       | 0       |
| YOLOv8s + ByteTrack (paced)        | GPU (CUDA) | FP32      | 28.85   | 61.37    | 0.23 / 50       | 0       |
| RT-DETR-l + ByteTrack (paced)      | GPU (CUDA) | FP32      | 16.80   | 30.00    | 48.35 / 50      | 554     |
| YOLOv8n + ByteTrack (paced)        | CPU        | FP32      | 15.81   | 30.00    | 46.36 / 50      | 506     |
| YOLOv8n + ByteTrack (paced)        | CPU        | INT8      | 13.03   | 30.00    | 46.42 / 50      | 658     |
| YOLOv8s + ByteTrack (paced)        | CPU        | FP32      | 6.64    | 30.00    | 45.53 / 50      | 964     |

### Sparse Multi-Target (`2cats_30fps.mp4`)

![Sparse Multi-Target Throughput]({{ '/assets/edgestream/edgestream_throughput_sparse.png' | relative_url }})
*Average throughput (FPS) across TensorRT FP16 (uncapped & paced), ONNX CUDA EP, and CPU fallback backends on `2cats_30fps.mp4`.*

| Setup                              | Backend    | Precision | Avg FPS | Peak FPS | Avg Queue Depth | Dropped |
| :--------------------------------- | :--------- | :-------- | :------ | :------- | :-------------- | :------ |
| YOLOv8n + ByteTrack (uncapped)     | TensorRT   | FP16      | 97.42   | 120.00   | 34.82 / 50      | 862     |
| YOLOv8s + ByteTrack (uncapped)     | TensorRT   | FP16      | 57.88   | 77.77    | 42.71 / 50      | 771     |
| RT-DETR-l + ByteTrack (uncapped)   | TensorRT   | FP16      | 24.43   | 32.78    | 35.83 / 50      | 856     |
| YOLOv8n + ByteTrack (paced)        | TensorRT   | FP16      | 28.48   | 120.00   | 0.03 / 50       | 0       |
| YOLOv8s + ByteTrack (paced)        | TensorRT   | FP16      | 28.70   | 76.39    | 0.14 / 50       | 0       |
| RT-DETR-l + ByteTrack (paced)      | TensorRT   | FP16      | 28.54   | 32.48    | 0.51 / 50       | 0       |
| YOLOv8n + ByteTrack (paced)        | GPU (CUDA) | FP16      | 30.20   | 116.28   | 0.34 / 50       | 0       |
| YOLOv8s + ByteTrack (paced)        | GPU (CUDA) | FP32      | 29.00   | 62.58    | 0.32 / 50       | 0       |
| RT-DETR-l + ByteTrack (paced)      | GPU (CUDA) | FP32      | 13.64   | 30.00    | 47.18 / 50      | 494     |
| YOLOv8n + ByteTrack (paced)        | CPU        | FP32      | 16.09   | 30.00    | 44.96 / 50      | 342     |
| YOLOv8n + ByteTrack (paced)        | CPU        | INT8      | 13.06   | 30.00    | 46.28 / 50      | 444     |
| YOLOv8s + ByteTrack (paced)        | CPU        | FP32      | 6.83    | 30.00    | 44.14 / 50      | 668     |

### Ring Buffer Saturation & Drops

![Ring Buffer Queue Depth]({{ '/assets/edgestream/edgestream_queue_depth.png' | relative_url }})
*Average queue depth across the 50-frame ring buffer; real-time paced GPU runs stay between `0.02` and `0.51` frames.*

![Ring Buffer Dropped Frames]({{ '/assets/edgestream/edgestream_frame_drops.png' | relative_url }})
*Total drop-oldest frame evictions; all real-time paced TensorRT FP16 and ONNX CUDA YOLOv8 runs achieve `0` dropped frames.*

### Legacy IoU vs. ByteTrack (`YOLOv8n`, TensorRT FP16)

![Legacy IoU vs ByteTrack]({{ '/assets/edgestream/edgestream_iou_vs_bytetrack.png' | relative_url }})
*Legacy Greedy IoU vs. ByteTrack + 8-state Kalman Filter throughput (`YOLOv8n`, TensorRT FP16).*

![Async SQLite Speedup]({{ '/assets/edgestream/edgestream_sqlite_speedup.png' | relative_url }})
*Uncapped throughput speedup from offloading SQLite inserts to the async WAL writer thread (`2.28×` on `traffic2_30fps.mp4`, `2.54×` on `2cats_30fps.mp4`).*

| Workload             | Mode     | Legacy IoU (Avg FPS) | ByteTrack (Avg FPS) | Avg Queue (IoU / ByteTrack) | Dropped (IoU / ByteTrack) |
| :------------------- | :------- | :------------------- | :------------------ | :-------------------------- | :------------------------ |
| `traffic2_30fps.mp4` | Uncapped | 78.07                | 79.40               | 46.28 / 46.30               | 982 / 980                 |
| `traffic2_30fps.mp4` | Paced    | 28.42                | 28.44               | 0.03 / 0.02                 | 0 / 0                     |
| `2cats_30fps.mp4`    | Uncapped | 82.86                | 97.42               | 45.43 / 34.82               | 667 / 862                 |
| `2cats_30fps.mp4`    | Paced    | 28.50                | 28.48               | 0.03 / 0.03                 | 0 / 0                     |

- **Async SQLite Telemetry:** Offloading SQLite inserts to the async WAL writer thread increased uncapped TensorRT FP16 throughput by $1.9\times$–$2.5\times$ (e.g., YOLOv8n from `34.85` $\rightarrow$ `79.40 FPS` on `traffic2`, `38.36` $\rightarrow$ `97.42 FPS` on `2cats`).
- **Real-Time RT-DETR-l:** Compiling `rtdetr-l` to TensorRT FP16 brings paced throughput from `13.6–16.8 FPS` (ONNX CUDA FP32) up to `28.4–28.5 FPS` with `0` dropped frames.

## Proof of Concept & Visual Demonstrations

Both demonstrations below showcase execution captures of the pipeline running the higher-fidelity **YOLOv8s** (11.2M parameters) model accelerated on **NVIDIA GPU** at real-time 30 FPS:

### Scenario A: Sparse Target & Polygon Loitering Alert

*Demonstrates persistent track ID retention and spatial-temporal dwell monitoring. Once a target loiters inside the designated polygon for longer than the **3.0-second minimum dwell threshold**, the bounding box and geofence dynamically turn **RED**.*

![Sparse Tracking Demo]({{ '/assets/edgestream/cats_recording.gif' | relative_url }})

### Scenario B: Dense Multi-Vehicle Tracking & Ingestion Drain

*Demonstrates multi-object track persistence and greedy IoU data association across 20–36 concurrent vehicles in dense traffic. Under real-time GPU inference, the consumer worker drains the ring buffer with zero stalls and minimal frame loss.*

![Dense Traffic Demo]({{ '/assets/edgestream/traffic_recording.gif' | relative_url }})

## Verification

Covered by **29 automated GoogleTest cases** across 8 suites (`DetectorTest`, `RingBufferConcurrencyTest`, `RingBufferTest`, `KalmanFilterTest`, `ByteTrackerTest`, `TrackerTest`, `ZoneMonitorTest`, and `DatabaseTest`).
