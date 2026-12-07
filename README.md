# Climate Risk and Health Prediction Using Machine Learning

## Project Overview

Climate change and environmental conditions, including extreme temperatures, rainfall patterns and prolonged heat exposure, can affect public health and mortality.

This project applies machine learning techniques to historical mortality records and environmental data to classify whether a mortality record is climate-sensitive or non-climate-sensitive.

The project follows an end-to-end machine learning workflow, from data exploration and preprocessing to model development, evaluation and interpretation.

## Project Objectives

- Explore historical mortality and environmental datasets.
- Identify patterns and relationships between demographic, geographic and climate-related variables.
- Clean and preprocess data for machine learning.
- Perform exploratory data analysis (EDA) and visualisation.
- Develop and compare classification models.
- Evaluate model performance using appropriate metrics.
- Identify important features influencing model predictions.
- Provide recommendations based on the findings.

## Dataset Description

The dataset contains historical mortality records and associated demographic, geographic and environmental information.

Key variables include:

- **Demographic:** Age and gender.
- **Geographic:** Location, zone, latitude and longitude.
- **Climate:** Average temperature, maximum temperature, minimum temperature and precipitation.
- **Target Variable:** `is_climate_sensitive` — indicates whether a mortality record is classified as climate-sensitive (1) or non-climate-sensitive (0).

## Technologies and Libraries

The project uses the following tools and technologies:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Workflow

1. **Business Understanding:** Define the problem and project objectives.
2. **Data Understanding:** Examine the dataset structure, variables and data quality.
3. **Data Cleaning:** Check for missing values, duplicates and inconsistencies.
4. **Exploratory Data Analysis:** Identify patterns, distributions and relationships through statistical analysis and visualisation.
5. **Data Preprocessing:** Prepare numerical and categorical variables for modelling.
6. **Model Development:** Train and compare classification algorithms.
7. **Model Evaluation:** Assess performance using accuracy, precision, recall, F1-score and other relevant metrics.
8. **Model Interpretation:** Examine feature importance and derive meaningful insights.
9. **Recommendations and Conclusion:** Discuss findings, limitations and potential applications.

## Expected Outcomes

- A better understanding of relationships between mortality records and climate-related variables.
- Identification of important predictors associated with climate-sensitive classifications.
- Comparison of machine learning classification algorithms.
- A predictive model for classifying climate-sensitive mortality records.
- Data-driven insights to support public health research and planning.

## Repository Structure

```text
Climate-Risk-and-Health-Prediction/
│
├── data/
│   ├── Train.csv
│   ├── Test.csv
│   └── data_dictionary.csv
│
├── notebooks/
│   └── Climate_Risk_Health_Prediction.ipynb
│
├── outputs/
│   ├── visualizations/
│   └── predictions/
│
├── README.md
└── requirements.txt
```

*Note: The folder structure above is a suggested organisation. Adjust it to match the actual files in your repository.*

## Project Limitations

- The model predicts the climate-sensitivity classification supplied in the dataset; it does not establish that climate conditions caused a particular death.
- The quality and completeness of available climate variables may affect predictive performance.
- Model predictions should be interpreted within the limitations of the available data.

## Conclusion

This project demonstrates the application of data science and machine learning to a public health problem. By analysing historical mortality records alongside environmental information, it explores patterns associated with climate-sensitive mortality classifications and demonstrates how predictive modelling can contribute to evidence-based public health research.

## Author and Contributors

**Programme:** Digital SkillUp Africa 2.0 – Data Science and Machine Learning

**Project Type:** Group Project

**Year:** 2026

---

*This project is an educational machine learning project, and its predictions should not be treated as medical diagnoses or definitive evidence of climate-related mortality.*
