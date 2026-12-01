### Feature Agreement with GTA
The team and the GTA had a discussion on Nov 20 discussing what the next feature would be for rep-bot, and we agreed on adding some form of automated enforcement to give the bot more functionality rather than relying on mods to check reputations to determine what users to watch.

### Issue covering this feature: [#3 History-based enforcement](https://github.com/ruasidev/rep-bot/issues/3)

### Changes needed
- Include actions to retrieve users' reputation to compare against servers' cutoffs to determine the warning type to send to users
- Save star cutoffs and alert channels per-server
- Allow admins to set up enforcement with `/enforcement` that gives a form
- Bot keeps track of how many firm warnings a poor-reputation user got and kicks that user when too low
