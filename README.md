# 📊 Store Item Demand Forecasting

## Project Description
This project predicts **daily sales for multiple stores and items** using historical data. Demand forecasting plays a crucial role in retail business strategy, helping companies **optimize inventory, reduce stockouts, and improve resource allocation**.  

The project involves **exploratory data analysis (EDA)**, **feature engineering**, and modeling using **LightGBM**, achieving a validation RMSE of **≈ 8.18**. Visualizations such as sales trends, top items, and store performance provide additional business insights.

Key highlights:
- What it does: Forecasts store-item sales at a daily level.  
- Why LightGBM: Efficient and powerful for tabular time-series data with categorical and numerical features.  
- Challenges: Capturing seasonality and handling large-scale multi-store, multi-item datasets.  
- Future improvements: Add lag features, rolling statistics, and external factors (holidays, promotions, weather).

---

## Table of Contents
1. [Project Description](#project-description)  
2. [How to Install and Run](#how-to-install-and-run-the-project)  
3. [How to Use](#how-to-use-the-project)  
4. [Credits](#credits)  
5. [License](#license)  

---

## How to Install and Run the Project
1. Clone this repository:
   ```bash
   git clone https://github.com/yeremiaimanuel/store-item-demand-forecasting.git
   cd store-item-demand-forecasting

2. Create a virtual environment (recommended)
   ```bash
   python -m venv venv
  Activate the environment
  source venv/bin/activate    # On Linux/Mac
  venv\Scripts\activate       # On Windows

3. Install the required dependencies
   ```bash
   pip install -r requirements.txt
   
4. Run Jupyter Notebook or Python scripts jupyter notebook

5. Open the notebook file (e.g., store_item_forecasting.ipynb)

6. Run all cells step by step to reproduce the analysis and model training

## Expected workflow
* Load and explore the dataset
* Perform exploratory data analysis (EDA)
* Apply feature engineering (time-based features)
* Train LightGBM regression model
* Evaluate results (RMSE, True vs Pred plots)
* Generate predictions for test data
## How to Use the Project
1. Open the notebook and run the cells in order.
The pipeline includes:
* Data loading and preprocessing
* Exploratory data analysis (EDA)
* Feature engineering (date-based features)
* LightGBM model training and evaluation
* Predictions and visualizations (True vs Predicted Sales) are included.
* Example visualization (True vs Predicted, first 200 samples):

## Credits
Author: Yeremia Imanuel Susanto
Dataset: Kaggle – Store Item Demand Forecasting Challenge
References:
1. LightGBM documentation
2. Kaggle community notebooks
   
## License
This project is licensed under the MIT License
.
You are free to use, modify, and distribute this project with attribution.
