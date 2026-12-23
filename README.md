
# 🏠 Chennai House Price Prediction using Linear Regression

A machine learning project that predicts house sale prices in Chennai from property features such as area, size, rooms, building type, parking facility, house age and quality scores.

## 📌 Problem Statement
House prices in Chennai vary with location, size, building type and facilities. This project builds a Linear Regression model that estimates the sale price from these property features.

## 📊 Dataset
- Chennai house sales dataset (`train_chennai_sale.csv`)
- 7,109 records, 22 columns
- Target: `SALES_PRICE`
- Areas: Adyar, Anna Nagar, Chrompet, KK Nagar, Karapakkam, T Nagar, Velachery

## 🧹 Data Cleaning
- Found spelling errors in `AREA`, `BUILDTYPE` and `PARK_FACIL` (for example "Chrmpet", "Comercial", "Other") and kept only the valid categories
- Removed rows with missing values in `N_BEDROOM`, `N_BATHROOM` and `QS_OVERALL`
- Checked for duplicate rows (none found)
- Final dataset: 6,989 records

## 🔧 Feature Engineering
- Converted `DATE_SALE` and `DATE_BUILD` to datetime
- Created `sale_year` and `house_age` (sale year minus build year)
- Mapped `PARK_FACIL` (Yes = 1, No = 0)
- One-Hot Encoding (`drop_first=True`) for `AREA` and `BUILDTYPE`

## ⚠️ Data Leakage Handling
`REG_FEE` and `COMMIS` were dropped because they are calculated from the sale price. Using them would give unrealistically high accuracy.

Other dropped columns: `PRT_ID` (identifier), `DATE_SALE`, `DATE_BUILD` (replaced by `sale_year` and `house_age`), `SALE_COND`, `UTILITY_AVAIL`, `STREET`, `MZZONE`.

## 🤖 Model
- Algorithm: Linear Regression (scikit-learn)
- Train-test split: 80% / 20%, `random_state=42`
- Features used: `INT_SQFT`, `N_BEDROOM`, `N_BATHROOM`, `N_ROOM`, `QS_ROOMS`, `QS_BATHROOM`, `QS_BEDROOM`, `QS_OVERALL`, `sale_year`, `house_age`, `PARK_FACIL`, area and building-type dummy columns

## 📈 Results

| Metric | Value |
|---|---|
| Train R² | 0.898 |
| Test R² | 0.899 |
| MAE | ₹9.56 lakh |
| RMSE | ₹11.94 lakh |

- The model explains about 90% of the variation in house prices.
- Train and test R² are almost the same, so there is no overfitting.
- On average, predictions differ from the actual price by about ₹9.6 lakh.
- RMSE is slightly higher than MAE, which means a few predictions have larger errors.

![Actual vs Predicted](actual_vs_predicted.png)

## 🛠️ Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Jupyter Notebook

## 📁 Project Files
- `LR1.ipynb`: notebook with cleaning, model and results
- `train_chennai_sale.csv`: dataset
- `actual_vs_predicted.png`: result graph
- `README.md`: project documentation

## ▶️ How to Run
1. Clone this repository
2. Install the libraries: `pip install pandas numpy scikit-learn matplotlib jupyter`
3. Start Jupyter Notebook: `jupyter notebook`
4. Open `LR1.ipynb` and run all cells

## 🚀 Future Improvements
- Compare with Ridge, Lasso, Random Forest and XGBoost
- Add cross-validation
- Try log-transformed price
- Build a Streamlit app for live price prediction

## 👩‍💻 Author
Keerthana S

[LinkedIn](https://linkedin.com/in/keerthanasekar0703) | [GitHub](https://github.com/Keerthana073)
