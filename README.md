# Predicting Lichess puzzle difficulty

Rasmus Vider & Mihkel Tomson  
Introduction to Data Science, autumn 2026  
Project ID: E11

## Idea
We try to estimate how hard a Lichess puzzle is (Rating) from themes and solution length. Also looking which themes tend to be harder.

Data: https://database.lichess.org/#puzzles

## Files
- `puzzles_sample_100k.csv` — 100k puzzle sample
- `analysis.ipynb` — cleaning, models, plots
- `README.md` — this file

## How to run
1. Install: pandas, numpy, matplotlib, scikit-learn, jupyter
2. Put `puzzles_sample_100k.csv` in the same folder as the notebook
3. Open `analysis.ipynb` and run all cells

## Method
- filter unstable ratings
- features: n_moves, theme flags, has_opening_tags
- baseline = mean rating
- linear regression + random forest
- compare with MAE
- don't use NbPlays / Popularity as features