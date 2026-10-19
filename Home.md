## Use Case Diagram

```mermaid
flowchart LR
    member(("Member"))
    mod(("Moderator"))
    admin(("Admin"))

    subgraph sys["rep-bot"]
        send([Send message])
        warn([Receive warning])
        board([View leaderboard])
        review([Review flagged messages])
        remove([Remove flagged message])
        rep([Check reputation])
        settings([Change scoring settings])
        analyze([Analyze message sentiment])
    end

    llm(("LLM API"))

    member --- send
    member --- warn
    member --- board
    mod --- review
    mod --- rep
    member --- rep
    admin --- settings
    admin -->|generalization| mod

    send -.->|«include»| analyze
    warn -.->|«extend»| analyze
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
| Check reputation | Member, Moderator | `/rep @user` shows that user's 1 to 5 star rating |
| View leaderboard | Member | `/rep-leaderboard` shows the top rated members |
| Review flagged messages | Moderator | In the dashboard, a mod sees the messages that lowered a user's rating and why |
| Remove flagged message | Moderator | A mod removes a flag the AI got wrong, and the rating recalculates |
| Change scoring settings | Admin | An admin changes scoring weights, warning thresholds, and ignored channels |

### Relationships
- **Include:** Send message always includes Analyze message sentiment
- **Extend:** Receive warning extends Analyze message sentiment (only when the score is below the threshold). Remove flagged message extends Review flagged messages (only when a flag is wrong)
- **Generalization:** Admin is a specialized Moderator, so admins can do everything moderators can
