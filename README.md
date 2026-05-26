# titanic-knn-classifier
🚀 Day 3 — AI Internship Journey

---

## 📌 Project Overview

This repository contains my Day 3 learning progress during my AI Internship.

I explored:
- Python for Machine Learning
- Data Preprocessing & Feature Engineering
- Handling Missing Values & Outliers
- Building a K-Nearest Neighbors (KNN) Classifier
- Hyperparameter Tuning (Finding Optimal K)
- Model Evaluation & Metrics

**Dataset used:**
Titanic Dataset

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

---

## 📊 Topics Practiced

### ✅ Data Preprocessing
- Reading CSV files
- Handling null values (median imputation for Age, most-frequent for Cabin & Embarked)
- Dataset shape & statistical summary
- Encoding categorical variables (LabelEncoder, OrdinalEncoder)

### ✅ Outlier Treatment
- Visualizing outliers using Seaborn Boxplots
- Applying Winsorization (scipy `winsorize`) on Age, SibSp, Parch, Fare, Cabin

### ✅ Feature Scaling
- Standardizing features using `StandardScaler`
- KNN is distance-based, so scaling is essential for accurate results

### ✅ Model Building
- Train-Test Split (80/20)
- K-Nearest Neighbors Classifier (`KNeighborsClassifier`)
- Tested multiple values of K to find the optimal number of neighbors
- Plotted Accuracy vs K graph to visualize the elbow point

### ✅ Model Evaluation
- Accuracy Score
- Classification Report (Precision, Recall, F1-Score)
- Confusion Matrix

---

## 📈 Results

| Metric | Score |
|--------|-------|
| Best K Value | **K = ?** |
| Accuracy | **?%** |
| Precision (Class 0) | ? |
| Precision (Class 1) | ? |
| Recall (Class 0) | ? |
| Recall (Class 1) | ? |
| F1-Score (Macro Avg) | ? |

> 📝 *Update the table above with your actual results after running the notebook.*

**Confusion Matrix:**
```
[[?  ?]
 [?  ?]]
```

---

## 📂 Files Included

| File | Description |
|------|-------------|
| `titanic_knn.ipynb` | Google Colab notebook |
| `titanic.csv` | Dataset |
| `README.md` | Project documentation |

---

## 🎯 Internship Progress

This is Day 3 of my AI & Machine Learning journey. Building on the Random Forest model from Day 2, I implemented a K-Nearest Neighbors classifier on the Titanic dataset, explored the effect of different K values, and understood the importance of feature scaling for distance-based algorithms. I will continue uploading my daily learning progress, projects, and experiments throughout the internship.

---

⭐ Connect With Me

Feel free to explore the repository and follow my learning journey.
