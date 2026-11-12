| Reused | Author and license | Used for |
|---|---|---|
| [discord.py](https://github.com/Rapptz/discord.py) | Rapptz and contributors, MIT | Bot client, events, slash commands, embeds, emojis |
| [vaderSentiment](https://github.com/cjhutto/vaderSentiment) | C.J. Hutto, MIT. Hutto and Gilbert, "VADER", ICWSM 2014 | Sentiment score and its word list |
| [python-dotenv](https://github.com/theskumar/python-dotenv) | Saurabh Kumar, BSD-3-Clause | Loading `.env` |
| [SQLite](https://www.sqlite.org/) via Python's `sqlite3` | Public domain / Python Software Foundation | Database |
| Our Sprint 1 UI | Our team | Starting point for #29, #30, #32, #33 |

The star images are our own.

**Code reuse was definitely beneficial!**
- **discord.py** handles all of Discord's connection and command details which made the entire bot take up less than 100 lines.
- **VADER** allows us to get working scores without any API key so that we could build the rating and trend logic without the LLM. The downside is that it only reads words and doesn't catch sarcasm or slang.
- **SQLite** doesn't need a database server which is perfect for a bot running on one machine.
- Our Sprint 1 UI was used in a way that we just had to wire in the backend and not worry about design anymore.