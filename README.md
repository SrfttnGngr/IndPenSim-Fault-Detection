# 🏭 Deep Learning for Industrial Fault Detection (IndPenSim)

![Comparison](Detailed_Comparison_Report.png)

## 📋 Project Overview
This project implements an industrial-grade **Anomaly Detection System** for Biopharmaceutical Manufacturing (Penicillin Fermentation). 

Using the **IndPenSim** dataset, I engineered a comparative study between a classical statistical method (**PCA**) and a modern Deep Learning approach (**Deep Denoising Autoencoder**). The goal was to detect process faults (specifically Acid Flow Rate deviations) in real-time while minimizing false alarms.

## 🚀 Key Results
The Deep Learning model significantly outperformed the industry-standard PCA baseline:

| Metric | PCA (Baseline) | Autoencoder (Champion) | Improvement |
| :--- | :--- | :--- | :--- |
| **R² Score (Quality)** | 0.72 | **0.82+** | **+14%** |
| **Accuracy** | 46.6% | **79.6%** | **+70%** |
| **F1-Score** | 0.28 | **0.82** | **+192%** |

**Key Achievement:** The Autoencoder successfully modeled the non-linear start-up phase of the fermentation process, effectively eliminating false alarms that plagued the linear PCA model.

## 🧠 Methodology

### 1. Data Pipeline
* **Source:** IndPenSim (100 Batches: 90 Normal, 10 Faulty).
* **Preprocessing:** "Batch Unfolding" to treat time-series snapshots as independent vectors, followed by `StandardScaler` normalization.
* **Ground Truth:** Generated utilizing 3-Sigma statistical limits on the "Golden Batch" reference data.

### 2. Champion Model Architecture
* **Type:** Deep Denoising Autoencoder (Unsupervised Learning).
* **Architecture:** `Input(19) -> [128-64-12] -> Bottleneck -> [64-128] -> Output(19)`.
* **Optimization:** * **Loss Function:** Huber Loss (Robust to outliers/spikes).
    * **Regularization:** Gaussian Noise Injection (Denoising) to force feature learning.
    * **Thresholding:** F1-Score Optimization loop to find the perfect sensitivity.

## 📊 Visual Analysis

### The "Head-to-Head" Battle
The timeline below demonstrates the signal stability. The **PCA (Green)** signal is noisy and triggers false alarms during the transient startup phase. The **Autoencoder (Purple)** remains stable until the actual fault occurs.

![Timeline](Head_to_Head_Comparison.png)

### Executive Dashboard
![Dashboard](Final_Dashboard.png)

## 💻 How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt