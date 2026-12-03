## Use Case Diagram

```mermaid
flowchart LR
    member(("Member"))
    mod(("Moderator"))
    admin(("Admin"))

    subgraph sys["rep-bot"]
        send([Send message])
        warn([Receive warning])
        kick([Get kicked])
        alert([Receive mod alert])
        board([View leaderboard])
        review([Review flagged messages])
        remove([Remove flagged message])
        rep([Check reputation])
        settings([Change scoring settings])
        enforce([Set up enforcement])
        analyze([Analyze message sentiment])
    end

    llm(("LLM API"))

    member --- send
    member --- warn
    member --- kick
    member --- board
    mod --- review
    mod --- alert
    mod --- rep
    member --- rep
    admin --- settings
    admin --- enforce
    admin -->|generalization| mod

    send -.->|«include»| analyze
    warn -.->|«extend»| analyze
    kick -.->|«extend»| warn
    alert -.->|«extend»| warn
    remove -.->|«extend»| review
    analyze --- llm
```

### Actors
- **Member**: anyone chatting in the Discord server.
- **Moderator**: keeps the server in check, reviews flags and determines punishments.
- **Admin**: a moderator who can also change the bot's settings.
- **LLM API**: the outside AI model that scores messages (secondary actor).

### Use Cases
| Use case | Actor(s) | Description |
|---|---|---|
| Send message | Member | A member chats in the server, every message gets analyzed |
| Analyze message sentiment | LLM API | The bot sends the message and the last n messages to the LLM, gets a score back, saves flagged messages, and updates the user's rating |
| Receive warning | Member | If a message scores badly, the bot warns the sender and the warning is more strict if their rating is already low |
| Get kicked | Member | On their third firm warning, the bot kicks the member from the server |
| Receive mod alert | Moderator | When a member below the server's cutoff gets a firm warning, mods get a one-line alert with a link to the message |
| Check reputation | Member, Moderator | `/rep @user` shows that user's 1 to 5 star rating |
| View leaderboard | Member | `/rep-leaderboard` shows the top rated members |
| Review flagged messages | Moderator | In the dashboard, a mod sees the messages that lowered a user's rating and why |
| Remove flagged message | Moderator | A mod removes a flag the AI got wrong, and the rating recalculates |
| Set up enforcement | Admin | An admin runs `/enforcement` to pick the mod alert channel, then types the star cutoff for firm warnings into a form |
| Change scoring settings | Admin | An admin changes scoring weights, warning thresholds, and ignored channels |

### Relationships
- **Include:** Send message always includes Analyze message sentiment
- **Extend:** Receive warning extends Analyze message sentiment (only when the score is below the threshold). Remove flagged message extends Review flagged messages (only when a flag is wrong). Get kicked and Receive mod alert extend Receive warning (only for firm warnings, and kicking only happens on the third one)
- **Generalization:** Admin is a specialized Moderator, so admins can do everything moderators can

## Sprint 1 Challenges
- **No LLM yet.** Connecting the LLM API on top of the bot and database was too much for the first sprint, so we score messages with VADER, a word-based sentiment library, as a placeholder. It can't read sarcasm or slang, which is what the LLM will fix next sprint.
- **Half stars in Discord.** Discord has no half-star emoji, so we made our own star images and the bot uploads them as emojis when it starts.
- **Keeping ratings fair.** One rude message shouldn't destroy a good rating, so each message only moves the rating 5% toward that message's score.
- **Testing private replies.** `/rep` replies are only visible to whoever ran it, so we added a `TESTING` setting in `.env` that makes replies public while testing.

## Implementation Summary
- `bot.py`: starts the bot, registers the `/rep`, `/enforcement`, and `/ping` commands, and builds the `/rep` embed. It also passes messages on to be scored, warns people whose messages get flagged, and kicks them on their third firm warning.
- `reputation.py`: updates a user's rating from each message score, flags very negative messages, and calculates the rating and trend.
- `analysis.py`: placeholder sentiment scoring with VADER.
- `enforcement.py`: decides between a nudge and a firm warning by comparing the sender's rating to the server's cutoff, and saves each server's settings.
- `actions.py`: the actions the bot can take in Discord, like reacting, replying, timing out, kicking, and warning.
- `alerts.py`: posts a one-line alert in the server's alert channel with a link to the flagged message.
- `settings_view.py`: the `/enforcement` form where admins type the star cutoff.
- `db.py`: SQLite tables and queries for ratings, message scores, flagged messages, and server settings.
- `config.py`: settings loaded from `.env`, plus default values like the 3.5 star cutoff.
