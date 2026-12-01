## Work distribution
Each issue is assigned to one person with its own branch and PR. Requirements docs (README, elicitation notes, use case diagram) were written by Loren. Each member wrote a user story and storyboard (#6 Loren, #11 Neha, #12 Brian, #13 Dev, #14 Ryan).

| Component | Issue / PR | Assigned to | Design docs |
|---|---|---|---|
| Bot setup and `/rep` UI | #16, #22 / PR #25 | Loren | U1 - U4 |
| SQLite persistence | #29 / PR #34 | Brian: 80% , Loren : 20%| P1 - P4 | 
| Semantic analysis | #30 / PR #35 | Neha | S1 - S4 |
| Reputation scoring | #32 / PR #36 | Dev | R1 - R4 | 
| Trend calculation | #33 / PR #37 | Ryan : 80%, Brian : 20% | T1 - T4 |
| Mod alerts | #41 | Loren | |
| Enforcement settings table | #42 | Neha | |
| Choose warning level from reputation | #43 | Dev | | 
| Warning replies | #44 | Brian | |
| Enforcement setup steps | #45 | Ryan | |

## Contribution

| Component | Member |
|---|---|
| Bot setup and `/rep` UI | Loren |
| SQLite persistence | Brian |
| Semantic analysis | Neha |
| Reputation scoring | Dev |
| Trend calculation | Ryan |
| Mod alerts | Loren |
| Enforcement settings table | Neha |
| Choose warning level from reputation | Dev |
| Warning replies | Brian | 
| Enforcement setup steps | Ryan |

## Design decisions
- Use three separate layers between `bot.py`, `reputation.py` + `analysis.py`, and `db.py`
    - Makes business logic stay out of the UI and SQL
    - Diagrams A1 and A3

- Allow for one rating per member per server for multiple servers
    - People's behavior can differ between servers
    - Diagrams P1 and P2

- Each message moves the rating 5% toward its own stars
    - One bad message doesn't ruin a good rating
    - Diagrams R1 and R4

- Flag messages at or below -0.5 and include the reason
    - Moderators can see why a message was flagged
    - Diagrams R3 and R4

- Trend = positive minus negative messages over 3 months
    - Easy to explain on the card (#13, #14)
    - Diagrams T1 and T4

- Scoring is isolated to a single function `score_message()`
    - The LLM can easily replace this
    - Diagrams S2 and S3

- A user is kicked from a server on their third firm warning without asking a mod
    - Adds an aspect of automated moderation without the need for mod involvement

## Diagram review
Each member's diagrams are checked against the code and approved by a different member.

| Diagrams | Member | Reviewed by |
|---|---|---|
| U1 - U4 | Loren | Brian |
| P1 - P4 | Brian | Loren |
| S1 - S4 | Neha | Loren |
| R1 - R4 | Dev | Loren |
| T1 - T4 | Ryan | Loren |