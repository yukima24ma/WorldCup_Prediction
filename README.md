# WorldCup_Prediction

Advanced Jupyter notebook project for predicting the 2026 FIFA World Cup using both supervised and unsupervised machine learning.

Main notebook:

- `world_cup_2026_match_predictor.ipynb`

Main outputs:

- `outputs/world_cup_2026_predictions.csv`
- `outputs/world_cup_2026_unsupervised_predictions.csv`
- `outputs/world_cup_2026_model_comparison.csv`
- `outputs/world_cup_2026_supervised_knockout.csv`
- `outputs/world_cup_2026_unsupervised_knockout.csv`
- `outputs/world_cup_2026_supervised_knockout_bracket.png`
- `outputs/world_cup_2026_unsupervised_knockout_bracket.png`

## Project Structure

- `data/raw/`: cached source data and optional manual match stats.
- `data/processed/`: cleaned training tables, rankings, team strength tables.
- `outputs/`: group-stage predictions, knockout simulations, and bracket images.

The notebook is designed to run top-to-bottom and cache public data locally.

## Data and Features

The project uses historical international match results from 1994 onward, 2026 World Cup fixtures, FIFA/Elo-style ranking signals, and rolling team form.

Core prediction features include:

- pre-match Elo rating difference
- FIFA rank difference or Elo-derived rank fallback
- recent points/form over rolling windows
- recent goals scored and conceded
- recent goal-difference trends
- home/away and neutral-site indicators
- host-country advantage
- World Cup / qualifier indicators

The notebook also supports detailed match-stat features through `data/raw/manual_match_stats.csv`, including:

- shots
- shots on target
- corners
- fouls
- offsides
- free kicks
- penalties
- yellow/red cards
- possession

Important: same-match stats are not used to predict that same match because that would leak future information. These stats only become valid pre-match features when supplied as historical rolling averages from past games. In the current run, the manual stats file is empty, so the detailed stat features were dropped as all-missing.

## Supervised Model

The supervised model trains directly on historical match outcomes:

- `Home Win`
- `Draw`
- `Away Win`

Models compared:

- Dummy baseline
- Logistic Regression
- Random Forest
- Hist Gradient Boosting
- XGBoost

Best selected model:

- `Random Forest`

The notebook selected Random Forest because it had the best log-loss score, meaning it produced the best probability quality among the tested models.

Latest test-set results:

| Model | Accuracy | Macro F1 | Log Loss |
|---|---:|---:|---:|
| Random Forest | 0.601 | 0.507 | 1.859 |
| Hist Gradient Boosting | 0.610 | 0.457 | 1.907 |
| XGBoost | 0.615 | 0.454 | 1.913 |
| Logistic Regression | 0.581 | 0.525 | 1.953 |
| Dummy Baseline | 0.476 | 0.215 | 25.426 |

Interpretation:

- Accuracy means the share of historical test matches where the predicted outcome class was correct.
- Log loss measures probability quality. Lower is better.
- The model predicts wins better than draws. Draws are the hardest class because football draws are noisy and less directly tied to team-strength gaps.

## Unsupervised Model

The unsupervised model does not train directly on `Home Win`, `Draw`, or `Away Win` labels.

Instead, it:

1. Builds one statistical profile per team from historical features.
2. Uses K-Means clustering to group teams by similar strength/profile.
3. Uses PCA to create a one-dimensional unsupervised strength score.
4. Predicts each matchup by comparing the two teams' strength scores.

The unsupervised model is useful for explaining team strength and team similarity. It is less direct than the supervised model because clustering does not naturally know what a "winner" is; the notebook converts strength-score differences into a match prediction afterward.

Current unsupervised profile:

- 323 team profiles
- 6 strength clusters
- 11 unsupervised team-profile features

## Heavily Relied-On Signals

The supervised model mainly relies on team-strength and recent-form differences, especially:

- Elo rating difference
- FIFA/rank difference
- rolling points difference
- rolling win/loss/form difference
- rolling goals scored/conceded difference
- host and neutral-site indicators

The unsupervised model mainly relies on:

- latest Elo strength
- ranking signals
- rolling recent team form
- rolling goal production/concession patterns
- public team-stat averages where available

Because the detailed manual stats file is currently empty, shots, corners, fouls, offsides, penalties, and free kicks are supported by the pipeline but are not yet heavily influencing the model.

## Key Findings

Group-stage predictions:

- Supervised model:
  - Home Win: 30
  - Away Win: 34
  - Draw: 8
- Unsupervised model:
  - Home Win: 37
  - Away Win: 26
  - Draw: 9

Knockout-stage projections:

- Supervised model champion: Portugal
- Unsupervised model champion: Spain

Projected finals:

- Supervised: Argentina vs Portugal, Portugal wins
- Unsupervised: Spain vs Argentina, Spain wins

The two models disagree because they answer slightly different questions:

- Supervised model: "Based on historical labeled matches, what outcome is most likely for this specific matchup?"
- Unsupervised model: "Which team appears stronger based on its statistical profile?"

This is why the supervised model is better for direct match-outcome prediction, while the unsupervised model is better for strength-ranking interpretation.

## Knockout Simulation Notes

The 2026 World Cup has a Round of 32, so the generated bracket is larger than a classic Round-of-16 bracket.

The notebook uses predicted group-stage results to create group standings. Since the model predicts outcomes but not exact scores, standings use:

- predicted points
- wins
- expected points / confidence
- team-strength tiebreakers

For third-place qualification slots such as `3A/B/C/D/F`, the notebook assigns the highest-ranked unused eligible third-place team. This is a deterministic approximation of FIFA's third-place allocation logic.

## Manual Match Stats

To add detailed historical stats, fill in:

- `data/raw/manual_match_stats.csv`

Expected columns include teams, date, score, shots, shots on target, corners, fouls, offsides, free kicks, penalties, cards, and possession.

After adding rows, rerun the notebook. The rolling detailed-stat features will automatically become available if enough historical rows are present.
