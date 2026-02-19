
🛍 Customer Segmentation using KMeans

📌 Project Overview

This project performs customer segmentation using KMeans clustering on mall customer data.

The objective is to group customers based on:

Age

Annual Income

Spending Score

Gender


This helps businesses design targeted marketing strategies.


---

⚙️ Workflow

1. Data Cleaning


2. Removing ID columns


3. Handling missing values


4. Encoding categorical variables


5. Feature Scaling (StandardScaler)


6. KMeans clustering (K=1 to 10)


7. Elbow Method & Silhouette Score evaluation


8. Final clustering (K=5)


9. PCA visualization




---

📊 Model Evaluation

Best Silhouette Score: 0.42 (K=10)

Business-selected clusters: K=5

Final cluster sizes:


Cluster	Count

0	51
1	20
2	42
3	49
4	38



---

🧠 Key Business Insights

High Income + High Spending → Premium Customers

High Income + Low Spending → Untapped Potential

Young + Low Income + High Spending → Promotion-Driven Customers

Mature + Moderate Spending → Stable Segment



---

📷 Visualization

PCA was used to reduce dimensions and visualize clusters in 2D space.


---

🛠 Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

PCA



---

🚀 Business Value

This segmentation can help:

Improve targeted marketing campaigns

Retain premium customers

Increase spending from under-engaged customers

Optimize marketing budget allocation
