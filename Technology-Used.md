**Language and platform**
- **Python 3.12+** used for the entire bot
- **Discord** for the UI: slash commands, embeds, private (ephemeral) replies, custom emojis, reactions, and forms (modals)

**Frameworks and libraries**
- **discord.py 2.7.1** client-server framework, which receives Discord events and slash commands and sends our replies
- **SQLite** (Python's `sqlite3`) for the database, stored in the `rep.db` file
- **vaderSentiment 3.3.2** placeholder sentiment scoring until the LLM is added
- **python-dotenv** loads the bot token and settings from `.env`

**Tools**
- **GitHub** issues for each task, branch and pull request per issue... this wiki
- **Mermaid** all of our diagrams
- **venv + pip**- dependencies in `requirements.txt`

**Design patterns**
- **Layered architecture**
  - UI (`bot.py`, `actions.py`, `alerts.py`, `settings_view.py`) -> business logic (`reputation.py`, `analysis.py`, `enforcement.py`) -> data (`db.py`)
- **Observer pattern**
  - discord.py calls our event handlers (`on_message`, `on_ready`)
- **Command**
  - each slash command (`/rep`, `/enforcement`, `/ping`) is a registered command object
- **Table Data Gateway** 
  - all SQL lives in `db.py`
- **Data Transfer Object** 
  - `UserStats` takes data from the database and brings it to the business logic
