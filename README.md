# Week-13-assignment
# Preprocessing Data Mushrooms Dataset

This repository contains the notebook **`Preprocessing Data Mushrooms Dataset.ipynb`**, which prepares a clean, modeling-ready slice of the classic **UCI Mushrooms** dataset for downstream scikit-learn work.

## Overview
I keep the target (*edible vs. poisonous*) and two categorical predictors (**odor**, **spore print color**), map the single-letter codes to human-readable labels, then encode to numerics for simple baselines and later one-hot modeling. I also include quick EDA bar charts, crosstabs, encoded scatter.

## Data
- UCI dataset page: https://archive.ics.uci.edu/ml/datasets/Mushroom  
- Raw data (CSV-like, no header):  
  https://archive.ics.uci.edu/ml/machine-learning-databases/mushroom/agaricus-lepiota.data  
- Names / data dictionary:  
  https://archive.ics.uci.edu/ml/machine-learning-databases/mushroom/agaricus-lepiota.names

## Columns used (in this notebook)
- **edibility** (target) — mapped from `class` (`e` = edible, `p` = poisonous)
- **odor** — mapped from single-letter code (e.g., `a`→almond, `p`→pungent)
- **spore_print_color** — mapped from single-letter code (e.g., `k`→black, `w`→white)

## Workflow (as implemented in the notebook)
1. **Load** raw file and apply official column names.  
2. **Subset** to `class`, `odor`, `spore-print-color`; rename to `edibility`, `odor`, `spore_print_color`.  
3. **Map codes → labels** for interpretability (per UCI names file).  
4. **Encode numerics**:
   - `is_poisonous` (0/1)  
   - `odor_code`, `spore_code` (category codes; one-hot can be done in the modeling notebook)
5. **EDA**:
   - Bar charts for `edibility`, `odor`, `spore_print_color`  
   - Row-normalized crosstabs showing **poisonous share** by `odor` and by `spore_print_color`  
   - Encoded scatter (`is_poisonous` vs. `odor_code` / `spore_code`) for a quick separability check
  
6. ** Based on the exploratory data analysis**:

**Odor**: The feature with the greatest potential of being a predictor for mushroom edibility appear to be odor. The scatterplot is indicative of separation associated with the many types of odor that created separation with edible and poisonous mushrooms. The edible mushrooms were associated with odor values 0, 1, and 6. The poisonous mushrooms were strongly associated with odor values 2, 3, 4, 5, 7, and 8.

**Cap Color**: The feature for cap color shows overlap with edible and poisonous mushrooms in every color type. There were edible mushrooms and poisonous mushrooms in every cap color type of mushrooms. Therefore, this feature is likely not independently discriminating on its own.

**Overall Assessment**: Clearly, odor is the strongest predictor of mushroom edibility with obvious separation patterns. When used in conjunction, the cap color feature may add some additional information and, again cap color lacked reliability as a stand-alone naturally-occurring predictor. In summary, an ML model using odor is likely going to be highly accurate, and cap color may be useful in some edge cases.
