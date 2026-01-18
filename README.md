\# SCT\_ML\_2 – Customer Segmentation using K-Means



\## Overview

This project performs customer segmentation using the K-Means clustering algorithm (unsupervised learning).

Customers are grouped based on:

\- Annual Income (k$)

\- Spending Score (1–100)



This is completed as part of the SkillCraft Technology Machine Learning Internship (Task 02).



---



\## Dataset

Source: Kaggle – Mall Customer Segmentation Data  

File used: `data/raw/Mall\_Customers.csv`



\### Features used

\- `Annual Income (k$)`

\- `Spending Score (1-100)`



---



\## Approach

1\. Load the dataset

2\. Select the two required features

3\. Scale features using `StandardScaler`

4\. Apply K-Means clustering (`k=5`)

5\. Visualize clusters using a scatter plot



---



\## Results

Running the script creates a scatter plot of the clustered customers and prints cluster sizes.



Example output:

\- Cluster 0: 81

\- Cluster 1: 39

\- Cluster 2: 22

\- Cluster 3: 35

\- Cluster 4: 23



---



\## How to Run

From the project root folder:



```bash

python -m pip install -r requirements.txt

python src/kmeans\_clustering.py



---



\## Author

Angel Joseph



