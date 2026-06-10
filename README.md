# 🚗 Car Safety Prediction using Decision Tree

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![ML](https://img.shields.io/badge/ML-Decision%20Tree-green)

## 📌 About the Project

This is a Machine Learning project where I built a **Decision Tree Classifier**
to predict whether a car is acceptable or not based on features like buying
price, maintenance cost, safety rating and passenger capacity.

I implemented **two models**  one using **Gini Index** and another using
**Entropy** as the splitting criterion  and compared their performance.
The project also includes **manual calculation** of Information Gain and
Gini Index from scratch to understand the core concepts deeply.

---

## ❓ Problem Statement

When buying a car, many factors affect whether it is a good choice or not.
This project tries to understand those factors and automatically classify
a car into one of four categories  **Unacceptable, Acceptable, Good or
Very Good**  using a Decision Tree model.

---

## 🛠️ Tools & Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Category Encoders

---

## 📂 Dataset Information

- **Source:** UCI Machine Learning Repository
- **Total Records:** 1728 cars
- **Type:** All categorical features

The dataset contains the following columns:

- `buying` — Buying price of the car
- `maint` — Maintenance cost
- `doors` — Number of doors
- `persons` — Passenger capacity
- `lug_boot` — Luggage boot size
- `safety` — Safety rating
- `class` — **Target column** (unacc, acc, good, vgood)

---

## 🔍 Exploratory Data Analysis (EDA)

During EDA, I:

- Checked the distribution of the target class
- Analyzed how safety and buying price affect car acceptability
- Checked for missing values across all columns
- Plotted bar charts and count plots to understand feature distributions

This helped me understand that **safety** is the most important feature
and the dataset is **imbalanced**  `unacc` dominates with 1210 records.

---

## 🤖 Machine Learning Models

- **Algorithm:** Decision Tree Classifier
- **Model 1:** criterion = `gini`
- **Model 2:** criterion = `entropy`
- **Train-Test Split:** 67% training, 33% testing
- **Encoding:** Ordinal Encoder (preserves natural order of categories)
- **Performance evaluated using:** Accuracy Score, Confusion Matrix,
Classification Report

Both models learn the relationship between car features and its
overall acceptability rating.

---

## 📊 Results

| Model | Train Accuracy | Test Accuracy |
|------------------------|----------------|---------------|
| Decision Tree (Gini) | 0.7865 | 0.8021 |
| Decision Tree (Entropy) | 0.7865 | 0.8021 |

> ✅ No overfitting training and test scores are comparable

---

## 📁 Project Structure

- `Car_safety_prediction.ipynb` → Main notebook with full code
- `mv car.data car.csv` → Dataset
- `car.c45-names.csv` → Feature names reference
- `car_names.csv` → Column names reference
- `README.md` → Project documentation

---

## 🔑 Key Insights

- `safety` has the highest Information Gain  most important feature
- Cars with **low safety** are almost always classified as `unacc`
- Both Gini and Entropy produce identical results on this dataset
- Classes `good` and `vgood` have low recall due to very few samples
- Deeper trees improve accuracy but risk overfitting
