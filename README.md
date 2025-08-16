# Crystal Structure Classification of ABO₃
This project focuses on building a machine learning model to classify the crystal structures of ABO₃-type perovskite materials. These materials are important in various fields like catalysis, fuel cells, and electronics. The goal was to use data-driven methods to predict the most likely crystal structure (e.g., cubic, orthorhombic, tetragonal) based on chemical and structural features.
# Project Overview
1. The dataset includes various physical, chemical, and structural properties of perovskite compounds with the general formula ABO₃.
2. The model predicts the crystal structure class (target variable) using supervised learning.
3. The classification is based on descriptors like atomic radii, electronegativity, tolerance factor, and other structural parameters.
# Objectives
1. Understand how machine learning can be applied in materials science.
2. Classify the crystal structure type of unknown perovskite compositions.
3. Identify which features most influence the structural classification.
# Dataset
1. Source: Kaggle Dataset - Crystal Structure Classification.
2. Contains labeled data for known ABO₃ compounds.
3. Includes features such as:
  a. A-site and B-site atomic properties
  b. Goldschmidt tolerance factor
  c. Ionic radii, electronegativity
  d. Coordination numbers and structural attributes
# Tools and Technologies
1. Python
2. Scikit-learn
3. Pandas, NumPy
4. Jupyter Notebook
# Methodology
1. Data Preprocessing
  a. Handled missing values and normalized features
  b. Performed feature engineering for domain-specific insights
2. Model Training
  a. Tested various classification models: Random Forest, SVM, and Logistic Regression
  b. Tuned hyperparameters using cross-validation
3. Model Evaluation
  a. Evaluated using accuracy, precision, recall, F1-score, and confusion matrix
  b. Feature importance was analyzed to understand driving factors
# Results
1. Achieved high classification accuracy 76.9%.
2. Identified key features like tolerance factor and ionic radii as top predictors
3. Random Forest performed best among the tested models
# Key Learnings
1. Gained hands-on experience in applying ML to a domain-specific problem
2. Understood how material properties can be translated into meaningful model features
3. Learned the importance of domain knowledge in feature engineering and interpretation
