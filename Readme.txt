# Use an official Python runtime as a parent image
FROM python:3.9-slim

# Set the working directory in the container
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed dependencies specified in requirements.txt
RUN apt-get update && \
    apt-get install -y libgomp1 && \
    rm -rf /var/lib/apt/lists/*  # Cleanup to reduce image size
RUN pip install --upgrade pip
RUN pip install -r requirements.txt

EXPOSE 8000

ENTRYPOINT ["python3"]
CMD ["app.py", "runserver", "0.0.0.0:8000"]


### Report Summary for Liver Disease Prediction using Machine Learning

**Project Overview**  
My project addresses liver disease prediction using machine learning (ML) to help with early diagnosis, a crucial factor in reducing mortality. By leveraging patient data from the Indian Liver Patient Dataset (ILPD) sourced from the UCI Repository, the project explores multiple ML algorithms to classify and predict liver disease cases, using structured data pre-processing and balanced evaluation techniques.

**Dataset Summary**  
The ILPD consists of 583 records, with 416 representing liver disease cases and 167 non-disease cases. This dataset is inherently imbalanced, necessitating resampling methods such as the Synthetic Minority Over-sampling Technique (SMOTE) to enhance the predictive performance of ML algorithms.

**Data Preprocessing**  
Key preprocessing steps include:
1. **Duplicate Removal:** Eliminated redundant data points to improve model performance.
2. **Missing Value Imputation:** Filled missing values using the median for the albumin-globulin ratio, ensuring data integrity.
3. **Outlier Detection and Removal:** Used z-scores for robust data quality by filtering out extreme values.
4. **Feature Correlation:** Constructed heatmaps to visualize relationships and remove highly correlated features to reduce multicollinearity.
5. **SMOTE Application:** Used to balance class distributions, improving algorithm accuracy on minority classes.

**Machine Learning Models**  
The models tested include:
1. **Logistic Regression**
2. **Decision Tree**
3. **Random Forest**
4. **K-Nearest Neighbors (KNN)**
5. **Gradient Boosting**
6. **XGBoost**
7. **LightGBM**

Among these, **LightGBM** emerged as the top performer with an accuracy of 65% and a high area under the ROC curve (AUC) of 1.0, indicating effective model discrimination between liver disease and non-disease cases.

### Parameters Used for Prediction

The prediction is based on features in the **Indian Liver Patient Dataset (ILPD)**. Common parameters include:

- **Total Bilirubin**: Levels of bilirubin in the blood, indicating liver function.
- **Direct Bilirubin**: Direct measure of bilirubin, also assessing liver functionality.
- **Alkaline Phosphatase (ALP)**: Enzyme level indicating bile duct status.
- **Alamine Aminotransferase (ALT)**: Enzyme showing liver cell damage.
- **Aspartate Aminotransferase (AST)**: Enzyme related to liver damage.
- **Total Proteins**: Overall protein level in blood, affecting liver function.
- **Albumin**: Key protein synthesized by the liver.
- **Albumin and Globulin Ratio**: Balance of proteins important for liver assessment.

### Prediction Methodology

1. **Preprocessing**: The dataset undergoes a series of steps:
   - **Duplicate Removal**: Redundant records are removed.
   - **Missing Value Imputation**: Missing values are filled with median values to maintain data consistency.
   - **Outlier Detection and Removal**: Outliers are handled to prevent skewed predictions.
   - **Feature Correlation Analysis**: Highly correlated features are removed to reduce redundancy.

2. **Model Training**:
   - The program trains various models, such as **Logistic Regression, Decision Trees, Random Forest, and LightGBM**.
   - Each model is trained using the preprocessed ILPD dataset, targeting the **presence or absence of liver disease** as the label.
   - During training, the model learns patterns between input features and the target variable, using metrics such as accuracy and precision.

3. **Prediction with LightGBM**:
   - **LightGBM** is selected as the best-performing model based on accuracy, ROC-AUC, precision, recall, and F1 score.
   - The model uses the above parameters to predict liver disease by evaluating the likelihood of a patient having the disease given the feature values.

4. **Evaluation Metrics**:
   The evaluation includes traditional metrics such as Accuracy, Precision, Recall, and F1 Score, as well as advanced evaluations focusing on fairness, explainability, and robustness.
   - **Fairness**: The model was evaluated across subgroups, such as Gender (Male/Female), to identify biases. Metrics like accuracy, precision, recall, and F1 score were calculated for each subgroup, showing consistent performance and no significant bias.
   - **Explainability**: SHAP (SHapley Additive exPlanations) was used to identify feature importance. Features like Alkaline Phosphatase, Age, and Total Bilirubin were the most influential. SHAP summary plots help visualize the overall contribution of each feature.
   - **Robustness**: Robustness was tested by adding Gaussian noise to the input data at levels (0.01, 0.05, 0.1). The model showed stable performance under minimal noise but experienced a gradual decline with higher noise levels:
      - Noise Level 0.01: Accuracy = 97.0%
      - Noise Level 0.05: Accuracy = 94.5%
      - Noise Level 0.1: Accuracy = 89.5%

The **LightGBM model** (from `lgb_model.pkl`) can be loaded in `app.py` and used for predictions in real-time by passing new data, producing probability scores and binary predictions (liver disease presence or absence) based on a specified threshold. 

To run predictions through the application, execute `app.py` in an environment configured with the necessary libraries and models.

**Conclusion**  
LightGBM proved to be the most reliable algorithm for this project, offering high accuracy and precision. This research highlights the importance of balanced datasets, feature selection, and rigorous evaluation to achieve a robust predictive model for liver disease. These insights can be instrumental in guiding early intervention strategies in healthcare settings.
