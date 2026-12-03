## Use an LLM for sentiment analysis
Right now, `analysis.py` scores messages with VADER, which judges a message by the words in it. That means it can't tell sarcasm, jokes, quotes, or slang apart from real insults. Our [requirements elicitation](https://github.com/ruasidev/rep-bot#automated-filters-only-match-words) found the same problem with keyword filters.

Our next step is to replace VADER with an LLM that reads each message along with the messages before it, so it can judge what someone actually meant. Issue [#20](https://github.com/ruasidev/rep-bot/issues/20) covers handling the LLM's responses so that bad output, timeouts, and rate limits don't crash the bot.

### Why it's a small change
We've planned for this since Sprint 1:
- All scoring goes through `analysis.score_message()`, so `analysis.py` is the only file that has to change. The rating, trend, and enforcement code all keep working with the same -1 to 1 score (diagrams S2 and S3).
- Flagged messages already have a `reason` column. Right now it lists VADER's negative words, but the LLM can fill it in with a real explanation of why the message was flagged.

### Why it matters
Now that the bot warns and kicks people on its own, a wrong score matters a lot more than it used to. Scoring messages in context means fewer people get warned or kicked over a joke or a quote.
