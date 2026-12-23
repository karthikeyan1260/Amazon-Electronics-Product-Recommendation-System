# 🛒 Amazon Electronics Product Recommendation System

### Collaborative Filtering using KNN, SVD & SVD++ with Gradio

An end-to-end Machine Learning project that recommends Amazon Electronics products based on user rating patterns using Collaborative Filtering techniques. The application provides personalized product recommendations, similar product discovery, popularity-based recommendations and interactive data visualizations through a Gradio interface.

---

## 📌 Project Overview

Online shopping platforms contain thousands of products, making it difficult for customers to discover products matching their interests.

This project implements a recommendation engine using the Amazon Electronics Ratings Dataset. It analyzes historical user-product interactions and predicts ratings for products that users have not previously rated.

Multiple Collaborative Filtering algorithms are implemented and evaluated to understand their recommendation performance.

The project also includes an interactive Gradio application with two main sections:

- **Visualize Report:** Explore dataset statistics, rating distributions, popular products and model performance.
- **Product Recommendation:** Generate personalized recommendations and discover similar products.

## 🎯 Problem Statement

Traditional product browsing requires customers to manually search through large product catalogs.

The objective of this project is to develop a recommendation system that:

- Identifies user preferences from historical ratings.
- Predicts ratings for previously unrated products.
- Recommends relevant products to existing users.
- Finds similar products using Item-Item Collaborative Filtering.
- Provides popularity-based recommendations for unknown users.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Recommendation Framework | Scikit-Surprise |
| Machine Learning | KNN, SVD, SVD++ |
| Model Optimization | GridSearchCV |
| Evaluation | RMSE, MAE, Precision@K, Recall@K |
| Web Interface | Gradio |
| Development Environment | Jupyter Notebook |

## 📂 Project Structure

```text
Amazon_Product_Recommendation/
│
├── Input/
│   └── ratings_Electronics.csv
│
├── Amazon_Product_Recommendation_using_KNN_and_SVD.ipynb
│
├── README.md
│
└── requirements.txt
```

## 📊 Dataset Description

**Dataset:** Amazon Electronics Ratings Dataset

The dataset contains historical customer ratings for electronic products.

| Column | Description |
|---|---|
| userId | Unique customer identifier |
| productId | Unique product identifier (ASIN) |
| rating | Customer rating (1–5) |
| timestamp | Date and time of rating |

### Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the ratings dataset using Pandas.
2. Explored dataset dimensions, data types and missing values.
3. Analyzed rating distributions and statistical summaries.
4. Removed the timestamp column.
5. Filtered users who provided at least 50 ratings.
6. Filtered products that received at least 10 ratings from the selected users.
7. Prepared the processed data for recommendation model training.

## ⚙️ Recommendation Algorithms

The project implements the following algorithms:

### 1. KNN Basic

Uses K-Nearest Neighbors to identify similar users and generate rating predictions.

### 2. KNN with Means – User-User

Identifies users with similar rating patterns and uses their preferences to predict ratings.

### 3. KNN with Means – Item-Item

Identifies similar products based on customer rating patterns.

### 4. KNN with Z-Score

Normalizes rating differences using user or item rating statistics to improve similarity-based predictions.

### 5. Singular Value Decomposition (SVD)

Uses Matrix Factorization to learn hidden user and product features and predict missing ratings.

### 6. SVD++

Extends SVD by incorporating implicit feedback from user interactions to improve rating predictions.

## 🔄 Model Development Workflow

```text
Amazon Electronics Ratings Dataset
              |
              v
      Exploratory Data Analysis
              |
              v
       Data Preprocessing
              |
              v
       User & Product Filtering
              |
              v
       Train-Test Split (70:30)
              |
              v
    Collaborative Filtering Models
              |
       +------+------+
       |             |
       v             v
   KNN Models     SVD Models
       |             |
       +------+------+
              |
              v
       Hyperparameter Tuning
              |
              v
       Model Evaluation
              |
              v
     Recommendation Generation
              |
              v
       Gradio Application
```

## 📈 Model Evaluation

Model performance is evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| RMSE | Measures the square root of average squared prediction errors |
| MAE | Measures the average absolute prediction error |
| Precision@5 | Measures the relevance of the top 5 recommendations |
| Recall@5 | Measures how many relevant products appear in the top 5 recommendations |

### Evaluation Techniques

- 70:30 Train-Test Split.
- 5-Fold Cross-Validation.
- GridSearchCV for hyperparameter optimization.
- Comparison of KNN, SVD and SVD++ models.
- Precision and Recall evaluation using a rating threshold of 3.5.

## 🖥️ Gradio Application

The project includes an interactive application with two major sections.

### 📊 1. Visualize Report

Explore the dataset and recommendation model performance through interactive reports.

Features:

- Rating Distribution.
- User and Product Activity.
- Most Rated Products.
- Highest Rated Products.
- Minimum rating count filtering for highest-rated products.
- KNN and SVD Model Comparison.
- RMSE and MAE comparison.
- Precision@5 and Recall@5 reporting.

### 🎯 2. Product Recommendation

Generate recommendations using different recommendation approaches.

**A. Recommend for a User**

- Select or enter a User ID.
- Choose a recommendation model.
- Select the number of recommendations.
- Generate personalized product recommendations.
- View predicted ratings, average ratings and rating counts.
- View products the selected user rated highly.
- Generate recommendations for a random user.

**B. Similar Products (KNN)**

- Select a product ID (ASIN).
- Discover similar products using Item-Item KNN.
- Explore product similarity and rating information.

**C. Popularity-Based Recommendations**

For users outside the modelling subset, the system provides popular products based on product rating activity.

**D. Amazon Product Links**

Each recommended product includes a direct Amazon product link.

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd Amazon_Product_Recommendation
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-surprise gradio
```

### 5. Add the Dataset

Download the Amazon Electronics Ratings Dataset and place the CSV file in:

```text
Amazon_Product_Recommendation/Input/ratings_Electronics.csv
```

### 6. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells in sequence.

The notebook trains the recommendation models and launches the Gradio application.

## 🌍 Real-World Applications

The recommendation system concepts used in this project can be applied to:

- **E-commerce:** Personalized product recommendations based on customer preferences.
- **Online Marketplaces:** Product discovery across large product catalogs.
- **Retail Platforms:** Identifying products with similar customer rating patterns.
- **Personalized Shopping:** Helping customers discover relevant products.
- **Customer Experience:** Reducing manual product-search effort.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding Collaborative Filtering recommendation systems.
- Implementing User-User and Item-Item KNN algorithms.
- Understanding Matrix Factorization using SVD and SVD++.
- Performing hyperparameter tuning using GridSearchCV.
- Evaluating recommendation models using RMSE and MAE.
- Understanding Precision@K and Recall@K.
- Working with user-product rating datasets.
- Building interactive Machine Learning applications using Gradio.
- Developing an end-to-end recommendation workflow.

## 🔮 Future Enhancements

- Integrate product metadata such as categories, titles and descriptions.
- Implement hybrid recommendation techniques.
- Add user authentication and personalized recommendation history.
- Improve recommendation performance for new users and products.
- Deploy the application as a cloud-hosted web application.

## 👨‍💻 Author

**Karthikeyan S**

Python | Machine Learning | Recommendation Systems | Generative AI

---

⭐ If you find this project useful, consider giving the repository a star!

**Project:** Amazon Electronics Product Recommendation System  
**Domain:** Machine Learning | Recommender Systems | E-commerce
