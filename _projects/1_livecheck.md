---
layout: page
title: LiveCheck
description: Face liveness and verification service for KYC-style selfie checks
img: assets/img/projects/livecheck.png
importance: 1
category: machine learning
---

<style>
  a.btn-outline-primary:hover,
  a.btn-outline-primary:focus {
    color: var(--global-hover-text-color);
    text-decoration: none;
  }
</style>

**One selfie in, one decision out.** An OpenCV quality gate, a CNN that tells real faces from presentation attacks (prints, screens, masks), and face matching against a reference photo, served as a containerized FastAPI service on ONNX Runtime.

<a href="https://github.com/emeelkaa/livecheck" class="btn btn-outline-primary" role="button">Code on GitHub</a>

#### Results

| Metric                           | Result                                |
| -------------------------------- | ------------------------------------- |
| Liveness (MobileNetV3, test set) | ACER 0.94% (APCER 0.83%, BPCER 1.06%) |
| Worst attack type                | tablet replay, APCER 3.33%            |
| Service latency, CPU             | 57 ms median per request (Docker)     |
| ONNX Runtime vs PyTorch          | 3.0× faster liveness inference        |

All accuracy numbers are measured within CelebA-Spoof, on subject-disjoint splits.

#### What I built

- **Data:** a subject-disjoint, balanced 24k-image subset of CelebA-Spoof.
- **Model:** MobileNetV3 vs ResNet-18 fine-tuned in PyTorch, tracked in MLflow; evaluated with the ISO/IEC 30107-3 metrics, broken down by 10 attack types and lighting.
- **Quality gate:** YuNet face detection plus sharpness and brightness checks, with thresholds calibrated on data. It stops 12.6% of attacks at a 3.7% retake rate.
- **Matching:** SFace embeddings and FAISS gallery search.
- **Serving:** FastAPI with Pydantic schemas, upload validation and per-step timings; ONNX Runtime and OpenCV only, in a slim Docker image without PyTorch.
- **Failure analysis:** missed attacks are mostly clean, tightly framed replays with no screen border or paper edge in view; some "false rejections" are label noise in the dataset.

**Stack:** PyTorch · OpenCV · FastAPI · Docker · ONNX Runtime · MLflow · FAISS · pytest
