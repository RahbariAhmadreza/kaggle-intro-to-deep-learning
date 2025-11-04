# 🧠 Kaggle Intro to Deep Learning — Local Working Version

This repository provides a **fully local, reproducible implementation** of Kaggle’s *Intro to Deep Learning* tutorial.  
It allows you to **run all lessons offline** without relying on Kaggle’s hidden helper functions or cloud dependencies.

---

## 🎯 Purpose

Kaggle’s notebooks often include preloaded datasets and hidden utilities that are not available outside the platform.  
This project recreates everything needed to reproduce the exercises locally — ideal for learning, experimentation, and extension.

---

## 📂 Project Structure

```
├── input/           # Place Kaggle datasets here (not included due to storage limits)
├── notebooks/       # Rebuilt and extended notebooks from the course
├── scripts/         # Utility scripts for data handling or model setup
├── outputs/         # Generated models, plots, and logs (gitignored)
├── requirements.txt # Pip dependencies with exact versions
├── environment.yml  # Conda environment file for full reproducibility
└── README.md
```

> ⚠️ The `input/` folder is not included in this repository because of storage limitations.  
> Please **download the datasets manually** from Kaggle and place them inside the `input/` folder.

---

## ⚙️ Setup

### Option 1 — Using Conda (recommended)
```bash
conda env create -f environment.yml
conda activate kaggle
```

### Option 2 — Using Pip
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

---

## ▶️ Run Locally
```bash
jupyter lab
```
Open any notebook inside the `notebooks/` folder and start exploring.

---

## 🙌 Acknowledgments
Based on Kaggle’s *Intro to Deep Learning* course by [Ryan Holbrook](https://www.kaggle.com/ryanholbrook).  
This local version was built for learning, experimentation, and offline use.

---
