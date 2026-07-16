# Car Price Prediction

A machine learning project that predicts the resale price of a used car based on its specifications and condition.

## Dataset

This project uses the [Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) from Kaggle, which includes details of used cars listed for resale.

**Features may include:**
- Car Name
- Year of purchase
- Present Price / Selling Price
- Kms Driven
- Fuel Type (Petrol/Diesel/CNG)
- Seller Type (Dealer/Individual)
- Transmission (Manual/Automatic)
- Owner (number of previous owners)

## Model

- **Algorithm:** Random Forest Regressor
- **Preprocessing steps:**
  - Encoding categorical features using `LabelEncoder`
  - Train-test split using `train_test_split`
- **Evaluation metrics:**
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - R² Score

## Results

| MAE | _ 0.6223491803278687_ |
| MSE | __0.9393111744565885_ |
| R² Score | _ 0.9616981508899042_ |

## How to Run

1. Clone this repository
```bash
   git clone https://github.com/chauhanaish555-stack/Car-Price-Prediction.git
```
2. Open `carprice_prediction.ipynb` in Jupyter Notebook or Google Colab
3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) or use the Kaggle API
4. Run all cells to reproduce the analysis and model training

## Tools & Libraries

- Python
- Pandas, NumPy
- Scikit-learn (RandomForestRegressor, LabelEncoder, train_test_split)
- Matplotlib, Seaborn
