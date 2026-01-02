# Regularized Linear Models
This repository contains implementations and documentation for Regularized Linear Regression techniques. Regularization is a form of regression that constrains or "regularizes" the coefficient estimates toward zero to prevent overfitting and improve model generalization.
In standard Linear Regression, the model minimizes the sum of squared errors. However, when a model has too many features or the features are highly correlated, it can become overly complex and sensitive to noise (Overfitting).
Regularization introduces a penalty term to the loss function to control the magnitude of the model coefficients (β).
# 1. Ridge Regression (L2 Regularization)
Ridge regression adds a penalty proportional to the square of the magnitude of the coefficients.

Loss Function: J(β)=∑(y−^y)2+λ∑β2
 
Impact: Shrinks coefficients significantly but rarely sets them to zero.

Ideal for: Situations where most features are expected to have a small, non-zero effect.
# 2. Lasso Regression (L1 Regularization)
Lasso (Least Absolute Shrinkage and Selection Operator) adds a penalty proportional to the absolute value of the coefficients.

Loss Function: J(β)=∑(y− ^y)2+λ∑∣β∣

Impact: Can force coefficients to be exactly zero, effectively performing automated feature selection.

Ideal for: Sparse datasets where only a few features are actually relevant.
# 3. Elastic Net
A hybrid model that combines both L1 and L2 penalties.

Use Case: Particularly effective when multiple features are correlated with each other (the grouping effect).
