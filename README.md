# Prodigy InfoTech Internship - Task 03
## Customer Purchase Prediction Using Decision Tree

### Overview
This project is part of my **Data Science Internship at Prodigy InfoTech**.  
The task is to **predict whether a customer will purchase a product or service** based on demographic and campaign-related data.

The dataset used is the **Bank Marketing Dataset** provided by Prodigy (UCI repository).  
This is a classic **binary classification problem**.

---

### Dataset
- Source: Prodigy InfoTech / UCI ML Repository  
- File used: `bank.csv`  
- Features: Demographics (age, job, marital, education, etc.) and campaign data  
- Target: `y` (1 = purchased, 0 = not purchased)

---

### Steps Performed

1. **Data Loading**
   - Loaded `bank.csv` using pandas
   - Checked structure, data types, and missing values

2. **Data Preprocessing**
   - Converted target column `y` to numeric (yes → 1, no → 0)
   - Encoded categorical features using **one-hot encoding**
   - Split data into features (`X`) and target (`y`)

3. **Train-Test Split**
   - Split data: 80% training, 20% testing

4. **Modeling**
   - Built a **Decision Tree Classifier**  
   - Optionally explored **Logistic Regression** to compare performance

5. **Evaluation**
   - Calculated **accuracy**, **confusion matrix**, and **classification report**  
   - Visualized the **confusion matrix** and **Decision Tree structure**

---

### Results
- Decision Tree Accuracy: ~`85-90%`  
- Confusion matrix shows strong prediction performance  
- Classification report confirms precision, recall, and F1-score

> Decision Tree provided interpretable rules for decision-making and successfully predicted customer purchase behavior using the given features.

---

### Tools & Libraries Used
- Python 3.x  
- pandas, numpy, matplotlib, seaborn  
- scikit-learn (DecisionTreeClassifier, train_test_split, metrics)

---

### Notes
- This notebook demonstrates a **complete ML workflow**: preprocessing → modeling → evaluation → visualization  
- Dataset is provided by Prodigy InfoTech  
- Task-03 is part of my **Data Science Internship** (January 2026)

