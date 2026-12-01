| Change | Type | When identified | How we accommodated it |
|---|---|---|---|
| VADER word-based sentiment instead of the LLM for the MVP | Requirements | Sprint 1 prototype (#26), late Oct 2026 | Scoring is separated in `analysis.score_message()` so the LLM can replace it later (#20) |
| Make reputation per server instead of per user | Design | Schema design (#17), Oct 29 | `(guild_id, user_id)` key in every table + `/rep` is server-only |
| Each message moves rating 5% toward its own star value | Design | Sprint 1, Nov 4, finalized in #32 on Nov 11 | Constants live in `config.py`, so admin settings (#5) can change them easily |
| Trend = positive minus negative messages over 3 months | Requirements (#13, #14) | Sprint planning, Nov 11 (#33) | `get_user_stats` returns recent scores, and footer shows the change with 🔺 or 🔻 |
| Flag reasons come from VADER's negative words instead of the LLM | Design | Nov 11 (#32) | `reason` column is nullable so LLM can fill it later |
| Custom half-star emojis | UI | Building `/rep`, Oct 29 (#22) | Star images are uploaded as application emojis at startup |
| Private `/rep` replies plus a testing mode | UI | Oct 29 (#22) | Replies are ephemeral, and `TESTING=1` makes them public |
| Settings moved into `config.py` | Architecture | Nov 11 to 12 (#29) | UI `bot.py`, logic `reputation.py` + `analysis.py`, data `db.py` |
| Warnings depend on the sender's reputation: members with poor rep get a firm warning and a mod alert, and everyone else gets a slap on the wrist | Requirements | Nov 30, history-based enforcement (#41 to #45) | `enforcement.get_level()` compares the rating to the server's cutoff, and `actions.warn()` replaced `actions.respond()` (#44) |
| Star cutoff and alert channel are saved per server instead of in `config.py` | Design | Nov 30 (#42) | New `guild_settings` table, and servers that haven't set it up use `DEFAULT_CUTOFF = 3.5` from `config.py` |
| Admins set up enforcement with `/enforcement` and a form | UI | Nov 30 (#45) | Alert channel is a slash command option, the cutoff is typed into a form, and the command is admin-only by default |
| Bot kicks a member on their 3rd firm warning without asking a mod | Requirements | Nov 30 (#41) | Uses the existing `actions.kick()`, and counts are kept in memory in `bot.py` so they reset when the bot restarts |
| Make mod alerts short text messages with a link instead of an embed | UI | Nov 30 (#41) | Keeps `alerts.py` small, but mods have to click the link to read the message |