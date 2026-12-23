# 🛒 Amazon Electronics Product Recommendation System

### Collaborative Filtering with KNN, SVD & SVD++ | Interactive Gradio Application

An end-to-end recommendation system built with Python and the Scikit-Surprise library. The project analyzes Amazon Electronics customer ratings, compares collaborative-filtering algorithms, and provides an interactive Gradio application for exploring rating patterns, generating user recommendations, and finding similar products.

---

## 📌 Project Overview

E-commerce platforms contain large product catalogs, making it difficult for customers to discover relevant products. This project uses historical user-product ratings to learn preference patterns and generate recommendations.

The notebook covers:

- Exploratory Data Analysis (EDA)
- Data preprocessing and filtering
- User-User and Item-Item collaborative filtering
- Matrix Factorization using SVD and SVD++
- Hyperparameter search and model evaluation
- Top-5 recommendation metrics
- An interactive Gradio application

## 🎯 Problem Statement

Build a recommendation system that can:

- Learn from historical customer ratings.
- Estimate ratings for products a user has not rated.
- Recommend products to an existing user.
- Find similar products using item-item KNN.
- Provide popularity-based recommendations when a user is not in the modelling subset.

## 🛠️ Technology Stack

| Area | Tools |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Recommendation algorithms | Scikit-Surprise |
| Models | KNN Basic, KNNWithMeans, KNNWithZScore, SVD, SVD++ |
| Model selection | GridSearchCV |
| Evaluation | RMSE, MAE, Precision@5, Recall@5 |
| Interactive UI | Gradio |
| Development | Jupyter Notebook |

## 📂 Repository Structure

```text
Amazon_Product_Recommendation/
│
├── Input/
│   └── ratings_Electronics.csv
│
├── Amazon_Electronics_Recommendation_System.ipynb
├── Installation_and_Run.txt
├── requirements.txt
└── README.md
```

> **Dataset note:** The ratings CSV may be large. It may not be included in this GitHub repository. Download it separately and place it in the `Input` folder. See [Installation and Run Guide](Installation_and_Run.txt) for the setup details and expected file path.

## 📊 Dataset

**Dataset:** Amazon Electronics Ratings Dataset

The notebook loads the CSV with these column names:

| Column | Description |
|---|---|
| `userId` | Customer identifier |
| `productId` | Product identifier / Amazon ASIN |
| `rating` | Customer rating |
| `timestamp` | Rating timestamp |

The notebook reads the dataset using:

```python
df = pd.read_csv(
    "Amazon_Product_Recommendation/Input/ratings_Electronics.csv",
    names=["userId", "productId", "rating", "timestamp"]
)
```

Make sure the file is located at the path expected by the notebook. If your local folder structure differs, update the path in the CSV-loading cell. If your downloaded CSV already contains a header row, check the `read_csv` header settings before running.

### Preprocessing

The notebook:

1. Loads and inspects the ratings data.
2. Explores data types, summary statistics and rating distributions.
3. Removes the timestamp column for recommendation modelling.
4. Filters users with at least 50 ratings.
5. Filters products with at least 10 ratings in the selected user subset.
6. Prepares the ratings for the Scikit-Surprise framework.

## ⚙️ Recommendation Algorithms

| Algorithm | Description |
|---|---|
| KNN Basic | Neighbour-based rating prediction |
| KNNWithMeans – User-User | Uses similarities between users and mean-centred ratings |
| KNNWithMeans – Item-Item | Uses similarities between products and mean-centred ratings |
| KNNWithZScore | Uses normalized rating values for neighbour-based prediction |
| SVD | Matrix Factorization that learns latent user and item factors |
| SVD++ | SVD extension that also incorporates implicit feedback |

The notebook compares these approaches to understand their rating-prediction and recommendation performance.

## 🔄 Workflow

```text
Amazon Electronics Ratings CSV
              |
              v
     Exploratory Data Analysis
              |
              v
       Data Preprocessing
              |
              v
  User and Product Rating Filters
              |
              v
       Train / Test Split
              |
              v
  Collaborative Filtering Models
       |                |
       v                v
   KNN Models       SVD / SVD++
       |                |
       +-------+--------+
               |
               v
      Hyperparameter Search
               |
               v
       Model Evaluation
               |
               v
   Recommendation Preparation
               |
               v
       Gradio Application
```

## 📈 Model Evaluation

The notebook uses:

- **Train/test split:** a 70:30 split for hold-out evaluation.
- **Cross-validation:** 5-fold cross-validation.
- **GridSearchCV:** searches model hyperparameters using RMSE and MAE.
- **RMSE:** measures the square root of the average squared prediction error.
- **MAE:** measures the average absolute prediction error.
- **Precision@5 and Recall@5:** evaluates top-5 recommendations using a relevance threshold of 3.5.

Model comparison plots are generated for RMSE and MAE. The notebook also reports top-5 Precision and Recall for the SVD hold-out predictions. Actual metric values depend on the dataset and execution.

## 🖥️ Gradio Application

The notebook launches an interactive Gradio interface with two main tabs.

### 1. 📊 Visualize Report

Explore reports for the full dataset or the modelling subset, including:

- Rating distribution
- User and product activity
- Most-rated products
- Highest-rated products
- Model comparison and evaluation metrics

### 2. 🎯 Product Recommendation

The recommendation interface includes:

- **Recommend for a user:** generate personalized product recommendations using the available trained models.
- **Model selection:** choose SVD, KNN-based models, or Popularity where available in the interface.
- **Random user:** explore recommendations for a randomly selected user.
- **Similar products:** find similar products using Item-Item KNN.
- **Popularity recommendations:** provide popular-product suggestions when a user is outside the modelling subset.
- **Amazon product links:** open a product page using its ASIN where a link is displayed.

## 🚀 Installation and Run

For the complete step-by-step setup—including Python installation, virtual environment creation, dependencies, dataset placement, notebook execution, Gradio usage, and troubleshooting—read:

**[📄 Installation_and_Run.txt](Installation_and_Run.txt)**

### Quick Setup

Recommended: Python 3.10 or 3.11.

Create and activate a virtual environment (Windows Command Prompt):

```bash
py -3.10 -m venv .venv
.venv\Scripts\activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip setuptools wheel
python -m pip install numpy pandas matplotlib seaborn scikit-surprise gradio notebook ipykernel
```

Place the dataset at:

```text
Amazon_Product_Recommendation/
└── Input/
    └── ratings_Electronics.csv
```

Start Jupyter Notebook from the directory that makes the notebook's CSV path resolve correctly:

```bash
jupyter notebook
```

Open `Amazon_Electronics_Recommendation_System.ipynb` and run the notebook cells **from top to bottom**. The Gradio application is launched near the end of the notebook. Open the local URL printed by Gradio (typically `http://127.0.0.1:7860`).

> **Important:** The notebook trains multiple models and performs hyperparameter search and cross-validation. Runtime and memory use depend on dataset size and hardware. SVD++ and KNN training can be resource-intensive. Keep the notebook kernel running while using the Gradio application.

## 💡 Key Learnings

- Collaborative Filtering concepts and recommendation workflows
- User-User and Item-Item similarity
- Matrix Factorization with SVD and SVD++
- Model selection and hyperparameter tuning
- Rating-prediction evaluation with RMSE and MAE
- Top-K recommendation evaluation with Precision and Recall
- Working with user-item rating data
- Building an interactive ML application with Gradio

## 🌍 Real-World Use Cases

- Personalized product discovery on e-commerce websites
- Product recommendations based on customer rating history
- Similar-item discovery in online marketplaces
- Popular-product suggestions for users with limited interaction history
- Improving product browsing and discovery experiences

## 🔮 Future Enhancements

- Add product metadata such as titles, categories and descriptions.
- Explore hybrid recommendation approaches.
- Add user accounts and saved recommendation history.
- Improve handling of new users and new products.
- Deploy the application to a cloud hosting platform.

## 👨‍💻 Author

**Karthikeyan S**

Python | Machine Learning | Recommendation Systems

---

If you find this project useful, feel free to ⭐ the repository.

