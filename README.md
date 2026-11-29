# Predicting League of Legends Game Outcomes

## About

This is my portfolio for Data Science & Machine Learning. It predicts the winner of professional League of Legends games using only what is known before the game starts: the teams' past results, the side they play on and the champions they pick. The project follows CRISP-DM.

The final model is a logistic regression, trained on 2017-2024 and tested on 5,710 games from 2025-2026.

- It got 62.4% of the test games right. Always picking blue gets 54.0%, and picking the team with the better record gets 60.8%.
- The draft adds about 1 percentage point, so team strength matters much more.
- Blue side won 53.5% of games from 2016 to 2026, and more than half in every year.
- On average, 6.2 of the ten most picked champions stay the same from one patch to the next, but only 2.9 after five patches.
- Game length couldn't be predicted from the draft.

## Files

- `FilipRaguz_final.ipynb`: the final portfolio
- `FilipRaguz_draft.ipynb`: a draft model
- `FilipRaguz_portfolio.odt`: the portfolio specification
- `data/`: the games and tournaments tables
- `figures/`: charts from the draft
- `requirements.txt`: the Python libraries and their versions

## How to run it

The notebook was made with Python 3.15. From this folder:

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab FilipRaguz_final.ipynb
```

## Why I chose these technologies

**Python and Jupyter**: We used both in class. Python has libraries for every step of this project, and a notebook keeps the code, the results and the explanations in one place.

**pandas and NumPy**: The data is made of tables, and pandas can filter, join and group them in a few lines. My specification planned to load the data with the Hugging Face `datasets` library, but pandas reads the files directly, so the extra library wasn't needed. NumPy is used for the calculations.

**Parquet**: The dataset already comes in this format. It's compressed (138,402 games take up 8.8 MB), it keeps the column types, and it can store the picks and bans as lists, which a CSV file can't do directly. A database wasn't needed, because the data is only read and it fits in memory.

**Logistic regression**: The outcome is yes or no, and the model gives a probability that can be explained through its coefficients. A caster needs both.

**Decision tree and random forest**: The tree was added to see if asking a series of questions works better than a formula. The random forest was added because a single tree overfits easily.

**Linear regression**: Used for game length, because it's a number instead of a yes or no.

**statsmodels and scikit-learn**: statsmodels gives the coefficient table with p-values, so it's used for the two regressions. scikit-learn is used for the decision tree and random forest.

**SciPy**: Used for the binomial and chi-square tests.

**matplotlib**: Draws the charts inside the notebook and works directly with pandas.

**Git and GitHub**: Keeps a backup and a history of the project.

## Sources

The dataset is [lol-esports-matches](https://huggingface.co/datasets/gptilt/lol-esports-matches) by GPTilt, built from [Leaguepedia](https://lol.fandom.com) and licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The files in `data/` keep that licence. All other sources are listed at the end of the notebook.
