# Used Car Classification and Price Prediction

This machine-learning coursework notebook uses six numerical features from
2,200 used-car records to identify premium vehicles and predict selling
prices in USD. It compares baseline and sample-weighted logistic and linear
regression models using an 80/20 stratified split. Median imputation and
scaling are fitted on the training set.

## Run the notebook

1. Install the dependencies with Python 3.10 or later.

   ```bash
   python -m pip install pandas numpy matplotlib scikit-learn notebook
   ```

2. Place the course-provided `Dataset2.csv` next to `Q2.ipynb`.
3. Run `jupyter notebook Q2.ipynb` and execute all cells.

## Test-set results

- Premium vehicle classification: the baseline reached 90.0% accuracy.
  Weighting increased premium recall from 34.0% to 83.0%, while overall
  accuracy fell to 82.3%.
- Price prediction: weighting reduced mean absolute error on high-price
  vehicles by 39.4%, from $5,432.87 to $3,290.01. Overall mean absolute error
  increased from $2,689.29 to $3,007.41.
