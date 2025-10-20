# Prompt Engineering based Network Intrusion Detection System

This repository contains the source code, datasets, and experiment results associated with the research paper:

> **Prompt Engineering based Network Intrusion Detection System**
> *Sunit Kumar Nandi, Ritesh Ratti, Sanasam Ranbir Singh, and Sukumar Nandi*
> Indian Institute of Technology Guwahati, India

---

## 📘 Overview

This work explores the use of **Large Language Models (LLMs)** with **prompt engineering** for **network intrusion detection** directly from raw network packets.
Unlike traditional supervised or unsupervised IDS methods that require extensive labeled training data and threshold tuning, our approach leverages pretrained LLMs (e.g., **Flan-T5**, **Mistral-7B**, **Gemma**, **LLaMa 3**) and prompt-based reasoning to identify network attacks without model-specific fine-tuning.

The system processes raw network packet data, converts it into textual representations of header and flow features, retrieves top-*k* similar instances using dense vector embeddings, and constructs structured prompts for LLM-based inference.

---

## 🧠 Key Features

* **Prompt Engineering–based IDS** using pretrained LLMs
* **Multiple views:** Network Header view (24 features) and Flow view (74 features)
* **No retraining or fine-tuning required**
* **Few-shot learning** with top-*k* retrieved examples via vector embeddings
* **Evaluated on the CICIDS2018 dataset** (FTP BruteForce attack)
* **Comparative experiments** across different:

  * LLMs: Flan-T5, Mistral-7B, Gemma, LLaMa 3
  * Feature sets (1, 2, 3)
  * Time windows (1–5 minutes)
  * Prompt types (Prompt 1, 2, 3)
  * Zero-shot and few-shot settings

---

## 🏗️ Repository Structure

```
Prompt-Engineering-NIDS/
│
├── notebooks/
│   ├── flan_t5_ids.ipynb           # Experiments using Flan-T5
│   ├── mistral_7b_ids.ipynb        # Experiments using Mistral-7B
│   ├── gemma_ids.ipynb             # Experiments using Gemma
│   └── llama3_ids.ipynb            # Experiments using LLaMa 3
│
├── data/
│   ├── data-60.csv                 # Processed network header features for 1 min/60s time window
│   ├── data-120.csv                # Processed network header features for 2 min/120s time window
│   ├── data-180.csv                # Processed network header features for 3 min/180s time window
│   ├── data-240.csv                # Processed network header features for 4 min/240s time window
│   ├── data-300.csv                # Processed network header features for 5 min/300s time window
│   ├── flowprofile-60.csv          # Processed network flow features for 1 min/60s time window
│   ├── flowprofile-120.csv         # Processed network flow features for 2 min/120s time window
│   ├── flowprofile-180.csv         # Processed network flow features for 3 min/180s time window
│   ├── flowprofile-240.csv         # Processed network flow features for 4 min/240s time window
│   └── flowprofile-300.csv         # Processed network flow features for 5 min/300s time window
│
├── results/
│   └── complete_results.xlsx       # Full results for all models, views, feature sets,
│                                   # time windows, and shot sizes
│
└── README.md
```

---

## ⚙️ Experimental Setup

* **Dataset:** CICIDS2018 (Canadian Institute for Cybersecurity)

  * FTP BruteForce and Benign traffic samples
  * Extracted using `CICFlowMeter-V3` and custom packet parsers
* **Hardware:**

  * AMD Ryzen 7950X3D (16 cores), 128 GB RAM
  * NVIDIA GeForce RTX 4090 GPU
  * Manjaro Linux (Docker-based environment)
* **Libraries:**

  * `transformers`, `torch`, `chromadb`, `sentence-transformers`, `tensorflow`

---

## 🔬 Methodology

1. **View Generation:**
   Extracts features from raw `.pcap` packet captures:

   * *Network View*: Header-level features (TCP, UDP, ICMP, IP, interface-level)
   * *Flow View*: Flow-level statistics (packet rates, inter-arrival times, subflows, etc.)

2. **Embedding Generation:**
   Converts features into natural-language text (e.g.,
   `Features#ipInReceives = 4, ipOutRequests = 2`)
   and encodes them using **all-MiniLM-L6-v2** sentence transformer.

3. **Vector Retrieval:**
   Uses **ChromaDB** to retrieve top-*k* similar instances for few-shot prompting.

4. **Prompt Construction:**
   Structured prompt = `Prompt Header + Retrieved Samples + Query`.

5. **LLM Inference:**
   The LLM (Flan-T5, Mistral-7B, Gemma, LLaMa 3) predicts `Attack` or `Benign`.

---

## 📊 Results Summary

* **Best F1-score and Accuracy:**
  100% (LLaMa 3, Flow View, Feature Set 3, 4-min window, K=5)
* **Performance Trend:**

  * Larger feature sets and time windows improve accuracy.
  * Flow view outperforms network view due to richer temporal context.
  * Few-shot prompting (K=5) significantly boosts detection accuracy vs zero-shot.
* **Comparison with Traditional IDS:**
  The proposed method surpasses existing supervised models (up to +7% in F1-score).

---

## 💡 Key Insights

* **Zero/Few-Shot Capability:** Detects novel or zero-day attacks without retraining.
* **Generalization:** Works across attack types and datasets by design.
* **No Threshold Dependency:** Eliminates need for manual tuning in anomaly detection.
* **Efficiency:** Average per-entry latency remains constant across window sizes; smaller time windows (1–5s) are feasible for real-time gigabit-level networks.

---

## 🧩 Future Work

* Automated prompt optimization for improved consistency
* Parameter-efficient fine-tuning with domain-specific embeddings
* Extension to multi-attack and multi-victim network scenarios
* Integration of multimodal (text + statistical + structural) data for improved robustness

---

## 👩‍💻 Authors

* **Sunit Kumar Nandi**, Indian Institute of Technology Guwahati
* **Ritesh Ratti**, Indian Institute of Technology Guwahati
* **Sanasam Ranbir Singh**, Indian Institute of Technology Guwahati
* **Sukumar Nandi**, Indian Institute of Technology Guwahati

---
