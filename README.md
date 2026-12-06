# Student Behavior Profiles

An ISE-291 team project exploring academic habits and student-life factors using unsupervised learning.

## Dataset
351 survey responses, 53 original columns, 10 selected features; 344 observations after cleaning. The public extract excludes sensitive mental-health questions and open-text responses.

Source: A. T. Rahman and M. A. I. Aziz, *Dataset for Analyzing University Students’ Behaviour*, Mendeley Data, v1 (2024), [DOI: 10.17632/5ny7cth7vw.1](https://doi.org/10.17632/5ny7cth7vw.1). Dataset attribution: CC BY 4.0, as documented in the project.

## Methods
Data cleaning, IQR screening, median imputation, ordinal encoding, scaling, EDA, PCA, K-means and complete-linkage hierarchical clustering.

## Results
The submitted notebook reports K-means with two clusters, MinMaxScaler and academic satisfaction excluded: silhouette 0.372, Davies–Bouldin 1.163, cluster sizes 178 and 166. These are exploratory profiles, not causal or predictive findings.

## Run locally
Install dependencies with `pip install -r requirements.txt`, launch `jupyter notebook` from the repository root, and open `ISE291_Final.ipynb`. Run all cells.

## Limitations
Self-reported, single-university survey; results should not be generalized or used for individual decisions.

## Contributors
Team 2 — ISE-291, KFUPM.
