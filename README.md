# CSC4101 — Artificial Intelligence Assignment (Kaggle Titanic)

**SZABIST University Larkana** | Department of Computer Science  
**Course:** CSC4101 — Artificial Intelligence  
**Instructor:** Abdul Muqtadar  
**Dataset:** Kaggle Titanic — Machine Learning from Disaster (`https://www.kaggle.com/competitions/titanic/data`)  
**Deadline:** 28/12/2026

---

## Project Overview

This repository contains the complete, reproducible implementation for the **CSC4101 Artificial Intelligence** assignment using Python, Pandas, Matplotlib, Seaborn, NumPy, and PyTorch:

- **Part A1 — Pandas Practice:** `Series` vs `DataFrame`, adding/deleting columns, `axis` explanation, renaming, logical filtering, ascending/descending sorting, `loc` vs `iloc`, and creating/loading the 3rd sheet of a multi-sheet Excel workbook (`outputs/titanic_multisheet.xlsx`).
- **Part A2 — Data Analytics & Visualization:** Survival vs non-survival plot, survival counts by both `Pclass` and `Sex`, frequency plots of categorical features (`Embarked`, `Pclass`, `Sex`), and an evidence-backed counter-intuitive pattern.
- **Part A3 — Data Preprocessing & Analysis:** Column removal with justification, raw vs post-drop duplicate analysis, missing-value imputation (fitted on training data only), categorical encoding, IQR outlier detection & discussion, correlation matrix heatmap, five selected features, and `Age` vs `Fare` scatter plot.
- **Part B2 — Verification:** Python verification of the manual Logistic Regression hand calculations (genuine records `PassengerId` `168`, `98`, and `601`; feature `Pclass`; `w = 0.1`, `b = -1`, `α = 0.01`; 2 epochs of batch gradient descent). *The handwritten B2 solution is completed separately by the student on paper.*
- **Part C — Logistic Regression from Scratch (NumPy):** Pure NumPy implementation (no `sklearn.linear_model.LogisticRegression`) trained for 10 epochs on the common 100-training / 10-testing split using 5 standardized features.
- **Part D1 — Logistic Regression with PyTorch:** Identical split, features, initial weights/bias, learning rate, and 10 epochs using `nn.Linear(5, 1)`, `nn.BCEWithLogitsLoss()`, and `torch.optim.SGD`, plus a direct comparison with NumPy.
- **Part D2 — PyTorch Tensor Operations Practice:** Clear demonstrations of `unsqueeze`, `squeeze`, `tolist`, `detach`, `view`, `clone`, `reshape`, and `to`.

---

## Repository Structure

```text
CSC4101-AI-Titanic-Assignment/
├── CSC4101_AI_Assignment_Titanic.ipynb   # Main executed Jupyter Notebook (all parts)
├── data/
│   ├── train.csv                         # Official Kaggle Titanic training set (891 × 12)
│   └── test.csv                          # Official Kaggle Titanic test set (418 × 11)
├── outputs/                              # Generated plots, Excel workbook, and split JSON
├── requirements.txt                      # Python package dependencies
├── .gitignore                            # Excludes secrets, caches, and temp files
└── README.md                             # This file
```

*(Note: Theory answers `CSC4101_AI_Theory_Answers.docx` and the manual calculation guide `B2_Hand_Calculation_Guide.pdf` are organized in the final submission folder alongside this project.)*

---

## Dataset Source & Reproduction

- **Official Source:** [Kaggle Titanic — Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data)
- **Included Files:** `data/train.csv` (891 rows × 12 columns) and `data/test.csv` (418 rows × 11 columns), both well under GitHub's 100 MB file limit.
- **How to download directly from Kaggle (optional):**
  1. Sign in to [Kaggle](https://www.kaggle.com/) and accept the rules at https://www.kaggle.com/competitions/titanic/rules.
  2. Download `train.csv` and `test.csv` from the Data tab into the `data/` folder.
  3. **Security:** Never commit `kaggle.json`, API tokens, `.env`, or passwords to GitHub.

---

## Windows Installation & Run Instructions

```powershell
# 1. Clone the repository
git clone https://github.com/2312187-cloud/CSC4101-AI-Titanic-Assignment.git
cd CSC4101-AI-Titanic-Assignment

# 2. Create and activate a virtual environment (recommended)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies (CPU PyTorch + data science stack)
pip install -r requirements.txt

# 4. Launch Jupyter Notebook and open CSC4101_AI_Assignment_Titanic.ipynb
jupyter notebook CSC4101_AI_Assignment_Titanic.ipynb
```

Or run the notebook non-interactively from PowerShell:
```powershell
python -m nbconvert --to notebook --execute --inplace CSC4101_AI_Assignment_Titanic.ipynb
```

---

## Academic Integrity

This repository contains honest, reproducible code run on the genuine Kaggle Titanic dataset. No synthetic data or fabricated metrics are used. Part B2's handwritten mathematical solution is intentionally completed on paper by the student using the separate calculation guide.
