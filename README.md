# Task 5 - Titanic Data Analysis

## 📌 Objective
Perform Exploratory Data Analysis (EDA) on the Titanic dataset to uncover patterns and relationships that influenced passenger survival.  
This task is part of the Data Analyst Internship.

---

## 📂 Dataset
**Name:** Titanic Dataset  
**Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data) or loaded directly using Python.  
**Rows:** 891  
**Columns:** 12  

---

## 🛠 Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

## 🔍 Steps Performed
1. **Data Loading & Inspection**
   - Loaded Titanic dataset into Pandas DataFrame
   - Checked data structure using `.info()` and `.describe()`
2. **Missing Values Handling**
   - Filled missing `Age` with median
   - Filled missing `Embarked` with mode
   - Dropped `Cabin` column due to excessive missing values
3. **Categorical vs Survival Analysis**
   - Plotted survival counts by `Sex`, `Pclass`, and `Embarked`
4. **Numerical vs Survival Analysis**
   - Plotted `Age` and `Fare` distributions for survived vs non-survived passengers
5. **Correlation Analysis**
   - Generated heatmap to identify numeric relationships
6. **Insights & Findings**
   - Females had a significantly higher survival rate than males
   - 1st Class passengers had higher survival rates
   - Passengers from Cherbourg (`Embarked = C`) had better survival odds
   - Higher fares correlated with higher survival probability
   - Younger passengers had slightly better survival chances

---

## 📊 Visualizations

### 1. Survival by Sex
![Survival by Sex](screenshots/survival_by_sex.png)

### 2. Survival by Pclass
![Survival by Pclass](screenshots/survival_by_pclass.png)

### 3. Survival by Embarked
![Survival by Embarked](screenshots/survival_by_embarked.png)

### 4. Age Distribution by Survival
![Age Distribution](screenshots/age_distribution.png)

### 5. Fare Distribution by Survival
![Fare Distribution](screenshots/fare_distribution.png)

### 6. Correlation Heatmap
![Correlation Heatmap](screenshots/correlation_heatmap.png)

---

## 📂 Repository Structure
