# WorldCup_Prediction

Advanced Jupyter notebook project for predicting 2026 FIFA World Cup match outcomes.

## Main file

- `world_cup_2026_match_predictor.ipynb`

## Folders

- `data/raw/`: cached downloaded pages/files and optional manual stats
- `data/processed/`: cleaned modeling tables
- `outputs/`: prediction CSV output

## Manual detailed stats fallback

The notebook creates `data/raw/manual_match_stats.csv` with the expected columns. Add rows there if you have match-level stats such as shots, corners, fouls, offsides, free kicks, penalties, cards, and possession.

Same-match stats are not used directly to predict the same match because that would leak future information. The model uses historical rolling averages only.
