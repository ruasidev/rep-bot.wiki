Our final feature is [#3 History-based enforcement](https://github.com/ruasidev/rep-bot/issues/3), which comes from user story [#8](https://github.com/ruasidev/rep-bot/issues/8): *As a moderator, I want warnings to depend on a member's history, so users who are usually nice aren't punished like repeat offenders are.*

When someone's message gets flagged, the bot warns them, and how firm the warning is depends on their reputation. Members above the server's star cutoff get a light warning, while members below it get a firm warning and the mods get an alert. If someone gets three firm warnings, the bot kicks them. Admins choose the cutoff and the alert channel with `/enforcement`.

## Sections
- [Change Log](Change-Log)
- [Technology Used](Technology-Used)
- [Contributions and Design Decisions](Contributions-and-Design-Decisions)
- [Software Reuse](Software-Reuse)
- [Agreement Minutes with the GTA](Agreement-Minutes-with-the-GTA)
- [Takeaways from UX design, software design and implementation](Takeaways-from-UX-design,-software-design-and-implementation)
- [What Is Next](What-Is-Next)

The design diagrams for this feature are A6 to A8 on the [Architecture and Design](Architecture-and-Design) page.

## UX categories
Our final feature falls under the two UX categories of **progressive disclosure** and **direct manipulation**.

**Progressive disclosure:** Only admins can see `/enforcement`, and setup is split into two steps. The command asks for the alert channel first, and then a form asks for the star cutoff. Setup is also optional, since servers that never run `/enforcement` still get warnings with the default cutoff of 3.5 stars, and mod alerts follow the same process. Each mod alert is a line of text with a link so mods only see the full message and the conversation around it if they click through. Screenshots of this are on the [Takeaways](Takeaways-from-UX-design,-software-design-and-implementation#progressive-disclosure) page.

**Direct manipulation:** Admins pick the alert channel from Discord's channel list instead of typing its name or ID. Warnings show up right on the message that caused them, where the bot reacts with 🤨 for a nudge or 🚩 for a firm warning and replies directly to it, so the sender knows exactly which message was problematic. The link in each mod alert takes mods straight to that message. Settings are also easy to undo, because running `/enforcement` again replaces the old ones.
