**Version:** 1.0  
**Date:** November 2024  
**Repository:** https://github.com/xylium117/hattrk  

---

## Abstract

**Hattrk** is a production-grade spatial football match simulation engine and probabilistic forecasting suite that bridges the divide between coarse statistical regression models and heavyweight 3D physics engines. The system simulates professional association football matches through a discrete-space continuous-time formulation grounded in three core pillars:

1. **18-Zone Tactical Pitch Grid** (`grid.py`) — A discrete 18-zone pitch discretization (3 vertical thirds × 6 horizontal channels) with continuous coordinate vectors, positional anchors, dynamic roaming (±1 zone), and Bresenham-style passing lane traversal with interception cones.

2. **4-Phase Micro-Possession State Machine** (`possession.py`) — Build-up → Progression → Final Third → Transition, executing 2–4 micro-ticks per match minute (750–950 passes/match at 88% accuracy), with Opta-calibrated Expected Goals ($xG$), defender shot-blocking physics (30–35% block rate), and goalkeeper resistance matrices.

3. **Biomechanical Stamina Degradation Framework** (`possession.py`) — Non-linear aerobic decay: $\Delta S(m) = 0.0044 \times (1 + \frac{90-S}{100}) \times M_{\text{tactics}} \times M_{\text{position}}$, with attribute degradation below 65% stamina threshold.

Coupled with the simulation engine is a **Headless Monte Carlo Ensemble Predictor** (`predictor.py`) executing 500–1,000 simulations/second (stdout suppressed, disk I/O disabled), anchored by a **444-Club Bradley-Terry Elo Prior** (`elo.py`), rolling 5-game form momentum curves (`WWDDL`), tactical philosophy friction matrices, and squad absence penalties. The predictor outputs calibrated full-market derivative pricing—1X2 probabilities, exact scoreline density matrices, Asian Handicaps (−0.5, −1.0, −1.5 with push settlement), Draw No Bet (DNB), Double Chance, Expected Points ($xP$)—achieving an empirical **Ranked Probability Score (RPS) of 0.174** (target ≤ 0.186).

**Keywords:** spatial simulation, football analytics, Monte Carlo methods, Bradley-Terry model, Expected Goals, biomechanical modeling, probabilistic forecasting

---

## Table of Contents

1. [Introduction & Problem Statement](#1-introduction--problem-statement)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Module Responsibilities](#3-module-responsibilities)
4. [Design Principles](#4-design-principles)
5. [18-Zone Tactical Pitch Grid](#5-18-zone-tactical-pitch-grid)
6. [Phase-Based Micro-Possession State Machine](#6-phase-based-micro-possession-state-machine)
7. [Dynamic Game-State AI & Mentalities](#7-dynamic-game-state-ai--mentalities)
8. [Biomechanical Stamina & Fatigue Physics](#8-biomechanical-stamina--fatigue-physics)
9. [Statistical Calibration & Anti-Blowout Engine](#9-statistical-calibration--anti-blowout-engine)
10. [Matchday Physics: Set Pieces, Referees, VAR, Weather](#10-matchday-physics-set-pieces-referees-var-weather)
11. [Dynamic Manager AI & Substitution Dynamics](#11-dynamic-manager-ai--substitution-dynamics)
12. [Macro Calibration & Bayesian Elo Prior](#12-macro-calibration--bayesian-elo-prior)
13. [Real-World Dynamic Match Context](#13-real-world-dynamic-match-context)
14. [Headless Monte Carlo Predictive Engine](#14-headless-monte-carlo-predictive-engine)
15. [Multi-Market Derivative Pricing Engine](#15-multi-market-derivative-pricing-engine)
16. [Model Optimization & Backtesting Pipeline](#16-model-optimization--backtesting-pipeline)
17. [Domestic League System & Season Simulator](#17-domestic-league-system--season-simulator)
18. [Data Assets](#18-data-assets)
19. [Testing, Validation & Empirical Benchmarks](#19-testing-validation--empirical-benchmarks)
20. [CLI & Programmatic Interfaces](#20-cli--programmatic-interfaces)
21. [Limitations & Future Roadmap](#21-limitations--future-roadmap)
22. [References](#22-references)

---

## 1. Introduction & Problem Statement

### 1.1 The Heuristic Arcade Trap

Conventional football simulators treat a 90-minute match as a sequence of disconnected minute-by-minute dice rolls:

$$\text{Roll} = \text{Random}() \times \text{Rating}_{\text{attacker}} - \text{Random}() \times \text{Rating}_{\text{defender}}$$

This heuristic abstraction ignores the continuous geometric flow of association football. Shots are the downstream culmination of multi-phase build-up passing sequences, territorial pitch gains, tactical pressing turnovers, and defensive overload traps—none of which are captured by stateless random rolls.

### 1.2 Lack of Spatial Grounding

Traditional text engines generate commentary without tracking spatial coordinates, rendering them incapable of representing:
- **Tactical Overloads**: A 3-on-2 overload in the left half-space vs. a defensive wingback
- **Passing Lane Interceptions**: A defensive midfielder cutting the passing lane between center-back and playmaker
- **Pressing Triggers**: Collective high-press traps springing in the defensive third

### 1.3 Runaway Scoreline Blowouts

Without empirical calibration, heuristic simulators suffer from catastrophic statistical skew:
- Overinflated $xG$ (average > 5.50 vs. real-world 2.65–3.10)
- Omission of shot blocking (real CBs block 30–35% of attempts)
- Compounding blowouts: heavy favorites routinely win 8-0, 9-1, 10-0

### 1.4 Static Second Half & Fatigue Omission

Conventional models treat player performance as static across 90 minutes, ignoring:
- 10.5–13.0 km covered per match with non-linear anaerobic drain
- 22–26% of goals occurring post-75th minute due to cognitive fatigue
- In-match tactical substitutions, defensive formation shifts, dynamic stoppage time

---

## 2. System Architecture Overview

### 2.1 Multi-Layered Data Flow

```
Data Layer → Macro Context → Spatial Grid → Possession Engine → Game-State AI → Execution
    ↓              ↓              ↓              ↓                ↓              ↓
elo.py         form/friction  grid.py       possession.py      gamestate.py   main.py
tactics.py     absences       (18 zones)    (4-phase flow)     (5 mentalities predictor.py
database.csv   (WWDDL)        passing lanes  stamina/fatigue   urgency calc   engine.py
```

### 2.2 Mermaid Architecture Diagram

```mermaid
flowchart TD
    subgraph DataLayer["Data & Assets Layer"]
        DB["database.csv<br/>(18K+ Players, 18 Attributes)"]
        CLUBS["elo.py<br/>(444-Club Elo Database)"]
        MGRS["managers.csv & club_managers.json<br/>(Manager Profiles)"]
        STAD["stadiums.json<br/>(Venues & Capacities)"]
    end

    subgraph MacroLayer["Macro Prior & Context Engine"]
        ELO_CALC["Bradley-Terry Win Probability & Goal Anchor"]
        FORM["Rolling Form Parser (WWDDL)"]
        TACTIC_FRICTION["Tactical Philosophy Friction Matrix"]
        ABSENCE["Squad Absence Penalty Engine"]
    end

    subgraph SpatialLayer["Spatial Geometry Layer"]
        GRID["18-Zone Tactical Grid (grid.py)"]
        ANCHOR["Player Spatial Anchors & Dynamic Roaming"]
        LANES["Passing Lane Interception & Pitch Control"]
    end

    subgraph StateMachineLayer["Micro-Possession Engine"]
        POSS["4-Phase Possession Flow (possession.py)"]
        FATIGUE["Biomechanical Stamina Decay & Positional Multipliers"]
        BLOCK["Defender Shot-Blocking Physics"]
        GK_RESIST["Goalkeeper Analytical Resistance"]
    end

    subgraph GameStateLayer["Game-State AI & Matchday Orchestration"]
        URGENCY["Dynamic Urgency AI (gamestate.py)"]
        COACH["Manager AI: 5 Substitutions & Fortress 5-3-2"]
        TIME["Dynamic Stoppage Time Physics (engine.py)"]
        PRACTICE["Choreographed Set Pieces & Environmental Physics"]
    end

    subgraph ExecutionLayer["Execution & Output Interfaces"]
        CLI_SIM["Interactive Matchday CLI (main.py)"]
        PRED_SIM["Headless Monte Carlo Predictor (predictor.py)"]
        API["Python Programmatic API (game.py)"]
    end

    subgraph AnalyticsLayer["Probabilistic Output & Market Derivatives"]
        ODDS["1X2 Probabilities & Exact Scoreline Density Matrix"]
        DERIVATIVES["Asian Handicap · DNB · Double Chance"]
        METRICS["Expected Goals (xG) · Expected Points (xP) · Player Props"]
        EVAL["Ranked Probability Score (RPS) Loss Minimization"]
    end

    DataLayer --> MacroLayer
    DataLayer --> SpatialLayer
    MacroLayer --> StateMachineLayer
    SpatialLayer --> StateMachineLayer
    StateMachineLayer --> GameStateLayer
    GameStateLayer --> ExecutionLayer
    ExecutionLayer --> AnalyticsLayer
```

---

## 3. Module Responsibilities

| File / Module | Responsibility | Primary Classes & Functions |
| :--- | :--- | :--- |
| [`grid.py`](grid.py) | 18-Zone tactical pitch discretization, spatial coordinates, player roaming, passing lane interception geometry | `PitchGrid`, `coord_to_zone()`, `zone_to_coord()`, `zone_distance()`, `get_zones_in_path()` |
| [`possession.py`](possession.py) | 4-phase micro-possession state machine, spatial passing, defender shot blocking, normalized Opta $xG$, goalkeeper resistance, biomechanical stamina decay | `PossessionEngine`, `PossessionPhase`, `simulate_possession_turn()`, `_decay_fitness()` |
| [`gamestate.py`](gamestate.py) | Real-time scoreline urgency evaluation, tactical mentality transitions, emergency forward shifts, protective low blocks | `GameStateManager`, `GameState`, `evaluate_mentality_shifts()`, `calculate_urgency()` |
| [`tactics.py`](tactics.py) | Tactical formations (4-3-3, 4-2-3-1, 3-5-2, etc.), positional familiarity matrices, team fluidity calculations, manager profiles | `Formation`, `Tactics`, `load_club_tactics()`, `calculate_team_fluidity()` |
| [`elo.py`](elo.py) | 444-club Elo database, Bradley-Terry win probability, expected goal difference anchors, rolling form parser, tactical friction matrices | `calculate_team_elo()`, `elo_win_probability()`, `elo_goal_difference_anchor()`, `parse_form_string()` |
| [`engine.py`](engine.py) | Full matchday simulation orchestration, coach AI (5 substitutions, super-subs, fortress shifts), dynamic stoppage time, scorecard generation | `simulate_match()`, `coach_ai()`, `calculate_stoppage_time()`, `set_save_scorecard()` |
| [`predictor.py`](predictor.py) | Headless Monte Carlo ensemble predictor (N=500–1000), market derivative pricing (Asian Handicap, DNB, DC, xP), coordinate loss hyperparameter optimizer | `predict_fixture()`, `calculate_asian_handicaps()`, `calculate_rps()`, `optimize_hyperparameters()` |
| [`game.py`](game.py) | High-level match fixture initialization, starting XI auto-selection, bench selection, team object assembly | `setup()`, `game()`, `firstxi()`, `pick_bench()` |
| [`main.py`](main.py) | Interactive command-line interface for human-guided match launches, custom team matchups, tournament modes | `main()`, interactive menu loops |
| [`league.py`](league.py) | Domestic round-robin league engine, standings, form integration, season awards | `League`, `simulate_matchday()`, `get_standings()` |
| [`season.py`](season.py) | Multi-continental season & tournament cup simulator, dynasty hall of fame | `ContinentalSeasonSimulator`, `run()`, `trophy_cabinet` |
| [`matchday.py`](matchday.py) | Set-piece choreography, referee profiles, VAR, weather physics, calibrated match ratings | `SetPieceEngine`, `RefereeProfile`, `VARReview`, `WeatherEngine` |

---

## 4. Design Principles

### 4.1 Zero Comments/Docstrings Production Standard

The entire Python codebase maintains **zero comments and zero docstrings** — enforced by AST/tokenizer tests. All code is self-documenting via clear naming conventions, type hints, and modular structure.

### 4.2 Modular Separation of Concerns

Each module has a single, well-defined responsibility with minimal coupling. The spatial grid knows nothing of Elo ratings; the possession engine knows nothing of referee personalities.

### 4.3 Deterministic Core with Stochastic Ensemble

The match engine is fully deterministic given identical random seed; stochasticity enters exclusively via the Monte Carlo ensemble in `predictor.py`.

### 4.4 Performance-First Architecture

- **Headless throughput**: ~1ms/match, 1,000 sims in ~1.1s
- **Memory footprint**: < 45 MB (cached Elo, tactical matrices, grid lookups)
- **Zero disk I/O** in prediction mode (stdout suppressed, scorecard writes disabled)

---

*Continue to [Page 2: Spatial Grid & Micro-Possession](page2_spatial_possession.md)*