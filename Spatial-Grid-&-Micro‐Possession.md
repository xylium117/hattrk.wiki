## 5. 18-Zone Tactical Pitch Grid (`grid.py`)

### 5.1 Tactical Coordinate System

The standard 105m × 68m pitch is discretized into **18 distinct tactical zones** arranged as a 6×3 grid:

```
       [ AWAY GOAL (Zones 15/16) ]
+------+------+------+------+------+------+
|  Z13 |  Z14 |  Z15 |  Z16 |  Z17 |  Z18 |  ← Attacking Third (Final Third & Box)
+------+------+------+------+------+------+
|  Z7  |  Z8  |  Z9  |  Z10 |  Z11 |  Z12 |  ← Middle Third (Circulation & Pressing)
+------+------+------+------+------+------+
|  Z1  |  Z2  |  Z3  |  Z4  |  Z5  |  Z6  |  ← Defensive Third (Build-up & Low Block)
+------+------+------+------+------+------+
       [ HOME GOAL (Zones 3/4) ]
```

**Vertical Thirds:**
- **Defensive Third**: Zones 1–6 (X ∈ [1, 6])
- **Middle Third**: Zones 7–12 (X ∈ [7, 12])
- **Attacking Third**: Zones 13–18 (X ∈ [13, 18])

**Horizontal Channels (6 channels):**
| Channel | Zones | Tactical Role |
|---------|-------|---------------|
| Left Wing | 1, 7, 13 | Wide play, crosses |
| Left Half-Space | 2, 8, 14 | Inverted winger cuts, through-balls |
| Central Left | 3, 9, 15 | Playmaker, box entries |
| Central Right | 4, 10, 16 | Playmaker, box entries |
| Right Half-Space | 5, 11, 17 | Inverted winger cuts, through-balls |
| Right Wing | 6, 12, 18 | Wide play, crosses |

### 5.2 Positional Anchors and Dynamic Roaming

Each tactical role possesses an anchor zone that shifts by possession phase:

| Role | Defensive Anchor | Build-up Anchor | Final Third Anchor |
|------|------------------|-----------------|---------------------|
| GK | Z3/Z4 | Z3/Z4 | Z3/Z4 |
| CB | Z3/Z4 | Z9/Z10 | Z9/Z10 |
| FB/WB | Z2/Z5 | Z8/Z11 | Z14/Z17 |
| CDM | Z9/Z10 | Z9/Z10 | Z10/Z11 |
| CM/B2B | Z9/Z10 | Z9/Z10 | Z14/Z17 |
| CAM | Z10/Z11 | Z14/Z15 | Z15/Z16 |
| Winger | Z13/Z18 | Z14/Z17 | Z15/Z16 |
| ST/CF | Z15/Z16 | Z15/Z16 | Z15/Z16 |

**Dynamic Roaming**: Players roam ±1 zone laterally/vertically based on:
- `positional_awareness` attribute (higher = more disciplined)
- `work_rate` attribute (higher = wider roaming)
- `pace` attribute (higher = more vertical runs)

### 5.3 Passing Lane Geometry and Interception Cones

When a pass is attempted from zone $Z_s$ to $Z_t$, the engine computes the linear ray path via Bresenham-style spatial traversal (`PitchGrid.get_zones_in_path()`):

```python
def get_zones_in_path(self, start_zone: int, target_zone: int) -> List[int]:
    """Bresenham-style grid traversal returning all zones intersected."""
    # Returns ordered list of zone IDs the pass traverses
```

**Interception Probability** for each defender $d$ in path:

$$P(\text{Interception}) = \min \left( 0.70, \frac{\sum_{d \in \text{defenders}} (\text{Defending}_d \times 0.5 + \text{Interceptions}_d \times 0.3 + \text{Pace}_d \times 0.2)}{\text{Passing}_{\text{passer}} + \text{Vision}_{\text{passer}} + 35.0 \times \text{Distance}} \right)$$

If the passing lane intersects an overloaded defensive zone, the circulating team is forced to recycle possession backward or switch play to unpressured wing channels.

### 5.4 Zone Distance Metrics and Pitch Control

```python
def zone_distance(self, z1: int, z2: int) -> float:
    """Euclidean distance between zone centroids in pitch coordinates."""
```

Pitch control surfaces computed via Voronoi-like influence decay from each player's current zone.

---

## 6. Phase-Based Micro-Possession State Machine (`possession.py`)

### 6.1 4-Phase Micro-State Machine

The `PossessionEngine` implements a discrete state machine with four phases:

```python
class PossessionPhase(Enum):
    BUILD_UP = "build_up"           # Defensive third → Middle third
    PROGRESSION = "progression"     # Middle third → Attacking third
    FINAL_THIRD = "final_third"     # Penalty area entries, shot creation
    TRANSITION = "transition"       # Turnover → Counter-attack / Counter-press
```

**State Transition Diagram:**

```mermaid
stateDiagram-v2
    [*] --> BuildUp: Turnover / Goal Kick / Restart
    BuildUp --> Progression: Line-breaking pass / Switch play
    BuildUp --> HighPressTurnover: Defensive 3rd turnover (Pressed!)
    HighPressTurnover --> FinalThird: High xG Counter-attack!
    
    Progression --> FinalThird: Successful through-ball / Cutback
    Progression --> MidfieldTurnover: Interception / Tackle in Z7-Z12
    MidfieldTurnover --> BuildUp: Transition restart
    
    FinalThird --> ShotAttempt: Penetrating dribble / Box cross
    FinalThird --> DefensiveClearance: Tackle / Blocked progression
    DefensiveClearance --> Progression: Second-ball duel
    
    ShotAttempt --> DefenderBlock: Block roll (30-35%)
    DefenderBlock --> CornerKick: Deflected out for corner
    DefenderBlock --> BuildUp: Defensive clearance
    
    ShotAttempt --> OnTargetShot: Unblocked effort on frame
    ShotAttempt --> OffTarget: Wide / Over bar (Goal kick)
    
    OnTargetShot --> GKSave: Parried / Caught cleanly
    OnTargetShot --> Goal: Converted via Opta xG!
    
    GKSave --> CornerKick: Tipped around post
    GKSave --> BuildUp: Caught cleanly by GK
    Goal --> [*]
```

### 6.2 Micro-Ticks and Ball Circulation

- Each match minute processes **2–4 micro-possession decisions** (`CHANCE_PER_MIN` configurable)
- Across 90 minutes: **750–950 completed passes/match** at **80–88% completion rate**
- Reproduces UEFA Champions League / Premier League statistical profiles

```python
def simulate_possession_turn(self, possessor: Team, phase: PossessionPhase) -> PossessionResult:
    """Single micro-tick: pass, dribble, shot, or turnover."""
    # 1. Select action based on phase, urgency, player attributes
    # 2. Compute spatial trajectory via get_zones_in_path()
    # 3. Resolve interceptions, blocks, GK saves
    # 4. Update phase, stamina, match events
    # 5. Return PossessionResult with outcome, xG, events
```

### 6.3 Transition States and Counter-Pressing

When turnover occurs in attacking/middle third, losing team initiates **5-second counter-pressing window** (`gegenpress`):

$$\text{Recovery Probability} = \frac{\sum \text{Pressing}_i \times \text{WorkRate}_i}{\text{Composure}_{\text{ball-carrier}} + \text{BallControl}_{\text{ball-carrier}} + \epsilon}$$

If aggregate pressing intensity exceeds ball-carrier's composure → immediate recovery in final third → high-danger counter-attack ($xG \approx 0.22$).

---

## 7. Mathematical Formulations

### 7.1 Pass Completion Probability

$$P(\text{Complete}) = \frac{\text{Passing}_p + \text{Vision}_p}{\text{Passing}_p + \text{Vision}_p + \text{InterceptionSum} + \text{DistancePenalty}}$$

### 7.2 Spatial Pressure Index

For zone $Z$ at time $t$:

$$\text{Pressure}(Z, t) = \sum_{a \in \text{attackers}} \frac{\text{Influence}_a}{d(Z, \text{pos}_a)^2} - \sum_{d \in \text{defenders}} \frac{\text{Influence}_d}{d(Z, \text{pos}_d)^2}$$

### 7.3 Zone Control Probability

$$P(\text{Control}_Z) = \sigma(\text{Pressure}(Z, t)) \quad \text{where } \sigma(x) = \frac{1}{1 + e^{-x}}$$

---

*Continue to [Page 3: Game-State AI & Biomechanical Stamina](page3_gamestate_stamina.md)*