# Implementation-of-K-Means-Clustering-for-Customer-Segmentation

## AIM:
To write a program to implement the K Means Clustering for Customer Segmentation.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm

1. Start the program and import the required libraries.
2. Load the customer dataset from the CSV file.
3. Select Annual Income and Spending Score as input features.
4. Apply K-Means clustering with 3 clusters and predict cluster labels.
5. Display the customer segments using a scatter plot and stop the program.

## Program:
```
Program to implement the K Means Clustering for Customer Segmentation.
Developed by: Shanmuga priya K
RegisterNumber:  212225040401
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

df = pd.read_csv("Mall_Customers.csv")

print("Customer Dataset:")
print(df.head())

X = df[['Annual Income (k$)', 'Spending Score (1-100)']]

kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)

df['Cluster'] = kmeans.fit_predict(X)

print("\nCustomer Segmentation:")
print(df)

plt.scatter(X['Annual Income (k$)'],
            X['Spending Score (1-100)'],
            c=df['Cluster'], cmap='rainbow')

plt.xlabel('Annual Income')
plt.ylabel('Spending Score')
plt.title('Customer Segmentation using K-Means')
plt.show()
```

## Output:
<img width="1778" height="657" alt="image" src="https://github.com/user-attachments/assets/1fa1bd05-d91d-4ccf-9de5-8e19f2d90507" />
<img width="1822" height="705" alt="image" src="https://github.com/user-attachments/assets/720844ec-698b-4a24-b53f-b84d0882fae9" />

##  Result:
Thus the program to implement the K Means Clustering for Customer Segmentation is written and verified using python programming.
