# 🧹 Task 2: Data Cleaning & Preprocessing

📘 **Data Science Internship - EduTech Solutions**

---

### 🎯 Objective
To process raw data and ensure data quality by handling missing values, identifying outliers, and transforming data types. 

---

### 📁 Dataset Information
* [cite_start]**Dataset Used:** Titanic Dataset 
* **Target:** Prepare passenger survival data for future modeling by ensuring consistency and mathematical normalization. 

---

### 🛠️ Preprocessing Steps Completed
1. **Missing Values:** Imputed missing ages with the median, filled embarked data with the mode, and dropped the Cabin column due to high sparsity.
2. **Data Consistency:** Removed duplicate records and converted Age from float to integer.
3. **Outlier Handling:** Capped extreme Ticket Fare values using the Interquartile Range (IQR) method.
4. **Feature Scaling:** Applied Min-Max scaling to the `Age` and `Fare` columns to normalize their ranges between 0 and 1.
5. **Data Export:** Generated the finalized `cleaned_titanic_dataset.csv` file. 

---

### 💻 Tools Used
* Python
* [cite_start]Pandas & NumPy 
* Jupyter Notebook
