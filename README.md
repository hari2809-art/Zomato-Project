# 🍽️ Zomato Restaurant Review Sentiment Analysis

## 📌 Project Overview

This project focuses on analyzing customer reviews from Zomato to
understand sentiment patterns and extract meaningful business insights.\
Using Natural Language Processing (NLP) and Data Visualization
techniques, we classify reviews into **Positive** and **Negative**
sentiments based on ratings.

------------------------------------------------------------------------

## 🎯 Problem Statement

To build a Machine Learning model that: - Cleans and processes
restaurant reviews - Performs sentiment classification - Visualizes
important insights using 15 different charts - Helps businesses
understand customer satisfaction trends

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   NLTK
-   Scikit-learn

------------------------------------------------------------------------

## 📊 Visualizations Included (15 Charts)

1.  Rating Distribution\
2.  Sentiment Count\
3.  Review Length Distribution\
4.  Average Review Length by Sentiment\
5.  Rating vs Review Length (Scatter Plot)\
6.  Rating Boxplot\
7.  Review Length Boxplot\
8.  Top Frequent Ratings\
9.  Sentiment Pie Chart\
10. Correlation Heatmap\
11. Cumulative Rating Distribution\
12. Review Length Trend Line\
13. Rating Density Plot\
14. Review Length Density Plot\
15. Average Rating by Sentiment

------------------------------------------------------------------------

## 🧹 Data Preprocessing Steps

-   Removed duplicate records
-   Cleaned rating column
-   Converted ratings to numeric format
-   Created Sentiment column (Positive ≥ 4, Negative \< 4)
-   Generated Review Length feature

------------------------------------------------------------------------

## 🤖 Model Workflow

1.  Text Cleaning (Stopwords removal, Lemmatization)
2.  Feature Extraction (TF-IDF / Count Vectorizer)
3.  Train-Test Split
4.  Model Training (Logistic Regression / Naive Bayes)
5.  Evaluation (Accuracy, Confusion Matrix)

------------------------------------------------------------------------

## 📈 Key Insights

-   Majority of ratings are 4 and 5.
-   Positive sentiment dominates the dataset.
-   Review length varies widely across sentiments.
-   Weak correlation exists between rating and review length.

------------------------------------------------------------------------

## 🚀 How to Run the Project

1.  Open Google Colab
2.  Upload the provided notebook (.ipynb file)
3.  Upload the dataset CSV file
4.  Run all cells sequentially

------------------------------------------------------------------------

## 📂 Project Structure

Zomato-Sentiment-Analysis/ │ ├── Zomato_Sentiment_Analysis.ipynb ├──
Zomato Restaurant reviews.csv ├── README.md └── requirements.txt

------------------------------------------------------------------------

## 👤 Author

**Gurram Harinath**\
NLP & Machine Learning Enthusiast

------------------------------------------------------------------------

## ⭐ Future Improvements

-   Add deep learning models (LSTM / BERT)
-   Deploy using Streamlit
-   Add real-time sentiment prediction API
