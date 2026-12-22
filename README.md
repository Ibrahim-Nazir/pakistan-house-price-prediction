
# 🏠 Pakistan House Price Predictor

Machine learning model jo Pakistan ke gharon ki sale price andazan batata hai
(city, location, size, bedrooms aur baths se).

## Dataset
- Source: Zameen.com Property Data Pakistan 2023
- link [ameen.com Property Data Pakistan 2023](https://www.kaggle.com/datasets/muhammadzafeer/zameen-com-property-data-pakistan-2023)
- Original size: 16,044 listings, 6 columns (city, location, price, bedrooms, baths, size)
- Size sq ft mein hai (1 Marla ≈ 225 sq ft)

## Method
1. EDA: price, city, location, size aur correlation ka analysis
2. Train/test split (80/20)
3. Pipeline: OneHotEncoder (city, location) + StandardScaler + model
4. Target ka log liya, kyun ke price bohat phaili hui hai
5. Kai models ka cross-validation se muqabla

## Results
| Metric | Value |
|---|---|
| R² | 0.873 |
| MAE | 78.4 lakh |
| Median error | 31.7 lakh |
| MAPE | 18.6% |

Model: Random Forest (200 trees). Scores test data par hain.

## Tools
Python, pandas, scikit-learn, Streamlit
