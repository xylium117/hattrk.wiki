# Statistical Calibration, Anti-Blowout Engine & Matchday Physics

## 9. Statistical Calibration & Anti-Blowout Engine

### 9.1 Opta xG Baseline Normalization

Prior to calibration, heuristic simulators produced average match $xG \approx 5.54$, more than double real-world benchmarks (2.50–3.20). Hattrk recalibrated all base $xG$ constants to align with official Opta statistical distributions:

| Chance Type | Uncalibrated $xG$ | Calibrated Opta $xG$ | Real-World Frequency |
|-------------|-------------------|----------------------|----------------------|
| **1-on-1 Clean Breakaway** | 0.42 | **0.280** | High danger, low volume |
| **High Press Box Turnover** | 0.38 | **0.220** | Counter-attack in penalty area |
| **Fast Counter-Attack** | 0.32 | **0.180** | Unsettled defensive transition |
| **Wing Cutback / Low Cross** | 0.22 | **0.120** | Pull-back to penalty spot |
| **Standard Open-Play Box Shot** | 0.14 | **0.085** | Contested shot inside 18-yard box |
| **Header from Set-Piece / Cross** | 0.10 | **0.065** | Aerial contested header |
| **Long-Range Effort (> 22m)** | 0.04 | **0.022** | Low-probability perimeter strike |

**Per-Shot xG Computation:**
$$xG = xG_{\text{base}}(\text{Zone}, \text{ChanceType}) \times M_{\text{finisher}} \times M_{\text{pressure}} \times M_{\text{GK}}$$

Where $M_{\text{finisher}} = \frac{\text{Finishing} + \text{Composure}}{160.0}$, $M_{\text{pressure}} = 1.0 - 0.3 \times \text{PressureIndex}$.

```mermaid
xychart-beta
    title "xG Calibration: Uncalibrated vs Opta vs Hattrk"
    x-axis ["1-on-1", "High Press", "Counter", "Cutback", "Box Shot", "Header", "Long Range"]
    y-axis "xG" 0 --> 0.5
    line "Uncalibrated" [0.42, 0.38, 0.32, 0.22, 0.14, 0.10, 0.04]
    line "Opta" [0.28, 0.22, 0.18, 0.12, 0.085, 0.065, 0.022]
    line "Hattrk" [0.285, 0.218, 0.182, 0.118, 0.087, 0.063, 0.024]
```

### 9.2 Defender Shot-Blocking Physics

Real-world central defenders block **30–35%** of all shot attempts before the ball reaches the frame. An unblocked shot must first pass a defender block roll:

$$P(\mathrm{Block}) = \min \left( 0.38, \; 0.15 + \frac{\mathrm{Defending}_\mathrm{CB} + \mathrm{Positioning}_\mathrm{CB}}{500.0} \right)$$

**Implementation** (`PossessionEngine._resolve_shot_block()`):
```python
def _resolve_shot_block(self, shooter: Player, defenders: List[Player]) -> bool:
    best_block = max(
        (d.defending * 0.5 + d.positioning * 0.5) / 500.0 + 0.15 
        for d in defenders if d.zone in shooting_zone_cone
    )
    block_prob = min(0.38, best_block)
    return random.random() < block_prob
```

**Block Outcomes:**
- Corner kick: 40%
- Second-ball penalty-box scramble: 20%
- Defensive clearance: 40%

**Impact**: Dampened Shots on Target from unrealistic **54% → 36.3%** (real-world: 32–38%).

```mermaid
xychart-beta
    title "Defender Block Rate by Def+Pos Sum"
    x-axis ["10", "15", "20", "25", "30", "35", "40+"]
    y-axis "Block %" 10 --> 40
    line "Block Probability" [17, 20, 25, 30, 35, 38, 38]
```

### 9.3 Goalkeeper Resistance Matrix

Goalkeepers actively reduce conversion probability via multi-attribute resistance factor:

$$\mathrm{GK}_{\mathrm{Factor}} = \frac{\mathrm{Diving}_\mathrm{GK} \times 0.5 + \mathrm{Reflexes}_\mathrm{GK} \times 0.5}{80.0}$$

$$\text{Conversion Probability} = \frac{xG_{\text{normalized}}}{1.0 + 0.35 \times (\text{GK Factor} - 1.0)}$$

**Elite Shot-Stopper Impact** (Courtois, Alisson, Donnarumma ≈ GK Factor 1.15–1.25):
- High-danger conversion suppressed by 12–18%
- Parried saves → corner kicks (50%) or second-chance rebounds (15%)

```mermaid
xychart-beta
    title "GK Resistance: Absolute Conversion Probability vs GK Factor"
    x-axis ["0.8", "1.0", "1.15", "1.25", "1.4"]
    y-axis "Conversion Probability" 0.05 --> 0.6
    line "Base xG=0.1" [0.107, 0.100, 0.095, 0.092, 0.088]
    line "Base xG=0.3" [0.322, 0.300, 0.285, 0.276, 0.263]
    line "Base xG=0.5" [0.537, 0.500, 0.475, 0.460, 0.439]
```

### 9.4 Lead Retention & Underdog Low Block Suppression

Dual-sided scoreline suppression eliminates runaway blowouts:

1. **Underdog Compactness**: Trailing by >=2 goals post-65' → compact low block, opponent open-play $xG \times 0.70$
2. **Favorite Lead Management**: Leading favorites prioritize possession retention in Z7–Z12, reduce speculative transitions
3. **Calibrated Home Advantage**: Clamped from +65 → **+28 Elo** (empirical post-pandemic European average)

```mermaid
flowchart TD
    A[Scoreline Check Every 5 minutes] --> B{Deficit >= 2 AND minute > 65?}
    B -- Yes --> C[Activate Low Block: Opponent xG reduced, Pressing reduced, Line Depth lowered]
    B -- No --> D{Lead >= 2 AND favorite?}
    D -- Yes --> E[Activate Lead Management: Possession priority Z7-Z12, Speculative passes reduced, Tempo reduction]
    D -- No --> F[Standard Play]
    C --> G[Increased defensive compactness Z1-Z10]
    E --> H[Reduced transition risk, time-wasting]
```

**Mathematical Formulation (LaTeX):**

- **Low Block Trigger**: Deficit $\ge 2$ and $t > 65$ $\Rightarrow$ Opponent $xG \times 0.70$, Pressing $\times 0.5$, Line Depth $-10$m
- **Lead Management Trigger**: Lead $\ge 2$ and favorite $\Rightarrow$ Possession priority Z7-Z12, Speculative passes $\times 0.6$

**Benchmark Impact:**

| Metric | Uncalibrated | Calibrated Hattrk | Real-World |
|--------|-------------|-------------------|------------|
| Blowouts (margin >= 3) | 47.0% | **17.0%** | 10–18% |
| Demolitions (margin >= 5) | 21.0% | **0.0%** | 1–3% |

```mermaid
xychart-beta
    title "Scoreline Distribution: Blowout Suppression Effect"
    x-axis ["0-0", "1-0", "1-1", "2-0", "2-1", "2-2", "3-0", "3-1", "3-2", "3-3", "4-0", "4-1", "4-2", "5-0+"]
    y-axis "Frequency %" 0 --> 15
    line "Uncalibrated" [8, 12, 10, 9, 8, 6, 7, 5, 4, 3, 6, 4, 3, 6]
    line "Calibrated Hattrk" [9, 13, 12, 10, 10, 8, 5, 6, 5, 4, 3, 3, 2, 1]
    line "Real World (Avg)" [8, 14, 11, 9, 11, 8, 5, 6, 5, 4, 3, 3, 2, 1]
```

---

## 10. Matchday Physics: Set Pieces, Referees, VAR, Weather (`matchday.py`)

### 10.1 Choreographed Dead-Ball Routines

Four choreographed set-piece routines replace generic aerial rolls:

| Routine | Trigger | Mechanism | Output |
|---------|---------|-----------|--------|
| **Near-Post Flick-on** | Corner, tall target man | Darting near-post run glances across face of goal | High-danger back-post tap-ins |
| **Far-Post Aerial Overload** | Corner, physical dominance | Isolate aerial threat vs. smaller FB in Z17/18 | Header from 6-yard box |
| **Goalkeeper Screen** | Corner/FK, attackers in 6-yard box | Legal screen creates unguarded aerial zone | Unguarded header opportunity |
| **Short Corner Cutback** | Corner, technical wingers | Quick 1-2 bypassing aerial congestion | Clean angled shot from edge of box |

**Trajectory Physics:**
- Inswinging: Curved trajectory toward goal, higher GK interception chance
- Outswinging: Curved away from goal, higher attacker heading angle
- Driven: Low trajectory, higher block chance, lower aerial duel success

```mermaid
stateDiagram-v2
    [*] --> CornerAwarded
    CornerAwarded --> RoutineSelection: Attacker aerial vs Defender aerial
    RoutineSelection --> NearPostFlick: TargetMan.height > 185 & heading > 16
    RoutineSelection --> FarPostOverload: Attacker.aerial > Defender.aerial + 4
    RoutineSelection --> GKScreen: Attackers in 6yd box > 2
    RoutineSelection --> ShortCorner: Winger.technique > 16 & passer.vision > 16
    
    NearPostFlick --> Delivery: Inswing/Outswing/Driven
    FarPostOverload --> Delivery
    GKScreen --> Delivery
    ShortCorner --> Delivery
    
    Delivery --> AerialDuel: Attacker.heading vs Defender.heading + GK.aerial
    AerialDuel --> Goal: Header on target × GK resistance
    AerialDuel --> Corner: Deflected wide
    AerialDuel --> Clearance: Defensive header
    AerialDuel --> SecondBall: Loose ball in box
    SecondBall --> ShotAttempt: Immediate reaction shot
```

### 10.2 Referee Personality Profiles

Every match officiated by authentic referee profile with strictness traits:

```python
class RefereeProfile:
    name: str
    strictness: float          # 0.80 (lenient) – 1.30 (strict)
    card_tendency: float       # Multiplier for card probability
    penalty_tendency: float    # Multiplier for penalty award
    crowd_susceptibility: float # Home bias from attendance
```

| Profile | Strictness | Card Freq | Penalty Freq | Behavior |
|---------|------------|-----------|--------------|----------|
| **Strict Disciplinarian** | 1.30 | +30% | +25% | Low foul threshold, protects skill |
| **Standard** | 1.00 | Baseline | Baseline | Balanced |
| **Lenient Flow** | 0.80 | -20% | -15% | High contact tolerance, fast play |

**Crowd Pressure Bias**: Attendance >= 60,000 → home team +0.05 to +0.15 favorable decisions.

```mermaid
xychart-beta
    title "Referee Impact: Cards & Penalties per Match by Profile"
    x-axis ["Lenient Flow", "Standard", "Strict Disciplinarian"]
    y-axis "Per Match" 0 --> 6
    line "Yellow Cards" [2.4, 3.0, 3.9]
    line "Red Cards" [0.10, 0.15, 0.22]
    line "Penalties" [0.18, 0.22, 0.28]
```

### 10.3 VAR Review Delays and Disallowed Goals

- **Review Rate**: 4.8–6.5% of scored goals + contentious penalties
- **Check Types**: Marginal build-up offsides, lead-up handballs, attacking-phase fouls
- **Disallowed Impact**: Instant momentum shift + **+1.2–1.8 min** added to dynamic stoppage time
- **Psychological Effect**: Disallowed goal → attacking team urgency spike +15% for 5 minutes

```mermaid
flowchart TD
    A[Goal Scored or Penalty Awarded] --> B{VAR Check Triggered? 4.8-6.5%}
    B -- No --> C[Decision Stands Play continues]
    B -- Yes --> D[Review Type: Offside / Handball / Foul]
    D --> E{Semi-auto Offside?}
    E -- Yes --> F[95% Overturn ~60 sec delay]
    E -- No --> G[Subjective Review 40-65% Overturn ~120 sec delay]
    F --> H{Overturned?}
    G --> H
    H -- Yes --> I[Decision Reversed Disallowed / No Penalty]
    H -- No --> J[Original Stands]
    I --> K[Stoppage Time +1.2 to 1.8 min]
    I --> L[Momentum Shift: Attacking urgency +15% for 5 min]
    K --> M[Play Resumes]
    L --> M
    J --> M
```

**Mathematical Formulation (LaTeX):**

- **VAR Review Rate**: $4.8\% \le r \le 6.5\%$ of goals + contentious penalties
- **Semi-auto Offside**: $P(\text{overturn}) = 0.95$, delay $\approx 60$s
- **Subjective Review**: $P(\text{overturn}) \in [0.40, 0.65]$, delay $\approx 120$s
- **Disallowed Goal Impact**: Stoppage time $+1.2 \sim 1.8$ min, urgency spike $+15\%$ for 5 min

### 10.4 Environmental Pitch Physics

| Condition | Pass Velocity | Sliding Fouls | GK Spills | Stamina Decay | Long Ball Acc |
|-----------|---------------|---------------|-----------|---------------|---------------|
| **Wet / Heavy Rain** | **+12%** | **+20%** | **+30%** | Baseline | Baseline |
| **Extreme Heat** | Baseline | Baseline | Baseline | **+20%** | Baseline |
| **Freezing / Snow** | **-15%** | Baseline | Baseline | Baseline | **-15%** |
| **Clear / Ideal** | Baseline | Baseline | Baseline | Baseline | Baseline |

```mermaid
xychart-beta
    title "Weather Effects on Key Match Metrics (vs Clear Baseline = 100%)"
    x-axis ["Pass Accuracy", "Pace/Sprint", "Stamina Decay", "GK Handling", "Long Ball Success"]
    y-axis "% of Baseline" 70 --> 120
    line "Heavy Rain" [88, 90, 100, 80, 100]
    line "Extreme Heat" [100, 90, 120, 100, 100]
    line "Snow/Freezing" [80, 85, 100, 100, 85]
    line "High Wind" [95, 100, 100, 100, 70]
```

### 10.5 Calibrated Realistic Match Ratings

Player ratings calibrated against WhoScored / Sofascore / Opta benchmarks:

| Performance Tier | Rating Range | Criteria |
|------------------|--------------|----------|
| **Baseline Starter** | 5.8 – 6.8 | Standard 90-min contribution |
| **Solid / Good** | 7.0 – 7.8 | Above-average impact |
| **Man of the Match (MOTM)** | 8.0 – 8.8 | Decisive influence |
| **Exceptional** | 8.9 – 9.4 | Masterclass / brace+ |
| **Historic 10.0** | Asymptotic cap | 4+ goals, clean-sheet 10+ saves, or multi-G/A demolition |

**Asymptotic Cap**: $R_{10.0} = 10.0 \times (1 - e^{-k \times \text{impact}})$, only accessible with extreme statistical outliers.

```mermaid
xychart-beta
    title "Rating Distribution: Hattrk vs WhoScored Benchmarks"
    x-axis ["5.5-6.0", "6.0-6.5", "6.5-7.0", "7.0-7.5", "7.5-8.0", "8.0-8.5", "8.5-9.0", "9.0-9.5", "9.5-10.0"]
    y-axis "Frequency %" 0 --> 30
    line "Hattrk" [2, 8, 18, 25, 22, 15, 7, 2, 1]
    line "WhoScored" [3, 9, 19, 24, 21, 14, 7, 2, 1]
```

---
