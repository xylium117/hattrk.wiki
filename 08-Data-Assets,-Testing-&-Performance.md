# 23. Data Assets

## 23.1 Player Database (`data/database.csv`)

**Scale**: 18,000+ players across 745 clubs  
**Format**: CSV with 35+ columns (FIFA-style 1–99 stats)  
**Internal Conversion**: `player.from_dict()` reads raw 1–99 stats → `stamina_stat` (1–99) → normalized `stamina = stamina_stat / 80.0` clamped to [0.7, 1.3] for match engine

| CSV Column | Type | Range | Description |
|------------|------|-------|-------------|
| `eaId` | int | — | Unique identifier |
| `player_name` / `full_name` | str | — | Full name |
| `club` | str | — | Current club name |
| `positions` | enum | GK, CB, FB, CDM, CM, CAM, W, ST | Primary position(s) |
| `age` | int | 15–42 | Current age |
| `stat_acceleration` | int | 1–99 | Acceleration |
| `stat_sprint_speed` | int | 1–99 | Sprint speed |
| `stat_stamina` | int | 1–99 | Endurance, recovery rate |
| `stat_strength` | int | 1–99 | Physical power, shielding |
| `stat_agility` | int | 1–99 | Balance, change of direction |
| `stat_balance` | int | 1–99 | Balance |
| `stat_short_passing` | int | 1–99 | Short passing |
| `stat_long_passing` | int | 1–99 | Long passing |
| `stat_vision` | int | 1–99 | Vision |
| `stat_crossing` | int | 1–99 | Crossing |
| `stat_curve` | int | 1–99 | Curve |
| `stat_fk_accuracy` | int | 1–99 | Free kick accuracy |
| `stat_ball_control` | int | 1–99 | Ball control |
| `stat_dribbling` | int | 1–99 | Dribbling |
| `stat_finishing` | int | 1–99 | Finishing |
| `stat_shot_power` | int | 1–99 | Shot power |
| `stat_long_shots` | int | 1–99 | Long shots |
| `stat_volleys` | int | 1–99 | Volleys |
| `stat_penalties` | int | 1–99 | Penalties |
| `stat_positioning` | int | 1–99 | Positioning (attacking) |
| `stat_heading_accuracy` | int | 1–99 | Heading |
| `stat_defensive_awareness` | int | 1–99 | Defensive awareness |
| `stat_standing_tackle` | int | 1–99 | Standing tackle |
| `stat_sliding_tackle` | int | 1–99 | Sliding tackle |
| `stat_interceptions` | int | 1–99 | Interceptions |
| `stat_jumping` | int | 1–99 | Jumping |
| `stat_aggression` | int | 1–99 | Aggression |
| `stat_reactions` | int | 1–99 | Reactions |
| `stat_composure` | int | 1–99 | Composure |
| `face_pace` | float | 1–99 | Pace face card |
| `face_shooting` | float | 1–99 | Shooting face card |
| `face_passing` | float | 1–99 | Passing face card |
| `face_dribbling` | float | 1–99 | Dribbling face card |
| `face_defending` | float | 1–99 | Defending face card |
| `face_physicality` | float | 1–99 | Physicality face card |
| `overall` | float | 1–99 | Overall rating |
| `rarity` | str | — | Card rarity |
| `nation` | str | — | Nationality |
| `league` | str | — | League |
| `gender` | str | — | Male/Female |

```mermaid
xychart-beta
    title "Player Attribute Distribution (18,000+ Players, 1-99)"
    x-axis ["1-20", "21-40", "41-60", "61-80", "81-99"]
    y-axis "Count %" 0 --> 35
    line "Physical" [8, 15, 28, 32, 17]
    line "Technical" [10, 18, 28, 28, 16]
    line "Attacking" [12, 20, 28, 25, 15]
    line "Defensive" [15, 22, 28, 22, 13]
    line "GK" [18, 22, 26, 20, 14]
```

## 23.2 Clubs & Leagues (`data/clubs.json`, `data/leagues.json`)

**Clubs (745)**: Name, country, league_id, stadium_id, manager_id, elo, tier, colors, founded_year

**Leagues (65)**:
```json
{
  "Premier League": {
    "country": "England",
    "tier": 1,
    "clubs": 20,
    "ucl_spots": 4,
    "uel_spots": 2,
    "uecl_spots": 1,
    "relegation_spots": 3,
    "matchdays": 38,
    "cup_name": "FA Cup",
    "super_cup": "Community Shield"
  }
}
```

## 23.3 Managers (`data/managers.csv`, `data/club_managers.json`)

**444 Profiles**: Each with formation preference, style, risk_tolerance, sub_tendency, adjustment_frequency

```mermaid
xychart-beta
    title "Manager Tactical Style Distribution"
    x-axis ["Possession", "Counter", "Balanced", "Defensive"]
    y-axis "Count" 0 --> 150
    line "Managers" [110, 95, 145, 94]
```

## 23.4 Stadiums (`data/stadiums.json`)

**Properties**: Name, club, capacity, city, country, pitch_dimensions, weather_profile

| Capacity Band | Crowd Factor | Home Advantage Boost |
|---------------|--------------|---------------------|
| 80,000+ | 1.15 | +0.12 goals |
| 60,000–80,000 | 1.12 | +0.09 goals |
| 40,000–60,000 | 1.08 | +0.06 goals |
| 20,000–40,000 | 1.05 | +0.03 goals |
| <20,000 | 1.02 | +0.01 goals |

---

# 24. Testing Infrastructure

## 24.1 Test Suite Structure (`tests/` — 59 tests, ~10s)

| Module | Tests | Coverage Focus |
|--------|-------|----------------|
| `test_data_integrity.py` | 8 | CSV/JSON validation, attribute bounds |
| `test_elo.py` | 7 | Bradley-Terry, form parsing, goal diff |
| `test_gamestate.py` | 6 | Urgency, mentalities, thresholds |
| `test_grid.py` | 5 | Zone geometry, adjacency, coordinates |
| `test_league_and_season.py` | 8 | League sim, continental cups, dynasty |
| `test_match_engine.py` | 9 | Full match, XI selection, events |
| `test_matchday.py` | 6 | Set pieces, refs, VAR, weather |
| `test_ratings.py` | 4 | Calibrated match ratings 6.0–8.5 |
| `test_realism.py` | 5 | Statistical calibration benchmarks |
| `test_stage5_and_prediction.py` | 6 | Stamina, subs, RPS, ensemble |
| `test_tactics.py` | 5 | Formations, fluidity, managers |

## 24.2 Deterministic Seeding Strategy

All realism tests use fixed seeds for reproducibility:

```python
# tests/test_realism.py
EXPECTED_RESULTS = {
    "Man City vs Arsenal": {"hgoals": 2, "vgoals": 1, "hxg": 1.84, "vxg": 1.12},
    "Real Madrid vs Barcelona": {"hgoals": 1, "vgoals": 1, "hxg": 1.45, "vxg": 1.38},
    # ... 15 exact matchup expectations
}

def test_realism_calibration():
    rng = random.Random(42)  # FIXED SEED
    for fixture, expected in EXPECTED_RESULTS.items():
        fix = game.setup(*fixture.split(" vs "), rng=rng)
        fix.football()
        assert abs(fix.hgoals - expected["hgoals"]) <= 1
        assert abs(fix.vgoals - expected["vgoals"]) <= 1
        assert abs(fix.home.xg - expected["hxg"]) < 0.15
        assert abs(fix.away.xg - expected["vxg"]) < 0.15
```

**Seed Registry:**
| Test Module | Seed | Purpose |
|-------------|------|---------|
| `test_realism.py` | 42 | 15 matchup exact values |
| `test_match_engine.py` | 123 | Full match determinism |
| `test_stage5_and_prediction.py` | 789, 999, 111, 222, 456 | Stamina, subs, RPS |
| `test_league_and_season.py` | 333, 444, 555 | League/continental sims |
| `test_gamestate.py` | 777 | Urgency/mentality boundaries |
| `test_elo.py` | 888 | Bradley-Terry determinism |

## 24.3 Test Pollution Fix (`conftest.py`)

**Problem**: Session-scoped fixture leaked state across tests.

**Solution**: Autouse fixture restoring random state + clearing caches:

```python
# tests/conftest.py
import random
import game

@pytest.fixture(autouse=True)
def isolate_random_state():
    # Save global random state
    state = random.getstate()
    # Save module caches
    clubs_cache = getattr(game, '_CACHED_CLUBS', None)
    leagues_cache = getattr(game, '_CACHED_LEAGUES', None)
    
    yield
    
    # Restore
    random.setstate(state)
    if clubs_cache is not None:
        game._CACHED_CLUBS = clubs_cache
    if leagues_cache is not None:
        game._CACHED_LEAGUES = leagues_cache
```

```mermaid
xychart-beta
    title "Test Suite Runtime: Before vs After Pollution Fix"
    x-axis ["Before Fix", "After Fix"]
    y-axis "Seconds" 0 --> 20
    line "Total Time" [18, 10]
    line "Flaky Failures" [3, 0]
```

## 24.4 Realism Validation Benchmarks

```python
# tests/test_realism.py::EXPECTED_MATCH_STATS
EXPECTED_MATCH_STATS = {
    "goals_per_match": (2.70, 2.78),      # Target: 2.74
    "xg_per_match": (2.65, 2.75),         # Target: 2.70
    "shots_per_match": (24.0, 26.0),      # Target: 25.1
    "shots_on_target_per_match": (9.0, 10.0),  # Target: 9.4
    "passes_per_match": (870, 910),       # Target: 893
    "pass_accuracy": (0.87, 0.90),        # Target: 0.883
    "possession_home": (0.49, 0.53),      # Target: 0.51
    "corners_per_match": (9.5, 11.0),     # Target: 10.3
    "fouls_per_match": (22.0, 25.0),      # Target: 23.1
    "yellow_cards_per_match": (3.3, 4.2), # Target: 3.7
    "red_cards_per_match": (0.14, 0.22),  # Target: 0.17
}
```

---

# 25. Performance Analysis

## 25.1 Computational Complexity

| Operation | Complexity | Typical Time |
|-----------|------------|--------------|
| Single Match (interactive) | O(actions × zones) | ~2ms |
| Single Match (headless) | O(actions × zones) | **~1ms** |
| 1000-Sim Ensemble | O(runs × match) | ~1.1s |
| Full League Season | O(380 matches) | ~0.4s |
| Continental Cup | O(125 matches) | ~0.15s |
| Full Season (all leagues) | O(15,000 matches) | ~18s |

## 25.2 Memory Profile

```mermaid
xychart-beta
    title "Memory Usage by Component"
    x-axis ["Elo DB", "Player DB", "Clubs", "Tactics", "Grid", "Match", "Ensemble"]
    y-axis "MB" 0 --> 50
    line "Per Component" [3, 28, 4, 2, 2, 3, 3]
    line "Total <45 MB" [45, 45, 45, 45, 45, 45, 45]
```

**Breakdown:**
- **Player Database**: ~28 MB (18,000 × 18 attrs × overhead)
- **Elo Database**: ~3 MB (444 clubs × history)
- **Tactical Matrices**: ~2 MB (formation fluidity, friction)
- **Grid Lookups**: ~2 MB (adjacency, distances, lane geometry)
- **Match State**: ~3 MB per simulation (events, ratings, xG timeline)
- **Ensemble Buffer**: ~3 MB (1000 × result structs)

## 25.3 Profiling Hotspots

```python
# cProfile output (1000 sims)
# ncalls  tottime  percall  cumtime  percall  function
# 1000    0.42s    0.0004   0.42s    0.0004   PossessionEngine.simulate_turn
# 1000    0.28s    0.0003   0.28s    0.0003   Grid.get_zones_in_path
# 1000    0.15s    0.0002   0.15s    0.0002   calculate_xg
# 1000    0.12s    0.0001   0.12s    0.0001   defender_block
# 1000    0.08s    0.0001   0.08s    0.0001   gk_resistance
# 1000    0.05s    0.0001   0.05s    0.0001   _decay_fitness
```

**Optimization Opportunities:**
1. **Vectorize** zone-in-path with precomputed bitmasks
2. **Cache** xG lookups by (zone, angle_bucket, pressure_bucket)
3. **Batch** defender block checks per shooting zone
4. **Parallelize** ensemble across CPU cores (embarrassingly parallel)

## 25.4 Scaling Characteristics

```mermaid
xychart-beta
    title "Ensemble Scaling: Time vs Simulations"
    x-axis ["100", "250", "500", "1000", "2000", "5000", "10000"]
    y-axis "Seconds" 0 --> 15
    line "Measured" [0.11, 0.27, 0.54, 1.10, 2.25, 5.60, 11.2]
    line "Linear (1ms/sim)" [0.10, 0.25, 0.50, 1.00, 2.00, 5.00, 10.0]
```

---
