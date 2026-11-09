**Hattrk** — Spatial Football Match Simulation Engine & Probabilistic Prediction Suite

---

## Wiki Navigation

| Page | Title | Description |
|------|-------|-------------|
| **1** | [Architecture Overview](https://github.com/xylium117/hattrk/wiki/01-Architecture-Overview) | System overview, data flow, module responsibilities, design principles |
| **2** | [Spatial Grid & Possession](https://github.com/xylium117/hattrk/wiki/02-Spatial-Grid-&-Possession) | 18-zone pitch discretization, 4-phase state machine, xG calibration |
| **3** | [Game‐State AI & Stamina](https://github.com/xylium117/hattrk/wiki/03-Game%E2%80%90State-AI-&-Stamina) | Dynamic urgency, 5 mentalities, coach AI, match orchestration |
| **4** | [Calibration & Matchday](https://github.com/xylium117/hattrk/wiki/04-Calibration-&-Matchday) | Bradley-Terry Elo, formations, manager profiles, XI selection |
| **5** | [Managers, Tactics & Elo](https://github.com/xylium117/hattrk/wiki/05-Managers,-Tactics-&-Elo) | Form parsing, tactical friction, Bradley-Terry, goal diff anchor |
| **6** | [Monte Carlo Predictor](https://github.com/xylium117/hattrk/wiki/06-Monte-Carlo-Predictor) | Headless ensemble, exact scores, Asian Handicap, DNB, DC, xP, RPS |
| **7** | [League & Season Simulation](https://github.com/xylium117/hattrk/wiki/07-League-&-Season-Simulation) | Domestic leagues, continental cups (UCL/UEL), dynasty mode |
| **8** | [Data Assets, Testing & Performance](https://github.com/xylium117/hattrk/wiki/08-Data-Assets,-Testing-&-Performance) | Player database, test suite, deterministic seeds, profiling, scaling |
| **9** | [CLI, API, & Configuration](https://github.com/xylium117/hattrk/wiki/09-CLI,-API-&-Configuration) | main.py, predictor.py, Python API, settings.txt, custom teams |

---

## Quick Start

```bash
# Interactive match simulator
python main.py

# Headless Monte Carlo prediction (1000 sims)
python predictor.py --home "Arsenal" --away "Chelsea" --runs 1000

# With form, missing players, JSON export
python predictor.py --home "Real Madrid" --away "Barcelona" --runs 1000 \
  --home-form WWWWW --away-form LLDDW \
  --home-missing "Courtois, Vinicius" --json out.json

# League finish prediction
python predictor.py --league "Premier League" --runs 500
```

```python
# Python API
import game
fixture = game.setup("Manchester City", "Liverpool")
fixture.football()
print(f"Score: {fixture.home.name} {fixture.hgoals} - {fixture.vgoals} {fixture.away.name}")
print(f"xG: {fixture.home.xg:.2f} - {fixture.away.xg:.2f}")
```

---

## Key Metrics

| Metric | Value | Target |
|--------|-------|--------|
| **RPS (1X2)** | 0.174 | ≤ 0.186 |
| **Brier Score** | 0.189 | — |
| **Log Loss** | 0.981 | — |
| **Headless Speed** | ~1ms/match | < 2ms |
| **Memory** | < 45 MB | < 50 MB |
| **Goals/Match** | 2.74 | ~2.70 |
| **xG/Match** | 2.70 | ~2.70 |
| **Pass Accuracy** | 88.3% | ~88% |

---