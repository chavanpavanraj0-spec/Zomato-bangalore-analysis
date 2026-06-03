# 🍽️ Zomato Bangalore Restaurant Analysis

## 📌 Project Overview
Analyzed 51,000+ Zomato restaurant records from Bangalore to uncover insights on pricing, ratings, cuisines, and location-based trends.

## 📊 Dataset
- **Source:** Kaggle - Zomato Bangalore Restaurants
- **Records:** 51,717 (after cleaning: 41,410)
- **Columns:** 17 (after cleaning: 13)
- **https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants
## 🛠️ Tools & Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📈 Analysis Performed
1. Top 10 locations with most restaurants
2. Top 10 most popular cuisines
3. Rating distribution
4. Cost vs Rating analysis
5. Online order vs Rating comparison
6. Restaurant type distribution
7. Cost distribution
8. Location wise average rating and cost
9. Top 10 budget restaurants (rating >= 4.0, cost <= 500)

## 🔍 Key Insights
- Lavelle Road has the highest average rating (4.14)
- Koramangala 5th Block has the most restaurants (2297)
- 300-400 rupees is the most common price range in Bangalore
- Continental cuisine is the highest rated cuisine
- Low cost restaurants have better ratings than expensive ones
- Belgian Waffle Factory is the best budget restaurant (4.9 rating, 400 rupees)
- Correlation analysis shows weak relationship between cost and rating (0.39)

## 📁 Project Structure
zomato-analysis/
├── zomato_banglore_dataset.ipynb
├── zomato.csv
└── README.md

## 🚀 How to Run
1. Clone this repository
2. Install required libraries: pip install pandas numpy matplotlib seaborn
3. Open zomato_banglore_dataset.ipynb in Jupyter Notebook
4. Run all cells
