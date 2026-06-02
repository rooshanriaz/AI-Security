# Security and Privacy of Machine Learning

This repository contains course work, experiments, and implementations from my university course on **Security and Privacy of Machine Learning**.

The repository covers adversarial machine learning attacks, privacy attacks, and privacy-preserving techniques, including evasion attacks, poisoning attacks, differential power analysis, model extraction, differential privacy, and membership inference.

## Topics Covered

### 1. Evasion Attacks
Experiments demonstrating how adversarial examples can fool trained machine learning models during inference.

### 2. Poisoning Attacks
Implementations showing how malicious training data can compromise model behavior.

### 3. Deep Partition Aggregation — DPA
Code and notes related to defensive mechansims using deep partition aggregation against poisoning attacks on models.

### 4. Semi Supervised DPA — SS-DPA
Implementation of SS-DPA technique to prevent against poisoning attacks.

### 5. Model Extraction
Implementations demonstrating how an attacker can approximate or steal a target model through query access.

### 6. Differential Privacy
Experiments using privacy-preserving mechanisms to reduce information leakage from machine learning models.

### 7. Membership Inference
Code demonstrating how attackers can infer whether a specific data sample was used during model training.

## Repository Structure

```txt
security-privacy-ml-course/
├── notebooks/        # Jupyter notebooks for experiments
├── src/              # Python source code
├── data/             # Dataset instructions or links
├── results/          # Experimental outputs and metrics
├── reports/          # Course writeups and summaries
├── docs/             # Methodology and references
└── assets/figures/   # Images, plots, and diagrams
