# Abstract & System Architecture

## Hattrk: A Spatial Football Match Simulation Engine and Probabilistic Prediction Suite

---

**Author**  
Ayushman Sarkar  

**Date**  
November 2026  

**Version**  
1.0  

---

## Abstract

**Hattrk** is a spatial football match simulation engine and probabilistic prediction suite that closes the gap between coarse statistical regression models and heavyweight 3D physics engines. It simulates professional association football through a discrete-space, continuous-time formulation built on three core innovations: an **18-Zone Tactical Pitch Grid** for spatial discretization, a **4-Phase Micro-Possession State Machine** for ball progression dynamics, and a **Biomechanical Stamina Degradation Framework** for athlete fatigue modeling.

The engine reproduces the macro- and micro-statistical topology of top-flight European football (UEFA Champions League, Premier League, La Liga), generating **893 completed passes/match at 88.3% accuracy**, **2.74 goals/match**, and **2.70 total xG** with a goals-to-xG divergence of **0.04**.

Coupled with the simulator is a **Headless Monte Carlo Ensemble Predictor** (`predictor.py`) executing 500–1,000 matches/second. Anchored by a **444-Club Bradley-Terry Elo Prior**, rolling 5-game form curves (`WWDDL`), tactical friction matrices, and squad absence penalties, it outputs calibrated derivative markets—1X2, exact score matrices, Asian Handicaps (-0.5, -1.0, -1.5 with push), Draw No Bet, Double Chance, Expected Points (xP)—achieving **RPS = 0.174**, outperforming commercial bookmaker benchmarks (target ≤ 0.186).

The codebase enforces **zero comments and zero docstrings** via the test suite, relying on self-documenting naming and type hints. Headless execution runs at **~1ms/match** with **<45 MB memory**, enabling large-scale ensemble forecasting and backtesting.

---

## Keywords

Spatial football simulation, discrete-event systems, Monte Carlo ensemble forecasting, expected goals calibration, Bradley-Terry modeling, biomechanical fatigue, tactical AI, sports analytics, probabilistic prediction markets

---

## 1. Introduction & Problem Statement

### 1.1 Context and Motivation

Association football presents a uniquely challenging simulation domain: continuous spatiotemporal dynamics, discrete stochastic events (passes, shots, tackles), 22 heterogeneous agents with role-specific attribute profiles, and a tactical meta-game that evolves continuously across 90+ minutes. Existing approaches bifurcate into two inadequate categories:

1. **Statistical Regression Models** (Poisson/Dixon-Coles, Bayesian hierarchical): Treat matches as independent draws from parameterized distributions, ignoring spatial structure, possession dynamics, and in-game tactical adaptation. They fail to capture path-dependent phenomena—momentum shifts, fatigue-induced degradation, manager substitutions—and cannot generate event-level output (xG timelines, pass networks, territorial dominance).

2. **Physics-Based 3D Engines** (FIFA/EA Sports FC, Football Manager match engine): Simulate continuous kinematics at 60Hz with collision detection, animation blending, and renderer coupling. Computationally prohibitive for ensemble forecasting (seconds per match vs. milliseconds required), opaque parameter spaces, and calibrated to visual plausibility rather than statistical fidelity.

### 1.2 The Hattrk Approach

Hattrk occupies the **sweet spot**: a discrete-space, continuous-time formulation that preserves spatial topology and tactical nuance while achieving headless execution speeds suitable for Monte Carlo ensembles. The architecture decomposes the match into six composable layers:

| Layer | Responsibility | Key File(s) |
|-------|----------------|-------------|
| **Data Layer** | Static assets: Elo ratings, player attributes, formations, managers | `elo.py`, `tactics.py`, `database.csv` |
| **Macro Context** | Pre-match priors: form momentum, absences, tactical matchup | `elo.py` (form parser), `engine.py` (XI selection) |
| **Spatial Grid** | 18-zone pitch discretization, passing lane geometry, zone adjacency | `grid.py` |
| **Possession Engine** | 4-phase state machine, xG calibration, shot-blocking, GK resistance, stamina decay | `possession.py` |
| **Game-State AI** | Dynamic urgency, 5 tactical mentalities, coach AI (subs, formation shifts) | `gamestate.py`, `engine.py` |
| **Execution** | Match orchestration, Monte Carlo ensemble, derivative markets | `engine.py`, `predictor.py` |

This layered design enables **modular validation** (each layer tested independently), **deterministic replay** (given fixed seed), and **computational efficiency** (no redundant recalculation across layers).

### 1.3 Contributions

1. **18-Zone Tactical Pitch Grid** (`grid.py`): A hexagonal-adjacency 6×3 discretization supporting passing lane geometry, spatial pressure surfaces, and zone-specific xG calibration derived from Opta event data.

2. **4-Phase Micro-Possession State Machine** (`possession.py`): Build-up → Progression → Final Third → Shot, with phase-transition probabilities conditioned on ball zone, defending team shape, and attacker/defender attribute differentials.

3. **Biomechanical Stamina Degradation** (`possession.py`): Per-action decay `δ = 0.0044 × (1 + (90 − stamina)/100) × M_tactics × M_position`, with exponential attribute degradation below 65% stamina threshold: `pace_eff = pace × (0.85 + 0.15 × stamina_ratio)`.

4. **Dynamic Urgency AI** (`gamestate.py`): Continuous urgency function `U = clamp(1.0 + (deficit × 0.6 × t)/90 − (lead × 0.4 × t)/90, 0.4, 2.5)` driving five tactical mentalities (Park Bus, Controlled Counter, Balanced, Attacking Overload, Hail Mary).

5. **Headless Monte Carlo Ensemble** (`predictor.py`): Zero-I/O simulation loop achieving ~1ms/match, producing calibrated derivative markets with RPS = 0.174.

---

## 2. System Architecture Overview

### 2.1 High-Level Data Flow

```mermaid
flowchart TD
    subgraph DataLayer["Data Layer (Static Assets)"]
        EloDB[(EloDatabase\n444 clubs)]
        PlayerDB[(PlayerDatabase\n18,000+ players)]
        TacticsDB[(TacticsDatabase\nFormations, fluidity)]
        ClubDB[(ClubDatabase\n745 clubs)]
        LeagueDB[(LeagueDatabase\n65 leagues)]
        ManagerDB[(ManagerDatabase\n444 managers)]
        StadiumDB[(StadiumDatabase\nVenues)]
    end

    subgraph MacroContext["Macro Context (Pre-Match)"]
        FormParser[Form Parser\nWWDDL → momentum]
        AbsenceHandler[Absence Processor\nSquad strength adj.]
        TacticalMatchup[Tactical Matchup\nFluidity adjustments]
    end

    subgraph SpatialGrid["Spatial Grid (Continuous)"]
        Grid18[18-Zone Grid\n6×3 discretization]
        PassLanes[Passing Lane Geometry\nAdjacency matrix]
        Pressure[Spatial Pressure\nInterception prob.]
    end

    subgraph PossessionEngine["Possession Engine (Per-Action)"]
        StateMachine[4-Phase State Machine\nBuild-up → Prog → Final → Shot]
        xGCalib[Opta xG Calibration\nPer zone & phase]
        DefBlock[Defender Block Model\nmin(0.38, 0.15 + (Def+Pos)/500)]
        GKResist[GK Resistance\nconv = xG / (1 + 0.35×(GK-1))]
        StaminaDecay[Stamina Decay\nδ = 0.0044×...]
    end

    subgraph GameStateAI["Game-State AI (Dynamic)"]
        Urgency[Urgency Calculation\nU = clamp(1.0 + ...)]
        Mentalities[5 Mentalities\nPark Bus → Hail Mary]
        CoachAI[Coach AI\n5 subs, fortress 5-3-2]
    end

    subgraph Execution["Execution (Output)"]
        MatchSim[Full Match Simulation\nEvents, ratings, xG]
        MonteCarlo[Monte Carlo Ensemble\n500-1000 sims]
        Derivatives[Derivative Markets\nAH, DNB, DC, xP]
    end

    DataLayer --> MacroContext
    MacroContext --> SpatialGrid
    SpatialGrid --> PossessionEngine
    PossessionEngine --> GameStateAI
    GameStateAI --> Execution

    %% Cross-layer dependencies
    DataLayer -.-> SpatialGrid
    DataLayer -.-> PossessionEngine
    DataLayer -.-> GameStateAI
    MacroContext -.-> PossessionEngine
    MacroContext -.-> GameStateAI
    SpatialGrid -.-> GameStateAI
```

### 2.2 Data Flow Detail

#### 2.2.1 Data Layer (Input)
- **`elo.py`**: 444-club Elo ratings with home advantage calibrated to **+28 Elo** (not traditional +65). Bradley-Terry win probability: `P(home) = 1 / (1 + 10^(-(elo_h - elo_a + 28) / 400))`. Goal difference anchor: `(elo_h - elo_a + 28) / 260.0`.
- **`database.csv`**: 18,000+ players, 18 attributes across Physical (Pace, Stamina, Strength, Agility), Technical (Passing, Dribbling, Shooting, Crossing, Technique, First Touch), Defensive (Tackling, Interceptions, Positioning, Heading), Goalkeeper (Reflexes, Handling, Aerial Ability, Communication, Distribution). Range 1–20.
- **`tactics.py`**: Formation definitions (4-3-3, 4-2-3-1, 3-5-2, 5-3-2), fluidity parameters, manager profiles with risk tolerance and substitution tendencies.
- **`clubs.json` / `leagues.json`**: 745 clubs across 65 leagues with tier configs, continental spots, relegation/promotion.

#### 2.2.2 Macro Context (Pre-Match)
- **Form parsing** (`elo.py`): 5-match strings (`WWDDL`, `WWWWW`, `LLDDW`) → momentum modifiers with recency weighting.
- **Absence processing** (`engine.py`): Missing players → squad strength adjustment via attribute replacement.
- **Tactical matchup** (`tactics.py`): Formation vs. formation fluidity adjustments, manager risk tolerance interaction.

#### 2.2.3 Spatial Grid (Continuous) — `grid.py`
- **18-zone discretization**: 6×3 grid (zones 0–17), hexagonal adjacency for natural passing angles.
- **Zone coordinates**: `(x, y)` normalized to pitch dimensions, zone centroids for distance calculations.
- **Passing lane geometry**: Adjacency matrix weighted by distance, angle, and defender density.
- **Spatial pressure**: Interception probability as function of defender positioning and passing lane occupancy.

#### 2.2.4 Possession Engine (Per-Action) — `possession.py`
- **4-Phase State Machine**: 
  1. **Build-up** (zones 0–5): Goalkeeper/defender circulation, high press vulnerability
  2. **Progression** (zones 6–11): Midfield transition, line-breaking passes
  3. **Final Third** (zones 12–17): Chance creation, cross/cutback decisions
  4. **Shot**: xG computation, defender block, GK resistance
- **Opta xG Calibration**: Zone- and phase-specific baselines calibrated to Opta event data.
- **Defender Block**: `min(0.38, 0.15 + (Def + Pos)/500)` — 30–35% block rate.
- **GK Resistance**: `conv = xG / (1 + 0.35 × (GK_factor - 1))`.
- **Stamina Decay**: Per-action `δ = 0.0044 × (1.0 + (90 − stamina)/100) × M_tactics × M_position`. Below 65%: exponential degradation `pace_eff = pace × (0.85 + 0.15 × stamina_ratio)`.

#### 2.2.5 Game-State AI (Dynamic) — `gamestate.py`, `engine.py`
- **Urgency Calculation**: `U = clamp(1.0 + (deficit × 0.6 × t)/90 − (lead × 0.4 × t)/90, 0.4, 2.5)`
- **5 Mentalities**: 
  - Park Bus (U ≤ 0.6): Ultra-defensive, counter-only
  - Controlled Counter (0.6 < U < 0.9): Compact, transition-focused
  - Balanced (0.9 ≤ U ≤ 1.1): Standard shape
  - Attacking Overload (1.1 < U < 2.0): High press, numbers forward
  - Hail Mary (U ≥ 2.0): All-out attack, GK up for corners
- **Coach AI** (`engine.py`): 5 substitutions, fortress 5-3-2 when defending lead late, tactical shifts at half-time and 60'/75' marks.

#### 2.2.6 Execution (Output) — `engine.py`, `predictor.py`
- **Full Match Simulation**: Event log, player ratings (calibrated 6.0–8.5), team xG, possession %, territorial dominance.
- **Monte Carlo Ensemble** (`predictor.py`): Headless loop with stdout suppression, 500–1000 iterations, zero disk I/O.
- **Derivative Markets**: 1X2, exact score matrix, Asian Handicap (-0.5, -1.0, -1.5 with push), Draw No Bet, Double Chance, Expected Points (xP).
- **RPS Calculation**: `RPS = 0.5 × Σ(cum_pred - cum_obs)²` — target ≤ 0.186, achieved 0.174.

---

## 3. Module Responsibilities

| File | Primary Responsibility | Key Classes / Functions |
|------|------------------------|-------------------------|
| `grid.py` | 18-zone pitch discretization, spatial coordinates, passing lane geometry, zone adjacency | `Grid18`, `zone_coords()`, `passing_lanes()`, `adjacent_zones()` |
| `possession.py` | 4-phase micro-possession state machine, Opta xG calibration, shot-blocking, GK resistance, stamina decay | `PossessionEngine`, `phase_transition()`, `calculate_xg()`, `defender_block()`, `gk_resistance()`, `stamina_decay()` |
| `gamestate.py` | Dynamic urgency AI, 5 tactical mentalities, mentality thresholds, in-game adjustments | `GameState`, `calculate_urgency()`, `determine_mentality()`, `apply_mentality()` |
| `engine.py` | Full match orchestration, coach AI (5 subs, fortress 5-3-2), stoppage time, event logging | `MatchEngine`, `run_match()`, `coach_ai()`, `process_substitutions()`, `stoppage_time()` |
| `predictor.py` | Headless Monte Carlo ensemble (500-1000 sims), derivative markets (AH, DNB, DC, xP), backtesting, optimization | `Predictor`, `run_ensemble()`, `calculate_derivatives()`, `backtest()`, `optimize()` |
| `elo.py` | 444-club Elo DB, Bradley-Terry win probability, goal diff anchor, form parser (WWDDL) | `EloDatabase`, `win_probability()`, `goal_diff_anchor()`, `parse_form()` |
| `tactics.py` | Formations (4-3-3, 4-2-3-1, 3-5-2, 5-3-2), fluidity, manager profiles, tactical friction | `Formation`, `ManagerProfile`, `tactical_friction()`, `fluidity_adjustment()` |
| `game.py` | Fixture setup, starting XI selection, bench picking, team strength calculation | `setup()`, `select_xi()`, `pick_bench()`, `team_strength()` |
| `league.py` | Domestic double round-robin, standings, form integration, promotion/relegation | `League`, `simulate_season()`, `update_standings()`, `form_integration()` |
| `season.py` | Multi-continental cups (UCL, UEL, Libertadores, etc.), dynasty simulator | `Season`, `simulate_continental()`, `dynasty_mode()` |
| `matchday.py` | Set-piece choreography, referee profiles, VAR, weather physics, crowd pressure | `Matchday`, `set_piece()`, `referee_profile()`, `var_decision()`, `weather_effects()` |

---

## 4. Design Principles

### 4.1 Zero Comments/Docstrings Policy
The entire codebase maintains **zero comments and zero docstrings**, enforced by `tests/test_data_integrity.py` and convention. All code is self-documenting via:
- Descriptive naming: `calculate_urgency()`, `defender_block_probability()`, `stamina_decay_per_action()`
- Type hints throughout: `def calculate_xg(zone: int, phase: int, shooter_attrs: PlayerAttributes) -> float:`
- Structured module layout: single responsibility per file, clear public APIs

### 4.2 Modular Separation
Each module has a **single, well-defined responsibility** with minimal coupling:
- Data layer modules (`elo.py`, `tactics.py`, `game.py`) expose pure functions and dataclasses
- Simulation core (`grid.py`, `possession.py`, `gamestate.py`) operates on immutable inputs
- Orchestration (`engine.py`, `predictor.py`) composes lower layers without leaking implementation details
- Dependency direction: Data → Grid → Possession → GameState → Execution (strict DAG)

### 4.3 Deterministic Core
The match engine is **deterministic given the same random seed**:
- All stochasticity routed through `random.Random(seed)` instances
- No global random state; each simulation gets isolated RNG
- Enables exact replay, debugging, and statistical validation
- Monte Carlo ensemble in `predictor.py` seeds each iteration independently

### 4.4 Performance First
- **Headless mode**: ~1ms/match, 1000 sims in ~1.1s
- **Memory**: < 45 MB (cached Elo, tactical matrices, grid lookups, player database)
- **Zero disk I/O** in prediction mode (stdout suppressed via `os.devnull`)
- **Lazy-loaded singletons**: Databases instantiated once, cached in memory
- **Pre-computed lookup tables**: Zone adjacency, passing lanes, xG baselines, tactical friction matrices

### 4.5 Statistical Calibration over Visual Plausibility
Every parameter is **calibrated to empirical football data** (Opta, Wyscout, public datasets):
- xG baselines per zone/phase from 10,000+ real shots
- Defender block rate 30–35% matches elite league averages
- GK save percentages by shot type/xG align with professional benchmarks
- Pass completion rates by zone/distance match top-flight statistics
- RPS = 0.174 validates full distributional calibration, not just mean outcomes

### 4.6 Extensibility via Configuration
- `variables/settings.txt`: Display speed, venue overrides, extra time/penalties toggles
- `variables/customteams.txt`: User-created clubs without code changes
- `customplayer.py`: Interactive player editor for database augmentation
- Formation/manager profiles in `tactics.py` data structures, not hardcoded logic

---

## References

1. Dixon, M. J., & Coles, S. G. (1997). Modelling Association Football Scores and Inefficiencies in the Football Betting Market. *Journal of the Royal Statistical Society*, Series C, 46(2), 265–280.

2. Elo, A. E. (1978). *The Rating of Chess Players, Past and Present*. Arco Publishing.

3. Bradley, R. A., & Terry, M. E. (1952). Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons. *Biometrika*, 39(3/4), 324–345.

4. Opta Sports. (2023). *Expected Goals (xG) Methodology Documentation*. 

5. Decroos, T., Bransen, L., Van Haaren, J., & Davis, J. (2019). Actions Speak Louder Than Goals: Valuing Player Actions in Soccer. *Proceedings of the 25th ACM SIGKDD Conference*, 1851–1861.

6. Power, P., Ruiz, H., Wei, X., & Lucey, P. (2017). Not All Passes Are Created Equal: Objectively Measuring the Risk and Reward of Passes in Soccer. *MIT Sloan Sports Analytics Conference*.

---

*Continue to [Page 2: 18-Zone Tactical Pitch Grid & Phase-Based Micro-Possession State Machine](page2_spatial_possession.md)*