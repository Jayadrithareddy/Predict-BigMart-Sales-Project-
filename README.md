# Predict-BigMart-Sales-Project-
The BigMart Sales Prediction project applies machine learning to forecast product sales across outlets using features like item type, MRP, weight, visibility, and store details. It covers data cleaning, feature engineering, EDA, and regression models (Linear, Random Forest, XGBoost) with evaluation via RMSE and R².
# 🛒 BigMart Sales Prediction

This project predicts the sales of products across different BigMart outlets using **machine learning models**. By analyzing product and store-level features, it aims to build a regression model that helps BigMart forecast future sales and make better inventory and marketing decisions.

---

## 📌 Project Overview
The goal is to predict sales for each product in various BigMart outlets based on features such as:
- Item type, item weight, and item visibility  
- Item Maximum Retail Price (MRP)  
- Outlet size, location, and establishment year  

---

## ⚙️ Steps Involved
1. **Data Preprocessing**  
   - Handle missing values (e.g., Item Weight, Outlet Size)  
   - Encode categorical variables (Item Type, Outlet Type, Location)  
   - Scale/normalize numerical features  

2. **Exploratory Data Analysis (EDA)**  
   - Sales distribution across products and outlets  
   - Correlation between features and sales  
   - Visualization of trends (heatmaps, barplots, boxplots)  

3. **Feature Engineering**  
   - Create new features (e.g., Outlet Age, Item Category)  
   - Transform skewed variables  
   - Drop irrelevant or redundant columns  

4. **Model Building**  
   - Linear Regression  
   - Decision Tree Regressor  
   - Random Forest Regressor  
   - XGBoost Regressor  

5. **Model Evaluation**  
   - Root Mean Squared Error (RMSE)  
   - R² Score  
   - Cross-validation  

---

## 📊 Results
- **Random Forest** and **XGBoost** performed best with the lowest RMSE.  
- Features like **MRP, Outlet Type, and Item Visibility** were found to be the most influential.  

---

## 🛠️ Tech Stack
- **Language**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost  

---

## 📂 Project Structure
├── data
│ ├── Train.csv
│ └── Test.csv
├── notebooks
│ └── BigMart_EDA_Model.ipynb
├── src
│ └── model.py
├── README.md
└── requirements.txt


---

## 🚀 How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/bigmart-sales-prediction.git
   cd bigmart-sales-prediction


Install dependencies

pip install -r requirements.txt


Run Jupyter Notebook or Python script to train and evaluate models.

📌 Future Work

Hyperparameter tuning for better accuracy

Try advanced models (LightGBM, CatBoost)

Deploy the model with Flask or Streamlit for real-time predictions

Email - settypallijayadrithareddy@gmail.com
Linkedin - https://www.linkedin.com/in/jayadrithareddy
