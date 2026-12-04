# ACT-Tail90

This repository accompanies our paper:

**Out-of-Distribution Detection via Intermediate-Layer
Activation Anomalies and Tail-Aware Compensation**

Xi Chen, Yi Zhang, Xinru Shi, and Lei Dong.

## Overview

ACT-Tail90 is a post-hoc out-of-distribution (OOD)
detection enhancement framework that combines
class-conditional intermediate-layer activation anomaly
modeling with tail-aware compensation.

## Key Features

- No classifier retraining required.
- Class-conditional intermediate-layer activation anomaly modeling.
- Quantile mapping and calibration using only ID data.
- Tail-aware compensation to mitigate direct-fusion interference.
- Compatibility with diverse OOD scoring mechanisms.

## Experimental Settings

The framework is evaluated under multiple settings:

- CIFAR-10 Balanced CE
- CIFAR-10 CE Long-Tail
- CIFAR-10 HARD-4
- Cross-architecture evaluation with DenseNet121
- ImageNet-1K STANDARD-4
- ImageNet-1K Near-OOD
- ImageNetV2 distribution shift

## Code Availability

The source code, experimental configurations, and
reproduction instructions are currently being prepared.
