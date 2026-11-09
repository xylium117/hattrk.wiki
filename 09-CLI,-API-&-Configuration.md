# 26. Command-Line Interface

## 26.1 Interactive Match Simulator (`main.py`)

```bash
python main.py
```

**Menu-Driven Flow:**
```
════════════════════════════════════════════
HATTRIK — Spatial Football Simulator v1.0
════════════════════════════════════════════

1. Quick Match (Random Teams)
2. Custom Match (Select Teams)
3. League Season
4. Continental Season
5. Dynasty Mode (Multi-Season)
6. Load Custom Team
7. Settings
8. Exit

Select [1-8]:
```

**Match Display Modes:**
- **Full**: Every action, commentary, xG timeline
- **Highlights**: Goals, key chances, cards, subs only
- **Summary**: Final score, xG, possession, ratings
- **Headless**: No output (for piping)

```mermaid
flowchart TD
    A[main.py Entry] --> B[Parse CLI Args\n--mode, --home, --away]
    B --> C{Mode?}
    C -- Interactive --> D[Menu Loop]
    C -- Quick --> E[Random Fixture]
    C -- Custom --> F[Team Selection]
    D --> G[Setup Fixture\ngame setup]
    E --> G
    F --> G
    G --> H[Run Match\nfixture football]
    H --> I[Display Results\nper mode]
    I --> J[Save Scorecard?\nvariables/settings.txt]
    J -- Yes --> K[Write to\nscorecards/]
    J -- No --> L[Return to Menu]
```

## 26.2 Headless Monte Carlo Predictor (`predictor.py`)

```bash
# Basic prediction
python predictor.py --home "Arsenal" --away "Chelsea" --runs 1000

# With form & missing players
python predictor.py --home "Real Madrid" --away "Barcelona" --runs 1000 \
  --home-form WWWWW --away-form LLDDW \
  --home-missing "Courtois, Vinicius" --away-missing "Ter Stegen"

# JSON export for programmatic use
python predictor.py --home "Liverpool" --away "Man City" --runs 500 --json out.json

# League finish prediction
python predictor.py --league "Premier League" --runs 500

# Backtesting & optimization
python predictor.py --backtest
python predictor.py --optimize
```

**Output Format (Human):**
```
════════════════════════════════════════════
PREDICTION: Arsenal vs Chelsea (1000 sims)
════════════════════════════════════════════

1X2 PROBABILITIES:
  Home Win:  42.3%
  Draw:      27.1%
  Away Win:  30.6%

EXPECTED GOALS:
  Arsenal: 1.62 xG
  Chelsea: 1.28 xG

EXACT SCORE MATRIX (Top 10):
  1-0: 11.2%   2-1: 9.8%   1-1: 9.5%
  2-0: 8.7%   0-1: 6.4%   0-0: 5.8%
  3-1: 4.2%   2-2: 3.9%   1-2: 3.5%
  3-0: 3.1%

ASIAN HANDICAP:
  Home -0.5:  1.89 (42.3%)
  Home -1.0:  2.35 (31.2%)  Push: 11.1%
  Home -1.5:  3.12 (20.8%)

DERIVATIVES:
  Draw No Bet (Home):  1.58
  Double Chance (1X):  1.34
  Expected Points:     Arsenal 1.54, Chelsea 1.17
  Over 2.5: 1.92 (48.7%)
  BTTS:     1.78 (53.1%)

RPS (Validation): 0.174
```

**Output Format (JSON):**
```json
{
  "fixture": "Arsenal vs Chelsea",
  "runs": 1000,
  "probabilities": {
    "home_win": 0.423,
    "draw": 0.271,
    "away_win": 0.306
  },
  "expected_goals": {"home": 1.62, "away": 1.28},
  "exact_score": {"1-0": 0.112, "2-1": 0.098, ...},
  "asian_handicap": {
    "-0.5": {"home": 1.89, "away": 2.12},
    "-1.0": {"home": 2.35, "away": 1.68, "push": 0.111},
    "-1.5": {"home": 3.12, "away": 1.42}
  },
  "derivatives": {
    "dnb_home": 1.58,
    "dc_1x": 1.34,
    "xp_home": 1.54,
    "xp_away": 1.17,
    "over_2_5": 1.92,
    "btts": 1.78
  },
  "rps": 0.174
}
```

---

# 27. Python Programmatic API

## 27.1 Core API (`game.py`)

```python
import game

# Setup fixture
fixture = game.setup("Manchester City", "Liverpool")

# Access pre-match data
print(f"Home Elo: {fixture.home.elo}")
print(f"Away Elo: {fixture.away.elo}")
print(f"Home XI: {[p.name for p in fixture.home.xi]}")
print(f"Away XI: {[p.name for p in fixture.away.xi]}")

# Run match
fixture.football()

# Access results
print(f"Score: {fixture.home.name} {fixture.hgoals} - {fixture.vgoals} {fixture.away.name}")
print(f"xG: {fixture.home.xg:.2f} - {fixture.away.xg:.2f}")
print(f"Possession: {fixture.home.possession:.1f}% - {fixture.away.possession:.1f}%")

# Player ratings
for p in fixture.home.xi + fixture.away.xi:
    print(f"{p.name}: {p.rating:.2f}")

# Match events
for event in fixture.events:
    print(f"{event.minute}' {event.type}: {event.description}")

# xG timeline
for xg_event in fixture.xg_timeline:
    print(f"{xg_event.minute}' {xg_event.team} {xg_event.player}: {xg_event.xg:.3f}")
```

## 27.2 Predictor API (`predictor.py`)

```python
from predictor import Predictor

# Initialize
pred = Predictor()

# Single match prediction
result = pred.predict_match(
    home="Arsenal",
    away="Chelsea",
    runs=1000,
    home_form="WWDDW",
    away_form="LDDWW",
    home_missing=["Saka"],
    away_missing=["James"]
)

# Access derivative markets
print(result.probabilities)      # 1X2
print(result.exact_score)        # Scoreline matrix
print(result.asian_handicap)     # AH lines
print(result.derivatives)        # DNB, DC, xP, O/U, BTTS

# League prediction
league_result = pred.predict_league("Premier League", runs=500)
print(league_result.standings_projection)
print(league_result.champion_prob)
print(league_result.relegation_prob)
print(league_result.top4_prob)
```

## 27.3 League & Season API

```python
from league import League
from season import Season

# Simulate single league season
league = League("Premier League")
league.simulate_season()
print(league.table)

# Full continental season
season = Season()
season.simulate_continental()
print(season.ucl_winner)
print(season.uel_winner)
print(season.uecl_winner)
print(season.libertadores_winner)

# Dynasty mode (multi-season)
dynasty = Season()
dynasty.dynasty_mode(seasons=10)
# Tracks: Elo evolution, player development, transfers, manager changes
```

---

# 28. Configuration System

## 28.1 `variables/settings.txt`

```ini
# Display Settings
speed = 2                    # 0=headless, 1=fast, 2=normal, 3=slow, 4=very slow
show_xg_timeline = true      # Show xG events during match
show_ratings = true          # Show player ratings at FT
show_possession = true       # Show possession % at FT

# Match Rules
extra_time = true            # Enable ET in knockouts
penalties = true             # Enable penalties after ET
var_enabled = true           # VAR interventions
injuries_enabled = true      # Injury events

# Venue Overrides (optional)
# venue_override = "Custom Stadium, 60000"

# Scorecard Output
save_scorecards = true       # Write scorecards to disk
scorecard_format = "txt"     # txt, json, html
scorecard_dir = "scorecards"

# Prediction Defaults
default_runs = 1000
default_seed = 42
```

## 28.2 `variables/customteams.txt`

```ini
# Format: Name|Country|Elo|Stadium|Manager|Formation|Style|Risk|Subs|Adj|Press|Line
# Example custom club:
AFC Wellington|New Zealand|1450|Sky Stadium|Custom Manager|4-3-3|BALANCED|1.0|STANDARD|0.5|1.0|1.0
```

## 28.3 `customplayer.py` — Interactive Player Editor

```bash
python customplayer.py
```

**Features:**
- Create new players with full 18-attribute profiles
- Edit existing player attributes
- Assign to clubs
- Validate attribute ranges (1-20)
- Auto-calculate Elo contribution
- Export to `database.csv`

---

# 29. Output Artifacts

## 29.1 Match Scorecards (`scorecards/`)

```mermaid
---
config:
    treeView:
        rowIndent: 80
        lineThickness: 3
    themeVariables:
        treeView:
            labelColor: '#FFFFFF'
            lineColor: '#FFFFFF'
---
treeView-beta
    scorecards/
        2024-11-09_Arsenal_v_Chelsea.txt
        2024-11-09_Real_Madrid_v_Barcelona.txt
        UCL/
            2024-11-09_QF_Arsenal_v_Bayern.txt
            2024-11-09_SF_Real_Madrid_v_Bayern.txt
            2024-11-09_Final_Real_Madrid_v_Dortmund.txt
```

**Scorecard Content:**
- Full match events with timestamps
- xG timeline with shot locations
- Player ratings (6.0-8.5 calibrated)
- Team stats: possession, shots, passes, tackles, interceptions
- Tactical analysis: mentality shifts, formation changes
- Referee decisions, VAR reviews, injuries
- Weather, attendance, crowd factor

## 29.2 Season Results (`season_results.txt`)

```
SEASON 2024-25 COMPLETE
═══════════════════════════════════════════════════════════════

PREMIER LEAGUE
Champion: Manchester City (92 pts)
UCL: Man City, Arsenal, Liverpool, Chelsea
UEL: Tottenham, Aston Villa
UECL: West Ham
Relegated: Sheffield Utd, Burnley, Luton

LA LIGA
Champion: Real Madrid (90 pts)
UCL: Real Madrid, Barcelona, Atletico, Athletic
UEL: Real Sociedad, Villarreal
Relegated: Almeria, Granada, Cadiz

...

UEFA CHAMPIONS LEAGUE
Winner: Real Madrid
Runner-up: Bayern Munich
Final: Real Madrid 2-1 Bayern Munich (Wembley)

UEL Winner: Bayer Leverkusen
UECL Winner: Fiorentina
Libertadores Winner: Palmeiras

INDIVIDUAL AWARDS
Golden Boot: Erling Haaland (Man City) - 34 goals
Golden Glove: Alisson (Liverpool) - 18 clean sheets
Best Player: Kevin De Bruyne (Man City) - 7.94 avg
Young Player: Kobbie Mainoo (Man Utd) - 7.42 avg
```

---

# 30. Roadmap & Future Work

## 30.1 v1.1 — Enhanced Realism

| Feature | Status | Effort |
|---------|--------|--------|
| **Set-piece xG per routine** | Planned | Medium |
| **Player trait system** (poacher, playmaker, etc.) | Planned | Medium |
| **Dynamic weather mid-match** | Planned | Low |
| **Fatigue injury risk model** | Planned | Low |
| **Improved goalkeeper distribution** | In Progress | Medium |

## 30.2 v1.2 — Tactical Depth

| Feature | Status | Effort |
|---------|--------|--------|
| **Opposition-specific game plans** | Design | High |
| **In-match tactical instructions** (target man, exploit flank) | Design | High |
| **Manager press conference / media impact** | Research | Medium |
| **Youth academy simulation** | Design | High |

## 30.3 v2.0 — Platform Expansion

| Feature | Status | Effort |
|---------|--------|--------|
| **Web API service** (FastAPI) | Planned | High |
| **Real-time data ingestion** (live odds, lineups) | Research | High |
| **Interactive web dashboard** | Planned | High |
| **Multi-language support** | Planned | Medium |
| **Plugin architecture** for custom leagues | Design | Medium |

## 30.4 Technical Debt & Quality

| Item | Priority | Notes |
|------|----------|-------|
| **Type hint coverage** → 100% | High | MyPy strict mode |
| **Property-based testing** (Hypothesis) | Medium | Edge case discovery |
| **Fuzz testing** for parser robustness | Low | Security hardening |
| **Benchmark CI pipeline** | High | Prevent perf regression |
| **Documentation auto-generation** | Medium | From type hints + docstrings |

---

# 31. Contributing & Development

## 31.1 Development Setup

```bash
git clone https://github.com/xylium117/hattrk.git
cd hattrk
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt  # Currently empty — stdlib only!
python -m pytest tests -v
```

---

# 32. License & Citation

**License**: MIT License — See `LICENSE` file

**Citation**:
```bibtex
@software{hattrik2026,
  author = {Sarkar, Ayushman},
  title = {Hattrk: Spatial Football Match Simulation Engine and Probabilistic Prediction Suite},
  version = {1.0},
  year = {2026},
  url = {https://github.com/xylium117/hattrk}
}
```

---