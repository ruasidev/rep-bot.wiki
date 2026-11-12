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