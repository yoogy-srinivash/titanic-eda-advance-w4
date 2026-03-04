# Titanic Survival Analysis — Exploratory Data Analysis (EDA)

## 1. Project Title

**Titanic Survival Analysis using Exploratory Data Analysis (EDA)**

---

## 2. Problem Statement

The objective of this project is to analyze the Titanic passenger dataset to identify patterns and factors that influenced passenger survival. Using exploratory data analysis techniques, we investigate demographic, socioeconomic, and travel-related variables to understand which features had the strongest impact on survival.

---

## 3. Dataset Description

The dataset used in this project is the **Titanic dataset from Kaggle**, containing passenger information from the RMS Titanic disaster in 1912.

Key columns include:

| Column   | Description                                        |
| -------- | -------------------------------------------------- |
| Survived | Survival outcome (0 = No, 1 = Yes)                 |
| Pclass   | Passenger class (1 = First, 2 = Second, 3 = Third) |
| Sex      | Passenger gender                                   |
| Age      | Passenger age                                      |
| SibSp    | Number of siblings/spouses aboard                  |
| Parch    | Number of parents/children aboard                  |
| Fare     | Ticket fare paid                                   |
| Cabin    | Cabin number                                       |
| Embarked | Port of embarkation (C, Q, S)                      |

The dataset contains **891 passengers and 12 features**.

---

## 4. Data Cleaning Steps

Several preprocessing steps were applied to improve data quality:

* Missing **Age values** were filled using the **median**.
* Missing **Embarked values** were filled using the **mode**.
* The **Cabin column** contained many missing values, so a new feature `HasCabin` was created to indicate whether cabin information was available.
* Outliers and skewness were inspected using visualizations.
* Additional engineered features were created for deeper analysis.

---

## 5. Key Insights

The exploratory analysis revealed several important patterns:

* **Gender was the strongest predictor of survival**, with female passengers having significantly higher survival rates.
* **Passenger class strongly influenced survival**, with first-class passengers more likely to survive.
* **Children had higher survival rates**, suggesting priority evacuation policies.
* **Family size affected survival probability**, with medium-sized families having better outcomes than passengers traveling alone or in large groups.
* Higher **ticket fare correlated with survival**, reflecting socioeconomic differences.

Statistical testing (Chi-square test) confirmed that the relationship between **gender and survival is statistically significant**.

---

## 6. Visualizations

The analysis includes several visualizations to explore patterns in the dataset:

* Survival distribution plots
* Age distribution histogram
* Survival rate by gender
* Survival rate by passenger class
* Survival vs family size
* Correlation heatmap of numerical features

These visualizations help identify trends and relationships between variables.

---

## 7. Technologies Used

This project was implemented using the following tools and libraries:

* **Python**
* **Pandas** – data manipulation
* **NumPy** – numerical operations
* **Matplotlib** – data visualization
* **Seaborn** – statistical visualization
* **SciPy** – statistical testing
* **Jupyter Notebook** – analysis environment
* **Git** – version control

---

## 8. How to Run

1. Clone the repository

```bash
git clone https://github.com/yoogy-srinivash/titanic-eda-advance-w4.git
```

2. Navigate to the project directory

```bash
cd titanic-eda
```

3. Create and activate a virtual environment

```bash
python -m venv .venv
```

Activate:

Windows

```bash
.venv\Scripts\activate
```

4. Install dependencies

```bash
pip install -r requirements.txt
```

5. Launch the notebook

```bash
jupyter notebook
```

Open:

```
notebooks/titanic_eda.ipynb
```

---

## 9. Future Work

Possible improvements and extensions for this project include:

* Building machine learning models to predict survival
* Performing feature importance analysis
* Applying advanced statistical techniques
* Creating interactive dashboards
* Comparing multiple classification algorithms

These steps will extend the analysis into a full machine learning pipeline.
