# Apartment Rental Price Tier Prediction

A supervised machine-learning project that classifies apartment rental listings into low, medium or high price tiers using listing and property features.

## Project workflow

### 1. Dataset
The project uses a 10,000-listing subset of an apartment rental dataset. The CSV file is stored in `Dataset/apartments_for_rent_classified_10K.csv`.

### 2. Preprocessing and feature engineering
The documented workflow includes:
- Handling outliers in price, square footage, bedroom and bathroom fields.
- Creating features such as amenity count, room density and bedroom/bathroom interaction.
- Encoding categorical listing and location fields.
- Scaling numerical features.
- Splitting the data into training and test sets.

### 3. Models
The notebook compares four classifiers:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

### 4. Evaluation
The existing project report records accuracy and class-level F1 scores, with SVM reported as the best-performing model in that experiment. Refer to the notebook for the evaluation workflow and results.

## Repository contents
- `Final project.ipynb` — end-to-end analysis and modelling notebook.
- `Dataset/apartments_for_rent_classified_10K.csv` — input dataset.
- `README.md` — project summary and reported findings.

## Requirements
- Python 3
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn

Install dependencies:

```bash
python -m pip install notebook pandas numpy matplotlib seaborn scikit-learn
```

## Run the project
1. Clone the repository.
2. Start Jupyter from the project directory.
3. Open `Final project.ipynb`.
4. Ensure the dataset path points to the CSV in `Dataset/`.
5. Run the notebook cells in order.

## Methodology considerations
When reproducing the experiment, check that preprocessing is fitted only on training data and then applied to the test data. This avoids information leakage. Re-evaluate model performance if the dataset, split, preprocessing or library versions change.

## License
No license is currently specified. Check the dataset's original terms before redistribution.
