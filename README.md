# SAGA-Net: Structure-Aware Geometry-Appearance Network for Multimodal Industrial Anomaly Detection

**Authors:** Xiaotian Chen, Hongbo Jiang*, Jingyang Hu, Siyu Chen, Lei Ye
**Affiliations:** Hunan University, Changsha, China; University of Science and Technology of China, Hefei, China

> *Corresponding author: Hongbo Jiang (hongbojiang2004@hnu.edu.cn)

## Overview

SAGA-Net is a reconstruction-based framework for **multimodal industrial anomaly detection (MIAD)** that fuses dense visual and geometric representations. It uses a **Unified Dense Geometric Prior (DGP)** to bridge heterogeneous sensors, spectral filtering to prevent modality interference, topology-preserving fusion, and joint residual evaluation to separate sensor noise from genuine defects.

## Motivation

Current MIAD methods face three main challenges:

- **Modality Interference:** Lack of early cross-modal interaction; direct feature concatenation causes spatial mismatch between 2D visual textures and 3D geometry distributions, obscuring important features.
- **Topology Degradation:** Rigid 1x1 point-to-pixel mappings during deep feature alignment disregard local spatial topologies vital for micro-structural defects.
- **Sensor Noise Sensitivity:** Simple distance metrics and memory banks cannot distinguish genuine physical defects from sensor noise, causing frequent false alarms on smooth normal backgrounds.

## Core Components

### 1. Unified Prior & Spatial-Geometric Filtering (UP-SGF)

To prevent dense RGB features from overwhelming sparse 3D cues, UP-SGF extracts high-frequency structural cues using a Laplacian kernel on the geometric prior, and generates an attention mask from the geometric prior via LayerNorm, 1x1 Conv, Sigmoid and bilinear upsampling. The mask safely modulates RGB features via a residual connection, protecting low-frequency nominal textures:

F_en = F_RGB + (F_RGB ⊙ M_attn)

### 2. Cross-viewpoint Synergistic Attention (CASA)

To solve topological degradation, CASA prevents structural information loss by aggregating local spatial contexts via large-kernel (7x7) depthwise convolutions. It then establishes fine-grained semantic-geometric correspondence through bidirectional cross-attention between 2D appearance and 3D geometry tokens.

### 3. Generative Residual Discriminator (GRD)

Replacing rigid heuristic distance metrics, GRD trains a data-driven multi-scale discriminator. It evaluates a joint residual map R_concat into which physically-coupled synthetic anomalies are injected through a hybrid noise N_hybrid (Perlin noise + geometric cutouts), so as to reliably separate genuine physical defects from sensor artifacts.

## Results


### MVTec 3D-AD (I-AUROC / AUPRO %)

| Method | Bagel | Cable G. | Carrot | Cookie | Rope | Tire | Mean |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SAGA-Net | 99.6 / 98.2 | 97.1 / 97.5 | 99.8 / 98.3 | 99.6 / 96.2 | 99.2 / 98.1 | 99.1 / 97.6 | **99.2 / 97.7** |

### Real-IAD D3 (I-AUROC / AUPRO %)

| Category | audio jack | common mode | connector | crimp box | ethernet | fuse holder | lego prop. | limit switch | Average |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SAGA-Net | 99.3/76.2 | 67.6/61.3 | 98.5/86.4 | 85.2/74.1 | 90.7/92.8 | 90.3/95.1 | 99.5/86.1 | 96.0/92.1 | **91.8/81.9** |

### Ablation Study (MVTec 3D-AD / Real-IAD D3)

| UP-SGF | CASA | GRD | MVTec I-AUROC | MVTec AUPRO | Real-IAD I-AUROC | Real-IAD AUPRO |
| --- | --- | --- | --- | --- | --- | --- |
| ✗ | ✗ | ✗ | 88.5 | 84.2 | 81.5 | 72.5 |
| ✓ | ✗ | ✗ | 93.7 | 89.4 | 84.3 | 75.2 |
| ✗ | ✓ | ✗ | 94.8 | 91.5 | 85.1 | 76.8 |
| ✗ | ✗ | ✓ | 92.4 | 88.1 | 84.8 | 77.1 |
| ✓ | ✓ | ✗ | 97.6 | 95.3 | 88.3 | 79.5 |
| ✓ | ✗ | ✓ | 96.5 | 94.1 | 87.2 | 78.5 |
| ✗ | ✓ | ✓ | 95.2 | 92.5 | 88.5 | 79.1 |
| ✓ | ✓ | ✓ | **99.2** | **97.7** | **91.8** | **81.9** |

## Datasets

- [MVTec 3D-AD](https://www.mvtec.com/company/research/datasets/mvtec-3d-ad)
- Real-IAD D3

## Code

The official implementation will be released soon. Stay tuned!

## Citation

If you find this work useful, please cite our paper (BibTeX will be available after publication).
