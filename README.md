# GalaxEye EO-SAR Binary Change Detection

## Project Title & Description

This project implements a binary change detection system for multimodal remote sensing imagery using Electro-Optical (EO) and Synthetic Aperture Radar (SAR) satellite image pairs.

The objective is to detect pixel-level changes between pre-event and post-event imagery for disaster monitoring, infrastructure inspection, and environmental analysis.

Approach used:

* EO RGB image + SAR grayscale fusion
* 4-channel multimodal input
* U-Net semantic segmentation model
* ResNet18 encoder backbone
* BCE + Dice loss
* Threshold optimization for improved test performance

---

## Requirements

Python version: Python 3.10.1

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Environment Setup

Create virtual environment:

```bash
python -m venv venv
```

Activate environment (Windows):

```bash
venv\Scripts\activate
```

Install packages:

```bash
pip install -r requirements.txt
```

---

## Dataset Structure

Expected dataset layout:

```text
data/
├── train/
│   ├── pre-event/
│   ├── post-event/
│   └── target/
│
├── val/
│   ├── pre-event/
│   ├── post-event/
│   └── target/
│
└── test/
    ├── pre-event/
    ├── post-event/
    └── target/
```

Dataset summary:

* Train: 2781 samples
* Validation: 334 samples
* Test: 77 samples

---

## Training

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run training notebooks:

* notebooks/03_model_training.ipynb
* notebooks/05_improved_training.ipynb

Configuration file:

* config.yaml

---

## Evaluation

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run evaluation notebook:

* notebooks/04_evaluation.ipynb

Final model checkpoint:

* outputs/improved_best_model.pth

---

## Model Weights

Public download link:
https://drive.google.com/file/d/1F_sKpwA_05rNzoedZusB75oiG75-DT_x/view?usp=drive_link

---

## Results

### Validation Results

| Metric    |  Score |
| --------- | -----: |
| Precision | 62.75% |
| Recall    | 56.18% |
| F1 Score  | 59.28% |
| IoU       | 42.13% |

### Test Results

| Metric         |  Score |
| -------------- | -----: |
| Precision      | 35.87% |
| Recall         | 34.95% |
| F1 Score       | 35.40% |
| IoU            | 21.51% |
| Pixel Accuracy | 91.76% |

---

## Project Outputs

```text
outputs/
├── improved_best_model.pth
├── final_metrics.txt
├── confusion_matrix.png
└── sample_predictions/
```

---

## Citation / References

Resources consulted:

* U-Net paper
* segmentation-models-pytorch documentation
* PyTorch documentation
* Albumentations documentation
* scikit-learn metrics documentation

---

## Author

Muhammad Shanu M
AI / Robotics / Machine Learning
