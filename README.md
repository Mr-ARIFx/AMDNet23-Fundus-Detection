# AMDNet23 — Fundus Image Disease Detection (CNN + Transformer)

**Author:** Md. Ariful Islam Opi

Complete repository for the AMDNet23 project: Age-Related Macular Degeneration (AMD) detection from retinal fundus images using CNNs and Vision Transformers.

## 📊 Dataset

**Original Dataset:** [AMDNet23 Fundus Image Dataset on Mendeley Data](https://data.mendeley.com/datasets/yj35kjgrv3/1)

- 1,994 fundus images compiled from 6 different sources
- 4 classes: `amd` (494), `diabetes` (500), `normal` (500), `cataract` (500)
- Stratified 70/15/15 train/valid/test split

---

## 📓 Notebooks (4 total)

Run in this order on Kaggle:

| # | Notebook | Description |
|---|----------|-------------|
| 00 | `amdnet23-00-data-split.ipynb` | Pools all images, creates stratified split, saves `train.csv`/`valid.csv`/`test.csv` |
| 01 | `amdnet23-01-cnn.ipynb` | CNN training: ResNet50, EfficientNet-B0, DenseNet121, ConvNeXt-T + 5-Fold CV |
| 02 | `02-pretrained-transformer-models.ipynb` | Transformer training: ViT-B/16, Swin-T, DeiT-S, MaxViT-T + 5-Fold CV |
| — | `amdnet23-inference-checker.ipynb` | **Inference checker** — loads best CNN + Transformer, upload real-life images for prediction |

---

## 🔍 Inference Checker (Real-Life Image Testing)

The `amdnet23-inference-checker.ipynb` notebook lets you upload real-life fundus images and get predictions from:

- **CNN:** ConvNeXt-T (best 5-Fold CV val_acc ≈ 0.9663)
- **Transformer:** DeiT-S (best CV best-fold test acc ≈ 0.9567)
- **Ensemble:** Average of both model probabilities

### How to run on Kaggle

1. Upload this notebook to Kaggle.
2. Add both training notebooks as **Dataset inputs**:
   - `/kaggle/input/notebooks/arifulislamopi/amdnet23-01-cnn`
   - `/kaggle/input/notebooks/arifulislamopi/02-pretrained-transformer-models`
3. Run all cells. Cell 9 shows an image upload button.
4. Upload a fundus image → instant prediction with confidence score.

> **Note:** Streamlit does not run inside Kaggle notebook cells. This uses **ipywidgets**, which works natively in Kaggle's Jupyter interface.

---

## 📸 Demo — Real-Life Predictions

Screenshots from the inference checker running on Kaggle (upload a fundus image → CNN, Transformer, and Ensemble predictions):

### 1. Diabetes — Ensemble: 93.56%
![Diabetes prediction](Output/Screenshot%202026-12-29%20212906.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | DIABETES | 93.08% |
| Transformer (DeiT-S) | DIABETES | 94.04% |
| Ensemble (avg) | DIABETES | 93.56% |

### 2. Cataract — Ensemble: 92.69%
![Cataract prediction](Output/Screenshot%202026-12-29%20212928.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | CATARACT | 92.71% |
| Transformer (DeiT-S) | CATARACT | 92.68% |
| Ensemble (avg) | CATARACT | 92.69% |

### 3. Cataract — Ensemble: 93.00%
![Cataract prediction](Output/Screenshot%202026-12-29%20212943.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | CATARACT | 92.95% |
| Transformer (DeiT-S) | CATARACT | 93.05% |
| Ensemble (avg) | CATARACT | 93.00% |

### 4. Normal — Ensemble: 89.06%
![Normal prediction](Output/Screenshot%202026-12-29%20213004.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | NORMAL | 92.27% |
| Transformer (DeiT-S) | NORMAL | 85.86% |
| Ensemble (avg) | NORMAL | 89.06% |

### 5. Normal — Ensemble: 89.75%
![Normal prediction](Output/Screenshot%202026-12-29%20213021.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | NORMAL | 90.31% |
| Transformer (DeiT-S) | NORMAL | 89.18% |
| Ensemble (avg) | NORMAL | 89.75% |

### 6. AMD — Ensemble: 72.41% (low-confidence flag shown)
![AMD prediction](Output/Screenshot%202026-12-29%20213044.png)

| Model | Prediction | Confidence |
|-------|-----------|------------|
| CNN (ConvNeXt-T) | AMD | 90.45% |
| Transformer (DeiT-S) | AMD | 54.37% ⚠️ low confidence |
| Ensemble (avg) | AMD | 72.41% |

> The confidence threshold (`CONFIDENCE_THRESHOLD = 0.60`) flags uncertain predictions — see the Transformer column in the AMD example.

---

## 📁 Repository Contents

```
AMDNet23_Notebook/
├── amdnet23-00-data-split.ipynb           # Data splitting (run once)
├── amdnet23-01-cnn.ipynb                  # CNN training + 5-Fold CV
├── 02-pretrained-transformer-models.ipynb # Transformer training + 5-Fold CV
├── amdnet23-inference-checker.ipynb       # Inference checker (with Kaggle outputs)
├── Output/                                # Screenshots from Kaggle run
│   ├── Screenshot 2026-12-29 212906.png
│   ├── Screenshot 2026-12-29 212928.png
│   ├── Screenshot 2026-12-29 212943.png
│   ├── Screenshot 2026-12-29 213004.png
│   ├── Screenshot 2026-12-29 213021.png
│   └── Screenshot 2026-12-29 213044.png
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
└── .gitignore                             # Git ignore rules
```

---

## 🛠️ Requirements

```
torch
torchvision
timm
numpy
pandas
pillow
matplotlib
ipywidgets
```

Install: `pip install -r requirements.txt`

---

## 🚀 GitHub Upload Instructions

1. Create a new repository on GitHub (e.g., `AMDNet23-Fundus-Detection`)
2. Upload all files from this folder to the repository
3. **Do NOT upload `.pth` model files** — they are large and stay on Kaggle as dataset inputs
4. The `.gitignore` already excludes `*.pth`, `*.pt`, `__pycache__`, and `.ipynb_checkpoints`

---

## 📄 License

MIT

---

## ⚠️ Disclaimer

This is a research/demo tool, not a medical device. Not for clinical diagnosis.