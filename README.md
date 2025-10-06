# 🌫️ Air Quality Index (AQI) Prediction

## 📘 Project Overview
This project predicts the **Air Quality Index (AQI)** based on historical weather and pollutant data.  
It uses machine learning regression models to forecast AQI values and help identify pollution trends over time.

The dataset was collected, cleaned, and preprocessed from raw HTML weather data and PM2.5 readings for the years **2013–2018**.  
The project includes several regression algorithms to compare performance and determine the best model for accurate AQI prediction.

---

## 🧩 Project Structure
📁 AQI-Predictor/
│
├── Data/
│ ├── Html_Data/
│ ├── Real-Data/
│ └── AQI/
│
├── AQI_Plot.py
├── Extract_combine.py
├── LinearRegression.ipynb
├── DecisionTree.ipynb
├── RandomForestRegressor.ipynb
├── RidgeLasso.ipynb
├── XgboostRegressor.ipynb
│
├── regression_model.pkl
├── random_forest_regression_model.pkl
├── lasso_regression_model.pkl
├── decision_regression_model.pkl
│
└── README.md

## ⚙️ Workflow / Lifecycle of the Project

1. **Data Extraction**
   - Raw weather and pollutant data were scraped from HTML files using **BeautifulSoup**.
   - Files were combined year-wise using the script `Extract_combine.py`.

2. **Data Preprocessing**
   - Missing values and invalid entries (`NoData`, `PwrFail`, `InVld`) were handled.
   - Data was averaged to daily AQI values.
   - Features such as Temperature, Humidity, Pressure, and Visibility were used.

3. **Exploratory Data Analysis (EDA)**
   - Visualization of AQI variation across years using Matplotlib.
   - Distribution and correlation analysis between meteorological variables and PM2.5.

4. **Model Training**
   - Models implemented:
     - Linear Regression
     - Decision Tree Regressor
     - Random Forest Regressor
     - Lasso Regression
     - XGBoost Regressor

5. **Model Evaluation**
   - Metrics used: **MAE**, **MSE**, **RMSE**
   - Models saved using Pickle for deployment.


## 📊 Model Performance Comparison

| Model                  | MAE        | MSE         | RMSE        |
|-------------------------|------------|--------------|--------------|
| **Decision Tree**       | 23.28      | 2221.78      | 47.14        |
| **Linear Regression**   | 44.84      | 3687.54      | 60.73        |
| **Random Forest**       | 23.95      | 1516.57      | 38.94        |
| **Lasso Regression**    | 44.51      | 3627.81      | 60.23        |
| **XGBoost Regressor**   | **19.81**  | **1433.65**  | **37.86**    |

✅ **Best Model:** XGBoost Regressor (lowest error values)

## 🧠 Key Learnings
- Importance of feature cleaning and consistent daily aggregation.
- Random Forest and XGBoost models handle non-linear relationships effectively.
- Evaluation metrics (MAE, MSE, RMSE) provide a better understanding of prediction errors.


## 🧰 Technologies Used
- **Python 3**
- **Pandas**, **NumPy** – Data processing
- **BeautifulSoup** – Web scraping
- **Matplotlib**, **Seaborn** – Data visualization
- **Scikit-learn**, **XGBoost** – Machine Learning models
- **Pickle** – Model serialization

## 🚀 How to Run the Project

1. **Clone this repository**
   ```bash
   git clone https://github.com/<your-username>/AQI-Predictor.git
   cd AQI-Predictor
Install dependencies

pip install -r requirements.txt
Run preprocessing scripts

python AQI_Plot.py
python Extract_combine.py
Train and evaluate models

Open the corresponding Jupyter notebooks (e.g., XgboostRegressor.ipynb)

Execute all cells to see performance and plots.

Predict AQI using saved model

import pickle
model = pickle.load(open('xgboost_regression_model.pkl', 'rb'))
prediction = model.predict([[T, TM, Tm, SLP, H, VV, V, VM]])
print("Predicted AQI:", prediction)

🧾 Future Improvements
Deploy a web dashboard for live AQI prediction.

Integrate real-time weather API.

Experiment with deep learning models (LSTM for time-series forecasting).

👤 Author
Tanzim
📧 Email: tanzimmansoori.ai@gmail.com
📍 Based in India
💡 Passionate about AI, ML, and real-world environmental analytics.