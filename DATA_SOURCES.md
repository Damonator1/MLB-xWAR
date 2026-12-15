# Data sources and reproduction

The original analysis uses season-level MLB batting and player value data from [FanGraphs](https://www.fangraphs.com/leaders/major-league) and [Baseball Savant](https://baseballsavant.mlb.com/). Raw exports are not included because redistribution permissions have not been verified. Obtain data directly from the providers under their applicable terms.

## Required local files
Place the following original-format CSVs in the same directory as `xWAR_Analysis.ipynb`.

| Filename | Source / content |
|---|---|
| 2021-2025 All Data.csv | FanGraphs batting, plate discipline and WAR components |
| 2021-2025 Statcast Batted Ball Data.csv | Baseball Savant batted-ball direction |
| 2021-2025 Other Statcast Stats.csv | Baseball Savant additional statistics including sprint speed |
| 2026 All Data.csv | FanGraphs testing-season batting and value statistics |
| 2026 Statcast Batted Ball Data.csv | Baseball Savant testing-season direction |
| 2026 Other Statcast Stats.csv | Baseball Savant testing-season additional statistics |

Sources: [batted-ball profile](https://baseballsavant.mlb.com/leaderboard/batted-ball), [sprint speed](https://baseballsavant.mlb.com/leaderboard/sprint_speed), [WAR documentation](https://library.fangraphs.com/misc/war/).

The original exports use a 200 PA minimum for the FanGraphs player sample. The notebook joins `MLBAMID` and `Season` with the corresponding Savant `id` or `player_id` and `year` fields. Exact original export settings and snapshot dates were not recorded in a separate manifest; refreshed exports may differ. Column names must match the notebook. The CSV files are ignored by Git, including the generated leaderboards.

## Setup
From the repository directory with Python installed:

```sh
python -m pip install -r requirements.txt
python -m notebook xWAR_Analysis.ipynb
```

Restart the kernel and run all cells. The final cell writes two leaderboard CSVs locally. Keep those files local unless redistribution is permitted. The requirements describe the portfolio preparation environment rather than the exact original course environment.
