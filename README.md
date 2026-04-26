# Utrecht Housing Price Prediction - SVR Analysis

This project develops a **Support Vector Regression (SVR)** model to predict housing prices in Utrecht, Netherlands. The analysis utilizes a dataset of 153 homes with 23 distinct features to identify the most significant factors influencing property values.

## 🚀 Project Overview

The study follows a comprehensive data science workflow:
1. **Data Cleaning & Imputation:** Handling missing values in a small dataset (153 observations) using median and mode imputation to preserve data integrity.
2. **Exploratory Data Analysis (EDA):** Visualizing distributions of prices, area, and building years, along with correlation analysis.
3. **Feature Engineering:** Selecting key variables such as house area, rooms, bathrooms, and energy labels.
4. **SVR Modeling:** Implementing Support Vector Regression with hyperparameter tuning using the `e1071` and `caret` libraries.
5. **Evaluation:** Assessing model performance using RMSE, MAE, and R-squared metrics.

## 📊 Dataset

The project uses the `2025-housing-dataset-alldata.csv` dataset, which includes features like:
- **Asking Price:** The target variable for prediction.
- **House Area / Lot Area / Garden Size:** Spatial dimensions of the properties.
- **Rooms / Bathrooms:** Structural characteristics.
- **Energy Label:** Efficiency ratings.
- **Location Data:** Zipcodes, latitude, longitude, and distance from train stations.

## 🛠️ Requirements

To run this project, you need **R** and **RStudio**. Install the required packages using:

```R
install.packages(c("e1071", "caret", "ggplot2", "dplyr", "tidyr", "corrplot", "scales", "Metrics"))
```

## 📂 Project Structure

- `Utrecht_Housing_SVR_Analysis.Rmd`: The main R Markdown source code.
- `Utrecht_Housing_SVR_Analysis.html`: The rendered analysis report.
- `2025-housing-dataset-alldata.csv`: The dataset used for the analysis.
- `.gitignore`: Standard R ignore patterns.
- `.gitattributes`: Configuration to ensure correct language detection on GitHub.

## 📈 Key Insights

- The model identifies **House Area** and **Location** as the primary drivers of housing prices in the Utrecht area.
- SVR provides a robust alternative to linear regression for this specific dataset structure.

---
*Project by Elif Avcu*
