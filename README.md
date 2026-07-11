# IPL 2022 — Exploratory Data Analysis (Capstone Project)

An exploratory data analysis (EDA) of the IPL 2022 season, covering match results, toss trends, player performance, and venue statistics using Python.

## Dataset

`IPL.csv` contains match-level data for the 2022 Indian Premier League season, with the following columns:

| Column | Description |
|---|---|
| `match_id` | Unique match identifier |
| `date` | Match date |
| `venue` | Stadium and city |
| `team1`, `team2` | Teams playing |
| `stage` | Tournament stage (e.g. Group) |
| `toss_winner`, `toss_decision` | Toss result and decision (Bat/Field) |
| `first_ings_score`, `first_ings_wkts` | First innings score and wickets |
| `second_ings_score`, `second_ings_wkts` | Second innings score and wickets |
| `match_winner` | Winning team |
| `won_by` | Runs or Wickets |
| `margin` | Margin of victory |
| `player_of_the_match` | Player of the match award |
| `top_scorer`, `highscore` | Top scorer and their score |
| `best_bowling`, `best_bowling_figure` | Best bowler and figures |

## Analysis Covered

- Most matches won by team
- Toss decision trends (bat vs field)
- Impact of winning the toss on winning the match
- How matches are won (by runs vs by wickets)
- Top "Player of the Match" award winners
- Top run scorers
- Top wicket takers
- Most-used venues
- Custom insights: highest winning margin, highest individual score, best bowling figures

## Tech Stack

- Python 3
- pandas, numpy — data manipulation
- matplotlib, seaborn — visualization
- Jupyter Notebook

## How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/Akshaybagde12/ipl_2022_capstone_project.git
   cd ipl-2022-capstone-project
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook IPL_capstone_project.ipynb
   ```

## Project Structure

```
.
├── IPL.csv                       # Raw dataset
├── IPL_capstone_project.ipynb    # EDA notebook
├── requirements.txt              # Python dependencies
└── README.md
```

## Author

Feel free to reach out with feedback or suggestions!
