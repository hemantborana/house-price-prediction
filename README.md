# House Price Prediction using Machine Learning

A comprehensive machine learning project comparing Linear Regression and K-Nearest Neighbors (KNN) models for predicting house prices based on various property features.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Features](#features)
- [Models Implemented](#models-implemented)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Visualizations](#visualizations)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

## 🎯 Project Overview

This project develops and evaluates predictive models to forecast house prices using machine learning algorithms. The analysis includes comprehensive exploratory data analysis (EDA), feature engineering, model training, and performance comparison between Linear Regression and K-Nearest Neighbors approaches.

**Academic Context:** Module 3 Assignment - Data Modeling and Visualization (DMV) Course

## 📊 Dataset

- **Total Records:** 500 houses
- **Features:** 7 independent variables
- **Target Variable:** Sale Price ($150k - $685k range)

### Features Description:
| Feature | Type | Description |
|---------|------|-------------|
| bedrooms | Numeric | Number of bedrooms (1-5) |
| bathrooms | Numeric | Number of bathrooms (1-3) |
| square_footage | Numeric | Total area in square feet (810-3991) |
| neighborhood | Categorical | Location (Downtown, Coastal, Urban, Suburb, Rural) |
| distance_to_city_center | Numeric | Distance in kilometers (0.5-30) |
| property_age | Numeric | Age of property in years (0-49) |
| condition | Categorical | Property condition (Excellent, Good, Fair, Poor) |

## ✨ Features

- Comprehensive Exploratory Data Analysis (EDA)
- Correlation analysis and heatmap visualization
- Categorical variable encoding (one-hot encoding)
- Train-test split (80-20 ratio)
- Linear Regression implementation
- K-Nearest Neighbors with hyperparameter tuning
- Model performance comparison
- Prediction on new data samples
- Professional visualizations and reports

## 🤖 Models Implemented

### 1. Linear Regression
- Simple and interpretable model
- Assumes linear relationships between features and target
- Best performer for this dataset

### 2. K-Nearest Neighbors (KNN)
- Non-parametric, instance-based learning
- Tested k values from 1 to 19
- Optimal k = 19 neighbors

## 📈 Results

### Model Performance Comparison

| Metric | Linear Regression | KNN (k=19) | Winner |
|--------|------------------|------------|---------|
| **R² Score (Test)** | 0.7550 | 0.4627 | 🏆 Linear Regression |
| **RMSE (Test)** | $54,154.64 | $80,195.66 | 🏆 Linear Regression |
| **MAE (Test)** | $44,748.59 | $65,724.13 | 🏆 Linear Regression |

### Key Insights:
- **Linear Regression** explains **76%** of the variance in house prices
- Average prediction error: **$44,749** (10.6% of mean house price)
- **Recommendation:** Use Linear Regression for production deployment

## 🚀 Installation

### Prerequisites
```bash
Python 3.8 or higher
```

### Clone the Repository
```bash
git clone https://github.com/hemantborana/house-price-prediction.git
cd house-price-prediction
```

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Or use requirements.txt:
```bash
pip install -r requirements.txt
```

## 💻 Usage

### Run the Jupyter Notebook
```bash
jupyter notebook House_Price_Prediction.ipynb
```

### Execute All Cells
1. Open the notebook in Jupyter
2. Click "Cell" → "Run All"
3. View results and visualizations inline

### Make Predictions on New Data
```python
# Example: Predict price for a new house
new_house = {
    'bedrooms': 3,
    'bathrooms': 2,
    'square_footage': 2000,
    'neighborhood': 'Downtown',
    'distance_to_city_center': 5.0,
    'property_age': 10,
    'condition': 'Good'
}

# Use the trained model
predicted_price = lr_model.predict(encoded_features)
print(f"Predicted Price: ${predicted_price:,.2f}")
```

## 📁 Project Structure

```
house-price-prediction/
│
├── House_Price_Prediction.ipynb    # Main Jupyter notebook
├──Dataset/ 
|   ├── House_Prices_Simple.csv         # Dataset
├── Reflection_Document.pdf         # Project report
├── requirements.txt                # Python dependencies
├── README.md                       # This file
│
├── visualizations/                 # Generated plots
│   ├── correlation_heatmap.png
│   ├── sqft_vs_price.png
│   ├── relationship_plots.png
│   ├── outliers_boxplots.png
│   ├── linear_regression_predictions.png
│   ├── knn_k_selection.png
│   ├── knn_predictions.png
│   └── model_comparison.png
│
└── LICENSE                         # MIT License
```

## 🔍 Key Findings

1. **Square footage** is the strongest predictor (correlation: 0.64)
2. **Distance to city center** negatively impacts price (correlation: -0.30)
3. **Downtown** neighborhoods command highest prices
4. **Property condition** significantly affects value
5. Linear relationships dominate this dataset
6. KNN struggles with high-dimensional feature space

## 🛠️ Technologies Used

- **Python 3.8+**
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical visualizations
- **scikit-learn** - Machine learning models and metrics
- **Jupyter Notebook** - Interactive development environment

## 📊 Visualizations

The project includes 8 professional visualizations:

1. **Correlation Heatmap** - Feature relationships
2. **Square Footage vs Price** - Primary relationship
3. **Multi-feature Relationships** - 4-plot comparison
4. **Outlier Detection** - Boxplots for all features
5. **Linear Regression Predictions** - Actual vs Predicted
6. **KNN K-Selection** - Hyperparameter optimization
7. **KNN Predictions** - Model performance visualization
8. **Model Comparison** - Side-by-side metrics

## 🔮 Future Improvements

- [ ] Add more features (school ratings, crime rates, amenities)
- [ ] Collect larger dataset for better generalization
- [ ] Implement ensemble methods (Random Forest, XGBoost)
- [ ] Add temporal analysis for market trends
- [ ] Create interactive web dashboard with Streamlit
- [ ] Implement polynomial feature engineering
- [ ] Add cross-validation for robust evaluation
- [ ] Deploy model as REST API

## 👨‍💻 Author

**Hemant Borana**

- GitHub: [@hemantborana](https://github.com/hemantborana)
- LinkedIn: [Hemant Borana](https://linkedin.com/in/hemant-parasmal-borana)
- Email: hemantpb123@gmail.com

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Dataset created for educational purposes
- DMV Course - Module 3 Assignment
- scikit-learn documentation and community
- Matplotlib and Seaborn visualization libraries

## 📞 Contact

For questions or feedback, please open an issue or contact me directly.

---

⭐ If you find this project helpful, please consider giving it a star!

**Project Status:** ✅ Complete | **Last Updated:** December 2025