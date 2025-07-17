# Apartment-Rental-Price-Tier-Prediction-using-Machine-Learning
Predict whether an apartment rental listing falls into a low, medium, or high price tier based on property features.

## 1. Loading and Preprocessing
The apartment rental dataset was sourced from the UCI Machine Learning Repository and a subset of 10,000 listings was used. Comprehensive preprocessing included:

- Removing or capping outliers for key numeric columns (`price`, `square_feet`, `bedrooms`, `bathrooms`)
- Engineering features such as `amenities_count`, `room_density`, and `bed_bath_interaction`
- One-hot encoding of categorical variables (`state`, `cityname`, `pets_allowed`, `fee`, etc.)
- Scaling all numeric columns via standardization
- Splitting data into 80% training and 20% test sets

The resulting preprocessed training set contained 8,000 samples and 2000 features due to high-cardinality encodings.

## 2. Model Implementation
Four classification algorithms were implemented to predict the "Low", "Medium", or "High" price tier:

1. Logistic Regression
2. Random Forest Classifier
3. Support Vector Machine (SVM)
4. K-Nearest Neighbors (KNN)

All models were trained on the processed training dataset.

## 3. Model Evaluation
Model performance was measured on the test set using Accuracy and the F1-score for each price tier, plus confusion matrices for qualitative insight.

| Model                | Accuracy | High F1 | Low F1 | Medium F1 |
|----------------------|----------|---------|--------|-----------|
| Logistic Regression  | 0.887    | 0.912   | 0.916  | 0.832     |
| Random Forest        | 0.866    | 0.904   | 0.889  | 0.806     |
| SVM                  | **0.943**| 0.956   | 0.957  | 0.915     |
| KNN                  | 0.777    | 0.832   | 0.812  | 0.689     |

**Best Model:**  
The Support Vector Machine (SVM) achieved the highest accuracy (94.3%) and provided the most balanced F1-scores across all classes. "Medium" price tier remained toughest to classify for all models.

## 4. Feature Importance Analysis
Feature importances were determined via permutation importance on the best-performing SVM classifier:

- Major contributing features: `square_feet`, `bathrooms`, `bedrooms`, `latitude`, `longitude`, specific city and state encodings, and `amenities_count`

## Summary Table

| Step                  | Key Findings                                   |
|-----------------------|------------------------------------------------|
| Preprocessing         | Outliers handled, features engineered and encoded |
| Best Model            | SVM (Accuracy = 0.943, strong F1 for all tiers)  |
| Most Important Features | square_feet, bedrooms, bathrooms, location      |


## Business Insights
- Property size, bedroom/bath count, and precise location are the leading drivers of rental price tier
- The SVM model enables highly effective and automated price tiering for large-scale listings
- Transparent feature importance supports decision-making for owners and renters seeking value

