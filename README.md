# Health Insurance Premium Prediction

A machine learning regression case study that estimates health insurance charges using customer demographic and lifestyle characteristics. The project explores the relationship between customer attributes and insurance costs, and compares Linear Regression models built with different feature combinations.

## Project objective
- Explore health insurance customer data and understand its structure
- Analyze factors associated with insurance charges
- Clean and prepare data for regression modelling
- Encode categorical variables and transform features
- Compare three Linear Regression models using progressively larger feature sets
- Evaluate predictive performance and examine statistical relationships using Statsmodels

## Dataset
The project uses health insurance customer data with the following variables:

| Feature | Description |
|---|---|
| Age | Customer age |
| BMI | Body Mass Index |
| Children | Number of children |
| Sex | Customer sex |
| Smoker | Smoking status |
| Region | Customer region |
| Charges | Health insurance charges (target variable) |

## Workflow
1. Load and inspect the dataset
2. Review data types, distributions, and data quality
3. Perform exploratory data analysis (EDA)
4. Preprocess the data and encode categorical variables
5. Prepare input features and the target variable
6. Split the data into 70% training and 30% testing sets
7. Build three Linear Regression models with different feature combinations
8. Evaluate model performance and compare R² scores
9. Use Statsmodels to examine statistical relationships
10. Summarize findings and conclusions

## Model development
Three Linear Regression models were developed to examine how adding customer characteristics affects the prediction of insurance charges.

| Model | Input features | Purpose |
|---|---|---|
| Model 1 | Age | Establish a baseline using age alone |
| Model 2 | Age, BMI | Examine the contribution of BMI alongside age |
| Model 3 | All selected features | Use age, BMI, children, sex, smoking status, and region |

## Model evaluation
The models are compared using the R² score to understand how much variation in insurance charges is explained by the selected features.

| Model | Features | R² score |
|---|---|---:|
| Model 1 | Age | 0.097 |
| Model 2 | Age + BMI | Not recorded in the available results |
| Model 3 | All selected features | Not recorded in the available results |

Only the Model 1 R² score is currently documented in the project information. The remaining scores are intentionally left unreported rather than estimated.

## Statistical analysis
**Statsmodels** is used to examine statistical relationships between customer characteristics and insurance charges. This analysis helps interpret the relationship between input variables and the target, alongside the predictive modelling work.

## Key observations
- Age alone has limited explanatory power in the documented baseline result (R² = 0.097).
- Comparing feature combinations helps assess the additional information provided by BMI and other customer characteristics.
- Demographic and lifestyle variables can be examined to understand patterns in insurance charges.
- Statistical relationships should be interpreted as associations; they do not by themselves establish causation.

## Tools and libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Run the project
1. Open or download this GitHub repository.
2. Open the project notebook in Jupyter Notebook or Google Colab.
3. Make sure the dataset is available at the file path used by the notebook.
4. Run the notebook cells in order to reproduce the analysis and model evaluation.

Install the main dependencies if needed:

```bash
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn jupyter
```

## Business takeaway
Estimating health insurance charges from customer characteristics can help demonstrate how data analysis and regression modelling support cost estimation. The project also shows why evaluating multiple feature combinations and interpreting statistical relationships are important parts of a machine learning workflow.

## Limitations
- This is a portfolio and learning case study using a static dataset, not a production insurance pricing system.
- Only the first model's R² score is documented in the available project results; the other model scores should be added after confirming the notebook outputs.
- Model performance may vary with data splits, preprocessing decisions, and the dataset used.
- Statistical associations should not be interpreted as proof of causation.
- Real-world insurance pricing requires representative data, careful validation, fairness checks, and compliance with applicable regulations.

## Author
**Ajay Vasudevan**  
B.Sc. Data Science | Expected graduation: 2027
