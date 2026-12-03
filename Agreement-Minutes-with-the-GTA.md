### Feature Agreement with GTA
The team and the GTA had a discussion on Nov 20 discussing what the next feature would be for rep-bot, and we agreed on adding some form of automated enforcement to give the bot more functionality rather than relying on mods to check reputations to determine what users to watch.

### Issue covering this feature: [#3 History-based enforcement](https://github.com/ruasidev/rep-bot/issues/3)

### Changes needed
On Nov 20, we agreed with the GTA to:
- Give the bot actions it can take on its own, like reacting, replying, timing out, and kicking ([#39](https://github.com/ruasidev/rep-bot/issues/39))
- Use those actions to automate enforcement to some degree, as described in #3

### Changes we made while building it (Nov 30)
When we started implementing the feature on Nov 30, we realized the original plan needed a few changes. There are more details in the [Change Log](Change-Log).
- How firm a warning is now depends on the sender's reputation compared to the server's cutoff ([#43](https://github.com/ruasidev/rep-bot/issues/43), [#44](https://github.com/ruasidev/rep-bot/issues/44))
- Each server saves its own star cutoff and alert channel ([#42](https://github.com/ruasidev/rep-bot/issues/42))
- Admins set everything up with `/enforcement`, which opens a form ([#45](https://github.com/ruasidev/rep-bot/issues/45))
- The bot keeps count of firm warnings and kicks a member on their third one ([#41](https://github.com/ruasidev/rep-bot/issues/41))
