Each of the diagrams were based on the same mermaid code to be consistent with each other.
## Loren: Bot setup and /rep (#16, #22)

**U1** Conceptual

```mermaid
classDiagram
    direction LR
    Member --> ReputationCard : requests
    ReputationCard --> StarRating : shows
```

**U2** Detailed

```mermaid
classDiagram
    class bot {
        <<module>>
        +rep(interaction: Interaction, target: Member) None
        +star_row(rating: float) str
    }
```

**U3** Sequence

```mermaid
sequenceDiagram
    participant B as bot.py
    participant R as reputation.py
    B->>R: get_reputation(user)
    R-->>B: rating
```

**U4** Activity

```mermaid
flowchart LR
    a(["/rep @user"]) --> b{"change at least 0?"}
    b -- yes --> c(["footer with 🔺"])
    b -- no --> d(["footer with 🔻"])
```

## Brian: SQLite persistence (#29)

**P1** Conceptual

```mermaid
classDiagram
    direction LR
    Member --> Reputation : has one per server
    Reputation --> MessageScore : stores
```

**P2** Detailed

```mermaid
classDiagram
    class db {
        <<module>>
        +init_db() Path
        +get_user_stats(guild_id: int, user_id: int) UserStats
    }
```

**P3** Sequence

```mermaid
sequenceDiagram
    participant R as reputation.py
    participant DB as db.py
    R->>DB: get_user_stats(user)
    DB-->>R: UserStats
```

**P4** Activity

```mermaid
flowchart LR
    a(["get_user_stats"]) --> b{"user in database?"}
    b -- yes --> c(["stored rating"])
    b -- no --> d(["default 5.0"])
```

## Neha: Semantic analysis (#30)

**S1** Conceptual

```mermaid
classDiagram
    direction LR
    Member --> Message : sends
    Message --> SentimentScore : gets
```

**S2** Detailed

```mermaid
classDiagram
    class analysis {
        <<module>>
        -_analyzer: SentimentIntensityAnalyzer
        +score_message(text: str) float
    }
```

**S3** Sequence

```mermaid
sequenceDiagram
    participant R as reputation.py
    participant A as analysis.py
    R->>A: score_message(text)
    A-->>R: score
```

**S4** Activity

```mermaid
flowchart LR
    a(["new message"]) --> b{"bot, DM, or empty?"}
    b -- yes --> c(["ignore"])
    b -- no --> d(["score and save"])
```

## Dev: Reputation scoring (#32)

**R1** Conceptual

```mermaid
classDiagram
    direction LR
    Message --> Reputation : moves
    Message --> Flag : can become
```

**R2** Detailed

```mermaid
classDiagram
    class reputation {
        <<module>>
        +message_stars(score: float) float
        +analyze_message(message: Message) None
    }
```

**R3** Sequence

```mermaid
sequenceDiagram
    participant R as reputation.py
    participant A as analysis.py
    R->>A: negative_words(text)
    A-->>R: words
```

**R4** Activity

```mermaid
flowchart LR
    a(["message score"]) --> b{"at or below -0.5?"}
    b -- yes --> c(["update rating and flag"])
    b -- no --> d(["update rating"])
```

## Ryan: Trend calculation (#33)

**T1** Conceptual

```mermaid
classDiagram
    direction LR
    Member --> MessageScore : earns
    MessageScore --> Trend : counted in
```

**T2** Detailed

```mermaid
classDiagram
    class reputation {
        <<module>>
        +get_reputation(guild_id: int, user_id: int) float
        +get_reputation_change(guild_id: int, user_id: int, months: int) int
    }
```

**T3** Sequence

```mermaid
sequenceDiagram
    participant R as reputation.py
    participant DB as db.py
    R->>DB: get_user_stats(user, 3 months)
    DB-->>R: recent scores
```

**T4** Activity

```mermaid
flowchart LR
    a(["each recent score"]) --> b{"above 0?"}
    b -- yes --> c(["+1"])
    b -- no --> d(["-1, or skip if 0"])
```
