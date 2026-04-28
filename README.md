# MSCR-Net: Multi-Scale Convolutional Refinement Network

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Dataset: Mendeley Data](https://img.shields.io/badge/Dataset-PSMCMD-blue)](https://data.mendeley.com/datasets/jain2025psmcmd)
[![Python: 3.8+](https://img.shields.io/badge/python-3.8+-green.svg)](https://www.python.org/)

Official implementation of **MSCR-Net**, a computationally efficient and robust multi-scale convolutional neural network designed for plant disease classification in complex environmental conditions.

---

## 📌 Overview

**MSCR-Net** addresses the challenges of real-world agricultural imaging, such as illumination variation, background clutter, and varying lesion sizes. Unlike many modern architectures, MSCR-Net avoids heavy attention mechanisms, instead leveraging a hierarchical multi-scale approach to capture fine-grained and coarse spatial patterns with minimal complexity.

### Key Innovations:
* **Hierarchical Multi-Scale Module:** Utilizes parallel $1 \times 1$ and $3 \times 3$ convolutional operations to learn features across varying lesion sizes and textures.
* **Post-Convolution Refinement:** Enhances semantic consistency and suppresses redundant or noisy activations.
* **Dual Global Pooling:** Integrates both **Global Average Pooling (GAP)** and **Global Max Pooling (GMP)** to aggregate global context and prominent features.
* **Attention-Free Efficiency:** Demonstrates that a well-designed multi-scale architecture can outperform attention-based models by reducing redundancy and instability.

---

## 📊 Performance

Evaluated on the **PSMCMD** dataset, MSCR-Net demonstrates state-of-the-art stability and accuracy:

| Metric | Value |
| :--- | :--- |
| **Accuracy** | **96.70%** |
| **F1-Score** | **87%** |
| **Precision** | **87%** |
| **Recall** | **87%** |

---

## 📁 Dataset: PSMCMD

The **Papaya–Sugarcane Multi-Crop Multi-Disease (PSMCMD)** dataset is a unified benchmark comprising high-resolution leaf images.

### Class Distribution
| Crops | Diseases | Count | Crops | Diseases | Count |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sugarcane** | Banded Chlorosis | 471 | **Sugarcane** | Viral Disease | 316 |
| | Brown Spot | 1722 | | Smut | 1194 |
| | Brown Rust | 314 | | Yellow Leaf | 650 |
| | Dried Leaves | 343 | **Papaya** | Anthracnose | 710 |
| | Grassy Shoot | 346 | | Bacterial Spot | 916 |
| | Healthy | 430 | | Curl | 1170 |
| | Pokkah Boeng | 297 | | Healthy | 456 |
| | Sett Rot | 642 | | Ring Spot | 1066 |

### Dataset Link

https://data.mendeley.com/datasets/5555cvmmgb/7

### Data Augmentation
To ensure robustness, the following pipeline is applied:
* **Geometric:** Random Flipping ($\pm90^\circ$), Scaling ($0.8-1.2\times$), Rotation ($\pm25^\circ$), and Zooming ($20\%$).
* **Photometric:** Controlled adjustments of brightness ($\pm20\%$), contrast ($\pm15\%$), and color saturation.

### Citation
If you use this work or the PSMCMD dataset, please cite:
\bibitem{jain2026psmcmd}
Anand, A. K. J., Nain, N., \& Jain, A. (2026). 
\newblock {PSMCMD}. 
\newblock \emph{Mendeley Data}, V7. 
\newblock \url{https://doi.org/10.17632/5555cvmmgb.7}


\bibitem{jain2025attention}
A. K. Jain and N. Nain, "Attention-Enhanced Hybrid CNN Architecture for Multi-Crop and Multi-Disease Classification: A Case Study on Papaya and Sugarcane," in \textit{10th International Conference on Computer Vision and Image Processing (CVIP 2025)}, Springer, 2025, pp. 20--31.	

---
### Training
python train.py --data_path ./data/PSMCMD --epochs 50 --batch_size 32
## 🚀 Getting Started

### Installation
```bash
git clone [https://github.com/username/MSCR-Net.git](https://github.com/username/MSCR-Net.git)
cd MSCR-Net
pip install -r requirements.txt

