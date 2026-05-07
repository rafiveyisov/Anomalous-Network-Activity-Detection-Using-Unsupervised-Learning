# Detect Anomalous Network Activity Using Unsupervised Learning

## Overview

This project develops an unsupervised anomaly detection system for identifying suspicious activity in network traffic logs using statistical learning and deep learning techniques.

The system was designed to detect cyberattacks such as:

- DDoS
- PortScan
- Web Attacks
- Brute Force Attempts
- SSH/FTP Attacks
- Heartbleed

without relying on fully labeled training data.

The project compares classical anomaly detection methods with neural network-based reconstruction models and evaluates their effectiveness in cybersecurity scenarios.

---

# Objectives

- Detect anomalous network behavior without explicit attack labels
- Compare statistical and neural unsupervised learning methods
- Understand the trade-off between precision and recall in cybersecurity detection systems
- Interpret anomaly predictions using explainable AI techniques (SHAP)

---

# Dataset

The project uses multiple traffic capture files from the CICIDS2017 intrusion detection dataset.

## Included Traffic Scenarios

```
[
 'Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv',
 'Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv',
 'Friday-WorkingHours-Morning.pcap_ISCX.csv',
 'Monday-WorkingHours.pcap_ISCX.csv',
 'Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv',
 'Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv',
 'Tuesday-WorkingHours.pcap_ISCX.csv',
 'Wednesday-workingHours.pcap_ISCX.csv'
]
```

## Selected Training/Testing Files

The following datasets were combined:

* Monday Working Hours
* Tuesday Working Hours
* Wednesday Working Hours
* Friday PortScan
* Friday DDoS
* Thursday Web Attacks

---

# Dataset Statistics

## Traffic Distribution

| Day                | Samples |
| ------------------ | ------- |
| Wednesday          | 692,703 |
| Monday             | 529,918 |
| Tuesday            | 445,909 |
| Friday PortScan    | 286,467 |
| Friday DDoS        | 225,745 |
| Thursday WebAttack | 170,366 |

---

## Missing Values

| Column       | Missing |
| ------------ | ------- |
| Flow Bytes/s | 1312    |

Missing and infinite values were replaced with zeros.

---

# Attack Distribution

| Label                  | Count     |
| ---------------------- | --------- |
| BENIGN                 | 1,713,258 |
| DoS Hulk               | 172,849   |
| DDoS                   | 128,016   |
| PortScan               | 90,819    |
| DoS GoldenEye          | 10,286    |
| FTP-Patator            | 5,933     |
| DoS slowloris          | 5,385     |
| DoS Slowhttptest       | 5,228     |
| SSH-Patator            | 3,219     |
| Web Attack Brute Force | 1,470     |
| Web Attack XSS         | 652       |
| SQL Injection          | 21        |
| Heartbleed             | 11        |

---

# Data Preprocessing

## Cleaning Pipeline

* Removed duplicate flows
* Replaced infinite values
* Filled missing values
* Removed non-behavioral identifiers:

  * Flow ID
  * Source IP
  * Destination IP
  * Timestamp
  * Day metadata

---

# Feature Engineering

The system used 78 numerical flow-level behavioral features including:

* Packet statistics
* Flow duration metrics
* Packet length distributions
* TCP flag counts
* Forward/backward packet behavior
* Timing statistics (IAT)
* Traffic rate metrics

---

# Train/Test Strategy

## Unsupervised Training

The models were trained only on benign traffic:

```text
Train shape: (1713258, 78)
```

## Semi-Supervised Evaluation

Testing was performed on mixed normal + attack traffic:

```text
Test shape: (937867, 78)
```

### Test Distribution

| Class   | Count   |
| ------- | ------- |
| Normal  | 513,978 |
| Anomaly | 423,889 |

---

# Models

## 1. Isolation Forest

Tree-based anomaly detector using random partitioning.

### Characteristics

* Good for sparse statistical outliers
* Fast and scalable
* Sensitive to contamination threshold

---

## 2. Autoencoder (PyTorch)

Deep neural reconstruction-based anomaly detector.

### Architecture

Encoder:

* 78 → 64 → 32 → 16

Decoder:

* 16 → 32 → 64 → 78

### Characteristics

* Learns compressed representation of normal traffic
* Detects anomalies using reconstruction error
* Handles nonlinear patterns effectively

---

# Evaluation Metrics

The following metrics were used:

* Precision
* Recall
* F1-Score
* ROC-AUC
* PR-AUC
* Average Precision
* Confusion Matrix
* Precision-Recall Curves

---

# Isolation Forest Results

| Metric    | Value  |
| --------- | ------ |
| Precision | 0.8300 |
| Recall    | 0.5940 |
| F1-Score  | 0.6924 |
| ROC-AUC   | 0.8086 |
| PR-AUC    | 0.7648 |

## Confusion Matrix

```text
[[462400  51578]
 [172101 251788]]
```

## Key Observation

Isolation Forest achieved high precision but struggled with recall, missing a significant portion of attacks.

---

# Autoencoder Results

| Metric    | Value  |
| --------- | ------ |
| Precision | 0.8668 |
| Recall    | 0.8856 |
| F1-Score  | 0.8761 |
| ROC-AUC   | 0.9458 |
| PR-AUC    | 0.9408 |

## Confusion Matrix

```text
[[456296  57682]
 [ 48490 375399]]
```

## Key Observation

The Autoencoder significantly outperformed Isolation Forest and produced balanced detection performance across both normal and attack traffic.

---

# Visualization Analysis

## Precision-Recall Curves

* Autoencoder maintained high precision across increasing recall
* Isolation Forest degraded rapidly under higher recall thresholds

## PCA Projection

* Autoencoder predictions closely matched actual anomaly clusters
* Isolation Forest detected many sparse outer points but missed dense attack manifolds

## Anomaly Score Distribution

* Autoencoder created cleaner separation between normal and anomalous traffic
* Isolation Forest scores showed substantial overlap

## Correlation Heatmap

Strong multicollinearity was observed among traffic features.

This negatively impacted tree-based isolation methods while benefiting the Autoencoder’s latent representation learning.

---

# Explainability (SHAP)

SHAP values were used to explain Isolation Forest anomaly decisions.

## Important Features

Top anomaly-driving features included:

* Bwd Packet Length Max
* Bwd Packet Length Std
* Flow IAT Max
* Packet Length Variance
* TCP Flag Statistics

---

# Key Findings

* Isolation Forest performed well for extreme statistical outliers
* Autoencoder captured complex nonlinear traffic behavior
* Reconstruction-based learning was more effective for modern network attacks
* Deep learning models handled feature redundancy better than tree-based methods

---

# Final Conclusion

The Autoencoder achieved superior anomaly detection performance across all major evaluation metrics.

While Isolation Forest provided strong precision for sparse anomalies, the Autoencoder demonstrated significantly better recall and overall robustness in detecting malicious traffic patterns.

The results suggest that reconstruction-based deep learning methods are more suitable for modern intrusion detection systems operating on high-dimensional network traffic data.

---

# Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* PyTorch
* Matplotlib
* Seaborn
* SHAP

---

# Future Improvements

* Ensemble anomaly detectors
* Real-time streaming detection
* Temporal sequence modeling (LSTM/Transformer)
* Adaptive threshold optimization
* Online learning for concept drift handling

---

# Notes

* Isolation Forest best for sparse outliers
* Autoencoder captured temporal and behavioral traffic patterns
* SHAP explanations improved anomaly interpretability
* Reconstruction error provided strong separation between normal and attack traffic
# Anomalous-Network-Activity-Detection-Using-Unsupervised-Learning
