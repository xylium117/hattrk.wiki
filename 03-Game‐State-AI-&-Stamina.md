Dynamic Game-State AI & Biomechanical Stamina Physics

## 7. Dynamic Game-State AI & Mentalities (`gamestate.py`)

### 7.1 Tactical Urgency Matrix

The `GameStateManager` evaluates team urgency at **5-minute intervals** and immediately following any goal, red card, or substitution:

$$\text{Urgency} = \text{clamp} \left( 1.0 + \frac{\text{Deficit} \times 0.6 \times \text{Elapsed}}{90.0} - \frac{\text{Lead} \times 0.4 \times \text{Elapsed}}{90.0}, \; 0.4, \; 2.5 \right)$$

Where:
- $\text{Deficit} = \max(0, \text{OpponentGoals} - \text{OwnGoals})$
- $\text{Lead} = \max(0, \text{OwnGoals} - \text{OpponentGoals})$
- $\text{Elapsed} = \text{CurrentMinute} \in [0, 90]$

```mermaid
flowchart TD
    A[Match Event: Goal / Red Card / Sub / 5-min tick] --> B[Calculate Deficit and Lead]
    B --> C[Compute Urgency U from Deficit, Lead, Elapsed]
    C --> D[Clamp to 0.4 - 2.5]
    D --> E{Determine Mentality from thresholds}
    E --> F[Apply Mentality Modifiers]
    F --> G[Update: Formation, Pressing, Passing Risk, Line Height, Sub Priority]
    
    H[Manager Risk Tolerance 0.5 - 1.5] --> E
    I[Competition Type League/Cup/Continental] --> E
    J[Home/Away Status] --> E
```

**Urgency Interpretation:**

| Urgency Range | Mentality | Tactical Behavior |
|---------------|-----------|-------------------|
| $U \leq 0.6$ | **Park the Bus** | All 10 outfielders compress Z1–Z6; passing risk → 0; opponent final-third resistance +45% |
| $0.6 < U \leq 0.9$ | **Controlled Counter** | Mid-block Z7–Z10; safe circulation; quick vertical through-balls to pace wingers |
| $0.9 < U \leq 1.1$ | **Balanced** | Standard positional anchors; default formation shape |
| $1.1 < U < 2.0$ | **Attacking Overload** | Fullbacks overlap Z13/Z18; pressing line pushes Z11/Z12 |
| $U \geq 2.0$ | **Hail Mary** | Trailing past 82'; CB pushed forward as target man (Z15/Z16); aerial duels +60% |

```mermaid
xychart-beta
    title "Urgency Curves: Scoreline Evolution Over 90 Minutes"
    x-axis ["0'", "15'", "30'", "45'", "60'", "75'", "90'"]
    y-axis "Urgency" 0.4 --> 2.5
    line "0-0 (Level)" [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
    line "1-0 Lead" [1.0, 0.95, 0.87, 0.80, 0.73, 0.67, 0.60]
    line "0-1 Behind" [1.0, 1.10, 1.20, 1.30, 1.40, 1.50, 1.60]
    line "0-2 Behind" [1.0, 1.20, 1.40, 1.60, 1.80, 2.00, 2.20]
    line "0-3 Behind" [1.0, 1.30, 1.60, 1.90, 2.20, 2.50, 2.50]
```

### 7.2 Five Dynamic Mentalities

```python
class GameState(Enum):
    PARK_BUS = "park_bus"           # <=0.6
    CONTROLLED_COUNTER = "controlled_counter"  # (0.6, 0.9]
    BALANCED = "balanced"           # (0.9, 1.1]
    ATTACKING_OVERLOAD = "attacking_overload"  # (1.1, 2.0)
    HAIL_MARY = "hail_mary"         # >=2.0
```

**Mentality Transitions** (`evaluate_mentality_shifts()`):
- Evaluated every 5 minutes + event triggers (goal, red card, sub)
- Hysteresis: requires sustained urgency shift to prevent oscillation
- Manager risk tolerance modulates thresholds (`manager.risk_tolerance ∈ [0.5, 1.5]`)

```mermaid
stateDiagram-v2
    [*] --> Balanced: Kickoff
    Balanced --> ControlledCounter: Lead >=1, t>30
    Balanced --> AttackingOverload: Deficit >=1, t>30
    ControlledCounter --> ParkBus: Lead >=2, t>60
    ControlledCounter --> Balanced: Level / Lead lost
    AttackingOverload --> HailMary: Deficit >=2, t>80
    AttackingOverload --> Balanced: Level / Lead gained
    HailMary --> AttackingOverload: Deficit reduced to 1
    ParkBus --> ControlledCounter: Lead reduced to 1
    
    note right of Balanced
        Hysteresis: 0.05 buffer
        between thresholds
        prevents oscillation
    end note
```

### 7.3 Mentality Effects on Engine Parameters

### 7.3 Mentality Effects on Engine Parameters

```mermaid
xychart-beta
    title "Possession Engine Modifiers by Mentality"
    x-axis ["Progression Speed", "Shot Frequency", "Cross Rate", "Dribble Rate"]
    y-axis "Multiplier" 0.4 --> 2.0
    line "Park Bus" [0.7, 0.5, 0.6, 0.5]
    line "Controlled Counter" [0.9, 0.8, 0.8, 0.9]
    line "Balanced" [1.0, 1.0, 1.0, 1.0]
    line "Attacking Overload" [1.2, 1.3, 1.4, 1.2]
    line "Hail Mary" [1.5, 1.8, 1.6, 1.5]
```

```mermaid
xychart-beta
    title "Defensive Action Multipliers by Mentality"
    x-axis ["Interception Rate", "Tackle Aggression", "Foul Rate"]
    y-axis "Multiplier" 0.5 --> 1.7
    line "Park Bus" [0.6, 0.7, 1.3]
    line "Controlled Counter" [0.8, 0.9, 1.1]
    line "Balanced" [1.0, 1.0, 1.0]
    line "Attacking Overload" [1.3, 1.2, 0.9]
    line "Hail Mary" [1.6, 1.4, 0.7]
```

```mermaid
xychart-beta
    title "Defensive Line Height Offset by Mentality"
    x-axis ["Park Bus", "Controlled Counter", "Balanced", "Attacking Overload", "Hail Mary"]
    y-axis "Offset (m)" -20 --> 20
    line "Line Height" [-15, -5, 0, 5, 15]
```

### 7.4 In-Match Emergency Shape Adjustments

| Scenario | Adjustment | Code Location |
|----------|------------|---------------|
| Trailing late (78'+, >=2 goals) | CB → Target man in Z15/Z16 | `GameStateManager.emergency_forward_shift()` |
| Leading late (75'+, >=1 goal) | Fortress 5-3-2 transition | `CoachAI.make_fortress_substitution()` |
| Red card | Compact 4-4-1 / 5-3-1 | `GameStateManager.numerical_disadvantage()` |

---

## 8. Biomechanical Stamina & Fatigue Physics (`possession.py`)

### 8.1 Non-Linear Aerobic and Anaerobic Decay

Stamina decay per minute $m$ modeled as function of player's stamina attribute, tactical pressing intensity, and positional workload:

$$\Delta S(m) = \text{base decay} \times \left(1.0 + \frac{90.0 - S_{\text{stat}}}{100.0}\right) \times M_{\text{tactics}} \times M_{\text{position}}$$

Where $\text{base decay} = 0.0044$ (0.44% per minute at reference stamina).

```mermaid
flowchart TD
    A[Action Occurs: Pass/Dribble/Sprint/Tackle] --> B[Lookup Player Stamina Attribute]
    B --> C[Calculate Stamina Factor]
    C --> D[Lookup M_tactics from current mentality]
    D --> E[Lookup M_position from player role]
    E --> F[Compute Decay]
    F --> G[Apply to current_fitness]
    G --> H{fitness < 65%?}
    H -- Yes --> I[Exponential attribute degradation kicks in]
    H -- No --> J[Attributes at 100%]
```

**Mathematical Formulation (LaTeX):**

$$\Delta S(m) = \text{base decay} \times \left(1.0 + \frac{90.0 - S_{\text{stat}}}{100.0}\right) \times M_{\text{tactics}} \times M_{\text{position}}$$

Where $\text{base decay} = 0.0044$.

**Implementation** (`_decay_fitness()`):
```python
def _decay_fitness(self, minute: int):
    for player in all_players:
        base = 0.0044
        stamina_factor = 1.0 + (90.0 - player.stamina) / 100.0
        tactical_mult = self.get_tactical_multiplier(player.team)
        positional_mult = self.get_positional_multiplier(player.position)
        decay = base * stamina_factor * tactical_mult * positional_mult
        player.fitness = max(0.0, player.fitness - decay)
```

### 8.2 Tactical Pressing & Positional Demand Multipliers

| Tactical Philosophy | $M_{\text{tactics}}$ | Description |
|---------------------|----------------------|-------------|
| **High Press / Gegenpress** | **1.32×** | Collective pressing, high defensive line |
| **Tiki-Taka / Possession** | **1.08×** | Constant circulation, positional rotations |
| **Balanced / Standard** | **1.00×** | Baseline reference |
| **Direct Counter** | **0.92×** | Deeper block, fewer pressing actions |
| **Low Block / Park the Bus** | **0.78×** | Minimal pressing, compact structure |
| *Passive Bench* | *0.00×* | No decay |

| Positional Role | $M_{\text{position}}$ | Distance Profile |
|-----------------|----------------------|------------------|
| **Box-to-Box Midfielder (CM/B2B)** | **1.25×** | 12.0–13.5 km/match |
| **Attacking Wingbacks (LWB/RWB)** | **1.25×** | High-speed flank overlaps |
| **Wingers & Forwards (LW/RW/ST)** | **1.10×** | Explosive sprinting bursts |
| **Defensive Midfielders (CDM)** | **1.00×** | Spatial shielding & duels |
| **Central Defenders (CB)** | **0.85×** | Positional compactness |
| **Goalkeepers (GK)** | **0.15×** | Minimal displacement |

```mermaid
xychart-beta
    title "M_tactics × M_position Combined Multipliers"
    x-axis ["Park Bus CB", "Balanced CM", "Overload B2B", "Hail Mary WB", "Counter ST", "GK (any)"]
    y-axis "Total Multiplier" 0 --> 1.7
    bar "Multiplier" [0.66, 1.0, 1.56, 1.625, 1.0, 0.15]
```

### 8.3 Stamina Decay Curves (90 Minutes)

```mermaid
xychart-beta
    title "Player Stamina Decay Curves (90 Minutes)"
    x-axis ["0'", "15'", "30'", "45'", "60'", "75'", "90'"]
    y-axis "Stamina %" 30 --> 100
    line "Low Block / CB (0.78×)" [100, 95, 90, 85, 79, 74, 68]
    line "Balanced / Winger (1.10×)" [100, 93, 86, 79, 71, 62, 54]
    line "High Press / Box-to-Box (1.65×)" [100, 90, 80, 69, 58, 47, 36]
    line "Hail Mary / Wingback (1.65×)" [100, 90, 80, 69, 58, 47, 36]
```

### 8.4 Effective Attribute Degradation (< 65% Stamina Threshold)

When physical fitness drops below 65%, cognitive and physical attributes degrade exponentially:

$$\mathrm{pace}_\mathrm{eff} = \mathrm{pace} \times \left(0.85 + 0.15 \times \frac{S}{100}\right)$$

$$\mathrm{defending}_\mathrm{eff} = \mathrm{defending} \times \left(0.82 + 0.18 \times \frac{S}{100}\right)$$

$$\mathrm{passing}_\mathrm{eff} = \mathrm{passing} \times \left(0.88 + 0.12 \times \frac{S}{100}\right)$$

Where $S$ = current stamina percentage (0–100).

```mermaid
xychart-beta
    title "Effective Attribute % vs Stamina"
    x-axis ["100%", "90%", "80%", "70%", "65%", "60%", "50%", "40%", "30%", "20%", "10%"]
    y-axis "Effective %" 20 --> 100
    line "Pace / Accel / Agility" [100, 100, 100, 100, 100, 92, 79, 66, 53, 40, 27]
    line "Defending / Strength" [100, 100, 100, 100, 100, 95, 85, 75, 65, 55, 45]
    line "Passing / Technical" [100, 100, 100, 100, 100, 97, 89, 81, 73, 65, 57]
    line "Mental (invariant)" [100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100]
```

**Fatigue-Induced Turnover Cascade:**
- Midfielders < 50% stamina: **+35% unforced passing turnovers** in defensive third
- Exhausted defenders beaten for pace: **+45% tactical fouls** (cynical foul surge)
- **Second-half card distribution**: 62% of cards occur post-55th minute (matches real football)

### 8.5 Recovery Dynamics

- **Half-time**: All players recover 8–12% stamina (scaled by `stamina` attribute)
- **Substitutions**: Fresh players enter at 100% fitness
- **Water breaks** (extreme heat): +3% recovery per break

```mermaid
xychart-beta
    title "Stamina Recovery at Half-Time"
    x-axis ["Elite (20)", "Good (15)", "Avg (10)", "Poor (5)"]
    y-axis "Recovery %" 0 --> 15
    line "Recovery" [12, 10, 8, 6]
```

### 8.6 Extra Time & Penalty Shootout Stamina Effects

**Additional Decay (Minutes 91-120):**
```python
et_multiplier = 1.0 + (minute - 90) * 0.01
# Minute 100: 1.10×
# Minute 110: 1.20×
# Minute 120: 1.30×
```

**Cramp Threshold:**
- Stamina < 15% → cramp risk per minute
- `cramp_prob = (15 - stamina) * 0.02`
- Cramp = forced substitution or severe attribute penalty (-50% pace)

**Penalty Shootout Composure:**
```python
penalty_composure = composure * (0.7 + 0.3 * stamina_ratio)
# Tired players more likely to miss
# GK stamina affects save probability similarly
```

```mermaid
xychart-beta
    title "Extra Time Stamina Decay Escalation"
    x-axis ["90'", "95'", "100'", "105'", "110'", "115'", "120'"]
    y-axis "Decay Multiplier" 1.0 --> 1.4
    line "ET Multiplier" [1.0, 1.05, 1.10, 1.15, 1.20, 1.25, 1.30]
```

---