**Language and platform**
- **Python 3.12+**: the whole bot.
- **Discord**: our UI. We use slash commands, embeds, private (ephemeral) replies, and custom emojis.

**Frameworks and libraries**
- **discord.py 2.7.1**: the client-server framework. It receives Discord events and slash commands and sends our replies.
- **SQLite** (Python's built-in `sqlite3`): the database, stored in the `rep.db` file.
- **vaderSentiment 3.3.2**: placeholder sentiment scoring until the LLM is added.
- **python-dotenv**: loads the bot token and settings from `.env`.

**Tools**
- **GitHub**: issues for each task, a branch and pull request per issue, and this wiki.
- **Mermaid**: all of our diagrams.
- **venv + pip**: dependencies in `requirements.txt`.

**Design patterns**
- **Layered architecture**: UI (`bot.py`) → business logic (`reputation.py`, `analysis.py`) → data (`db.py`).
- **Observer**: discord.py calls our event handlers (`on_message`, `on_ready`).
- **Command**: each slash command (`/rep`, `/ping`) is a registered command object.
- **Table Data Gateway**: all SQL lives in `db.py`.
- **Data Transfer Object**: `UserStats` carries data from the database to the logic.
- **Facade**: `analysis.py` hides the sentiment library behind `score_message()`.
