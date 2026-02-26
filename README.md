# ProphitBet — Soccer Bets Predictor

ProphitBet is a Machine Learning Soccer Bet prediction desktop application. The name combines "Profit" and "Prophet". It analyzes team form with visualizations, computes statistics from previous matches of a selected league, and predicts match outcomes using Neural Networks and Random Forests.

Data is sourced from [football-data.co.uk](https://www.football-data.co.uk/). Upcoming fixtures can be parsed from [Footystats](https://footystats.org/). Trained models are auto-saved and can be reloaded on the next run. **An internet connection is required to download league data.**

---

## Screenshots

| Main Window | Correlation Analysis |
|---|---|
| ![gui](screenshots/stats.png) | ![correlation](screenshots/correlations.png) |

| Feature Importance | Class Distribution |
|---|---|
| ![importance](screenshots/importance.png) | ![targets](screenshots/targets.png) |

---

## Features

### League Statistics
For each league the app computes 16 statistical features per match (8 for home team, 8 for away team):

| Column | Description |
|--------|-------------|
| HW | Last N wins of the home team at home |
| HL | Last N losses of the home team at home |
| HGF | Goals scored by home team in last N home matches |
| HGA | Goals conceded by home team in last N home matches |
| HGD-W | Wins with ≥ G goal difference at home (last N) |
| HGD-L | Losses with ≥ G goal difference at home (last N) |
| HW% | Total home win rate since league start |
| HD% | Total home draw rate since league start |
| AW / AL / AGF / AGA / AGD-W / AGD-L / AW% / AD% | Same metrics for the away team |

### Analysis Tools
- **Correlation Heatmap** — identify collinear features
- **Feature Importance** — 4 methods: Ensemble Learning, Variance Analysis, Univariate Analysis, Recursive Feature Elimination
- **Class Distribution** — detect class imbalance that may bias the model

### Models
- **Neural Network** — fully connected network with Batch Normalization, GELU activation, and optional odds noise injection
- **Random Forest** — sklearn classifier with optional probability calibration

### Prediction
- **Single match prediction** — select teams and enter bookmaker odds
- **Fixture parsing** — batch-predict upcoming matches parsed from a downloaded Footystats HTML page; export results to CSV

---

## Supported Leagues

13 leagues are included out of the box (downloaded from football-data.co.uk):

- Premier League (England)
- Premiership (Scotland)
- Bundesliga I (Germany)
- Serie A (Italy)
- La Liga (Spain)
- Ligue I (France)
- Eredivisie (Netherlands)
- Jupiler Pro League (Belgium)
- Liga I (Portugal)
- Super Lig (Turkey)
- Super League (Greece)
- Serie A (Brazil)
- Allsvenskan (Sweden)

### Adding a Custom League
Edit `database/leagues.csv` and add a row with these columns:

| Column | Example |
|--------|---------|
| Country | Russia |
| League Name | Premier League |
| Base Url | https://www.football-data.co.uk/new/RUS.csv |
| Year Start | 2015 |
| League Type | `extra` |
| Fixtures Url | https://footystats.org/russia/russian-premier-league |

---

## Requirements

| Library | Install |
|---------|---------|
| Python 3.9+ | https://www.python.org/ |
| NumPy | `pip install numpy` |
| Pandas | `pip install pandas` |
| Matplotlib | `pip install matplotlib` |
| Seaborn | `pip install seaborn` |
| Scikit-Learn | `pip install scikit-learn` |
| XGBoost | `pip install xgboost` |
| TensorFlow | `pip install tensorflow` |
| TensorFlow-Addons | `pip install tensorflow-addons` |
| jellyfish | `pip install jellyfish` |

---

## Installation & Running

```bash
# 1. Clone the repository
git clone https://github.com/YHHuan/Prophit_Soccer_Betting.git
cd Prophit_Soccer_Betting

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow tensorflow-addons jellyfish

# 3. Run the application
python main.py
```

Runs on both **Windows** and **Linux**.

---

## Project Structure

```
ProphitBet/
├── main.py                   # Entry point
├── variables.py              # Global path constants
├── database/
│   ├── entities/             # League and config data classes
│   ├── network/              # Data download (football-data API)
│   ├── preprocessing/        # Feature engineering & statistics
│   ├── repositories/         # Repository pattern for data management
│   └── reader.py             # CSV league reader
├── models/
│   ├── model.py              # Abstract base model
│   ├── neuralnet/nn.py       # Fully connected neural network (TensorFlow)
│   └── randomforest/rf.py    # Random forest classifier (sklearn)
├── analysis/features/        # Feature analysis (correlation, importance, classes)
├── filters/                  # Evaluation filtering by odds range
├── fixtures/                 # HTML fixture parser & team name matching
├── gui/
│   ├── main/window.py        # Main application window
│   ├── analysis/             # Analysis plot windows
│   └── dialogs/              # League, model, and task dialogs
└── screenshots/              # UI screenshots
```

---

## Bug Fixes (this fork)

The following bugs from the original codebase have been corrected:

| File | Bug | Fix |
|------|-----|-----|
| `database/repositories/repository.py` | `shutil.rmtree('checkpoint_path')` used a string literal instead of the variable, so checkpoints were never deleted | Changed to `shutil.rmtree(checkpoint_path)` |
| `gui/dialogs/model.py` | `odd_x` and `odd_2` parameters were swapped in the prediction call, producing wrong match predictions | Swapped back to correct order |
| `gui/dialogs/model.py` | Layer validation used `== list` comparison which always returns `False`, so invalid input was never caught | Changed to `isinstance(..., list)` |
| `database/network/footballdata/api.py` | `df[df['HG'].isna()] = 0` set entire matching rows to 0, corrupting all columns | Changed to `df['HG'] = df['HG'].fillna(0)` |
| `database/entities/leagues.py` | `range(..., date.today().year)` excluded the current season from downloads | Changed to `date.today().year + 1` |
| `models/randomforest/rf.py` | Calibrated RF model was built with a fresh `RandomForestClassifier(n_jobs=-1)`, silently discarding the `n_estimators` setting | Passed `n_estimators` to the inner classifier |
| `gui/analysis/classes.py` | Class distribution window had the title "Correlations Plot" | Corrected to "Class Distribution Plot" |

---

## License

This project is based on [ProphitBet-Soccer-Bets-Predictor](https://github.com/kochlisGit/ProphitBet-Soccer-Bets-Predictor) by kochlisGit.
