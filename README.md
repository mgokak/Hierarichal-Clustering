# Agglomerative (Hierarchical) Clustering

## Overview

This repository contains a Jupyter Notebook that demonstrates **Agglomerative Clustering**, a form of **hierarchical clustering** used in unsupervised learning. The notebook focuses on understanding how clusters are formed step by step, how distance between clusters is measured, and how dendrograms are used to visualize cluster hierarchy.

---

## Table of Contents

1. Installation  
2. Project Structure  
3. What is Agglomerative Clustering  
4. Agglomerative Clustering Implementation  
5. Linkage Methods  
6. Dendrogram Visualization   

---

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

---

## Project Structure

- `AgglomerativeClustering.ipynb` – Notebook demonstrating hierarchical clustering and dendrograms

---

## What is Agglomerative Clustering

Agglomerative clustering is a **bottom-up hierarchical clustering algorithm**.

Key ideas:
- Each data point starts as its own cluster
- Closest clusters are merged iteratively
- The process continues until the desired number of clusters is reached

Unlike K-Means, cluster assignments are not updated iteratively.

---

## Agglomerative Clustering Implementation

The notebook applies agglomerative clustering using `scikit-learn`.

Basic commands used:
```python
from sklearn.cluster import AgglomerativeClustering

model = AgglomerativeClustering(n_clusters=3, linkage='ward')
labels = model.fit_predict(X)
```

---

## Linkage Methods

Linkage methods define how the distance between clusters is calculated.

Common linkage methods:
- **Ward** – minimizes variance within clusters
- **Complete** – maximum distance between cluster points
- **Average** – average distance between cluster points
- **Single** – minimum distance between cluster points

Example:
```python
AgglomerativeClustering(n_clusters=3, linkage='complete')
```

---

## Dendrogram Visualization

Dendrograms help visualize the hierarchical structure of clusters.

Key points:
- Show how clusters merge at different distance levels
- Help decide the optimal number of clusters
- Cutting the dendrogram gives final clusters

Common commands:
```python
from scipy.cluster.hierarchy import dendrogram, linkage

Z = linkage(X, method='ward')
dendrogram(Z)
```

---


## Author

**Manasa Vijayendra Gokak**  
Graduate Student – Data Science  
DePaul University
