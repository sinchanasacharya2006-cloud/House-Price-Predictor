# House Price Prediction

## About the Project

This project predicts house prices using the California Housing dataset. The main objective was to understand the complete machine learning workflow, starting from data preprocessing and visualization to training and comparing different regression models.

The project was developed in Jupyter Notebook using Python and Scikit-learn.

---

## Dataset

- **Dataset:** California Housing Prices
- **Target Column:** `median_house_value`

The dataset contains information such as location, house age, number of rooms, population, median income, and ocean proximity.

---

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## What I Did

- Loaded and explored the dataset
- Checked the dataset information and summary statistics
- Handled missing values
- Created visualizations to understand the data
- Converted categorical data into numerical values
- Split the data into training and testing sets
- Trained multiple regression models
- Compared the performance of the models
- Visualized feature importance and prediction errors

---

## Models Used

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

The models were evaluated using RMSE and 5-fold cross-validation.

---

## Results

| Model | RMSE |
|-------|------|
| Linear Regression | *(Add your result)* |
| Random Forest | *(Add your result)* |
| Gradient Boosting | *(Add your result)* |

The Random Forest model gave the best performance with the lowest RMSE.

---

## Visualizations

### Correlation Heatmap

*(Insert screenshot here)*

### Feature Importance

*(Insert screenshot here)*

### Residual Plot

*(Insert screenshot here)*

---

## Conclusion

This project helped me understand how regression models can be used to predict house prices. Among the three models, Random Forest performed the best on this dataset. I also learned how data preprocessing and visualization improve the overall performance and understanding of a machine learning model.

---

## How to Run

1. Clone this repository.
2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open `House_Price_Predictor.ipynb` in Jupyter Notebook.
4. Run all the cells.

---

## Project Structure

```
House_Price_Predictor/
│
├── House_Price_Predictor.ipynb
├── README.md
├── requirements.txt
├── house_price_model.pkl
└── data/
    └── housing.csv
```