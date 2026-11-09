# Hattrk Wiki

**Hattrk** is an open-source, high-performance spatial football match simulation engine and probabilistic sports analytics suite. Designed to bridge the divide between coarse statistical regression models and heavyweight 3D physics engines, Hattrk simulates professional association football matches through a discrete-space continuous-time formulation grounded in an **18-Zone Tactical Pitch Grid**, a **4-Phase Micro-Possession State Machine**, and a **Biomechanical Stamina Degradation Framework**.

Rather than relying on ungrounded heuristic rolls or linear dice rolls, every match event in Hattrk is derived from spatial coordinates, pitch control surfaces, passing lane geometry, goalkeeper analytical profiles, and dynamic manager tactical mentalities. The simulation architecture reproduces the macro- and micro-statistical topology of top-flight European football (UEFA Champions League, English Premier League, and La Liga), generating an average of **893 completed passes per match at 88.3% accuracy**, **2.74 goals per match**, and **2.70 total Expected Goals ($xG$)**, with a goals-to-$xG$ divergence of just **0.04**.

Coupled with the simulation engine is a **Headless Monte Carlo Ensemble Predictor** (`predictor.py`) capable of running 500 to 1,000 complete match simulations per second. Anchored by a **444-Club Bradley-Terry Elo Prior**, rolling 5-game form momentum curves (`WWDDL`), tactical philosophy friction matrices, and squad absence penalties, Hattrk outputs calibrated full-market derivative pricing—including 1X2 probabilities, exact scoreline density matrices, Asian Handicaps (-0.5, -1.0, -1.5 with push mechanics), Draw No Bet (DNB), Double Chance, and Expected Points ($xP$)—achieving an empirical **Ranked Probability Score (RPS) of 0.174**, significantly outperforming standard commercial bookmaker benchmarks.

## Quick Navigation

### Architecture
- [Overview](architecture/overview.md) — High-level data flow and module responsibilities
- [Data Layer](architecture/data-layer.md) — Elo ratings, form, absences, tactical profiles
- [Spatial Grid](architecture/spatial-grid.md) — 18-zone pitch discretization and passing lanes
- [Possession Engine](architecture/possession-engine.md) — 4-phase micro-possession state machine
- [Game-State AI](architecture/gamestate-ai.md) — Dynamic urgency and 5 tactical mentalities
- [Matchday Physics](architecture/matchday-physics.md) — Set pieces, referees, VAR, weather

### Algorithms
- [xG Calibration](algorithms/xg-calibration.md) — Opta-calibrated expected goals
- [Stamina Decay](algorithms/stamina-decay.md) — Biomechanical fatigue modeling
- [Elo & Bradley-Terry](algorithms/elo-bradley-terry.md) — Win probability and goal diff anchor
- [Asian Handicap](algorithms/asian-handicap.md) — Derivative markets and push settlement
- [RPS & Brier](algorithms/rps-brier.md) — Probabilistic scoring metrics

### Modules
- [grid.py](modules/grid.md) — 18-zone geometry and spatial coordinates
- [possession.py](modules/possession.md) — 4-phase flow, shot-blocking, GK resistance
- [gamestate.py](modules/gamestate.md) — Urgency calculation and mentalities
- [engine.py](modules/engine.md) — Match orchestration, coach AI, stoppage time
- [predictor.py](modules/predictor.md) — Monte Carlo ensemble, derivative markets
- [elo.py](modules/elo.md) — 444-club database, form parser
- [tactics.py](modules/tactics.md) — Formations, fluidity, manager profiles
- [league.py](modules/league.md) — Domestic double round-robin
- [season.py](modules/season.md) — Continental cups, dynasty simulator
- [matchday.py](modules/matchday.md) — Set pieces, referee profiles, weather
- [game.py](modules/game.md) — Fixture setup, XI selection

### CLI Reference
- [main.py](cli/main.md) — Interactive match simulator
- [predictor.py](cli/predictor.md) — Headless Monte Carlo prediction
- [API Usage](cli/api.md) — Programmatic Python interface

### Testing
- [Test Suite](testing/test-suite.md) — 59 tests structure and execution
- [Realism Validation](testing/realism-validation.md) — Statistical calibration benchmarks

### Data Assets
- [Player Database](data-assets/player-database.md) — 18,000+ players, 18 attributes
- [Clubs & Leagues](data-assets/clubs-leagues.md) — 745 clubs, 65 leagues
- [Managers](data-assets/managers.md) — 444 manager profiles
- [Stadiums](data-assets/stadiums.md) — Venues with crowd pressure modeling

---

## Quick Start

```bash
# Run a match interactively
python main.py

# Headless prediction (1000 simulations)
python predictor.py --home "Arsenal" --away "Chelsea" --runs 1000

# With form, missing players, JSON export
python predictor.py --home "Real Madrid" --away "Barcelona" --runs 1000 \
  --home-form WWWWW --away-form LLDDW \
  --home-missing "Courtois, Vinicius" --json out.json

# Run full test suite
python -m pytest tests -v
```

## Key Metrics

| Metric | Target | Achieved |
|--------|--------|----------|
| RPS (Ranked Probability Score) | ≤ 0.186 | 0.174 |
| Defender Block Rate | 30-35% | Calibrated |
| Headless Speed | — | ~1ms/match |
| Memory Usage | — | < 45 MB |

## Code Standards

- **Zero comments/docstrings** — Enforced by tests; code is self-documenting via clear naming
- **Type hints** — Used throughout for clarity
- **Modular architecture** — Clear separation of concerns across modules