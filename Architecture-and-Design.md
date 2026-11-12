*Diagrams for each component are on [Feature 1 Design Diagrams](Feature-1-Design-Diagrams)*

## Layers

**A1: Layers**

```mermaid
flowchart TB
    user(["Discord user"]) <--> discord["Discord API"]
    discord <--> bot

    subgraph ui["UI layer"]
        bot["bot.py"]
    end
    subgraph app["Application layer"]
        rep["reputation.py"]
        ana["analysis.py"]
    end
    subgraph data["Persistence layer"]
        dbm["db.py"]
        sqlite[("rep.db")]
    end

    bot --> rep
    rep --> ana
    rep --> dbm
    dbm --> sqlite
    bot -.->|"init_db at startup"| dbm
```

## Class diagrams

**A2: Conceptual class diagram**

```mermaid
classDiagram
    direction LR
    class Member
    class Message
    class Reputation {
        stars
    }
    class Trend
    class FlaggedMessage
    Member "1" --> "*" Message : sends
    Member "1" --> "1" Reputation : has
    Message "*" --> "1" Reputation : changes
    Reputation --> Trend : shows
    Message "1" --> "0..1" FlaggedMessage : can become
```

**A3: Detailed class diagram** (each Python module is drawn as a class)

```mermaid
classDiagram
    direction LR
    class bot {
        <<UI layer>>
        +on_message(message) None
        +rep(interaction, target) None
    }
    class reputation {
        <<application layer>>
        +analyze_message(message) None
        +get_reputation(guild_id, user_id) float
        +get_reputation_change(guild_id, user_id, months) int
    }
    class analysis {
        <<application layer>>
        +score_message(text) float
        +negative_words(text) list~str~
    }
    class db {
        <<persistence layer>>
        +init_db() Path
        +save_score(guild_id, user_id, score) None
        +get_user_stats(guild_id, user_id, months) UserStats
        +update_rating(guild_id, user_id, rating) None
    }
    class UserStats {
        <<dataclass>>
        +rating: float
        +messages_analyzed: int
        +recent_scores: list~float~
    }
    bot ..> reputation
    reputation ..> analysis
    reputation ..> db
    db ..> UserStats
```

## Roles

| Module | Role |
|---|---|
| `bot.py` | Discord events and the `/rep` reply |
| `reputation.py` | Rating, flags, and trend rules |
| `analysis.py` | Sentiment scoring |
| `db.py` | All SQL |

## Issues found

- The logic takes a Discord `Message` object instead of plain data.
- `reputation.py` uses the `db` module directly with no interface in between
- `bot.py` calls `db.init_db()` directly at startup
- `/rep` reads the same user from the database twice

*These are small so we just kept them for the MVP*

## Sequence diagrams

**A4: A member sends a message**

```mermaid
sequenceDiagram
    actor M as Member
    box UI layer
        participant B as bot.py
    end
    box Application layer
        participant R as reputation.py
        participant A as analysis.py
    end
    box Persistence layer
        participant DB as db.py
    end
    M->>B: sends a message
    B->>R: analyze_message(message)
    R->>A: score_message(text)
    A-->>R: score
    R->>DB: save_score(score)
    R->>DB: get_user_stats()
    DB-->>R: rating
    R->>DB: update_rating(rating)
    opt score <= -0.5
        R->>DB: save_flagged_message(...)
    end
```

**A5: A member runs `/rep @user`**

```mermaid
sequenceDiagram
    actor M as Member
    box UI layer
        participant B as bot.py
    end
    box Application layer
        participant R as reputation.py
    end
    box Persistence layer
        participant DB as db.py
    end
    M->>B: /rep @user
    B->>R: get_reputation(user)
    R->>DB: get_user_stats(user)
    DB-->>R: UserStats
    R-->>B: rating
    B->>R: get_reputation_change(user, 3)
    R->>DB: get_user_stats(user, 3)
    DB-->>R: UserStats
    R-->>B: change
    B-->>M: reputation card
```

## Compare with layered architecture
Our project matches the layered design well, since the UI only delegates for the user, the business logic is only in `reputation.py` and `analysis.py`, the SQL is only in `db.py`, and the calls go down the layers. Although there are some small exceptions listed in the Issues found.
