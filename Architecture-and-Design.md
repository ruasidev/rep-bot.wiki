*The diagrams for each Feature 1 component are on [Feature 1 Design Diagrams](Feature-1-Design-Diagrams). A6 to A8 below cover our final feature, [#3 History-based enforcement](https://github.com/ruasidev/rep-bot/issues/3).*

## Layers

**A1: Layers**

```mermaid
flowchart TB
    user(["Discord user"]) <--> discord["Discord API"]
    discord <--> bot

    subgraph ui["UI layer"]
        bot["bot.py"]
        form["settings_view.py"]
        act["actions.py"]
        alerts["alerts.py"]
    end
    subgraph app["Application layer"]
        rep["reputation.py"]
        ana["analysis.py"]
        enf["enforcement.py"]
    end
    subgraph data["Persistence layer"]
        dbm["db.py"]
        sqlite[("rep.db")]
    end

    bot --> rep
    bot --> enf
    bot --> act
    bot --> alerts
    bot --> form
    form --> enf
    alerts --> enf
    rep --> ana
    rep --> dbm
    enf --> dbm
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
    class Server
    class EnforcementSettings {
        cutoff
        alert_channel
    }
    class Warning {
        level
    }
    class ModAlert
    Member "1" --> "*" Message : sends
    Member "1" --> "1" Reputation : has
    Message "*" --> "1" Reputation : changes
    Reputation --> Trend : shows
    Message "1" --> "0..1" FlaggedMessage : can become
    Server "1" --> "0..1" EnforcementSettings : has
    FlaggedMessage "1" --> "1" Warning : gets
    Warning ..> Reputation : level depends on
    Warning ..> EnforcementSettings : compared with cutoff
    Warning "1" --> "0..1" ModAlert : firm warnings send
```

**A3: Detailed class diagram** (each Python module is drawn as a class, except `CutoffForm`, which is an actual class in `settings_view.py`)

```mermaid
classDiagram
    direction LR
    class bot {
        <<UI layer>>
        +firm_warnings: dict
        +on_message(message) None
        +rep(interaction, target) None
        +enforcement(interaction, channel) None
    }
    class CutoffForm {
        <<UI layer>>
        +cutoff: TextInput
        +channel: TextChannel
        +on_submit(interaction) None
    }
    class actions {
        <<UI layer>>
        +react(message, emoji) None
        +reply(message, text) None
        +timeout(member, duration, reason) None
        +kick(member, reason) None
        +warn(message, level) None
    }
    class alerts {
        <<UI layer>>
        +alert_mods(message) None
    }
    class reputation {
        <<application layer>>
        +message_stars(score) float
        +analyze_message(message) float
        +get_reputation(guild_id, user_id) float
        +get_reputation_change(guild_id, user_id, months) int
    }
    class analysis {
        <<application layer>>
        +score_message(text) float
        +negative_words(text) list~str~
    }
    class enforcement {
        <<application layer>>
        +get_level(guild_id, user_id) str
        +get_alert_channel(guild_id) int
        +save_settings(guild_id, channel_id, cutoff) None
    }
    class db {
        <<persistence layer>>
        +init_db() Path
        +save_score(guild_id, user_id, score) None
        +save_flagged_message(...) None
        +get_user_stats(guild_id, user_id, months) UserStats
        +update_rating(guild_id, user_id, rating) None
        +get_settings(guild_id) tuple
        +save_settings(guild_id, channel_id, cutoff) None
    }
    class UserStats {
        <<dataclass>>
        +rating: float
        +messages_analyzed: int
        +recent_scores: list~float~
    }
    bot ..> reputation
    bot ..> enforcement
    bot ..> actions
    bot ..> alerts
    bot ..> CutoffForm
    CutoffForm ..> enforcement
    alerts ..> enforcement
    reputation ..> analysis
    reputation ..> db
    enforcement ..> db
    db ..> UserStats
```

## Roles

| Module | Role |
|---|---|
| `bot.py` | Discord events, the `/rep` and `/enforcement` commands, and counting firm warnings |
| `settings_view.py` | The `/enforcement` form |
| `actions.py` | Actions the bot can take in Discord: reacting, replying, timing out, kicking, and warning |
| `alerts.py` | Sending mod alerts |
| `reputation.py` | Rating, flags, and trend rules |
| `analysis.py` | Sentiment scoring |
| `enforcement.py` | Choosing the warning level and saving each server's settings |
| `db.py` | All SQL |

## Issues found

- The logic takes a Discord `Message` object instead of plain data.
- `reputation.py` uses the `db` module directly with no interface in between
- `bot.py` calls `db.init_db()` directly at startup
- `/rep` reads the same user from the database twice
- `bot.py` counts firm warnings and decides when to kick someone, which is business logic sitting in the UI layer. The count is also only kept in memory, so it resets whenever the bot restarts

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
        R->>A: negative_words(text)
        A-->>R: words
        R->>DB: save_flagged_message(...)
    end
    R-->>B: score
    opt score <= -0.5
        Note over B: warn the sender (A6)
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

**A6: A flagged message gets a warning**

```mermaid
sequenceDiagram
    actor M as Member
    box UI layer
        participant B as bot.py
        participant AC as actions.py
        participant AL as alerts.py
    end
    box Application layer
        participant E as enforcement.py
    end
    box Persistence layer
        participant DB as db.py
    end
    actor Mo as Moderator
    B->>E: get_level(guild, user)
    E->>DB: get_settings(guild)
    DB-->>E: channel, cutoff
    E->>DB: get_user_stats(guild, user)
    DB-->>E: rating
    E-->>B: firm if rating is below cutoff, else nudge
    B->>AC: warn(message, level)
    AC-->>M: reaction and reply on the message
    opt level is firm
        B->>B: add 1 to firm_warnings
        opt 3 or more firm warnings
            B->>AC: kick(member)
            AC-->>M: kicked from the server
        end
        B->>AL: alert_mods(message)
        AL->>E: get_alert_channel(guild)
        E->>DB: get_settings(guild)
        DB-->>E: channel, cutoff
        E-->>AL: channel
        opt alert channel is set
            AL-->>Mo: 🚩 alert with a link to the message
        end
    end
```

**A7: An admin runs `/enforcement`**

```mermaid
sequenceDiagram
    actor Ad as Admin
    box UI layer
        participant B as bot.py
        participant F as CutoffForm
    end
    box Application layer
        participant E as enforcement.py
    end
    box Persistence layer
        participant DB as db.py
    end
    Ad->>B: /enforcement channel
    B->>F: CutoffForm(channel)
    F-->>Ad: form asking for the star cutoff
    Ad->>F: types the cutoff
    F->>E: save_settings(guild, channel, cutoff)
    E->>E: keep the cutoff between 1 and 5
    E->>DB: save_settings(guild, channel, cutoff)
    F-->>Ad: Settings saved! (only the admin sees it)
```

## Activity diagram

**A8: How the bot handles a flagged message**

```mermaid
flowchart TB
    a(["flagged message"]) --> b{"rating below the server's cutoff?"}
    b -- no --> c(["🤨 nudge reply"])
    b -- yes --> d(["🚩 firm warning reply"])
    d --> e{"3 or more firm warnings?"}
    e -- yes --> f(["kick"])
    e -- no --> g{"alert channel set?"}
    f --> g
    g -- yes --> h(["alert mods"])
    g -- no --> i(["done"])
```

## Compare with layered architecture
Our project matches the layered design well, since the UI only delegates for the user, the business logic is only in `reputation.py`, `analysis.py`, and `enforcement.py`, the SQL is only in `db.py`, and the calls go down the layers. Although there are some small exceptions listed in the Issues found.
