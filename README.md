# Spotify Recommendation System

This project builds a content-based music recommendation system 
using Spotify audio features.

The system recommends similar songs based on numerical audio 
characteristics such as danceability, energy, tempo, valence, 
acousticness and loudness.

---

## Problem Statement

The goal is to recommend songs similar to a given input track 
based purely on audio feature similarity rather than popularity 
or lyrics.

---

## Approach

1. Selected numerical audio features.
2. Standardized features using StandardScaler.
3. Used cosine similarity to measure similarity between songs.
4. Computed similarity dynamically to avoid memory-heavy full matrices.
5. Returned top recommendations along with similarity scores.

---

## Dataset

The dataset used for this project is publicly available on Kaggle:

Spotify Tracks Dataset  
https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

Note: The CSV file is not included in this repository due to size constraints.

## Technologies Used

- Python
- Pandas
- NumPy
- scikit-learn
- Jupyter Notebook

---

## Example Usage

```python
recommend("night dancer", df, scaled_features)
```

---

## Key Features

- Case-insensitive song matching
- Special character handling
- Duplicate recommendation removal
- Memory-efficient similarity computation

---

## Future Improvements

- Convert into a Flask web application
- Add genre-based filtering
- Include popularity weighting
- Improve recommendation diversity
