# Google Play Store App Analytics & Success Prediction

A comprehensive data analysis and machine learning project that analyzes 10,000+ Google Play Store apps to identify success factors and predict app ratings.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)
![pandas](https://img.shields.io/badge/pandas-latest-green.svg)

## 📋 Project Overview

This project performs in-depth analysis of Google Play Store applications to uncover patterns and factors that contribute to app success. Using machine learning techniques, we build predictive models that can estimate an app's rating based on various characteristics.

**Key Questions Answered:**

- What factors drive high user ratings?
- How do different app categories perform?
- What's the relationship between pricing and ratings?
- Can we predict an app's success before launch?

## 🎯 Project Goals

1. **Data Analysis**: Explore and understand the Google Play Store dataset
2. **Data Cleaning**: Handle missing values, outliers, and inconsistencies
3. **EDA**: Visualize relationships between ratings and various factors
4. **Feature Engineering**: Create meaningful features for modeling
5. **Machine Learning**: Build and compare multiple predictive models
6. **Insights**: Provide actionable recommendations for app developers

## 📊 Dataset

The analysis uses the Google Play Store dataset containing:

- **10,841 apps** (9,660 after cleaning)
- **13 features** including:
  - App name and category
  - User rating and number of reviews
  - Size, installs, and pricing
  - Content rating and type (Free/Paid)
  - Last update and version info

## 🛠️ Technologies Used

- **Python 3.8+**
- **Data Analysis**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
  - Linear Regression
  - Ridge & Lasso Regression
  - Random Forest Regressor
  - Gradient Boosting Regressor
- **Jupyter Notebook**: For interactive analysis

## 📁 Project Structure

```
google-playstore-analysis/
├── google_playstore_analytics.ipynb    # Main analysis notebook
├── googleplaystore.csv                 # Main dataset
├── googleplaystore_user_reviews.csv    # User reviews dataset
├── README.md                           # Project documentation
└── license.txt                         # License information
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Analysis

1. Clone the repository:

```bash
git clone <repository-url>
cd google-playstore-analysis
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook google_playstore_analytics.ipynb
```

3. Run all cells to reproduce the analysis

## 📈 Analysis Pipeline

### 1. Data Loading & Exploration

- Load dataset and examine structure
- Check data types and missing values
- Generate initial statistics

### 2. Data Cleaning & Preprocessing

- Remove duplicates (1,181 found)
- Handle missing values
- Clean and convert data types:
  - Size: Convert to MB
  - Installs: Extract numeric values
  - Price: Convert to USD
  - Rating: Filter to valid range (1-5)

### 3. Exploratory Data Analysis (EDA)

**Key Findings:**

- **Rating Distribution**: Mean = 4.17, Median = 4.30
- **Most Popular Categories**: FAMILY (1,600+ apps), GAME (900+ apps), TOOLS (700+ apps)
- **Best Rated Categories**: EVENTS, EDUCATION, ART_AND_DESIGN (avg ~4.4)
- **Free vs Paid**: 92.6% free apps, 7.4% paid apps
- **Price Range**: $0.99 - $400 (median $2.99 for paid apps)
- **App Sizes**: Average 21.75 MB, Median 13.00 MB

### 4. Feature Engineering

Created advanced features:

- **Log Transformations**: `Log_Reviews`, `Log_Installs`, `Log_Size`
- **Engagement Metrics**: `Review_Rate` (reviews per install)
- **Popularity Score**: Combined installs and reviews
- **Categorical Features**: Encoded categories, content ratings, app types
- **Price & Size Categories**: Binned into meaningful groups

### 5. Machine Learning Models

Trained and compared 5 regression models:

| Model                 | Train R² | Test R² | RMSE   | MAE    |
| --------------------- | -------- | ------- | ------ | ------ |
| **Gradient Boosting** | 0.7012   | 0.1098  | 0.5467 | 0.3812 |
| Linear Regression     | 0.1117   | 0.1298  | 0.5403 | 0.3773 |
| Ridge Regression      | 0.1117   | 0.1298  | 0.5404 | 0.3773 |
| Lasso Regression      | 0.0894   | 0.0842  | 0.5545 | 0.3897 |
| Random Forest         | 0.4025   | 0.1452  | 0.5357 | 0.3717 |

**Best Model**: Gradient Boosting Regressor

- Average prediction error: ±0.38 stars
- Explains ~11% of rating variance on test set

### 6. Feature Importance

Top factors influencing app ratings:

1. **Review Rate** (32.1%) - Engagement metric
2. **Log Size** (17.1%) - App size
3. **Category** (14.4%) - App category
4. **Log Reviews** (13.8%) - Number of reviews
5. **Popularity Score** (11.9%) - Combined metric

## 💡 Key Insights & Recommendations

### Success Factors Analysis

**High-Rated Apps (4.5+) vs Low-Rated Apps (<3.5):**

- Higher user engagement (more reviews)
- Well-optimized app sizes
- Better category selection
- Quality-focused development

### Recommendations for Developers

1. **Focus on User Engagement**
   - Encourage user reviews and ratings
   - Build an active user community
   - Respond to feedback promptly

2. **Optimize App Size**
   - Keep app size reasonable (median: 13 MB)
   - Remove unnecessary assets
   - Consider download size impact

3. **Pricing Strategy**
   - Free apps dominate but paid apps show similar ratings
   - Consider freemium model for broader reach
   - Price competitively within category

4. **Category Selection**
   - Research category competition
   - Understand average ratings in target category
   - Some categories have higher rating potential

5. **Quality Over Quantity**
   - Focus on app quality and user experience
   - Regular updates and bug fixes
   - Test thoroughly before launch

6. **Leverage Data**
   - Use predictive models to estimate expected ratings
   - Identify improvement areas before launch
   - Monitor metrics post-launch

## 🔮 Prediction Function

The project includes a custom prediction function:

```python
predict_app_rating(
    category='GAME',
    content_rating='Everyone',
    app_type='Free',
    reviews=100000,
    installs=5000000,
    size_mb=50.0,
    price=0.0
)
# Returns: 4.28 / 5.0
```

## 📊 Visualizations

The notebook includes comprehensive visualizations:

- Rating distributions and box plots
- Category analysis (count and ratings)
- Price distributions for free vs paid apps
- Size and install patterns
- Correlation heatmaps
- Model performance comparisons
- Feature importance charts
- Prediction accuracy plots

## 🔍 Correlation Analysis

Key correlations with rating:

- **Size**: +0.063 (weak positive)
- **Reviews**: +0.055 (weak positive)
- **Installs**: +0.040 (weak positive)
- **Price**: -0.021 (very weak negative)

## 📝 Future Improvements

- [ ] Fine-tune hyperparameters for best model
- [ ] Add NLP analysis of app descriptions
- [ ] Include update frequency as a feature
- [ ] Build REST API for predictions
- [ ] Create interactive dashboard (Plotly/Dash)
- [ ] Perform sentiment analysis on user reviews
- [ ] Add time-series analysis for trends
- [ ] Develop A/B testing recommendations

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

See [license.txt](license.txt) for details.


## 🙏 Acknowledgments

- Dataset source: Kaggle Google Play Store Apps
- scikit-learn documentation and community
- Data visualization inspiration from Seaborn gallery

---

---

For questions or feedback, please open an issue in the repository.
