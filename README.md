# Cybersecurity and AI Case Studies – Coursework (MOD006570, Element 010)

**Student:** Navya Tati (SID 2463845)

## Contents
- `cyber_ai_coursework.ipynb` – Jupyter notebook with all code and saved outputs.

## Part A – Intrusion detection model
- Dataset: Edge-IIoTset (DNN-EdgeIIoT-dataset.csv), 15 classes (Normal + 14 attacks).
- Cleaning, balanced sampling (max 20,000 per class), stratified 70/15/15 split.
- Models compared: Logistic Regression, Random Forest and four neural network configurations.
- Final model: neural network (128-64) with learning-rate schedule and log-transformed features.
- Test results: accuracy 0.927, macro F1 0.909, 0 missed attacks.

## Part B – Label-flipping data poisoning
- Three strategies: random flip, attack-to-Normal, and a proposed concentrated boundary-aware attack.
- Poisoning levels 5–40%; every model tested on the clean test set.
- Graphs of attack detection rate, macro F1 and per-class detection.

## How to run
Open the notebook in Google Colab and run all cells. The dataset downloads automatically with `kagglehub`. TensorFlow, scikit-learn, pandas and matplotlib are required (pre-installed in Colab).
