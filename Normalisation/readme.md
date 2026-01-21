# Feature Scaling: Normalization

This notebook demonstrates **Min–Max Normalization** and its effect on model performance.

## Concept
Normalization rescales numerical features to a fixed range (usually 0–1) while preserving relative distances.

## Steps
- Train-test split
- Apply MinMaxScaler (fit on training data only)
- Train a distance-based model
- Compare performance before and after normalization

## Use Case
Normalization is especially useful for **distance-based models** like KNN and K-Means.
