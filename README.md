# Delivery Delays, Customer Satisfaction, and Freight Cost

An applied statistical analysis of the **Olist Brazilian E-Commerce** dataset: exploring how delivery delays impact customer review scores and analyzing the relationship between freight cost, package attributes, distance, and customer experience.

## Project Overview

This repository contains Python analysis (Google Colab / Jupyter) and SQL queries focused on logistics performance and customer satisfaction metrics on a real-world e-commerce dataset.

Key Research Questions:

* **RQ1 (Delays & Ratings):** How does actual delivery delay relative to the estimated delivery date affect customer ratings (`review_score`)?
* **RQ2 (Freight Cost Drivers):** What drives shipping cost (`freight_value`) more strongly — product weight/dimensions or the distance between seller and buyer?
* **RQ3 (Regional Differences):** Are there statistically significant differences in delivery times and late-delivery rates across states/regions?

## Dataset

This project uses the public **Olist Brazilian E-Commerce** dataset from Kaggle:

* Source: `olistbr/brazilian-ecommerce`
* Data is loaded automatically in the notebook using `kagglehub`. Raw CSV files are not stored in this repository due to GitHub file size limits.

## Tech Stack

* **Python:** `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`
* **SQL:** queries for data preparation and aggregation (`queries.sql`)
* **Environment:** Google Colab / Jupyter Notebook
* **Data Loading:** `kagglehub`

## Repository Structure

```text
├── Delivery-Delays-Customer-Satisfaction-and-Freight-Cost.ipynb   # Main notebook with analysis and visualizations
├── queries.sql                                                    # SQL queries (if added separately)
└── README.md                                                      # Project documentation
```

## How to Run

1. Open the `.ipynb` file in **Google Colab** (or locally in Jupyter Notebook).
2. Install required packages if they are not already available:
   ```bash
   pip install kagglehub pandas numpy scipy matplotlib seaborn
   ```
3. Run the cells in order — the dataset will be downloaded automatically via `kagglehub`.

*Author: [Shambilova](https://github.com/Shambilova)*
