# ❤️ Heart Attack EDA Project

## 📘 Overview
This project explores and analyzes a **Heart Disease dataset** to uncover patterns, relationships, and insights that may help understand the factors contributing to heart attacks.

The main goal of this project is to perform **Exploratory Data Analysis (EDA)** using Python libraries such as **Pandas, NumPy, Matplotlib, and Seaborn** — visualizing data trends and identifying correlations among important health indicators.

---

## 📊 Dataset Information
The dataset contains information about various medical attributes such as:
- **Age** – Age of the patient  
- **Sex** – Gender (M/F)  
- **ChestPainType** – Type of chest pain experienced  
- **RestingBP** – Resting blood pressure (mm Hg)  
- **Cholesterol** – Serum cholesterol (mg/dl)  
- **FastingBS** – Fasting blood sugar (1 = true, 0 = false)  
- **RestingECG** – Resting electrocardiogram results  
- **MaxHR** – Maximum heart rate achieved  
- **ExerciseAngina** – Exercise-induced angina (Y/N)  
- **Oldpeak** – ST depression induced by exercise  
- **ST_Slope** – Slope of the peak exercise ST segment  
- **HeartDisease** – Target variable (1 = heart disease, 0 = normal)

---

## 🧰 Tools and Libraries Used
- **Python 3.13**
- **Pandas** – Data manipulation
- **NumPy** – Numerical computation
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical plotting


---

## 🔍 EDA Objectives
1. Understand dataset structure and handle missing values  
2. Explore categorical and numerical features  
3. Identify outliers and correlations  
4. Visualize feature distributions and relationships  
5. Detect key risk factors that may lead to heart attacks

---

## 📈 Visualizations Used
- `countplot` → Distribution of chest pain types and gender   
- `heatmap` → Correlation between numerical variables  
- `histoplot` → for Age wise sorting
- `boxplot` → Outlier detection for cholesterol and age  
- `pairplot` → Overview of feature interactions  

---

## 🧠 Key Insights (Example)
- Males had a higher incidence of heart disease than females.  
- **Age** and **Cholesterol** showed moderate correlation with heart disease.  
- Patients with **ATA (Typical Angina)** chest pain type had lower risk.  
- **MaxHR** tended to decrease with age.  

---

## 📂 Project Structure

## 📌 Conclusion

- Through this EDA, we’ve identified several health indicators that show a strong relationship with heart disease. This analysis
- can serve as a foundation for predictive modeling or machine learning approaches to detect potential heart attacks early.