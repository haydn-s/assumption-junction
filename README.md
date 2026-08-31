# Team Name: Team "The Ohio State University Fans" (especially Rahul)

### Contributors: Haydn Stucker, Rahul Govil, Konur Nordberg

## Dataset

The Telco Customer Churn dataset is a dataset from the Teclo telecommunications company on their observed churn. Each row is a separate customer with various variables such as gender, tenure, InternetService, and more. Most columns are categorical, with a few numeric features as well.

The prediction task is to predict the Churn variable, a binary yes/no. There are mostly no values in this column. The dataset is mostly not null.

## Assumption Checks

| Model | Key Assumptions Checked | Evidence | Concern |
|---|---|---|---|
| Linear regression | Linearity, Residuals vs. Fitted Values, RESET test, Independence of observations, Homoscedasticity, Normality of Residuals, Q-Q Plot, Jarque-Bera, Multicollinearity, Influential Outliers | Evidence consisted as plots or score values. For example, the histogram of residuals does not match a normal shape. The extremely small RESET test shows that linear regression is not a great fit. | Almost every assumption is violated. Primarily, the output variable is binary and not continuous, so linearity itself is violated. This causes many tests to fail such as the RESET test which is significantly smaller than 0.05.  |
| Logistic regression |  |  |  |
| GAM | Multicollinearity, Response Distribution | There is evidence of a binary response, and of mostly non multicollinear features. Most VIF values are below 10, indicating not much concern. | There are some VIF values above 10, primarily some of the categorical variables are adding the encodings. This isn't much of a concern, but should be taken into account. Also, tenure, MonthlyCharges, and TotalCharges are fairly correlated with each other, so this should be accounted for as well. |

## Model Comparison

| Model | Performance Evidence | Interpretability Strength | Interpretability Weakness |
|---|---|---|---|
| Linear regression | Test MSE was 0.1459 and Test R^2 was 0.255. Plot of actual vs predicted churn values. | An interpretability strength of linear regression is that coefficients are easy to explain. Each one compared to the target variable explains a clear directional and magnitude of their relationship. | An interpretability weakness of linear regression is that correlated coefficients make them harder to explain. This is the case in this context. |
| Logistic regression |  |  |  |
| GAM | F1-Score = .5567 | The coefficients of the model features are interpretable as they are straight numbers that relate to the various feature functions. Also, the partial dependence graphs allow for people to see how the target relates to specific features. | The curves are additive on the log-odds scale, which is less interpretable when viewing on this scale compared to probabilities. |

## Recommendation

Recommended model:

Why this model:

What the company can responsibly conclude:

What the company should not conclude yet:

One next analysis we would run:
