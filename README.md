# QMANet: Quantum-Enhanced Anomaly Detection in Surveillance Videos

> A hybrid classical-quantum deep learning framework for automated anomaly detection in surveillance video streams.

**Internship Project** | NIT Warangal  
**Author:** Janamanchi Rathna Koushal  
**Guide:** Dr. Ilaiah Kavati (Assistant Professor Grade-I, CSE, NIT Warangal)  
**Co-Guide:** Mr. Riyaz Mohammed (Assistant Professor, CSE, SR University)

---

## Overview

QMANet (Quantum-enhanced Memory-Augmented Network) is a novel hybrid classical-quantum deep learning architecture for self-supervised anomaly detection in surveillance video. It integrates:

- A **3D Convolutional Autoencoder** for spatio-temporal feature extraction
- A **Saliency Map Module** for adaptive regional focus
- A **Memory Module** for dynamic learning of normal behavioral patterns
- A **Quantum Decision Gate (QDG)** using parameterized quantum circuits for anomaly classification

The system is trained exclusively on normal video data, making it practical for real-world deployment without the need for anomaly labels.

---

## Architecture

```
Input Video Clip
      │
      ▼
 C3D Encoder ──────────────────────► Saliency Map Module
      │                                      │
      ▼                                      ▼
 Latent Features ──────────────► Memory Module
      │                                      │
      ▼                                      ▼
 C3D Decoder                     Quantum Decision Gate (QDG)
      │                                      │
      ▼                                      ▼
Reconstruction Error ◄──── Classical Combiner ◄────┘
      │
      ▼
 Anomaly Score → Threshold → Normal / Anomalous
```

### Key Components

| Component | Description |
|---|---|
| **C3D Encoder** | Extracts spatio-temporal features using 3D Conv layers + Batch Norm + ReLU + MaxPooling |
| **C3D Decoder** | Reconstructs input video from latent space using Transposed 3D Conv layers |
| **Saliency Map Module** | Produces attention weights to focus memory on relevant regions |
| **Memory Module** | Stores prototypical normal patterns; high deviation → anomaly |
| **Quantum Decision Gate** | Encodes features into quantum states, processes through a PQC (RealAmplitudes), outputs anomaly probability |

---

## Results

Evaluated on the **Avenue dataset** (with UCSD Ped1/Ped2 also used for training/testing):

| Class | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Normal | 1.00 | 1.00 | 1.00 | 5783 |
| Anomalous | 1.00 | 1.00 | 1.00 | 140 |
| **Overall Accuracy** | | | **1.00** | **5923** |

- Zero false positives, zero false negatives on the test set
- Normal anomaly score std deviation: **0.0203** (tight clustering → reliable thresholding)
- AUC-ROC: **1.00**

---
### Requirements

- Python 3.8+
- PyTorch
- Qiskit (`qiskit`, `qiskit-machine-learning`)
- OpenCV
- NumPy, scikit-learn, matplotlib

---

## Training Details

| Hyperparameter | Value |
|---|---|
| Clip Length | 16–32 frames |
| Frame Size | 128×128 or 256×256 |
| Optimizer | Adam / RMSprop |
| LR Scheduler | ReduceLROnPlateau / CosineAnnealingLR |
| Loss | λ₁·L_recon + λ₂·L_memory + λ₃·L_quantum |
| Training Data | Normal videos only (self-supervised) |

Anomaly threshold is set as:  
`T = μ_normal + k * σ_normal`  
where μ and σ are computed from normal validation scores.

---

## Datasets

The model was developed and evaluated on:

- [CUHK Avenue Dataset](http://www.cse.cuhk.edu.hk/leojia/projects/detectabnormal/dataset.html)
- [UCSD Anomaly Detection Dataset (Ped1 / Ped2)](http://www.svcl.ucsd.edu/projects/anomaly/dataset.htm)

---
---

## Future Work

- Deployment on edge devices (model pruning, quantization)
- Running QDG on real NISQ quantum hardware
- Multi-modal fusion (audio + video)
- Explainability via Grad-CAM style heatmaps
- Federated learning for privacy-preserving surveillance
- Continual/online learning for adaptive environments

---

## Citation

If you use this work, please cite:

```
Janamanchi Rathna Koushal. "Quantum-Enhanced Anomaly Detection in Surveillance Videos (QMANet)."
Internship Report, NIT Warangal, under Dr. Ilaiah Kavati. 2024.
```

---

## Acknowledgements

- Dr. Ilaiah Kavati, NIT Warangal — for guidance and mentorship
- Mr. Riyaz Mohammed, SR University — for co-supervision
- NIT Warangal, Department of Computer Science and Engineering
