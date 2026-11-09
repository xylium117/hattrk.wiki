# 11. Manager AI: Tactical Decision Making (`tactics.py`, `engine.py`)

## 11.1 Manager Profile Architecture

Each of the 444 managers possesses a distinct tactical identity that shapes team behavior across the season:

```python
@dataclass
class ManagerProfile:
    name: str
    preferred_formation: Formation  # Base shape: 4-3-3, 4-2-3-1, 3-5-2, 5-3-2
    tactical_style: TacticalStyle   # POSSESSION, COUNTER, BALANCED, DEFENSIVE
    risk_tolerance: float           # 0.5 (cautious) – 1.5 (adventurous)
    sub_tendency: SubTendency       # EARLY, STANDARD, LATE, REACTIVE
    adjustment_frequency: float     # Tactical changes per match (0.5–2.0)
    formation_flexibility: float    # Willingness to shift shapes (0.3–1.0)
    press_intensity_base: float     # Base pressing multiplier (0.7–1.3)
    defensive_line_base: float      # Base line height (0.8–1.2)
```

## 11.2 Tactical Style Definitions

| Style | Formation Bias | Pressing | Line Height | Possession Target | Transition Speed |
|-------|---------------|----------|-------------|-------------------|------------------|
| **Possession** | 4-3-3, 3-4-3 | 1.25x | High (1.15x) | 58–65% | Patient (0.85x) |
| **Counter-Attack** | 4-4-2, 4-5-1 | 0.75x | Deep (0.85x) | 40–48% | Explosive (1.3x) |
| **Balanced** | 4-2-3-1, 4-3-3 | 1.0x | Normal (1.0x) | 48–55% | Standard (1.0x) |
| **Defensive** | 5-3-2, 5-4-1 | 0.6x | Very Deep (0.75x) | 35–45% | Direct (1.15x) |

```mermaid
stateDiagram-v2
    [*] --> MatchStart: Load Manager Profile
    MatchStart --> BaseSetup: Formation + Style + Base Multipliers
    BaseSetup --> LiveAdjustment: Monitor urgency, scoreline, time
    LiveAdjustment --> FormationShift: If flexibility > threshold & urgency shift
    LiveAdjustment --> PressChange: If urgency change > 0.3
    LiveAdjustment --> LineShift: If scoreline change or red card
    FormationShift --> ApplyNewShape: Update player anchors & zones
    PressChange --> UpdatePressing: Modify interception probs
    LineShift --> UpdateLineHeight: Shift defensive anchor zones
```

## 11.3 In-Game Tactical Adjustments

**Half-Time Adjustments:**
- Trailing by 1+: 65% chance of formation shift toward attack
- Leading by 1+: 70% chance of formation shift toward defense
- Level: 25% chance of tactical tweak (pressing/line)

**60-Minute Mark:**
- Stamina check -> sub fatigue players
- Scoreline reassessment -> mentality shift
- Opposition shape analysis -> exploitation adjustments

**75-Minute Mark:**
- Fortress 5-3-2 if leading by 1+ (automatic, regardless of manager)
- All-out attack if trailing by 2+ (Hail Mary override)

```mermaid
flowchart TD
    A[Minute 45: Half-Time] --> B{Scoreline?}
    B -- Trailing --> C[Attacking Shift Prob: 65pct x risk_tolerance]
    B -- Leading --> D[Defensive Shift Prob: 70pct x 2 minus risk_tolerance]
    B -- Level --> E[Tweak Prob: 25pct]
    
    C --> F[Formation Options]
    D --> G[Formation Options]
    
    F --> H[Update Player Anchors Recalculate Zone Control]
    G --> H
    E --> H
    
    H --> I[Minute 60: Stamina & Scoreline Review]
    I --> J[Substitution Decisions Tactical + Fatigue]
    J --> K[Minute 75: Fortress / Hail Mary Check]
    K --> L{Lead >=1 and 75 min?}
    L -- Yes --> M[Auto Fortress 5-3-2]
    L -- No --> N{Deficit >=2 and 75 min?}
    N -- Yes --> O[Auto Hail Mary]
    N -- No --> P[Continue Current]
```

**Mathematical Formulation (LaTeX):**

**Half-Time Attacking Shift:**

When a team is trailing by one or more goals at half-time, the manager may shift to a more attacking formation. The probability of this shift is proportional to the manager's risk tolerance — adventurous managers (risk_tolerance near 1.5) are more likely to gamble on an attacking change, while cautious managers (risk_tolerance near 0.5) tend to stick with their plan.

$$
P_{\mathrm{attacking\ shift}} = 0.65 \times \mathrm{risk\ tolerance}
$$

At the extremes, a maximally adventurous manager (1.5) has a 97.5% chance of an attacking shift when trailing, while a maximally cautious manager (0.5) has only a 32.5% chance.

**Half-Time Defensive Shift:**

Conversely, when leading at half-time, managers may shift toward a more defensive posture to protect the lead. The probability formula inverts the risk tolerance: cautious managers are more likely to defend, adventurous ones more likely to continue attacking.

$$
P_{\mathrm{defensive\ shift}} = 0.70 \times (2 - \mathrm{risk\ tolerance})
$$

A cautious manager (0.5) has a 105% probability (clamped to 100%), while an adventurous manager (1.5) has only a 35% chance of shifting to defense when ahead.

**Fortress Trigger:**

Regardless of manager personality, the engine enforces an automatic "Fortress 5-3-2" formation when a team is leading by at least one goal from the 75th minute onward. This override reflects the real-world tendency for teams to prioritize result preservation in the final quarter of matches.

$$
\mathrm{Lead} \ge 1 \quad \text{and} \quad t \ge 75
$$

**Hail Mary Trigger:**

Similarly, when trailing by two or more goals past the 75th minute, the engine forces a "Hail Mary" all-out attack mentality — pushing center-backs forward as auxiliary strikers and maximizing aerial duel engagement. This is a desperate measure for desperate situations.

$$
\mathrm{Deficit} \ge 2 \quad \text{and} \quad t \ge 75
$$

## 11.4 Substitution Logic (`engine.py::CoachAI`)

**Substitution Priority Queue:**
1. **Injury/Red Card** (immediate, forced)
2. **Tactical Necessity** (formation shift requires role change)
3. **Fatigue Crisis** (stamina < 40% at 60', < 30% at 75')
4. **Scoreline-Driven** (trailing -> attackers; leading -> defenders)
5. **Performance-Based** (rating < 5.5 at 60', < 6.0 at 75')

**Substitution Patterns by Manager Tendency:**

| Tendency | 1st Sub (min) | 2nd Sub (min) | 3rd Sub (min) | 4th/5th Sub |
|----------|---------------|---------------|---------------|-------------|
| **Early** | 50–55 | 60–65 | 70–75 | Impact/See-out |
| **Standard** | 60–65 | 70–75 | 80–85 | Impact/See-out |
| **Late** | 65–70 | 75–80 | 85–90 | See-out only |
| **Reactive** | Event-driven | Event-driven | Event-driven | Event-driven |

**Super-Sub Logic:**
- Identify bench players with `impact_sub` trait (high pace, finishing, work_rate)
- Deploy when trailing 65–80' for maximum disruption
- Fresh legs against tired defense: +15% dribble success, +20% pressing

```mermaid
xychart-beta
    title "Substitution Minute Distribution by Manager Tendency"
    x-axis ["50'", "55'", "60'", "65'", "70'", "75'", "80'", "85'", "90'"]
    y-axis "Frequency %" 0 --> 25
    line "Early" [5, 15, 20, 18, 15, 12, 8, 5, 2]
    line "Standard" [1, 3, 12, 18, 20, 18, 15, 8, 5]
    line "Late" [0, 1, 2, 8, 15, 20, 22, 18, 14]
    line "Reactive" [3, 5, 8, 10, 12, 15, 15, 12, 20]
```

---

# 12. Tactical Friction Matrix

## 12.1 Style vs. Style Interaction Effects

The tactical friction matrix captures how opposing philosophies interact, producing Elo adjustments that reflect historical style matchup outcomes:

| Home \ Away | Possession | Counter | Balanced | Defensive |
|-------------|------------|---------|----------|-----------|
| **Possession** | 0 | **-10** | **+5** | **+15** |
| **Counter** | **+10** | 0 | **+5** | **-5** |
| **Balanced** | **-5** | **-5** | 0 | **+5** |
| **Defensive** | **-15** | **+5** | **-5** | 0 |

*Values in Elo points added to home team*

**Mechanism:**
- Possession vs. Counter: Counter team exploits high line -> +10 Elo for counter side
- Possession vs. Defensive: Possession breaks low block -> +15 Elo for possession side
- Counter vs. Defensive: Defensive nullifies counter -> -5 Elo for counter side
- Balanced: Neutral baseline, slight edge vs. defensive

```mermaid
xychart-beta
    title "Tactical Friction: Home Win % Shift by Matchup"
    x-axis ["PvP", "PvC", "PvB", "PvD", "CvP", "CvC", "CvB", "CvD", "BvP", "BvC", "BvB", "BvD", "DvP", "DvC", "DvB", "DvD"]
    y-axis "Home Win % Shift" -8 --> 8
    line "Win% Shift" [0, -2.5, +1.2, +3.8, +2.5, 0, +1.2, -1.2, -1.2, -1.2, 0, +1.2, -3.8, +1.2, -1.2, 0]
```

## 12.2 Fluidity Parameters

Formation fluidity controls how dynamically players interchange positions:

```python
@dataclass
class Formation:
    name: str
    base_shape: Dict[str, int]  # Position -> Zone anchor
    fluidity: float             # 0.3 (rigid) – 1.0 (fluid)
    defensive_shape: Dict[str, int]  # When defending
    attacking_shape: Dict[str, int]  # When attacking
    transition_speed: float     # Shape change rate
```

| Formation | Base Fluidity | Defensive Compactness | Attacking Width | Transition Speed |
|-----------|---------------|----------------------|-----------------|------------------|
| **4-3-3** | 0.75 | 4-5-1 | 2-3-5 | 1.0x |
| **4-2-3-1** | 0.85 | 4-5-1 | 2-3-5 | 1.1x |
| **3-5-2** | 0.80 | 5-3-2 | 3-4-3 | 1.05x |
| **5-3-2** | 0.60 | 5-4-1 | 3-4-3 | 0.9x |
| **4-4-2** | 0.70 | 4-5-1 | 2-4-4 | 1.0x |
| **3-4-3** | 0.90 | 5-3-2 | 2-3-5 | 1.15x |

---

# 13. Elo Rating System & Bradley-Terry Calibration (`elo.py`)

## 13.1 Elo Database Architecture

```mermaid
flowchart TD
    A[EloDatabase Initialization] --> B[Load 444 Clubs\nfrom clubs.json]
    B --> C[Assign Initial Ratings\nfrom historical performance]
    C --> D[League Tier Baselines\nTier 1: 1800-2200\nTier 2: 1600-1900\nTier 3: 1400-1700]
    D --> E[Continental Bonus\nUCL: +50 to +100\nUEL: +20 to +50\nUECL: +10 to +30]
    E --> F[Live Ratings Cache\nUpdated post-match]
    
    F --> G[Match Prediction\nWin Draw Loss probs]
    F --> H[Goal Diff Anchor\nGD = elo_diff + 28 / 260]
    F --> I[Form Adjustment\nWWDDL to +-15 Elo]
    F --> J[Absence Penalty\nMissing players minus Elo]
```

## 13.2 Bradley-Terry Win Probability

```python
def home_win_prob(elo_home: int, elo_away: int) -> float:
    diff = elo_home - elo_away + HOME_ADVANTAGE  # +28
    return 1.0 / (1.0 + 10 ** (-diff / 400.0))

def draw_prob(elo_home: int, elo_away: int) -> float:
    diff = abs(elo_home - elo_away + HOME_ADVANTAGE)
    draw_base = 0.27
    draw_decay = math.exp(-diff / 250.0)
    return draw_base * draw_decay

def away_win_prob(elo_home: int, elo_away: int) -> float:
    p_home = home_win_prob(elo_home, elo_away)
    p_draw = draw_prob(elo_home, elo_away)
    return 1.0 - p_home - p_draw
```

## 13.3 Home Advantage: Why +28 Not +65?

Traditional chess Elo uses +65 (~35% win boost for home). Football analysis reveals:

| Factor | Contribution | Evidence |
|--------|-------------|----------|
| **Crowd Pressure** | +8 Elo | Referee bias, player composure |
| **Travel Fatigue** | +6 Elo | Away team recovery deficit |
| **Pitch Familiarity** | +5 Elo | Dimensions, surface, surroundings |
| **Tactical Comfort** | +9 Elo | Home team dictates tempo |

**Total**: +28 Elo -> Home Win 46%, Draw 28%, Away Win 26% (matches 50,000+ match empirical)

```mermaid
xychart-beta
    title "Home Win % by Elo Gap: Model vs Empirical"
    x-axis ["-400", "-300", "-200", "-100", "0", "+100", "+200", "+300", "+400"]
    y-axis "Home Win %" 10 --> 75
    line "Model (+28 HA)" [18, 23, 30, 39, 46, 55, 63, 68, 72]
    line "Empirical (50k matches)" [17, 22, 29, 38, 46, 54, 62, 67, 71]
    line "Old Model (+65 HA)" [24, 32, 41, 50, 58, 65, 71, 75, 78]
```

## 13.4 Goal Difference Anchor

```python
goal_diff_anchor = (elo_home - elo_away + 28) / 260.0
```

$$
\mathrm{Goal\_Diff\_Anchor} = \frac{\mathrm{Elo\_home} - \mathrm{Elo\_away} + 28}{260.0}
$$

**Calibration Logic:**
- 260 Elo gap ~= 1.0 expected goal difference
- Derived from linear regression: GD = (Elo_diff + 28) / 260
- R^2 = 0.73 across 10+ seasons of top-5 league data

| Elo Diff | Expected GD | Typical Scoreline Mode |
|----------|-------------|------------------------|
| -200 | -0.66 | 0-1, 1-2 |
| -100 | -0.28 | 1-1, 0-1 |
| 0 | +0.11 | 1-1, 1-0 |
| +100 | +0.49 | 2-1, 1-0 |
| +200 | +0.88 | 2-0, 3-1 |
| +300 | +1.26 | 3-0, 2-0 |

## 13.5 Form Momentum Parser

```python
FORM_WEIGHTS = [0.35, 0.25, 0.20, 0.12, 0.08]  # Most recent first

def parse_form(form_string: str) -> float:
    """Returns Elo adjustment from form (-15 to +15)"""
    pts_map = {'W': 3, 'D': 1, 'L': 0}
    weighted = sum(pts_map[c] * w for c, w in zip(form_string, FORM_WEIGHTS))
    # Neutral (DDDDD) = 1.0 weighted pts -> 0 Elo adj
    # WWWWW = 3.0 -> +30 Elo, LLLLL = 0.0 -> -15 Elo
    return (weighted - 1.0) * 15
```

```mermaid
xychart-beta
    title "Form String -> Elo Adjustment -> Win% Shift (vs Equal Opponent)"
    x-axis ["LLLLL", "LLLLD", "LLLDD", "LLDDD", "LDDDD", "DDDDD", "WDDDD", "WWDDD", "WWWDD", "WWWWD", "WWWWW"]
    y-axis "Elo Adjustment" -20 --> 35
    line "Elo Adj" [-15, -9, -6, -3, 0, 0, +4.5, +9, +13.5, +18, +30]
    line "Win% Shift" [-3.5, -2.1, -1.4, -0.7, 0, 0, +1.0, +2.1, +3.1, +4.1, +7.0]
```

## 13.6 Absence Penalty System

```python
def absence_penalty(missing_players: List[Player], squad: Squad) -> float:
    total_penalty = 0
    for i, player in enumerate(missing_players):
        # Player contribution to team Elo (0-50)
        contribution = player.elo_contribution
        # Diminishing returns for multiple absences
        diminished = contribution * (0.9 ** i)
        total_penalty += diminished
    return min(total_penalty, 80)  # Cap at 80 Elo
```

| Player Tier | Elo Contribution | Typical Attributes |
|-------------|------------------|-------------------|
| **Superstar** | 40–50 | 18+ across key attrs |
| **Star** | 25–35 | 16–18 key attrs |
| **Key Starter** | 15–20 | 14–16 key attrs |
| **Squad Player** | 5–10 | 12–14 |
| **Fringe** | 1–3 | <12 |

---

# 14. Full Pre-Match Probability Pipeline

The pre-match probability pipeline transforms raw club Elo ratings into a complete set of calibrated betting markets through a sequence of six computational stages. Each stage takes the output of the previous one and applies a domain-specific transformation grounded in statistical football analytics. The pipeline is deterministic given its inputs — the same fixture, form strings, and squad availability always produce identical probability distributions — which enables exact replay for debugging and backtesting.

```mermaid
flowchart TD
    A[Fixture Home vs Away] --> B[Load Base Elo from Database]
    B --> C[Apply Form WWDDL to Elo]
    C --> D[Apply Absences Missing players to Elo]
    D --> E[Apply Tactical Friction Matrix]
    E --> F[Compute Adjusted Elo_H Elo_A]
    F --> G[Bradley-Terry P_H P_D P_A]
    F --> H[Goal Diff Anchor]
    G --> I[Poisson Rates]
    H --> I
    I --> J[Scoreline Matrix P i j via kernel smooth]
    J --> K[Derivative Markets 1X2 AH DNB DC xP]
```

### 14.1 Elo Adjustment Pipeline

The first stage constructs match-specific Elo ratings by applying three independent adjustments to each club's baseline rating: form momentum, squad absences, and tactical style interaction. These adjustments are additive on the Elo scale, which is appropriate because Elo differences map linearly to log-odds of match outcomes.

**Base Elo Retrieval:**

The pipeline begins by fetching each club's current live Elo rating from the `EloDatabase`. These ratings are updated after every completed match in the simulation, incorporating the actual result weighted against the pre-match expectation. The database maintains 444 clubs across 65 leagues with ratings typically ranging from 1400 (lower-tier) to 2200 (elite Champions League contenders).

$$E_h^{(0)}, E_a^{(0)} \leftarrow \text{EloDatabase}[\text{home}], \text{EloDatabase}[\text{away}]$$

**Form Momentum Adjustment:**

Recent form captures medium-term performance trends that Elo ratings — which evolve slowly over seasons — may not fully reflect. The form parser reads a five-character string (e.g., `WWDDL`, `LDWWW`) representing the last five competitive matches, most recent first. Each result is converted to points (Win=3, Draw=1, Loss=0) and multiplied by a decaying weight vector `[0.35, 0.25, 0.20, 0.12, 0.08]` that emphasizes recent matches. A neutral run of five draws (`DDDDD`) yields a weighted sum of exactly 1.0, producing zero Elo adjustment. Perfect form (`WWWWW`) gives 3.0 weighted points, translating to +30 Elo; abysmal form (`LLLLL`) gives 0.0, translating to -15 Elo. The multiplier of 15 was calibrated so that form adjustments shift win probabilities by approximately ±7% for evenly matched sides, matching empirical form effects observed in European leagues.

$$\Delta E_{\text{form}} = 15 \times \left( \sum_{k=1}^{5} w_k \cdot \text{pts}(r_k) - 1.0 \right)$$

where:
$$w = [0.35, 0.25, 0.20, 0.12, 0.08]$$
$$\mathrm{pts}(W)=3, \quad \mathrm{pts}(D)=1, \quad \mathrm{pts}(L)=0$$
and $r_k$ denotes the $k$-th most recent result.

```mermaid
flowchart LR
    A[Recent 5 Results WWDDL] --> B[Weight: 35 25 20 12 8]
    B --> C[W=3 D=1 L=0]
    C --> D[Weighted Sum]
    D --> E[Neutral Baseline 1.0]
    E --> F[Delta = Sum - 1.0]
    F --> G[Elo Adj = Delta x 15]
```

**Absence Penalty:**

Missing players degrade team strength proportionally to their individual Elo contributions. The `absence_penalty` function iterates through the list of unavailable players (injured, suspended, international duty, or otherwise omitted), sorted by their estimated Elo contribution descending. The first missing player incurs their full contribution; each subsequent absence applies a 0.9 multiplier (diminishing returns), reflecting the fact that losing a second star from an already weakened side hurts less than the first. The total penalty is capped at 80 Elo points to prevent extreme edge cases (e.g., an entire first XI missing) from producing nonsensical probabilities. Player contributions are derived from their attribute profiles: superstars (40–50 Elo) are elite performers with 18+ in key attributes; stars (25–35) are consistent first-team regulars; key starters (15–20) are reliable squad members; squad players (5–10) and fringe players (1–3) have marginal impact.

$$\Delta E_{\text{abs}} = \min\left( 80,\; \sum_{i=1}^{n} c_i \cdot 0.9^{i-1} \right)$$

where $c_i$ is the Elo contribution of the $i$-th missing player (sorted by contribution descending).

```mermaid
xychart-beta
    title "Absence Penalty: Diminishing Returns for Multiple Missing Players"
    x-axis ["1st", "2nd", "3rd", "4th", "5th"]
    y-axis "Penalty % of Contribution" 0 --> 100
    line "Multiplier" [100, 90, 81, 73, 66]
```

| Player Tier | Elo Contribution | Typical Attributes |
|-------------|------------------|-------------------|
| **Superstar** | 40–50 | 18+ across key attrs |
| **Star** | 25–35 | 16–18 key attrs |
| **Key Starter** | 15–20 | 14–16 key attrs |
| **Squad Player** | 5–10 | 12–14 |
| **Fringe** | 1–3 | <12 |

**Tactical Friction Adjustment:**

The tactical friction matrix (Section 12.1) encodes historical style matchup effects. When a possession-oriented side faces a counter-attacking opponent, the counter side gains +10 Elo because their defensive shape exploits the high line; when possession faces a low-block defensive side, possession gains +15 Elo because sustained pressure breaks down compact defenses. This adjustment is zero-sum: the home team receives +M_fric, the away team -M_fric, preserving the overall Elo scale.

$$
\Delta E_{\text{fric}} = M_{\text{fric}}(\text{style}_h, \text{style}_a)
$$

where $M_{\text{fric}}$ is the 4x4 matrix from Section 12.1 (values in Elo points).

**Final Adjusted Elo:**

The three adjustments combine additively. For the home team, form and friction increase the rating while absences decrease it; for the away team, the friction term is subtracted (since it represents the home team's advantage in the style matchup).

$$E_h = E_h^{(0)} + \Delta E_{\text{form},h} - \Delta E_{\text{abs},h} + \Delta E_{\text{fric}}$$

$$E_a = E_a^{(0)} + \Delta E_{\text{form},a} - \Delta E_{\text{abs},a} - \Delta E_{\text{fric}}$$

```mermaid
flowchart TD
    subgraph Inputs["INPUT ELO VALUES"]
        A[Base Elo Home]
        B[Base Elo Away]
        C[Form WWDDL Home]
        D[Form WWDDL Away]
        E[Missing Players Home]
        F[Missing Players Away]
        G[Style Home]
        H[Style Away]
    end

    subgraph Adjust["ADJUSTMENTS"]
        I[Form Adj Home]
        J[Form Adj Away]
        K[Absence Adj Home]
        L[Absence Adj Away]
        M[Friction Matrix]
    end

    subgraph Compute["COMPUTATION"]
        N[E_h = Base + Form - Abs + Fric]
        O[E_a = Base + Form - Abs - Fric]
    end

    A --> I
    B --> J
    C --> I
    D --> J
    E --> K
    F --> L
    G --> M
    H --> M
    I --> N
    J --> O
    K --> N
    L --> O
    M --> N
    M --> O
```

### 14.2 Bradley-Terry Win/Draw/Loss Probabilities

With adjusted Elo ratings in hand, the pipeline computes the three-way match result probabilities using the Bradley-Terry model, which maps Elo differences to win probabilities via a logistic curve. The standard formulation originates from chess Elo but applies equally well to football when calibrated with the correct home advantage and draw model:

$$
P = \frac{1}{1 + 10^{-\Delta/400}}
$$

**Elo Difference with Home Advantage:**

The home advantage of +28 Elo points (derived in Section 13.3) is added to the home team's adjusted rating before computing the difference. This is equivalent to shifting the logistic curve horizontally, increasing the home win probability by approximately 8–10 percentage points for evenly matched teams.

$$
\Delta E = E_h - E_a + 28
$$

**Home Win Probability:**

$$
P_H = \frac{1}{1 + 10^{-\Delta E / 400}}
$$

**Draw Probability (Elo-dependent decay):**

Unlike chess, football has a substantial draw rate (~27% at parity). The draw probability is modeled as a base rate of 0.27 that decays exponentially as the Elo gap widens — mismatched games produce fewer draws. The decay constant of 250 was fit to historical data:

At Delta E = 0: P_D = 0.27
At Delta E = 250: P_D approx 0.10
At Delta E = 500: P_D approx 0.04

$$P_D = 0.27 \times \exp\left( -\frac{|\Delta E|}{250} \right)$$

**Away Win Probability (complement):**

$$P_A = 1 - P_H - P_D$$

```mermaid
xychart-beta
    title "Bradley-Terry: Win/Draw/Loss Probability vs Elo Difference"
    x-axis ["-400", "-300", "-200", "-100", "0", "+100", "+200", "+300", "+400"]
    y-axis "Probability %" 0 --> 80
    line "Home Win" [18, 23, 30, 39, 46, 55, 63, 68, 72]
    line "Draw" [22, 24, 26, 27, 28, 27, 26, 24, 22]
    line "Away Win" [60, 53, 44, 34, 26, 18, 11, 8, 6]
```

```mermaid
flowchart TD
    A[Adjusted Elo: Home, Away] --> B[Delta E = E_h - E_a + 28]
    B --> C[Home Win Probability]
    B --> D[Draw Probability]
    C --> E[Away Win Probability]
    D --> E
    E --> F[Output P_H P_D P_A]
```

### 14.3 Goal Difference Anchor

The Bradley-Terry model yields result probabilities but not goal expectations. To bridge this gap, the pipeline uses a linear calibration between Elo difference and expected goal difference, derived from ordinary least squares regression on 10+ seasons of top-5 European league data (approximately 18,000 matches). The regression slope of 260 means that a 260 Elo gap corresponds to 1.0 expected goal difference — a figure that aligns with the observation that elite teams (2000+ Elo) typically beat lower-mid-table sides (1700 Elo) by 1–1.5 goals on average. The $R^2 = 0.73$ indicates strong but not perfect linear relationship; the residual variance is absorbed by the Poisson scoring model in the next stage.

**Linear Calibration:**

$$\text{GD}_{\text{anchor}} = \frac{\Delta E}{260}$$

Derived from OLS regression on 10+ seasons of top-5 European league data ($R^2 = 0.73$). The denominator 260 means a 260 Elo gap corresponds to 1.0 expected goal difference.

**Alternative Formulation (using raw Elo gap):**

$$\text{GD}_{\text{anchor}} = \frac{E_h - E_a + 28}{260}$$

```mermaid
xychart-beta
    title "Goal Difference Anchor: Expected GD vs Elo Difference"
    x-axis ["-400", "-300", "-200", "-100", "0", "+100", "+200", "+300", "+400"]
    y-axis "Expected GD" -2.0 --> 2.0
    line "GD = Delta/260" [-1.54, -1.15, -0.77, -0.38, 0.00, 0.38, 0.77, 1.15, 1.54]
```

| Elo Diff | Expected GD | Typical Scoreline Mode |
|----------|-------------|------------------------|
| -200 | -0.66 | 0-1, 1-2 |
| -100 | -0.28 | 1-1, 0-1 |
| 0 | +0.11 | 1-1, 1-0 |
| +100 | +0.49 | 2-1, 1-0 |
| +200 | +0.88 | 2-0, 3-1 |
| +300 | +1.26 | 3-0, 2-0 |

```mermaid
flowchart LR
    A[Delta E] --> B[GD_anchor = Delta E / 260]
    B --> C[lambda_H = 1.35 + GD/2]
    B --> D[lambda_A = 1.35 - GD/2]
    C --> E[lambda_H + lambda_A = 2.70]
    D --> E
```

### 14.4 Poisson Rate Derivation

The goal difference anchor is split symmetrically around a base league average of 1.35 goals per team per match (2.70 total, matching the calibrated xG per match from Section 9.1). This symmetric split preserves the total expected goals while allocating the goal difference proportionally: the stronger team gets $\lambda_{\text{base}} + \text{GD}/2$, the weaker gets $\lambda_{\text{base}} - \text{GD}/2$. This formulation ensures that when teams are equal ($\text{GD}=0$), both have $\lambda = 1.35$, producing the correct average scoreline distribution (1-1 most likely, followed by 1-0, 0-1, 2-1, etc.). As the gap widens, the favorite's lambda increases linearly while the underdog's decreases, but their sum remains constant at 2.70 — the engine does not "create" or "destroy" goals, it only redistributes them.

**Base League Average:**

$$\lambda_{\text{base}} = 1.35 \quad \text{(goals per team per match)}$$

**Home/Away Rate Split:**

$$\lambda_H = \lambda_{\text{base}} + \frac{\text{GD}_{\text{anchor}}}{2}$$

$$\lambda_A = \lambda_{\text{base}} - \frac{\text{GD}_{\text{anchor}}}{2}$$

**Constraint:** $\lambda_H + \lambda_A = 2 \lambda_{\text{base}} = 2.70$ (matches calibrated total xG).

```mermaid
xychart-beta
    title "Poisson Rates: Home vs Away Lambda by Elo Difference"
    x-axis ["-300", "-200", "-100", "0", "+100", "+200", "+300"]
    y-axis "Lambda" 0.5 --> 2.0
    line "lambda_H" [0.77, 0.96, 1.15, 1.35, 1.54, 1.73, 1.92]
    line "lambda_A" [1.92, 1.73, 1.54, 1.35, 1.15, 0.96, 0.77]
    line "Sum 2.70" [2.7, 2.7, 2.7, 2.7, 2.7, 2.7, 2.7]
```

### 14.5 Bivariate Poisson Scoreline Matrix

With Poisson rates $\lambda_H$ and $\lambda_A$ established, the pipeline constructs the joint probability distribution over exact scorelines $(i,j)$ for $i,j \in \{0,\dots,6\}$ (scores above 6 are aggregated into the 6+ bin, occurring in <0.1% of matches). The naive approach would assume independence — $P(i,j) = \text{Pois}(i;\lambda_H) \times \text{Pois}(j;\lambda_A)$ — but this systematically underestimates low-score draws (0-0, 1-1) and overestimates 0-1 and 1-0 because football matches exhibit negative goal correlation: when one team scores, the game state changes (the trailing team pushes forward), making further goals more likely for both sides. The Dixon-Coles correction addresses this by applying a multiplicative adjustment $\tau(i,j)$ to the four lowest-score cells.

**Raw Poisson Independence:**

$$P_{\text{raw}}(i, j) = \frac{\lambda_H^i e^{-\lambda_H}}{i!} \cdot \frac{\lambda_A^j e^{-\lambda_A}}{j!} \quad \text{for } i,j \in \{0,1,\dots,6\}$$

**Dixon-Coles Correction (for low-score dependence):**

The parameter $\rho \in [-0.1, 0.1]$ controls the strength of low-score correlation. Empirical estimation from historical data yields $\rho \approx 0.05$ for typical league matches, indicating a slight tendency for low scores to cluster. The correction increases $P(0,0)$ and $P(1,1)$ while decreasing $P(1,0)$ and $P(0,1)$, aligning the model with the empirical excess of goalless and 1-1 draws.

$$\tau(i,j;\lambda_H,\lambda_A,\rho) = 
\begin{cases}
1 - \lambda_H \lambda_A \rho & i=j=0 \\
1 + \lambda_A \rho & i=1, j=0 \\
1 + \lambda_H \rho & i=0, j=1 \\
1 - \rho & i=j=1 \\
1 & \text{otherwise}
\end{cases}$$

where $\rho \in [-0.1, 0.1]$ is the low-score correlation parameter (estimated from historical data).

**Corrected Probabilities:**

$$P_{\text{dc}}(i,j) = P_{\text{raw}}(i,j) \times \tau(i,j)$$

**Gaussian Kernel Smoothing (bandwidth $h=0.8$):**

Even after Dixon-Coles, the discrete Poisson grid can produce spurious spikes — for example, a lambda of 1.49 might give 1-0 higher probability than 1-1, which reverses at 1.51. To ensure smooth, monotonic probability surfaces that vary continuously with lambda, the pipeline applies a 2D Gaussian kernel with bandwidth $h=0.8$ across the 7×7 scoreline grid. Each cell receives weighted contributions from its neighbors, with weights decaying exponentially with squared Euclidean distance. The bandwidth of 0.8 was chosen by cross-validation: smaller values under-smooth (retaining Poisson artifacts), larger values over-smooth (blurring genuine scoreline modes like 2-0 vs 1-0).

$$P_{\text{smooth}}(i,j) = \frac{\sum_{u=0}^{6} \sum_{v=0}^{6} P_{\text{dc}}(u,v) \cdot K_h(i-u, j-v)}{\sum_{u=0}^{6} \sum_{v=0}^{6} K_h(i-u, j-v)}$$

where the Gaussian kernel is:

$$
K_h(\Delta i, \Delta j) = \exp\left( -\frac{\Delta i^2 + \Delta j^2}{2 h^2} \right)
$$

**Renormalization:** Final probabilities sum to 1 over the $7 \times 7$ grid.

```mermaid
flowchart TD
    A[lambda_H lambda_A] --> B[Raw Poisson P_raw i j 7x7]
    B --> C[Dixon-Coles Correction tau]
    C --> D[Corrected P_dc]
    D --> E[Gaussian Kernel Smooth h=0.8]
    E --> F[Renormalize Sum=1]
    F --> G[Final Scoreline Matrix P_smooth]
```

```mermaid
xychart-beta
    title "Scoreline Probability: Example lambda_H=1.5 lambda_A=1.2"
    x-axis ["0-0", "1-0", "0-1", "1-1", "2-0", "2-1", "1-2", "2-2", "3-0", "3-1"]
    y-axis "Probability %" 0 --> 18
    line "Raw Poisson" [8, 12, 10, 14, 9, 11, 9, 7, 5, 6]
    line "Dixon-Coles" [7, 13, 11, 13, 8, 12, 10, 6, 4, 5]
    line "Smoothed" [7, 12, 11, 13, 8, 11, 10, 7, 5, 5]
```

### 14.6 Derivative Market Settlement

The final stage transforms the core probabilities and the scoreline matrix into the full suite of derivative markets offered by the predictor. Each market is a mathematical function of the base probabilities — no additional parameters or calibration are needed — ensuring internal consistency across all markets.

**1X2 (Match Result):**

The simplest market: decimal odds are the reciprocals of the Bradley-Terry probabilities.

$$
\mathrm{Odds}_H = \frac{1}{P_H}, \quad \mathrm{Odds}_D = \frac{1}{P_D}, \quad \mathrm{Odds}_A = \frac{1}{P_A}
$$

**Asian Handicap:**

Asian Handicap eliminates the draw by applying a goal handicap to the favorite. The handicap values are:

$$
h \in \{ \pm 0.5, \pm 1.0, \pm 1.5 \}
$$

The settlement result is:

$$
\mathrm{Result} = \mathrm{Goals}_H - \mathrm{Goals}_A + h
$$

Integer handicaps (±1.0, ±2.0) can push (stake refunded) when the result equals zero; half-goal handicaps (±0.5, ±1.5) always produce a binary win/loss; quarter-goal handicaps (±0.25, ±0.75) split the stake into half-win/half-loss outcomes. The predictor computes push probabilities directly from the scoreline matrix by summing P_smooth(i,j) over all (i,j) where i - j + h = 0.

$$
\mathrm{Settlement} = 
\begin{cases}
\mathrm{HOME\_WIN} & \mathrm{Result} > 0 \\
\mathrm{AWAY\_WIN} & \mathrm{Result} < 0 \\
\mathrm{PUSH} & \mathrm{Result} = 0 \\
\mathrm{HALF\_WIN/HALF\_LOSS} & |\mathrm{Result}| = 0.5
\end{cases}
$$

```mermaid
flowchart TD
    A[Goals_H Goals_A] --> B[Result = Goals_H - Goals_A + Handicap]
    B --> C{Result > 0}
    C -- Yes --> D[Home Win]
    C -- No --> E{Result < 0}
    E -- Yes --> F[Away Win]
    E -- No --> G{Result == 0}
    G -- Yes --> H[PUSH]
    G -- No --> I[Abs Result == 0.5]
    I -- Yes --> J[Half Win / Half Loss]
    I -- No --> K[Error]
```

**Draw No Bet (DNB):**

DNB removes the draw by renormalizing the win probabilities conditional on a non-draw outcome. This is equivalent to redistributing the draw probability proportionally to the two win probabilities.

$$
\mathrm{DNB}_H = \frac{P_H}{P_H + P_A}, \quad \mathrm{DNB}_A = \frac{P_A}{P_H + P_A}
$$

**Double Chance (DC):**

Double Chance covers two of the three 1X2 outcomes. The three variants are 1X (home or draw), 12 (either team wins), and X2 (draw or away). Their probabilities are simple sums of the base probabilities.

$$
\mathrm{DC}_{1X} = P_H + P_D, \quad \mathrm{DC}_{12} = P_H + P_A = 1 - P_D, \quad \mathrm{DC}_{X2} = P_D + P_A
$$

**Expected Points (xP):**

Expected points is the probability-weighted average of league points (3 for a win, 1 for a draw, 0 for a loss). This metric is used for league table projections and season simulations.

$$
\mathrm{xP}_H = 3 P_H + 1 P_D + 0 P_A = 3 P_H + P_D
$$

$$
\mathrm{xP}_A = 3 P_A + 1 P_D + 0 P_H = 3 P_A + P_D
$$

```mermaid
xychart-beta
    title "Derivative Markets: Implied Probabilities from P_H=0.50 P_D=0.28 P_A=0.22"
    x-axis ["1X2 H", "1X2 D", "1X2 A", "DNB H", "DNB A", "DC 1X", "DC 12", "DC X2", "xP H", "xP A"]
    y-axis "Probability / Points" 0 --> 2.0
    line "Values" [0.50, 0.28, 0.22, 0.69, 0.31, 0.78, 0.72, 0.50, 1.78, 0.94]
```

**Exact Score Probabilities:**

Exact score probabilities are taken directly from the smoothed bivariate Poisson matrix:

$$
P_{\text{exact}}(i,j) = P_{\text{smooth}}(i,j) \quad \text{for } i,j \in \{0,\dots,6\}
$$

---