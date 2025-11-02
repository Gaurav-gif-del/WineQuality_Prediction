
# Wine Quality Prediction � Proposal Level 2

Advanced classification project (RandomForest, SVC, SGD). See 'wine_analysis_report.xlsx' and 'wine_outputs' folder for results.


## ?? Overview
This project predicts the **quality of wine** based on its physicochemical properties using **Machine Learning**.  
Three models were trained and compared:
- **Linear Regression**
- **Random Forest Regressor**
- **XGBoost Regressor**

The project also includes **exploratory data analysis**, **feature engineering**, **visualization**, **model comparison**, and **Excel pivot reporting**.


## ?? Objectives
- Understand key chemical factors affecting wine quality.
- Apply multiple ML models to predict wine quality.
- Generate visual and statistical insights.
- Automate the workflow with reproducible code.

## ?? Dataset Information
**File name:** `WineQT.csv`  
**Target variable:** `quality`  
**Total features:** 12 (physicochemical parameters)  
**Examples:**
- Fixed Acidity  
- Volatile Acidity  
- Citric Acid  
- Residual Sugar  
- pH  
- Alcohol  
- Sulphates  
- Density  

## ?? Steps Performed (45+ Detailed Steps)
1. Importing essential libraries  
2. Loading and inspecting dataset (`WineQT.csv`)  
3. Cleaning missing or invalid values  
4. Exploratory Data Analysis (EDA) with plots  
5. Distribution analysis of the target variable  
6. Correlation heatmap of all features  
7. Outlier detection using IQR and Boxplots  
8. Feature scaling and transformation  
9. Categorical encoding (if any)  
10. Model setup � Logistic Regression  
11. Model setup � Random Forest  
12. Model setup � Gradient Boosting (XGBoost or CatBoost)  
13. Model training with train-test split  
14. Performance evaluation (Accuracy, Precision, Recall, F1)  
15. Confusion matrix visualization  
16. ROC Curve and AUC calculation  
17. Cross-validation for stability check  
18. Feature importance analysis  
19. SHAP explainability for feature influence  
20. Saving processed datasets and charts  
21. Exporting final models as `.pkl` files  
22. Excel-based pivots and summary  
23. Creating documentation reports  
24. Generating final visual dashboard (charts folder)  
25. Preparing GitHub repository for internship submission  

---




## ?? Folder Structure

WineQuality_Project/
�
+-- WineQT.csv
+-- Wine_Quality_Prediction.ipynb
+-- README_Wine_Project.md
+-- Wine_analysis_report.xlsx
�
+-- Wine_outputs/ There is many outputs according to data


## ?? Models Used
| Model | Purpose | Key Metric |
|--------|----------|------------|
| Logistic Regression | Baseline classifier | Accuracy |
| Random Forest | Ensemble method | F1 Score |
| Gradient Boosting | Advanced model | ROC-AUC |

## ?? Excel Work

In Excel, two pivot tables were created to analyze wine data � 
first showing average quality across alcohol levels, and second 
showing the correlation between citric acid and pH. These visual
 insights support the findings from the machine learning model.
 
 
 ????? Author

Gaurav Kumar
B.Tech (3rd Year) | Data Enthusiast