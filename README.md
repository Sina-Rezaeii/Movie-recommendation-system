# Movie Recommendation System

This project is a Jupyter notebook for trying a few movie recommendation methods with the MovieLens data from the IBM Machine Learning with Python course.

The notebook includes:
- Content-Based Filtering
- User-Based Collaborative Filtering
- Hybrid recommendations
- Popularity-based recommendations
- A small offline evaluation

## Data

The notebook downloads `movies.csv` and `ratings.csv` into the `data` folder when they are not already there.

The ratings file is large, so the notebook uses 500 active users for the recommendation part. This keeps the user-item matrix smaller.

## Run

Use Python 3.9 or newer.

Install the libraries:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Movie_Recommendation_System.ipynb` and run the cells in order.

You need an internet connection the first time, so the dataset can be downloaded.
