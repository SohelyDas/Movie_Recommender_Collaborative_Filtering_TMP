# Movie Recommendation System Using Collaborative Filtering

## Project Overview

A personalized movie recommendation system developed
using Collaborative Filtering and Truncated Singular
Value Decomposition (SVD).

This project is part of The Manhattan Project
Data Science Masterclass.

## Problem Statement

Predict unobserved user ratings and generate personalized
movie recommendations by learning latent patterns from
historical user-movie interactions.

## Dataset

Original dataset: Movie_Ratings.xlsx

The workbook contains movies, users and ratings worksheets.

- Users with rating history: 943
- Rated movies: 1,682
- Cleaned rating records: 100,000
- Matrix sparsity: 93.70%

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

## Project Workflow

1. Data understanding
2. Data cleaning
3. Exploratory data analysis
4. User-item matrix construction
5. Mean centering and sparse matrix representation
6. Train-validation-test splitting
7. Truncated SVD baseline
8. Hyperparameter tuning
9. Dimensionality reduction
10. Model evaluation
11. Personalized recommendations
12. Cold-start handling

## Model Performance

| Metric | Result |
|---|---:|
| Optimal SVD Components | 10 |
| User Mean Baseline RMSE | 1.0464 |
| Two-Component SVD RMSE | 0.9985 |
| Optimized SVD RMSE | 0.9858 |
| Optimized SVD MAE | 0.7804 |
| Dimensionality Reduction | 99.39% |
| Precision@10 | 0.1254 |
| Recall@10 | 0.1486 |
| Hit Rate@10 | 0.5960 |

## Key Features

- Personalized Top-N movie recommendations
- Hyperparameter-optimized Truncated SVD
- Existing-user recommendations
- New-user latent factor estimation
- Popularity-based cold-start fallback
- Rating prediction and ranking evaluation

## Repository Structure

- Movie_Ratings.xlsx
- Movie_Recommender_Collaborative_Filtering.ipynb
- README.md
- visualizations/
- results/

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab.
3. Upload Movie_Ratings.xlsx.
4. Run all notebook cells sequentially.
5. Explore the generated movie recommendations.

## Limitations

The model relies on historical interactions and may
experience cold-start challenges for unseen movies.
Offline metrics do not establish production performance.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology

## Academic Project

The Manhattan Project - Data Science Masterclass
