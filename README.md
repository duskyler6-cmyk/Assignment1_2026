# Assignment 1 — QANet

**COMP5329 Deep Learning — University of Sydney, Semester 1 2026**

This repository contains the codebase for Assignment 1 (QANet).

## Files in This Repository

- `assignment1_fullrun.ipynb` — Main notebook (training and evaluation pipeline)
- `requirements.txt` — Required dependencies
- Folders: `Data`, `EvaluateTools`, `Losses`, `Models`, `Optimizers`, `Schedulers`, `Tools`, `TrainTools`

**Note**: This repository currently only includes `assignment1_fullrun.ipynb`. There is no separate `assignment1.ipynb` (submission-safe version).

---

## Colab Quick Start

### Step 0 — Use GPU Runtime
In Colab:
- **Runtime → Change runtime type → GPU**

### Step 1 — Mount Google Drive
```python
from google.colab import drive
drive.mount('/content/drive')
```

### Step 2 — Clone or reuse the repo
```python
import os

REPO_URL = "https://github.com/duskyler6-cmyk/Assignment1_2026.git"
PROJECT_ROOT = "/content/drive/MyDrive/Assignment1_2026"

if not os.path.exists(PROJECT_ROOT):
    !git clone {REPO_URL} {PROJECT_ROOT}
else:
    print("Repository already exists")
```

### Step 3 — Install dependencies
```python
!pip install -r {PROJECT_ROOT}/requirements.txt -q
!python -m spacy download en_core_web_sm
```

### Step 4 — Open the notebook you want
- Open and run assignment1_fullrun.ipynb from top to bottom.

---

## Recommended workflow

1. Use `assignment1_fullrun.ipynb` as your main working notebook.
2. Run the preprocessing and sanity check sections first to ensure data and labels are correct.
3. Then proceed with model training and final evaluation.

**Tips**:
- Always use GPU runtime in Colab.
- If you encounter path or data issues, rebuild the `_data/` outputs before long training.
- Trust a clean Colab rerun if local and Colab results differ.

---
---

## Dataset protocol summary

### Full-data notebook (`assignment1_fullrun.ipynb`)
- `download()`
- `_data/squad/train-v1.1.json`
- `_data/squad/dev-v1.1.json`
- `_data/glove/glove.840B.300d.txt`

---

## Important sanity gates

This notebook is designed to stop early if major assumptions fail.

### 1) Preprocess stats sanity
Checks that:
- enough records were built,
- embedding coverage is not suspiciously low.

### 2) Label upper bound sanity
Decodes stored gold `(y1, y2)` spans back into text and compares them to the official answers.

If this upper bound is poor, long training is not trustworthy.

### 3) Tiny-subset overfit sanity
It is a debugging gate that asks whether the model can memorize a tiny real subset.

If this fails, the model implementation is still broken and you should not continue into long training.

---

## Output directories

### Full-data notebook
- model dir: `_model_full/`
- log dir: `_log_full/`

---

## Practical notes

- If local and Colab results disagree, trust a **clean Colab rerun** with rebuilt `_data/` outputs.
- If the sync cell does not show the expected latest files, **restart the runtime** and rerun from the top.
- If you switch between the two notebooks, remember that they intentionally use **different datasets and output directories**.
- Full-data training is much heavier than the submission-safe mini-data workflow.

---

## Repository structure highlights

Assignment1_2026/  
├── assignment1_fullrun.ipynb  
├── requirements.txt  
├── README.md  
├── Data/  
├── EvaluateTools/  
├── Losses/  
├── Models/  
├── Optimizers/  
├── Schedulers/  
├── Tools/  
└── TrainTools/  

---

## Additional Notes

- This is a QANet implementation for the COMP5329 Deep Learning assignment.
- The main entry point is `assignment1_fullrun.ipynb`.
- Install dependencies using `requirements.txt` before running.
- Use GPU runtime in Colab for best performance.
- Run all cells from top to bottom after a clean runtime restart.

