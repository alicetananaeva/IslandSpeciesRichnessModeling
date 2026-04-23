# Island species richness — regression trees and Random Forest

Portfolio project: a reproducible analysis of global island **species richness** using:

- a baseline **species–area relationship** model (power-law)
- a **CART regression tree** (DecisionTreeRegressor)
- a **Random Forest** regression model

**Notebook:** `island_species_richness_regression_trees.ipynb`  

## Summary

This project compares classic parametric modeling of the species–area relationship with non-parametric tree-based models that can capture nonlinearities and interactions among biophysical predictors.

## Key findings (high level)

- A nonlinear power-law model provided a useful baseline but had limited held-out performance (testing R² = 0.252).
- The CART model substantially improved predictive performance (testing R² = 0.774).
- Random Forest achieved the strongest held-out performance in this analysis (testing R² = 0.905).
- Feature importance in the Random Forest model suggested that island area remained the dominant predictor, with elevation, temperature, and precipitation contributing additional signal.

## Project structure / what to look at first

- **Start here**: `island_species_richness_regression_trees.ipynb` — full analysis with preprocessing, model fitting, evaluation, and figures.
- **Environment**: `requirements.txt` — Python dependencies for rerunning the notebook.

## Data availability

The original dataset is **not** distributed with this repository.

## Data input

Expected local input file (place in the repository root unless you change the path in the notebook):

- `sd01.csv`

Expected key fields include:

- `SR_EST` (species richness outcome)
- `Area`, `Elev`, `Temp`, `Prec`, `Dist` (core predictors used in models)

## How to run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open `island_species_richness_regression_trees.ipynb`.

## Reproducibility notes

- The notebook avoids absolute paths and is intended to run from the repository root.
- Any randomness is controlled via `random_state`.

## License

Shared for portfolio purposes. Please check the dataset source terms before redistributing `sd01.csv`.
