# 🧩 CV INSIGHTS

An intelligent system that **categorizes** resumes into pre-defined job roles and **ranks** them based on model confidence — achieving **~98% accuracy** on test data.

---

## 🚀 Features

- **Resume Categorization**  
  Uses a `OneVsRestClassifier` to assign resumes to relevant categories with high precision.

- **Ranking by Confidence**  
  Ranks candidates based on classification confidence scores for better shortlisting.

- **Modular Pipeline**  
  End-to-end flow: Preprocessing → Feature Extraction → Classification → Ranking.

---

## 📁 Project Structure

- `main.py` – Script for loading and predicting on new resumes  
- `resume_screening_With_Pipeline.ipynb` – Jupyter notebook with full development walkthrough  
- `resume_pipeline.pkl` – Pre-trained pipeline for quick loading and predictions  
- `templates/`, `static/`, `temp/` – Support directories for web interface (if applicable)

---

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/PrathamMahajan/Resume-Categorizer-and-Ranker.git
cd Resume-Categorizer-and-Ranker
