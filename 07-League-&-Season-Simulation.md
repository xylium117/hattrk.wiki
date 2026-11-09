# 19. Domestic League Simulation (`league.py`)

## 19.1 League Structure & Scheduling

```mermaid
flowchart TD
    A[League Initialization] --> B[Load Clubs from\nleague config]
    B --> C[Generate Double\nRound-Robin Fixtures]
    C --> D[Assign Matchdays:\nHome/Away Balanced]
    D --> E[Season Loop:\nFor each matchday]
    E --> F[Simulate All Fixtures\nin Parallel/Batch]
    F --> G[Update Standings:\nPts, GD, GF, H2H]
    G --> H[Update Form Strings\nWWDDL rolling]
    H --> I{More Matchdays?}
    I -- Yes --> E
    I -- No --> J[Final Standings\nChampions, UCL, UEL,\nRelegation]
    J --> K[Awards:\nGolden Boot, Glove,\nBest Player, Young Player]
```

## 19.2 Standings Calculation

```mermaid
flowchart TD
    A[Match Complete:\nhgoals, agoals] --> B{Compare Goals}
    B -- Home Wins --> C[Home: +3 pts, W+1\nAway: L+1]
    B -- Draw --> D[Home: +1 pt, D+1\nAway: +1 pt, D+1]
    B -- Away Wins --> E[Away: +3 pts, W+1\nHome: L+1]
    C --> F[Update Goal Difference:\nHome GD += hgoals-agoals\nAway GD += agoals-hgoals]
    D --> F
    E --> F
    F --> G[Update Goals For/Against:\nHome GF += hgoals, GA += agoals\nAway GF += agoals, GA += hgoals]
    G --> H[Update Form String:\nHome form = form + result slice 5\nAway form = form + result slice 5]
    H --> I[Re-rank Standings:\n1. Points\n2. Goal Difference\n3. Goals For\n4. H2H Points\n5. H2H GD\n6. Away Goals H2H\n7. Playoff if needed]
```

## 19.3 Continental Qualification & Relegation

| League Tier | UCL Spots | UEL Spots | UECL Spots | Relegation |
|-------------|-----------|-----------|------------|------------|
| **Tier 1** (PL, La Liga, BL, Serie A, Ligue 1) | 4 | 2 | 1 | 3 |
| **Tier 2** (Eredivisie, Liga Portugal, etc.) | 2 | 2 | 1 | 2-3 |
| **Tier 3** (Championship, 2. Bundesliga, etc.) | 1 | 1 | 1 | 2-4 |
| **Tier 4+** | 1 (Qual) | 1 (Qual) | 1 (Qual) | 2-4 |

```mermaid
xychart-beta
    title "Premier League Final Table Distribution (1000 Seasons)"
    x-axis ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20"]
    y-axis "Avg Points" 0 --> 95
    line "Avg Points" [86, 79, 74, 70, 65, 60, 56, 52, 49, 46, 43, 41, 39, 37, 35, 34, 32, 36, 32, 28]
    line "UCL Cutoff" [70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70]
    line "Relegation Zone" [36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36, 36]
```

## 19.4 Season Awards Calculation

```mermaid
flowchart TD
    A[Season Complete\nAll Matches Played] --> B[Collect All Player Stats]
    B --> C[Golden Boot:\nSort by Goals DESC\nTiebreak: Fewer Pens\nTiebreak: Minutes ASC]
    B --> D[Golden Glove:\nFilter GK >= 15 starts\nSort by Clean Sheets DESC\nTiebreak: GA/90 ASC]
    B --> E[Best Player:\nFilter >= 20 starts\nSort by Avg Rating DESC\nRange: 6.0-8.5 calibrated]
    B --> F[Young Player:\nFilter Age < 23 at season start\nFilter >= 20 starts\nSort by Avg Rating DESC]
    C --> G[Output Winners]
    D --> G
    E --> G
    F --> G
```

---

# 20. Continental Competition Simulation (`season.py`)

## 20.1 Competition Hierarchy

```mermaid
flowchart TD
    A[Season Initialization] --> B[Domestic Leagues\n65 Leagues Simulate]
    B --> C[Continental Cups\nQualification from Leagues]
    C --> D[UCL: 32 Teams\nGroup -> KO]
    C --> E[UEL: 32 Teams\nGroup -> KO]
    C --> F[UECL: 32 Teams\nGroup -> KO]
    C --> G[Libertadores: 32 Teams\nGroup -> KO]
    C --> H[Sudamericana: 32 Teams\nGroup -> KO]
    C --> I[Other Confederations:\nAFC, CAF, CONCACAF, OFC]
    D --> J[UCL Final]
    E --> K[UEL Final]
    F --> L[UECL Final]
    G --> M[Libertadores Final]
    H --> N[Sudamericana Final]
    J --> O[Club World Cup\nQualification]
    K --> O
    L --> O
    M --> O
    N --> O
```

## 20.2 UEFA Modern Format (2024+)

**League Phase (Single Table, 36 Teams):**
- Each team plays 8 matches (4H, 4A) vs different opponents
- Seeded pots by Elo: Pot 1 (top 9), Pot 2 (9-18), Pot 3 (19-27), Pot 4 (28-36)
- Top 8 -> Round of 16 directly
- 9th-24th -> Knockout Play-offs (9v24, 10v23, ...)
- 25th-36th -> Eliminated

**Knockout Phase:**
- R16, QF, SF: Two-legged (home/away)
- Final: Single leg at neutral venue
- Aggregate scoring, away goals **NOT** counted (abolished 2021)
- Extra time -> Penalties if level after 180/210 minutes

```mermaid
stateDiagram-v2
    [*] --> LeaguePhaseDraw: 36 teams, 4 pots
    LeaguePhaseDraw --> LeaguePhase: 8 MDs, 4H/4A
    LeaguePhase --> FinalTable: Rank 1-36
    FinalTable --> Top8Direct: Rank 1-8 -> R16
    FinalTable --> PlayOffs: Rank 9-24 -> KO Playoff
    FinalTable --> Eliminated: Rank 25-36 -> Out
    
    PlayOffs --> Round16: Winners (8) join Top 8
    Round16 --> QuarterFinals: 2 legs
    QuarterFinals --> SemiFinals: 2 legs
    SemiFinals --> Final: Single leg neutral
    Final --> [*]: Champion
```

## 20.3 Two-Legged Tie Simulation

```mermaid
flowchart TD
    A[Two-Legged Tie:\nhome_first, away_first] --> B[Leg 1: home_first at Home]
    B --> C[game.setup + football\nagg_h = hgoals_leg1\nagg_a = vgoals_leg1]
    C --> D[Leg 2: away_first at Home\nSwapped Home/Away]
    D --> E[game.setup + football\nagg_h += vgoals_leg2\nagg_a += hgoals_leg2]
    E --> F{Aggregate Compare}
    F -- agg_h > agg_a --> G[home_first Wins\nReturn: home_first, score]
    F -- agg_a > agg_h --> H[away_first Wins\nReturn: away_first, score]
    F -- Level --> I[Extra Time + Penalties\nsimulate_extra_time_and_penalties]
    I --> J[Return Winner + Score]
```

## 20.4 Women's Competitions (UWCL, etc.)

UWCL mirrors men's modern format:
- 16-team group stage (4 groups of 4) -> QF (2 legs) -> SF (2 legs) -> Final (1 leg)
- All group winners + runners-up advance
- Final at pre-selected neutral venue

```mermaid
flowchart TD
    A[UWCL Qualification\nDomestic Champions] --> B[Group Stage\n4 Groups of 4 Teams]
    B --> C[Top 2 Each Group\n-> Quarter-Finals]
    C --> D[QF: 2 Legs\nHome/Away]
    D --> E[SF: 2 Legs\nHome/Away]
    E --> F[Final: 1 Leg\nNeutral Venue]
    F --> G[Champion]
    
    H[UWCL Final Not Played Bug] --> I[FIXED: Dynamic round naming\nin UEFAModernTournament]
    I --> J[Final scorecard\ngenerated correctly]
```

---

# 21. Dynasty Mode: Multi-Season Simulation

## 21.1 Season-to-Season Dynamics

```mermaid
flowchart TD
    A[Season N Complete] --> B[Update Club Elo\nfrom all results]
    B --> C[Player Development\nAge curves, potential]
    C --> D[Manager Changes\nPerformance-based]
    D --> E[Youth Intake\nNew regens]
    E --> F[Retirements\nAge > 36, low form]
    F --> G[League Restructure\nPromotion/Relegation]
    G --> H[Season N+1 Setup\nNew fixtures, squads]
    H --> I[Simulate Season N+1]
```

## 21.2 Player Development & Aging

| Age | Development Rate | Peak Window | Decline Rate |
|-----|------------------|-------------|--------------|
| 16-19 | +2 to +4 attrs/season | -- | -- |
| 20-23 | +1 to +2 attrs/season | Physical peak | -- |
| 24-27 | +0 to +1 attrs/season | **Full Peak** | -- |
| 28-30 | 0 | Technical peak | -0.5/season |
| 31-33 | -0.5/season | -- | -1.0/season |
| 34-36 | -1.0/season | -- | -1.5/season |
| 37+ | -2.0/season | -- | Rapid |

**Potential** (hidden 1-20): Caps maximum attribute growth. High potential + low current = breakout candidate.

---

# 22. Season Results Output & Statistics

## 22.1 Season Results File Format

```
SEASON 2024-25 -- PREMIER LEAGUE
═══════════════════════════════════
CHAMPION: Manchester City (92 pts)
UCL: Manchester City, Arsenal, Liverpool, Chelsea
UEL: Tottenham, Aston Villa
UECL: West Ham
RELEGATED: Sheffield Utd, Burnley, Luton

TOP SCORER: Erling Haaland (34 goals)
GOLDEN GLOVE: Alisson (18 clean sheets)
BEST PLAYER: Kevin De Bruyne (7.94 avg)

FINAL TABLE:
Pos  Team                    Pld  W   D   L   GF  GA  GD  Pts
1    Manchester City         38  29  5   4   89  28  61  92
2    Arsenal                 38  26  6   6   81  32  49  84
3    Liverpool               38  25  7   6   85  35  50  82
...
18   Sheffield United        38  6   9   23  32  71  -39 27
19   Burnley                 38  5   10  23  29  68  -39 25
20   Luton Town              38  4   8   26  27  75  -48 20
```

## 22.2 Continental Competition Results

```
UEFA CHAMPIONS LEAGUE 2024-25
═══════════════════════════════════
WINNER: Real Madrid
RUNNER-UP: Bayern Munich

FINAL: Real Madrid 2-1 Bayern Munich (Wembley)

SEMIFINALS:
Real Madrid 2-2 Bayern Munich (agg 4-3)
  Leg 1: Real Madrid 2-2 Bayern Munich
  Leg 2: Bayern Munich 1-2 Real Madrid (aet)
Manchester City 1-1 PSG (agg 3-2)
  Leg 1: Man City 1-0 PSG
  Leg 2: PSG 1-2 Man City

QUARTERFINALS:
Arsenal 1-2 Bayern Munich (agg 2-3)
Atletico 2-2 Dortmund (agg 4-5, pens)
PSG 3-1 Barcelona (agg 5-2)
Real Madrid 3-2 Man City (agg 4-3)
```

---