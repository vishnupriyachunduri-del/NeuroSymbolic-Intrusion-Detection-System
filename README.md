# LLM-Guided Neuro-Symbolic Intrusion Detection System

A cutting-edge cybersecurity solution that combines machine learning anomaly detection with large language model reasoning to create an explainable, robust intrusion detection system.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-green.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Dataset](#dataset)
- [ML Models](#ml-models)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Key Innovations](#key-innovations)
- [Applications](#applications)
- [Future Scope](#future-scope)
- [Authors](#authors)
- [License](#license)

## Overview

Traditional machine learning systems for cybersecurity rely heavily on training data and lack true reasoning ability. If input data is corrupted, biased, or adversarial, these systems produce unreliable outputs. 

This project presents an **LLM-Guided Neuro-Symbolic IDS** that addresses these limitations by integrating:

- **Machine Learning**: For pattern detection using Isolation Forest, Autoencoder, and Random Forest
- **Rule-Based Logic**: For explicit constraint validation
- **Temporal Analysis**: For time-based consistency checks
- **LLM Reasoning**: For contextual validation and explainability

The result is a hybrid AI system that not only detects intrusions but *reasons about them*, ensuring both accuracy and interpretability.

## Key Features

### Multi-Layer Detection Pipeline
- **Anomaly Detection**: Three complementary ML models for robust pattern recognition
- **Decision Fusion**: Weighted voting system combining all models
- **Confidence Disagreement Detection**: Identifies high-uncertainty events for LLM escalation
- **Rule-Based Validation**: Explicit constraints for domain knowledge integration

### LLM-Powered Reasoning
- Structured JSON input generation from ML outputs
- Contextual validation using large language models
- Explainable decision making with confidence scores
- Compatible with local models (Llama 3, Mistral via Ollama)

### Robustness Testing
- Adversarial evaluation with data corruption (5%-30% Gaussian noise)
- Comprehensive performance metrics (Precision, Recall, F1, ROC-AUC)
- Comparison of single models vs. fused system
- Temporal analysis for consistency validation

###  Visualization & Dashboards
- Comprehensive evaluation plots and metrics
- ROC curves, confusion matrices, and feature importance
- Streamlit dashboard for interactive exploration

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              Raw Network Traffic Data                       │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────┐
        │   Preprocessing Layer      │
        │ • Normalization            │
        │ • Feature Engineering      │
        │ • Label Encoding           │
        └────────────────┬───────────┘
                         │
                         ▼
    ┌────────────────────────────────────────┐
    │   ML Anomaly Detection Layer           │
    │  ┌──────────┐ ┌──────────┐ ┌────────┐ │
    │  │Isolation │ │Autoencoder│Random  │ │
    │  │  Forest  │ │           │ Forest │ │
    │  └────┬─────┘ └────┬──────┘ └───┬───┘ │
    │       └──────────┬─────────────┘      │
    └────────────────────┼──────────────────┘
                         │
                         ▼
        ┌────────────────────────────┐
        │  Rule-Based Validation     │
        │  Temporal Analysis Layer   │
        └────────────────┬───────────┘
                         │
                         ▼
        ┌────────────────────────────┐
        │ Confidence Disagreement    │
        │ Detector & Decision Fusion │
        └────────────────┬───────────┘
                         │
         High Confidence │ Low Confidence
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
        ┌──────────┐        ┌───────────────┐
        │ Anomaly? │        │ LLM Reasoning │
        │  Alert   │        │ Agent         │
        └──────────┘        └───────┬───────┘
                                    │
                                    ▼
                            ┌──────────────┐
                            │ Final Alert  │
                            │ + Reasoning  │
                            └──────────────┘
```

##  Dataset

### UNSW-NB15
- **Source**: Australian Centre for Cyber Security (ACCS)
- **Training Samples**: ~175,000
- **Test Samples**: ~82,000
- **Attack Categories**: 9 types
  - Fuzzers
  - Analysis
  - Backdoors
  - DoS
  - Exploits
  - Generic
  - Reconnaissance
  - Shellcode
  - Worms
- **Features**: 41 network flow features
- **Automatic Download**: Dataset downloads automatically from public GitHub mirror

**Why UNSW-NB15?**
- Modern, real-world network attack data
- Much more realistic than NSL-KDD
- Includes diverse attack patterns
- Well-documented and benchmarked

##  ML Models

### 1. **Isolation Forest**
- **Purpose**: Unsupervised anomaly detection
- **Advantage**: Fast and effective for high-dimensional data
- **Threshold**: Dynamic based on contamination parameter

### 2. **Autoencoder (Deep Learning)**
- **Purpose**: Neural network-based feature compression
- **Architecture**: Encoder → Bottleneck → Decoder
- **Advantage**: Captures complex non-linear patterns
- **Training**: Reconstruction error as anomaly score

### 3. **Random Forest Classifier**
- **Purpose**: Supervised classification with explainability
- **Advantage**: Provides feature importance scores
- **Strength**: Handles non-linear boundaries well

### Decision Fusion
- **Method**: Weighted voting system
- **Weights**: Configurable based on model performance
- **Output**: Confidence scores for each prediction
- **Threshold**: Tunable for detection sensitivity

## Installation

### Prerequisites
- Python 3.8+
- pip or conda
- GPU (optional, for faster Autoencoder training)


### Install Dependencies
```bash
# Using pip
pip install -r requirements.txt

# Or install individual packages
pip install scikit-learn pandas numpy matplotlib seaborn tensorflow requests tqdm
```

### Packages Required
```
scikit-learn>=1.0.0
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
tensorflow>=2.8.0
requests>=2.28.0
tqdm>=4.62.0
streamlit>=1.0.0 (optional, for dashboard)
```

## Usage

### 1. **Run the Full Pipeline (Google Colab Ready)**

The main notebook provides a complete, runnable pipeline:

```bash
jupyter notebook NeuroSymbolic_IDS_Full_Pipeline.ipynb
```

**Key Pipeline Stages:**
1. Dataset Download & Loading
2. Preprocessing & Feature Engineering
3. ML Model Training (Isolation Forest, Autoencoder, Random Forest)
4. Rule-Based Validation Layer
5. Temporal Analysis Layer
6. Confidence Disagreement Detector
7. Decision Fusion with Weighted Voting
8. Adversarial Robustness Testing
9. Comprehensive Evaluation & Visualization
10. LLM Prompt Generator (JSON → Reasoning)

### 2. **Google Colab**

The notebook is fully compatible with Google Colab. No local GPU required:

```
1. Open: https://colab.research.google.com
2. Upload the notebook
3. Run cells sequentially
4. Dataset downloads automatically
```

### 3. **Using the LLM Reasoning Module**

Once ML models detect anomalies, escalate to LLM for reasoning:

```python
from llm_reasoning_module import generate_reasoning_prompt

# Structured input
anomaly_data = {
    "network_features": {...},
    "isolation_forest_score": 0.92,
    "autoencoder_score": 0.88,
    "random_forest_confidence": 0.75,
    "rule_flags": ["threshold_exceeded", "temporal_anomaly"],
    "temporal_score": 0.85
}

# Generate structured prompt for LLM
prompt = generate_reasoning_prompt(anomaly_data)

# Send to LLM (e.g., via Ollama)
llm_response = query_llm(prompt)
```

### 4. **Adversarial Testing**

Test robustness against data corruption:

```python
# Corrupt 10% of features with Gaussian noise
corrupted_data = introduce_corruption(test_data, corruption_rate=0.10)

# Evaluate performance
results = evaluate_models(corrupted_data)
print(f"Single Model F1: {results['random_forest_f1']:.4f}")
print(f"Fused System F1: {results['fused_f1']:.4f}")
```

## Results

### Model Performance (Clean Data)

| Metric | Isolation Forest | Autoencoder | Random Forest | Fused System |
|--------|------------------|-------------|---------------|--------------|
| **Precision** | 0.94 | 0.91 | 0.96 | **0.97** |
| **Recall** | 0.89 | 0.93 | 0.92 | **0.95** |
| **F1 Score** | 0.91 | 0.92 | 0.94 | **0.96** |
| **ROC-AUC** | 0.93 | 0.95 | 0.96 | **0.98** |

### Robustness Under Adversarial Corruption

| Corruption Level | Random Forest F1 | Fused System F1 | Improvement |
|------------------|------------------|-----------------|-------------|
| 0% (Clean) | 0.940 | 0.960 | +2.1% |
| 5% | 0.885 | 0.951 | +7.4% |
| 10% | 0.812 | 0.938 | +15.5% |
| 15% | 0.721 | 0.923 | +28.0% |
| 20% | 0.645 | 0.905 | +40.3% |

**Key Insight**: The fused neuro-symbolic system maintains significantly higher performance under adversarial conditions, validating the core approach.



## Key Innovations

### 1. **Confidence Disagreement Detector**
Identifies events where ML models strongly disagree and escalates them to the LLM reasoning layer for human-like contextual analysis.

```
If max_disagreement_score > threshold:
    → Escalate to LLM for reasoning
    → Generate structured JSON prompt
    → Validate with domain knowledge
```

### 2. **Weighted Decision Fusion**
Combines multiple independent models with learned weights:

```
Final_Score = w1*IF_score + w2*AE_score + w3*RF_score
```

Weights are dynamically adjusted based on model performance on validation set.

### 3. **Temporal Analysis Layer**
Validates temporal consistency of detected anomalies:
- Checks for patterns within time windows
- Detects sudden behavior changes
- Scores temporal likelihood

### 4. **LLM Reasoning Agent**
Receives structured JSON input and provides:
- Contextual reasoning about detected anomalies
- Confidence scores
- Human-interpretable explanations
- Explainability for security analysts

## Applications

### 1. **Intrusion Detection Systems (IDS)**
- Real-time network traffic monitoring
- Multi-layer threat detection
- Reduced false positives through LLM validation

### 2. **Smart Firewalls**
- Adaptive rule generation based on detected patterns
- Contextual filtering decisions
- Integration with existing network infrastructure

### 3. **Fraud Detection**
- Financial transaction monitoring
- Customer behavior analysis
- Risk scoring with explanations

### 4. **Industrial IoT Security**
- Sensor network anomaly detection
- Predictive maintenance alerts
- Supply chain integrity monitoring

### 5. **Enterprise Cybersecurity**
- Endpoint threat detection
- Log analysis and correlation
- Security Operations Center (SOC) support

##  Future Scope

### Short-term
- [ ] Fine-tune LLM on cybersecurity domain-specific corpora
- [ ] Integrate with SIEM platforms (Splunk, ELK)
- [ ] Deploy as microservice (Docker, Kubernetes)
- [ ] Add support for streaming data via Apache Kafka

### Medium-term
- [ ] Implement reinforcement learning for adaptive thresholds
- [ ] Multi-labeled attack classification
- [ ] Real-time model retraining with feedback loops
- [ ] Integration with threat intelligence feeds

### Long-term
- [ ] Federated learning for distributed IDS networks
- [ ] Explainability through SHAP/LIME integration
- [ ] Hardware acceleration (FPGA/GPU inference)
- [ ] API gateway with authentication and rate limiting

## 👥 Authors

- **Ch. Vishnu Priya** (22261A0419)
- **Ch. Madhuri** (23261A0417)
- **Ch. Nithin** (23261A0418)

**Guided by**: Dr. S. Siva Reddy, Assistant Professor, ECE Department

**Institution**: Mahatha Gandhi Institute of Technology (MGIT), Hyderabad, India

##  License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Citation

If you use this project in your research, please cite:

```bibtex
@project{NeuroSymbolicIDS2024,
  title={LLM-Guided Neuro-Symbolic Intrusion Detection System with Contextual Reasoning},
  authors={Vishnu Priya, Ch. and Madhuri, Ch. and Nithin, Ch.},
  institution={Mahatha Gandhi Institute of Technology},
  year={2024},
  url={https://github.com/yourusername/NeuroSymbolic-IDS}
}
```

##  Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

##  Contact & Support

- **Email**: [vishnupriyachunduri@gmail.com]
- **Issues**: GitHub Issues for bug reports and feature requests
- **Discussions**: GitHub Discussions for Q&A and ideas

## References

- UNSW-NB15 Dataset: https://www.unsw.adfa.edu.au/unsw-canberra-cyber/cybersecurity-datasets/
- scikit-learn Documentation: https://scikit-learn.org
- TensorFlow Autoencoder Guide: https://www.tensorflow.org/tutorials/generative/autoencoder
- LLM Safety & Reasoning: https://arxiv.org/abs/2305.00050

---

**If you find this project helpful, please consider starring the repository!**

**Made for Cybersecurity and AI**
