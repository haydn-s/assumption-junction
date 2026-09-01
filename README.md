# Team Name: Team "The Ohio State University Fans" (especially Rahul)

### Contributors: Haydn Stucker, Rahul Govil, Konur Nordberg

## Dataset

The Telco Customer Churn dataset is a dataset from the Teclo telecommunications company on their observed churn. Each row is a separate customer with various variables such as gender, tenure, InternetService, and more. Most columns are categorical, with a few numeric features as well.

The prediction task is to predict the Churn variable, a binary yes/no. There are mostly no values in this column. The dataset is mostly not null.

## Assumption Checks

| Model | Key Assumptions Checked | Evidence | Concern |
|---|---|---|---|
| Linear regression | Linearity, Residuals vs. Fitted Values, RESET test, Independence of observations, Homoscedasticity, Normality of Residuals, Q-Q Plot, Jarque-Bera, Multicollinearity, Influential Outliers | Evidence consisted as plots or score values. For example, the histogram of residuals does not match a normal shape. The extremely small RESET test shows that linear regression is not a great fit. | Almost every assumption is violated. Primarily, the output variable is binary and not continuous, so linearity itself is violated. This causes many tests to fail such as the RESET test which is significantly smaller than 0.05.  |
| Logistic regression | Binary outcome, Independence of observations, No perfect separation, Limited multicollinearity (VIF), Sufficient sample size, Linearity of the logit | Class counts confirmed a binary target, a duplicate-row check supported independence, and standard-error inflation checks plus VIF values showed no perfect separation and limited multicollinearity. Events-per-predictor was ~65, comfortably satisfying sample-size requirements. A Box-Tidwell test and empirical logit plots showed linearity holding for MonthlyCharges (p=0.217) but violated for tenure and TotalCharges (p<0.001 each). | Linearity is violated for tenure and TotalCharges, some VIFs likely exceed 10, and the classes are moderately imbalanced (~3:1). |
| GAM | Multicollinearity, Response Distribution | There is evidence of a binary response, and of mostly non multicollinear features. Most VIF values are below 10, indicating not much concern. | There are some VIF values above 10, primarily some of the categorical variables are adding the encodings. This isn't much of a concern, but should be taken into account. Also, tenure, MonthlyCharges, and TotalCharges are fairly correlated with each other, so this should be accounted for as well. |

## Model Comparison

| Model | Performance Evidence | Interpretability Strength | Interpretability Weakness |
|---|---|---|---|
| Linear regression | Test MSE was 0.1459 and Test R^2 was 0.255. Plot of actual vs predicted churn values. | An interpretability strength of linear regression is that coefficients are easy to explain. Each one compared to the target variable explains a clear directional and magnitude of their relationship. | An interpretability weakness of linear regression is that correlated coefficients make them harder to explain. This is the case in this context. |
| Logistic regression | Weighted Average F1-Score: 0.78 | The interpretability strength of a logistic regression model is that the coefficients are easy to explain to non-technical stakeholders. The relationships are easy to demonstrate graphically. | Severe multicollinearity (VIF ~876 for MonthlyCharges) destabilizes individual coefficients, making their odds-ratio interpretations unreliable despite solid overall accuracy. The model also only predicts churn as a static yes/no, offering no insight into when churn will occur. |
| GAM | F1-Score = .5567 | The coefficients of the model features are interpretable as they are straight numbers that relate to the various feature functions. Also, the partial dependence graphs allow for people to see how the target relates to specific features. | The curves are additive on the log-odds scale, which is less interpretable when viewing on this scale compared to probabilities. |

## Recommendation

Recommended model: **Logistic Regression**

Why this model: **It's a binary classification model, logistic regression has the most interpretability. The performance results also show that a logistic model has the best F1-Score.**

What the company can responsibly conclude: **InternetService and ContractType are the best indicators for churn.**

What the company should not conclude yet: **With the class imbalance, we could still be predicting false-positives. The results should be analyzed deeper before pushing to production.**

One next analysis we would run: **Investigate the data more to clean up impacts from class imbalance. We would also investigate regularization and explore the impacts L1 and L2.**
