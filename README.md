# AI-Customer-Segmentation-Analytics

## 🚀 Overview

AI-Customer-Segmentation-Analytics is a machine learning-powered web application that helps businesses identify distinct customer groups based on purchasing behavior. Using the K-Means Clustering algorithm, the system analyzes customer data and segments customers into meaningful clusters, enabling data-driven marketing and business strategies.

The application is built with Streamlit and provides interactive visualizations, cluster analysis, and customer insights through an easy-to-use dashboard.

---

## 🎯 Objectives

* Analyze customer purchasing behavior.
* Identify customer segments using unsupervised machine learning.
* Visualize customer groups for business decision-making.
* Support targeted marketing and customer retention strategies.

---

## ✨ Features

* 📂 Upload customer datasets in CSV format.
* 👀 Preview uploaded data instantly.
* 📊 Elbow Method visualization for optimal cluster selection.
* 🎛️ Interactive cluster selection using Streamlit widgets.
* 🤖 K-Means clustering implementation.
* 📈 Customer segmentation visualization.
* 🎯 Cluster centroid identification.
* 🖥️ User-friendly and interactive dashboard.

---

## 🛠️ Technology Stack

### Programming Language

* Python

### Libraries & Frameworks

* Streamlit
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn

### Machine Learning

* K-Means Clustering
* Elbow Method

---

## 📂 Dataset Information

The project utilizes the Mall Customers Dataset containing:

| Feature                | Description                |
| ---------------------- | -------------------------- |
| CustomerID             | Unique customer identifier |
| Gender                 | Customer gender            |
| Age                    | Customer age               |
| Annual Income (k$)     | Annual income of customer  |
| Spending Score (1-100) | Spending behavior score    |

### Features Used for Clustering

* Annual Income (k$)
* Spending Score (1-100)

---

## 📊 Project Workflow

1. Upload customer dataset.
2. Load and preprocess data.
3. Select relevant customer features.
4. Apply the Elbow Method to determine the optimal number of clusters.
5. Train the K-Means Clustering model.
6. Assign customers to clusters.
7. Visualize segmented customer groups.
8. Analyze customer behavior patterns.

---

## 🧠 Machine Learning Approach

### K-Means Clustering

K-Means is an unsupervised machine learning algorithm that partitions customers into clusters based on similarities in purchasing behavior.

### Elbow Method

The Elbow Method is used to determine the optimal number of clusters by plotting the Within-Cluster Sum of Squares (WCSS) against the number of clusters.

---

## 📸 Application Screens

The dashboard provides:

* Dataset Preview
* Elbow Method Chart
* Clustered Dataset View
* Customer Segmentation Scatter Plot
* Cluster Centroids Visualization

(Add screenshots here)

---

## ▶️ Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/your-username/AI-Customer-Segmentation-Analytics.git
```

### Navigate to Project Folder

```bash
cd AI-Customer-Segmentation-Analytics
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

## 📈 Business Applications

* Customer Profiling
* Market Basket Analysis
* Personalized Marketing Campaigns
* Customer Retention Strategies
* Product Recommendation Planning
* Consumer Behavior Analysis
* Business Intelligence and Analytics

---

## 🔮 Future Enhancements

* Integration with real-time customer databases.
* Advanced clustering algorithms (DBSCAN, Hierarchical Clustering).
* Interactive Plotly dashboards.
* Customer lifetime value prediction.
* Automated marketing recommendations.
* Downloadable cluster reports.

---

## 📁 Project Structure

```text
AI-Customer-Segmentation-Analytics/
│
├── app.py
├── Mall_Customers.csv
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── dashboard.png
    ├── elbow_method.png
    └── clustering_output.png
```

---

## 👩‍💻 Author

**Swati Jadhav**

Aspiring Data Scientist | Machine Learning Enthusiast | Python Developer


If you found this project useful, please consider giving it a ⭐ on GitHub. It helps support future development and encourages further contributions.
