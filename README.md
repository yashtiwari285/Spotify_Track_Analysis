# Spotify Tracks Analysis

A detailed analysis of Spotify tracks features and popularity. This project explores relationships between various audio markers—such as danceability, energy, and acousticness—and their impact on a track's popularity.

## Project Overview

The objective is to perform exploratory data analysis (EDA) on a dataset of 114,000 Spotify tracks to uncover patterns in music features across different genres and artists.

## Key Features

- **Data Cleaning:**
    - Removal of redundant index columns.
    - Handling of missing values.
    - Identification and removal of duplicate track entries.
- **Exploratory Data Analysis (EDA):**
    - Statistical summaries of popularity and audio features.
    - Distribution analysis for key metrics like danceability.
- **Visualizations:**
    - Histograms for feature distributions.
    - Boxplots for outlier detection.
    - Correlation heatmaps to identify relationships between audio features (e.g., energy vs. loudness).

## Dataset Summary

The dataset includes 114,000 tracks across 21 columns, including:
- **Metadata:** Track ID, Artists, Album Name, Track Name, Genre.
- **Audio Features:** Danceability, Energy, Key, Loudness, Speechiness, Acousticness, Instrumentalness, Liveness, Valence, Tempo.
- **Target Metric:** Popularity.

## Observations

- **Top Artists:** The Beatles, George Jones, and Stevie Wonder are among the most frequently occurring artists in this collection.
- **Correlations:** High correlation observed between energy and loudness.
- **Popularity Factors:** Trends between specific audio features and track popularity are examined through visual distributions.

## How to Use

1. **Install Dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
2. **Launch Analysis:**
   Open `data.ipynb` in your preferred Jupyter environment to see the full code and resulting visualizations.

---
*Created as part of a data insights study.*
