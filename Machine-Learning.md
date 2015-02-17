# Introduction
## Unsupervised Learning
- Google News.
- Understanding genomics.
- Organize computing clusters.
- Social network analysis.
- Market segmentation.
- Astronomical data analysis.

# Linear regression with one variable (Univariate linear regression)
## Model Representation
- Regression Problem : Predict real-value output.
- h_\(theta) (x) = \(theta)_0 + \(theta)_1 x

## Cost Function
- Squared error cost function: Commonly used for linear regression problems.
- Minimize cost function.

## Gradient Descent Algorithm

# Multivariate linear regression
- h_\{theta}(x) = \Sigma_{i = 0 to n}\{theta}_i x_i
- Use gradient descent to find the variable values.
- Feature scaling to improve convergence rate of gradient descent: normalize feature values; mean normalization.

# Alternate to Gradient Descent
- Conjugate Descent
- BFGS
- LBFGS

# Multiclass classification
- One vs All.

# Regularization
## Over Fitting
- High variance - not enough data to constrain it.
- Fails to generalize, predict unseen data.
- Reduce some features; model selection.
- Regularization - keep all the features, reduce the magnitude/value of some features.

## Cost Function
- Penalizing parameters makes for a simpler hypothesis, less prone to over fitting.
- Minimize regularized cost function.

# Bias vs Variance
## Regularization
- large \lambda : high bias, underfit; small \lambda : high variance, overfit.
- If a learning algorithm has high bias, more training data will not help much.
- If a learning algorithm has high variance, more training data will help my exposing the gap between training and cross validation error.

# Learning Curves
- Plot error vs training size and see what the learning algorithm suffers from - high bias or high variance.

# Tips
- Plot learning curves.
- Error analysis - manually looking at the error cases and analyzing them is quite useful.
- Numerical evaluation with/without using stemming software; upper case/lower case.
- Don't spend too much time with the quick and dirty implementation and see what works, what doesn't. Go on about fine tuning, improving the algorithm, model from there on.

## Skewed Classes
- Use precision and recall to evaluate.
- Model/algorithm with high precision and high recall performs very well despite skewed classes.
- There is a trade off involved between precision and recall.
- Precision and recall can be compared using average: (P + R )/ 2; not the best way to compare.
- Using F-score is a better way: Harmonic meant of P and R.

#Unsupervised Learning

- Clustering algorithms
-- Market segmentation; SNA; Organize computing clusters; Astronomical data analysis.

##k-means algorithm
- Most popular and widely used clustering algorithm.
- Iterative algorithm: 1. Cluster assignment step. 2. Grouping.
 
#Dimensionality Reduction

##Data Compression

