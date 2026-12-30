# What makes a Spotify song popular?

I looked at about 32,800 playlist entries from Spotify and asked which features of a song go together with its popularity: how it sounds, its genre, or when it came out.

## What I found

- **Sound alone says little.** Energy, speechiness, length and the other audio features are weak predictors.
- **Genre and release year matter together.** In most genres, newer songs are more popular. **Rock is the exception:** older rock songs are more popular than newer ones.
- **The pattern held up in cross-validation**, where the model with genre × year beat both a simpler model and one that used every feature.

![Popularity by release year, one panel per genre](images/year_vs_popularity_by_genre.png)

*Each dot is a song in a playlist. Popularity is on a logit scale, so higher means more popular. The line in the rock panel is the only one going down.*

## How I did it

1. **[Explore](01_eda.ipynb):** distributions, relationships between variables, and patterns within each genre
2. **[Model](02_modeling.ipynb):** six linear regression models, from an intercept-only baseline to interactions and a nonlinear term. Then 5-fold cross-validation of the best one against a simpler and a bigger model

## What to keep in mind

- **The best model explains about 8% of the variation in popularity.** Most of what makes a song popular isn't in this data, such as the artist's fame, marketing or social media.
- **These are associations, not causes.**
- **Only songs that were in playlists are included.** The old rock songs here may be mostly the hits that lasted.
- **Some songs repeat**, because one song can be in several playlists: 28,356 different songs in 32,833 rows.
- **Popularity is a snapshot** from early 2020.

## Data

[Spotify Songs](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-01-21) from TidyTuesday. The notebooks load it from the web, so there is nothing to download.

## Run it

```
pip install -r requirements.txt
jupyter lab
```

Final project for Data Centric Computing (CMPINF 2100), MS in Data Science, University of Pittsburgh, summer 2026.
