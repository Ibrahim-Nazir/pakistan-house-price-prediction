
# 🏠 Pakistan House Price Predictor

Machine learning model jo Pakistan ke gharon ki sale price andazan batata hai
(city, location, size, bedrooms aur baths se).

**Live app:** [link baad mein lagayein]

## Dataset
- Source: [Kaggle dataset ka naam aur link]
- Original size: 16,044 listings, 6 columns (city, location, price, bedrooms, baths, size)
- Size sq ft mein hai (1 Marla ≈ 225 sq ft)

## Data cleaning
| Step | Rows |
|---|---|
| Original data | 16,044 |
| Duplicates hataye | [number] |
| 0 price/size/bedrooms/baths hataye | [number] |
| City-wise price per sq ft outliers (5%-95%) | [number] |
| Final data | 8,609 |

- Kam aane wali locations (10 se kam listings) ek `other` group mein.
- Final data mein 198 unique locations.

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

## Limitations
- Scores cleaned listings par hain. Outlier cleaning split se pehle hui.
- Ghar ki age, condition aur facilities data mein nahi hain.
- Mehnge gharon par ghalti zyada hoti hai.
- Price sirf andazan hai, asal qeemat nahi.

## Files
- `house_price_model.ipynb`: poora analysis aur model
- `app.py`: Streamlit app
- `data/zameen.csv`: dataset

## Run locally
```
pip install -r requirements.txt
streamlit run app.py
```

## Tools
Python, pandas, scikit-learn, Streamlit
