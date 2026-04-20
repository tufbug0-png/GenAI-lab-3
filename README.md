# Gaussian Mixture Models (GMM)

## Overview
This project demonstrates the use of **Gaussian Mixture Models (GMM)** for clustering and probabilistic modeling of data.

GMM is a soft clustering technique that assumes data is generated from a mixture of several Gaussian distributions, allowing more flexibility than hard clustering methods like K-Means.

---

## Objective
- Understand and implement Gaussian Mixture Models
- Perform clustering on data using probabilistic methods
- Visualize how GMM models data distribution

---

## What is GMM?
Gaussian Mixture Model represents data as a combination of multiple Gaussian distributions.

Each data point has a probability of belonging to each cluster instead of being assigned to a single cluster.

---

## Workflow

### 1. Data Preparation
- Load dataset
- Visualize data distribution

---

### 2. Model Implementation
- Use `GaussianMixture` from `sklearn.mixture`
- Specify number of components (clusters)

---

### 3. Training
- Fit the model to the dataset
- Estimate parameters:
  - Mean
  - Covariance
  - Mixing coefficients

---

### 4. Prediction
- Assign probabilities to each data point
- Perform soft clustering
- Optionally convert to hard clusters

---

### 5. Visualization
- Plot clustered data
- Visualize Gaussian distributions (ellipses)

---

## Results
- GMM successfully identifies clusters with different shapes
- Works better than K-Means for non-spherical distributions
- Provides probabilistic cluster assignments

---

## Technologies Used
- Python
- NumPy
- Matplotlib
- Scikit-learn

---
## Author
Anurag Yadav
