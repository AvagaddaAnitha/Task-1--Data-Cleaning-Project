**🧹 Data Cleaning & Preprocessing on Titanic Dataset**
**Project Overview**

This project focuses on cleaning and preprocessing a raw dataset to make it suitable for machine learning and data analysis. The dataset used here is a Customer Sales Dataset that contains details about customers, their purchases, and sales amounts. The project demonstrates how to identify and handle missing values, encode categorical features, remove outliers, and normalize numerical features to improve the overall quality and consistency of the data.

**Objective**

The main objective of this project is to learn and implement the essential steps of data cleaning and preprocessing. It aims to transform messy raw data into a structured, consistent, and analysis-ready format. The project also helps in understanding how preprocessing improves model accuracy and ensures reliable analysis results.

**Tools and Libraries Used
**
The project is implemented in Python using libraries such as Pandas and NumPy for data manipulation, Matplotlib and Seaborn for data visualization, and Scikit-learn for encoding and scaling techniques.

**Steps in the Project**
1. Import and Explore the Dataset
The dataset is imported using the Pandas library. Basic exploration is performed to understand the data structure, column names, data types, and missing values. Descriptive statistics are generated using the .describe() method, and .info() is used to check data types and non-null counts.

2. Handle Missing Values
Missing values are handled carefully to prevent data loss. Numerical columns are filled with their respective mean values, while categorical columns are filled using the mode. After this step, the dataset is checked again to ensure that no missing values remain.

3. Encode Categorical Variables
Since machine learning algorithms require numerical input, categorical variables are converted into numerical form. Label Encoding is used for converting text labels into numeric codes. For datasets with non-ordinal categorical data, One-Hot Encoding can also be used.

4. Detect and Remove Outliers
Outliers are detected visually using boxplots. To remove extreme outliers, the Interquartile Range (IQR) method is applied. This ensures that the dataset is free from noise and the numerical values are within a reasonable range.

5. Normalize or Standardize Data
The numerical columns are standardized using the StandardScaler technique from Scikit-learn. This step scales all numerical features so that they have a similar range, improving the performance and stability of machine learning models.

6. Save the Cleaned Dataset
After completing all preprocessing steps, the cleaned dataset is saved as a new CSV file named cleaned_data.csv, which can be used directly for model training or further analysis.

**Visualizations**

Boxplots are created before and after removing outliers to visualize the changes in data distribution. Histograms can also be used to check how data is distributed across features. Visualizations help in understanding the overall structure and behavior of the dataset before and after cleaning.

**Learning Outcomes**

By completing this project, one learns how to handle missing data, encode categorical variables, detect and remove outliers, and apply normalization or standardization. It builds a strong foundation for data preprocessing, which is a crucial step before building any predictive or analytical model.


**Repository Structure**

The repository includes the main notebook file Task1.ipynb, the original raw dataset Titanic-Dataset.csv, and the final cleaned dataset cleaned_data.csv. A README.md file is also included to explain the steps and structure of the project.
