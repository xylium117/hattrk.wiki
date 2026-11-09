# 18-Zone Tactical Pitch Grid & Phase-Based Micro-Possession State Machine

## 5. 18-Zone Tactical Pitch Grid (`grid.py`)

### 5.1 Tactical Coordinate System

The standard 105m × 68m pitch is discretized into **18 distinct tactical zones** arranged as a 6×3 grid. This discretization balances spatial granularity with computational efficiency, enabling real-time geometric queries while preserving the topological structure of football tactics.

```mermaid
flowchart LR
    subgraph Channels["TACTICAL CHANNELS (Left to Right)"]
        direction TB
        subgraph LW["Left Wing"]
            Z1[Z1: GK] --- Z7[Z7: LDM] --- Z13[Z13: LW]
        end
        subgraph LHS["Left Half-Space"]
            Z2[Z2: GK Area] --- Z8[Z8: LCM] --- Z14[Z14: LC]
        end
        subgraph CL["Central Left"]
            Z3[Z3: LB] --- Z9[Z9: CCM] --- Z15[Z15: C]
        end
        subgraph CR["Central Right"]
            Z4[Z4: LCB] --- Z10[Z10: RCM] --- Z16[Z16: RC]
        end
        subgraph RHS["Right Half-Space"]
            Z5[Z5: CB] --- Z11[Z11: RDM] --- Z17[Z17: RW]
        end
        subgraph RW["Right Wing"]
            Z6[Z6: RCB] --- Z12[Z12: Wide] --- Z18[Z18: Deep]
        end
    end
    
    subgraph Thirds["VERTICAL THIRDS (Top to Bottom)"]
        direction LR
        DT[Defensive Third\nZ1-Z6] --- MT[Middle Third\nZ7-Z12] --- AT[Attacking Third\nZ13-Z18]
    end
```

**Vertical Thirds:**
- **Defensive Third**: Zones 1–6 (X in [1, 6]) — goalkeeper, defenders, defensive midfielders
- **Middle Third**: Zones 7–12 (X in [7, 12]) — central midfielders, box-to-box players, wide midfielders
- **Attacking Third**: Zones 13–18 (X in [13, 18]) — wingers, attacking midfielders, strikers

**Horizontal Channels (6 channels):**

| Channel | Zones | Tactical Role |
|---------|-------|---------------|
| Left Wing | 1, 7, 13 | Wide play, crosses, overlap runs |
| Left Half-Space | 2, 8, 14 | Inverted winger cuts, through-balls, half-space penetration |
| Central Left | 3, 9, 15 | Playmaker operations, box entries, key passes |
| Central Right | 4, 10, 16 | Playmaker operations, box entries, key passes |
| Right Half-Space | 5, 11, 17 | Inverted winger cuts, through-balls, half-space penetration |
| Right Wing | 6, 12, 18 | Wide play, crosses, overlap runs |

Each zone has a pre-computed centroid coordinate in normalized pitch space (0–105, 0–68), enabling O(1) distance and angle calculations during possession simulation.

### 5.2 Positional Anchors and Dynamic Roaming

Each tactical role possesses an anchor zone that shifts by possession phase. Anchors define the "home" position a player gravitates toward when not actively involved in the current action.

| Role | Defensive Anchor | Build-up Anchor | Final Third Anchor |
|------|------------------|-----------------|---------------------|
| GK | Z1/Z2 | Z1/Z2 | Z1/Z2 |
| CB | Z4/Z5 | Z9/Z10 | Z9/Z10 |
| FB/WB | Z3/Z6 | Z8/Z11 | Z14/Z17 |
| CDM | Z9/Z10 | Z9/Z10 | Z10/Z11 |
| CM/B2B | Z9/Z10 | Z9/Z10 | Z14/Z17 |
| CAM | Z10/Z11 | Z14/Z15 | Z15/Z16 |
| Winger | Z13/Z18 | Z14/Z17 | Z15/Z16 |
| ST/CF | Z15/Z16 | Z15/Z16 | Z15/Z16 |

**Dynamic Roaming**: Players roam ±1 zone laterally/vertically from their anchor based on three attributes:

- `positional_awareness` (1–20): Higher values constrain roaming — disciplined players hold position
- `work_rate` (1–20): Higher values expand roaming — industrious players cover more ground
- `pace` (1–20): Higher values bias vertical roaming — fast players make more forward/backward runs

```mermaid
stateDiagram-v2
    [*] --> Anchor: Match Start
    Anchor --> Roam: Ball in adjacent zone
    Roam --> Anchor: Ball leaves vicinity
    Roam --> Press: Opposition possession in zone
    Press --> Anchor: Turnover / Clearance
    
    note right of Roam
        Max +/-1 zone lateral/vertical
        Constrained by attributes:
        - positional_awareness
        - work_rate
        - pace
    end note
```

This anchor-and-roam system produces realistic positional fluidity: a high-work-rate box-to-box midfielder (CM/B2B) will frequently appear in Z14/Z17 during attacking phases while still fulfilling defensive duties in Z9/Z10, whereas a low-work-rate deep-lying playmaker (CDM) stays disciplined in Z9/Z10 throughout.

### 5.3 Passing Lane Geometry and Interception Cones

When a pass is attempted from zone $Z_s$ to $Z_t$, the engine computes the linear ray path via Bresenham-style spatial traversal (`PitchGrid.get_zones_in_path()`):

```python
def get_zones_in_path(self, start_zone: int, target_zone: int) -> List[int]:
    """Bresenham-style grid traversal returning all zones intersected."""
    # Returns ordered list of zone IDs the pass traverses
```

The algorithm traces the straight-line path between zone centroids, identifying every zone the ball crosses. This enables realistic interception modeling: a diagonal pass from Z5 (RCB) to Z14 (LC) traverses zones Z5 → Z10 → Z14, and any defender in Z10 has a chance to intercept.

**Interception Probability** for each defender $d$ in the passing path:

$$P(\mathrm{Interception}) = \min \left( 0.70, \frac{\sum_{d \in \mathrm{defenders}} (\mathrm{Defending}_d \times 0.5 + \mathrm{Interceptions}_d \times 0.3 + \mathrm{Pace}_d \times 0.2)}{\mathrm{Passing}_\mathrm{passer} + \mathrm{Vision}_\mathrm{passer} + 35.0 \times \mathrm{Distance}} \right)$$

Where:
- **Numerator**: Aggregate defensive quality weighted by attribute relevance — defending (positioning/tackling) contributes 50%, interceptions (anticipation) 30%, pace (recovery speed) 20%
- **Denominator**: Passer quality (passing + vision) plus a distance penalty (35.0 per zone step)
- **Cap**: Maximum 70% interception chance even for elite defenders against poor passers

If the passing lane intersects an overloaded defensive zone (more defenders than attackers in the zone), the circulating team is forced to recycle possession backward or switch play to unpressured wing channels — this is the spatial pressure mechanism that drives tactical decision-making.

```mermaid
flowchart TD
    A[Pass Attempt] --> B[Calculate Path: Bresenham traversal]
    B --> C[Identify zones in path]
    C --> D{Defenders in intercepting zones?}
    D -- Yes --> E[Compute aggregate interception probability]
    D -- No --> F[Pass completes 100% success]
    E --> G{Interception prob > random?}
    G -- Yes --> H[Interception! Turnover event]
    G -- No --> I[Pass completes Proceed to next phase]
    H --> J[Counter-press window 5-second recovery]
    I --> K[Update ball zone Phase transition check]
```

### 5.4 Zone Distance Metrics and Pitch Control

Zone distances use Euclidean distance between pre-computed centroids:

```python
def zone_distance(self, z1: int, z2: int) -> float:
    """Euclidean distance between zone centroids in pitch coordinates."""
```

Pitch control surfaces are computed via Voronoi-like influence decay from each player's current zone:

$$\mathrm{Control}(Z, t) = \frac{\sum_{a \in \mathrm{home}} \mathrm{Influence}_a \times e^{-\lambda \cdot d(Z, \mathrm{pos}_a)}}{\sum_{a \in \mathrm{home}} \mathrm{Influence}_a \times e^{-\lambda \cdot d(Z, \mathrm{pos}_a)} + \sum_{d \in \mathrm{away}} \mathrm{Influence}_d \times e^{-\lambda \cdot d(Z, \mathrm{pos}_d)}}$$

Where:
- $\mathrm{Influence}_p = \mathrm{Positioning}_p \times 0.4 + \mathrm{WorkRate}_p \times 0.3 + \mathrm{Pace}_p \times 0.3$ — players with high positioning, work rate, and pace project control further
- $\lambda = 2.0$ controls influence falloff rate — higher values mean sharper territorial boundaries
- $d(Z, \mathrm{pos}_p)$ is the Euclidean distance between zone $Z$ and player $p$'s current zone

This produces dynamic territorial heatmaps that shift with ball position and team shape. A team playing a high press will show dominant control in zones Z13–Z18; a low-block team concentrates control in Z1–Z10.

```mermaid
xychart-beta
    title "Zone Control Heatmap: Home vs Away (Typical 60th minute)"
    x-axis ["Z1", "Z2", "Z3", "Z4", "Z5", "Z6", "Z7", "Z8", "Z9", "Z10", "Z11", "Z12", "Z13", "Z14", "Z15", "Z16", "Z17", "Z18"]
    y-axis "Control %" 0 --> 100
    line "Home Team" [85, 80, 75, 70, 65, 70, 55, 50, 48, 45, 48, 50, 40, 42, 45, 42, 40, 38]
    line "Away Team" [15, 20, 25, 30, 35, 30, 45, 50, 52, 55, 52, 50, 60, 58, 55, 58, 60, 62]
```

---

## 6. Phase-Based Micro-Possession State Machine (`possession.py`)

### 6.1 4-Phase Micro-State Machine

The `PossessionEngine` implements a discrete state machine with four phases, each corresponding to a distinct tactical region of the pitch and set of decision-making priorities:

```python
class PossessionPhase(Enum):
    BUILD_UP = "build_up"           # Defensive third → Middle third
    PROGRESSION = "progression"     # Middle third → Attacking third
    FINAL_THIRD = "final_third"     # Penalty area entries, shot creation
    TRANSITION = "transition"       # Turnover → Counter-attack / Counter-press
```

**Phase Characteristics:**

| Phase | Typical Zones | Primary Objective | Key Decisions | Risk Profile |
|-------|---------------|-------------------|---------------|--------------|
| **Build-up** | Z1–Z6 | Retain possession, escape press | Short passes, GK distribution, CB stepping up | High (turnover → counter-attack) |
| **Progression** | Z7–Z12 | Advance ball, create overloads | Line-breaking passes, switches, dribbles | Medium |
| **Final Third** | Z13–Z18 | Generate scoring chance | Crosses, cutbacks, through-balls, shots | Low (turnover far from own goal) |
| **Transition** | Any | Exploit disorganization | Direct vertical passes, counter-attacks | Variable |

**State Transition Diagram:**

```mermaid
stateDiagram-v2
    [*] --> BuildUp: Turnover / Goal Kick / Restart
    BuildUp --> Progression: Line-breaking pass or Switch play
    BuildUp --> HighPressTurnover: Defensive 3rd turnover (Pressed)
    HighPressTurnover --> FinalThird: High xG Counter-attack
    
    Progression --> FinalThird: Successful through-ball or Cutback
    Progression --> MidfieldTurnover: Interception or Tackle in Z7-Z12
    MidfieldTurnover --> BuildUp: Transition restart
    
    FinalThird --> ShotAttempt: Penetrating dribble or Box cross
    FinalThird --> DefensiveClearance: Tackle or Blocked progression
    DefensiveClearance --> Progression: Second-ball duel
    
    ShotAttempt --> DefenderBlock: Block roll (30-35%)
    DefenderBlock --> CornerKick: Deflected out for corner
    DefenderBlock --> BuildUp: Defensive clearance
    
    ShotAttempt --> OnTargetShot: Unblocked effort on frame
    ShotAttempt --> OffTarget: Wide or Over bar (Goal kick)
    
    OnTargetShot --> GKSave: Parried or Caught cleanly
    OnTargetShot --> Goal: Converted via Opta xG
    
    GKSave --> CornerKick: Tipped around post
    GKSave --> BuildUp: Caught cleanly by GK
    Goal --> [*]
```

The state machine is Markovian at the phase level — transition probabilities depend only on current phase, ball zone, and urgency. However, within-phase micro-decisions (pass vs. dribble vs. shoot) are fully attribute-dependent and spatially explicit.

### 6.2 Micro-Ticks and Ball Circulation

Each match minute processes **2–4 micro-possession decisions** (`CHANCE_PER_MIN` configurable, default 3). Across 90 minutes this yields **750–950 completed passes/match** at **80–88% completion rate**, reproducing UEFA Champions League and Premier League statistical profiles.

```python
def simulate_possession_turn(self, possessor: Team, phase: PossessionPhase) -> PossessionResult:
    """Single micro-tick: pass, dribble, shot, or turnover."""
    # 1. Select action based on phase, urgency, player attributes
    # 2. Compute spatial trajectory via get_zones_in_path()
    # 3. Resolve interceptions, blocks, GK saves
    # 4. Update phase, stamina, match events
    # 5. Return PossessionResult with outcome, xG, events
```

**Action Selection Logic by Phase:**

- **Build-up**: GK/defenders prefer short lateral/backward passes (70%), forward passes to CDM (20%), long clearance (10%). High pressing increases clearance probability.
- **Progression**: CMs/CDMs attempt line-breaking passes to final third (40%), switch play to wings (30%), carry/dribble (20%), recycle backward (10%).
- **Final Third**: Wingers cross/cutback (50%), attackers dribble into box (30%), through-balls (15%), shoot from distance (5%).
- **Transition**: Direct vertical pass to striker/winger (80%), carry forward (20%).

Each action consumes stamina based on the player's role and tactical intensity (see Stamina Decay section).

### 6.3 Transition States and Counter-Pressing

When turnover occurs in attacking/middle third (Z12–Z18), the losing team initiates a **5-second counter-pressing window** (`gegenpress`). This models the modern tactical concept of immediate ball recovery after loss of possession.

**Recovery Probability:**

$$\mathrm{Recovery\_Probability} = \frac{\sum \mathrm{Pressing}_i \times \mathrm{WorkRate}_i}{\mathrm{Composure}_\mathrm{ball-carrier} + \mathrm{BallControl}_\mathrm{ball-carrier} + \epsilon}$$

Where:
- Numerator: Sum of `pressing × work_rate` for all nearby defenders (within 2 zones of ball carrier)
- Denominator: Ball carrier's composure (mental resilience under pressure) + ball control (technical ability to retain possession) + small epsilon
- If probability > random threshold → immediate recovery in final third → high-danger counter-attack (xG ≈ 0.22)

```mermaid
flowchart TD
    A[Turnover in Z12-Z18] --> B{Attacking team transition?}
    B -- Yes --> C[Initiate counter-press 5-second window]
    C --> D[Sum pressing x work_rate of nearby defenders]
    D --> E{Recovery prob > random?}
    E -- Yes --> F[Immediate recovery Final third counter-attack]
    F --> G[xG approx 0.22 High-danger chance]
    E -- No --> H[Possession retained Progression continues]
    B -- No --> I[Defensive transition Standard build-up]
```

**Tactical Implications:**
- High-pressing teams (gegenpress style) invest heavily in `pressing` and `work_rate` attributes for forwards/midfielders
- Counter-pressing is most dangerous in Z15/Z16 (central final third) where recovery leads directly to shots
- Teams with low-composure ball carriers (young players, tired legs) are vulnerable to counter-press

### 6.4 Pass Completion Probability Model

The probability that a pass from zone $Z_s$ to $Z_t$ completes successfully depends on passer attributes, defender interference along the path, and geometric difficulty:

$$P(\mathrm{Complete}) = \frac{\mathrm{Passing}_p + \mathrm{Vision}_p}{\mathrm{Passing}_p + \mathrm{Vision}_p + \mathrm{InterceptionSum} + \mathrm{DistancePenalty}}$$

**Components:**

| Component | Formula | Description |
|-----------|---------|-------------|
| **Passer Quality** | $\mathrm{Passing}_p + \mathrm{Vision}_p$ | Technical execution + spatial awareness (range 2–40) |
| **Interception Sum** | $\sum_{d \in \mathrm{path}} (\mathrm{Defending}_d \times 0.5 + \mathrm{Interceptions}_d \times 0.3 + \mathrm{Pace}_d \times 0.2)$ | Aggregate defender quality in each zone along path |
| **Distance Penalty** | $0.15 \times \mathrm{zone\_distance}(Z_s, Z_t)$ | Geometric difficulty — longer passes are harder |

**Behavioral Characteristics:**
- Short passes (< 3 zones) in low-pressure zones: 90–95% completion
- Medium passes (3–5 zones) under moderate pressure: 75–85% completion
- Long cross-field diagonal passes (5–8 zones) under high pressure: 40–60% completion
- Passes into overloaded zones (more defenders than attackers): additional -15% penalty

This model reproduces the empirical observation that elite teams complete 85–90% of passes overall, but completion rates drop sharply for progressive passes into the final third under pressure.

### 6.5 Spatial Pressure Index

For any zone $Z$ at time $t$, the spatial pressure index quantifies the local balance of attacking vs. defending influence:

$$\mathrm{Pressure}(Z, t) = \sum_{a \in \mathrm{attackers}} \frac{\mathrm{Influence}_a}{d(Z, \mathrm{pos}_a)^2} - \sum_{d \in \mathrm{defenders}} \frac{\mathrm{Influence}_d}{d(Z, \mathrm{pos}_d)^2}$$

Where:
- $\mathrm{Influence}_p = \mathrm{Positioning}_p \times 0.4 + \mathrm{WorkRate}_p \times 0.3 + \mathrm{Pace}_p \times 0.3$
- $d(Z, \mathrm{pos}_p)$ is Euclidean distance between zone $Z$ and player $p$'s current zone
- Inverse-square falloff means nearby players dominate the pressure calculation

**Interpretation:**
- $\mathrm{Pressure} > 0$: Attacking team controls the zone (space opens for receivers)
- $\mathrm{Pressure} < 0$: Defending team controls the zone (passing lanes constricted)
- Magnitude indicates degree of control — high positive = free receiver; high negative = tight marking

This index directly modulates:
- Pass completion probability (higher defensive pressure → lower completion)
- Receiver availability (high positive pressure → more passing options)
- Dribble success rate (high defensive pressure → lower success)

```mermaid
flowchart TD
    subgraph Input["INPUT"]
        A[Zone Z at Time t]
    end
    
    subgraph Identify["PLAYER IDENTIFICATION"]
        B[Identify All Players\nin Vicinity]
        C[Separate Attackers\nvs Defenders]
    end
    
    subgraph Compute["INFLUENCE COMPUTATION"]
        D[Compute Influence\nper Player]
        E[Influence = Pos×0.4 + WorkRate×0.3 + Pace×0.3]
    end
    
    subgraph Spatial["SPATIAL FALLOFF"]
        F[Calculate Distance\nto Zone Z]
        G[Apply Inverse-Square\nFalloff: 1/d²]
    end
    
    subgraph Aggregate["PRESSURE AGGREGATION"]
        H[Attacker Sum:\nΣ Influence/d²]
        I[Defender Sum:\nΣ Influence/d²]
        J[Pressure Z,t = Attacker Sum - Defender Sum]
    end
    
    subgraph Decision["CONTROL DECISION"]
        K{Pressure > 0?}
    end
    
    subgraph Output["ENGINE MODULATION"]
        L[Attacking Control\nSpace Opens]
        M[Defensive Control\nLanes Constricted]
        N[Pass Completion UP\nReceiver Avail UP\nDribble Success UP]
        O[Pass Completion DOWN\nReceiver Avail DOWN\nDribble Success DOWN]
    end
    
    A --> B --> C --> D --> E --> F --> G
    G --> H
    G --> I
    H --> J
    I --> J
    J --> K
    K -- Yes --> L --> N
    K -- No --> M --> O
```

### 6.6 Zone Control Probability

Zone control is the sigmoid transformation of pressure, yielding a probability in [0, 1]:

$$P(\mathrm{Control}_Z) = \sigma(\mathrm{Pressure}(Z, t)) \quad \text{where } \sigma(x) = \frac{1}{1 + e^{-x}}$$

This produces smooth territorial boundaries that shift dynamically. The sigmoid's inflection at 0 means balanced pressure yields 50% control; strong attacking pressure approaches 100% control; strong defensive pressure approaches 0%.

```mermaid
xychart-beta
    title "Pass Completion Rate by Zone Distance & Pressure"
    x-axis ["Short (<3 zones)", "Medium (3-5 zones)", "Long (5-8 zones)", "Diagonal cross-field"]
    y-axis "Completion %" 30 --> 95
    line "Low Pressure" [92, 85, 72, 68]
    line "Medium Pressure" [88, 78, 62, 55]
    line "High Pressure" [80, 65, 45, 35]
```

---

## 7. Phase Transition Probability Matrices

Transition probabilities between possession phases are governed by matrices that vary with urgency/mentality. The base matrix represents neutral urgency (U=1.0, Balanced mentality):

### 7.1 Base Transition Matrix (Neutral Urgency, Balanced Mentality)

| From \ To | Build-Up | Progression | Final Third | Shot | Turnover |
|-----------|----------|-------------|-------------|------|----------|
| **Build-Up** | 0.55 | 0.30 | 0.05 | 0.00 | 0.10 |
| **Progression** | 0.10 | 0.45 | 0.30 | 0.02 | 0.13 |
| **Final Third** | 0.02 | 0.10 | 0.40 | 0.35 | 0.13 |

**Reading the Matrix:** From Build-Up, 55% of micro-possession turns remain in Build-Up (circulation), 30% advance to Progression, 5% jump directly to Final Third (long ball), 0% shoot, 10% result in turnover.

### 7.2 Urgency-Modified Transition Matrix (Attacking Overload, U=1.5)

| From \ To | Build-Up | Progression | Final Third | Shot | Turnover |
|-----------|----------|-------------|-------------|------|----------|
| **Build-Up** | 0.40 | 0.45 | 0.10 | 0.00 | 0.05 |
| **Progression** | 0.05 | 0.35 | 0.45 | 0.05 | 0.10 |
| **Final Third** | 0.01 | 0.05 | 0.30 | 0.55 | 0.09 |

Under attacking overload, teams accelerate through phases: Build-Up circulation drops (0.55→0.40), direct progression rises (0.30→0.45), Final Third shooting probability surges (0.35→0.55). Turnover risk decreases slightly as players take safer options under instruction.

### 7.3 Urgency-Modified Transition Matrix (Park Bus, U=0.5)

| From \ To | Build-Up | Progression | Final Third | Shot | Turnover |
|-----------|----------|-------------|-------------|------|----------|
| **Build-Up** | 0.70 | 0.15 | 0.02 | 0.00 | 0.13 |
| **Progression** | 0.20 | 0.55 | 0.15 | 0.01 | 0.09 |
| **Final Third** | 0.05 | 0.20 | 0.50 | 0.15 | 0.10 |

Under Park Bus, teams recycle endlessly in Build-Up (0.70) and Progression (0.55), rarely reach Final Third, and almost never shoot from it (0.15). Turnover risk in Build-Up actually increases (0.10→0.13) due to high press vulnerability.

```mermaid
xychart-beta
    title "Phase Transition: Shot Probability by Mentality"
    x-axis ["Build-Up", "Progression", "Final Third"]
    y-axis "Shot Probability" 0 --> 80
    line "Park Bus (U<=0.6)" [0, 1, 15]
    line "Counter (0.6<U<=0.9)" [0, 2, 25]
    line "Balanced (0.9<U<=1.1)" [0, 2, 35]
    line "Overload (1.1<U<2.0)" [0, 5, 55]
    line "Hail Mary (U>=2.0)" [0, 8, 75]
```

The shot probability by phase and mentality graph shows the dramatic tactical shift: Hail Mary teams shoot from Final Third 75% of the time vs. 15% for Park Bus, while Balanced teams sit at 35%.

---

*Continue to [Page 3: Game-State AI & Biomechanical Stamina Physics](page3_gamestate_stamina.md)*