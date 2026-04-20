# 🌱 Crop Yield Prediction using Machine Learning

## 📌 Overview

This project aims to predict crop yield based on various agricultural and environmental factors such as rainfall, temperature, pesticide usage, and region. The model uses machine learning techniques to analyze historical data and provide accurate yield predictions.

---

## 🎯 Objective

To build a machine learning model that can:

* Predict crop yield (kg/hectare)
* Help in agricultural planning and decision-making
* Analyze the impact of environmental factors on crop production

---

## 📊 Dataset

The dataset used in this project contains the following features:

* **Area** (Country/Region)
* **Year**
* **Rainfall**
* **Temperature**
* **Pesticides**
* **Yield** (Target variable)

### Sample Data

```
Area,Year,Rainfall,Temperature,Pesticides,Yield
India,2010,700,25,45,2800
USA,2011,550,21,42,4200
China,2012,700,26,52,3700
```

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## 🧠 Machine Learning Model

* **Algorithm Used:** Random Forest Regressor
* Handles non-linear relationships effectively
* Provides better accuracy compared to basic models

---

## 🔄 Project Workflow

1. Data Collection
2. Data Preprocessing
3. Feature Engineering
4. Train-Test Split
5. Model Training
6. Prediction
7. Evaluation

---

## 📈 Model Evaluation

* **MAE (Mean Absolute Error)**
* **R² Score**

---

## 🚀 How to Run the Project

### Step 1: Clone Repository

```
git clone https://github.com/your-username/crop-yield-prediction.git
```

### Step 2: Install Dependencies

```
pip install pandas numpy matplotlib scikit-learn
```

### Step 3: Run the Code

```
python project_code.py
```

---

## 📊 Output

* Predicted crop yield values
* Graph: Actual vs Predicted Yield
* Feature Importance Visualization

---

## 🎤 Viva Explanation (Short)

> This project uses a Random Forest model to predict crop yield based on environmental and agricultural factors. It helps in understanding how different parameters affect crop production.

---

## ⚠️ Limitations

* Small dataset
* Limited features (no soil quality, fertilizer data)

---

## 🔮 Future Scope

* Add real-time weather API
* Build a web application
* Use advanced deep learning models

---

## 👨‍💻 Author

* Your Name

---

## 📜 License

This project is for educational purposes only.
