# 🌫️ Air Quality Index (AQI) Prediction Using XGBoost

## 📌 Project Overview

This project predicts the **Air Quality Index (AQI)** using the **XGBoost Regression algorithm**. The model is trained on air-quality data containing different pollutant concentrations such as PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, and Toluene.

The project performs data analysis, visualizes pollutant relationships, trains an XGBoost regression model, evaluates its performance, and allows users to enter pollutant values to receive a predicted AQI and corresponding AQI category.

---

## 🎯 Objective

The main objectives of this project are:

* Predict AQI based on air-pollution parameters.
* Understand the relationship between different pollutants and AQI.
* Apply the XGBoost algorithm to a regression problem.
* Evaluate the performance of the trained model.
* Predict AQI using real-time user input.
* Classify the predicted AQI into an appropriate AQI category.

---

## 📂 Dataset

The project uses an `air_quality_data.csv` dataset containing **29,531 records and 18 columns**.

Important columns include:

* `City`
* `Date`
* `PM2.5`
* `PM10`
* `NO`
* `NO2`
* `NOx`
* `NH3`
* `CO`
* `SO2`
* `O3`
* `Benzene`
* `Toluene`
* `AQI`
* `AQI_Bucket`
* `Year`
* `Month`
* `Season`

### 🎯 Target Variable

```text
AQI
```

### 🔍 Features Used

The following pollutant features are used to train the model:

```text
PM2.5
PM10
NO
NO2
NOx
NH3
CO
SO2
O3
Benzene
Toluene
```

`AQI_Bucket` is not used as a feature because it is derived from AQI and using it would cause **target leakage**.

---

## ⚙️ How the Project Works

The program first loads and analyzes the air-quality dataset using Pandas. It checks the dataset structure, missing values, duplicate records, and statistical information. Exploratory visualizations such as AQI distribution and a correlation heatmap are generated to understand the data. The selected pollutant features are then separated from the target variable, AQI, and the data is divided into training and testing sets. An **XGBRegressor** model is trained on the training data and evaluated using MAE, MSE, RMSE, and R² Score. Feature importance is also analyzed, and an Actual vs Predicted AQI graph is displayed. Finally, the trained model is saved using Joblib and can be used to accept user-provided pollutant values and predict the AQI and its corresponding category.

---

## 🧠 Algorithm Used

### XGBoost Regressor

**XGBoost (Extreme Gradient Boosting)** is a machine-learning algorithm based on gradient-boosted decision trees.

It is particularly useful for this project because AQI depends on complex and non-linear relationships between multiple pollutants.

The model used in this project is:

```python
XGBRegressor(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=6,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42,
    objective="reg:squarederror"
)
```

---

## 📊 Model Evaluation

Since AQI prediction is a regression problem, the following evaluation metrics are used:

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted AQI values.

### Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted AQI values.

### Root Mean Squared Error (RMSE)

The square root of MSE. It provides the error in the same unit as AQI.

### R² Score

Measures how well the model explains the variation in AQI values.

A higher R² score indicates better model performance.

---

## 📈 Visualizations

The project generates the following visualizations:

### 1. AQI Distribution

Shows the distribution of AQI values in the dataset.

### 2. Correlation Heatmap

Shows the correlation between different pollutants and AQI.

### 3. Feature Importance

Displays which pollutant features contribute most to the XGBoost model's predictions.

### 4. Actual vs Predicted AQI

Compares the actual AQI values with the values predicted by the model.

---

## 🖥️ AQI Prediction System

After training the model, the program asks the user to enter pollutant concentrations:

```text
PM2.5
PM10
NO
NO2
NOx
NH3
CO
SO2
O3
Benzene
Toluene
```

The trained XGBoost model then predicts the AQI.

### Example Input

```text
PM2.5: 45
PM10: 80
NO: 10
NO2: 30
NOx: 40
NH3: 20
CO: 0.8
SO2: 15
O3: 40
Benzene: 1.5
Toluene: 5
```

### Example Output

```text
====================================
          AQI PREDICTION
====================================

Predicted AQI     : 92.37
AQI Category      : Satisfactory

====================================
```

The exact prediction will depend on the trained model.

---

## 🌡️ AQI Categories

The project categorizes the predicted AQI as follows:

| AQI Range | Category     |
| --------: | ------------ |
|      0–50 | Good         |
|    51–100 | Satisfactory |
|   101–200 | Moderate     |
|   201–300 | Poor         |
|   301–400 | Very Poor    |
|      401+ | Severe       |

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **XGBoost**
* **Joblib**

---

## 📁 Project Structure

```text
AQI-Prediction/
│
├── air_quality_data.csv
├── AQI-Prediction.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <your-repository-link>
```

### 2. Navigate to the project directory

```bash
cd AQI-Prediction
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

Run the Python program using:

```bash
python AQI-Prediction.py
```

The program will:

1. Load the dataset.
2. Analyze the data.
3. Generate visualizations.
4. Train the XGBoost model.
5. Evaluate model performance.
6. Save the trained model.
7. Ask for pollutant values.
8. Predict AQI.
9. Display the AQI category.

---

## 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
joblib
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```


---

## 🚀 Future Improvements

The project can be further improved by:

* Adding more environmental parameters such as temperature and humidity.
* Including `City` as a model feature through categorical encoding.
* Using historical AQI values for time-series prediction.
* Hyperparameter tuning of the XGBoost model.
* Implementing cross-validation.
* Creating a graphical user interface.
* Developing a web application using Flask or Django.
* Deploying the model as an online AQI prediction service.
* Adding real-time air-quality API data.

---

## 🎓 Learning Outcomes

This project helped me understand:

* Data loading and preprocessing using Pandas.
* Exploratory Data Analysis (EDA).
* Correlation analysis.
* Feature selection.
* Regression problems in Machine Learning.
* XGBoost Regression.
* Train-test splitting.
* Model evaluation using MAE, MSE, RMSE, and R².
* Feature importance analysis.
* Data visualization using Matplotlib and Seaborn.
* Saving and loading ML models using Joblib.
* Taking user input for real-time predictions.
* AQI classification based on predicted values.

---

## 👨‍💻 Author

**Danish Solkar**

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.
