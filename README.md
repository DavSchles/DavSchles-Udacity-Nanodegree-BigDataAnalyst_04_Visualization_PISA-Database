# 📊 PISA 2012 Dataset Exploration

## 📌 Project Overview
The **PISA 2012** dataset, provided by the PISA Institute, investigates education topics worldwide. This project focuses on identifying key student features that influence academic performance across different countries.

*   **Dataset Size:** 485k+ rows | 636 columns
*   **Goal:** Feature selection for future Machine Learning models.

## 🛠 Tech Stack
*   **🐍 Language:** Python 3.9
*   **📊 Data Manipulation:** `Pandas 1.5.3`, `NumPy 1.26.4`
*   **📈 Visualization:** `Seaborn 0.13.2`, `Matplotlib 3.9.2`
*   **📓 Environment:** Anaconda / Jupyter Notebook

## 📂 Project Structure
*   **`data/raw/`**: Original PISA 2012 files.
*   **`data/processed/`**: Cleaned and unified datasets.
*   **`docs/`**: Final slideshow and technical reports.
*   **`notebooks/`**: Exploratory Data Analysis (EDA).

*	For a better experience, you do not need to execute the **'Part_I_01_Preliminary Wrangling'** notebook - in which the initial larde PISA2012 dataset gets downsized - and can start with the notebook **'Part_I_02_exploration.ipynb'** instead.

## 📝 Summary of Findings

*   **🌍 Country Distribution:** Data is unbalanced (e.g., Mexico has 30k students vs. China's 5k). Analysis focuses on sociological relationships rather than absolute proportions.
*   **⚖️ Genders:** Well-balanced distribution between Male and Female.
*   **🎂 Age:** All students are between 15 and 17 years old. Feature excluded from further analysis.
*   **🎓 Parents' Education:** ~50% have an Academic profile (ISCED 5/6), while only ~2% have No Degree.
*   **🔢 Score Correlation:** Math, Reading, and Science scores are strongly correlated.
*   **🏫 Geography & Scores:** School Country strongly influences the mean Math Score (e.g., Peru 360 vs. China 610).
*   **🙋‍♂️ Father Presence:** The father's presence at home positively impacts both the **Wealth Index** and student scores.
*   **💰 Wealth vs. Math:** Strong positive correlation between Wealth and Math scores, except for the "super-rich" (Index > 3) who show a slight performance dip.
*   **⚠️ Multicollinearity:** Wealth Index and Parents' Degree are strongly correlated, posing a risk of multicollinearity for future ML models.

## 💡 Key Insights for Presentation
1.  **Metric Redundancy:** Math, Reading, and Science scores behave almost identically.
2.  **Gender Gap:** While Math/Science are balanced, girls outperform boys in **Reading** across all countries.
3.  **Socio-Economic Impact:** Parents' degree and Wealth are the strongest predictors of success, but their correlation requires careful feature selection (multicollinearity).

## 🚀 Setup & Installation

### Option 1: Using Conda (Recommended)
```bash
conda env create -f environment.yml
conda activate udacity_bda_pisa
````

### Option 2: Using Pip
````bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
````