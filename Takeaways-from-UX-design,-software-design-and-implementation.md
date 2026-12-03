# Details on how UX design refined our product
## Recognition over recall (familiar metal models)
`/rep` turns the -1 to 1 sentiment score of people into a 1-5 star rating for the UI. 

Justification: This is done because people already know about 5-star ratings and don't have to judge people's reputations on a decimal number between -1 and 1. Keeping the UI familiar to users reuses their mental model of ratings and helps keep rep-bot easy to use.
<img width="770" height="504" alt="image" src="https://github.com/user-attachments/assets/029f4ff7-d9c3-41e3-8243-18153d0fa743" />

## Progressive disclosure
With rep-bot, each role only sees what it needs to use. 
Members can only see people's reputations and their trend, and the flagged messages and their scores stay in the database and don't appear in `/rep`. The response to `/rep` is also ephemeral, so only the person who asked can see the reputation.
Mods get a one-line alert with a message link for flagged messages from users with a low reputation. The alert gives a short summary, and the link opens the whole conversation.
Admins are the only ones who see `/enforcement`. Setup also happens in two steps, where the first step is picking a channel, then a modal asks for a single field for the reputation threshold for alerts.

Justification: Most users only need to see whether a person is nice and don't need to see the details on why. Hiding the information that the reputation score is based on from the user keeps casual users from getting overwhelmed or confused while using rep-bot. The ephemeral reply also prevents publicly shaming people for their reputation. 
<img width="1216" height="806" alt="image" src="https://github.com/user-attachments/assets/aff56a1e-238c-4d3b-bf29-426c2ada4525" />
<img width="1088" height="144" alt="image" src="https://github.com/user-attachments/assets/de049f02-5d5a-47cb-8e7a-dc23d35b869c" />

## Visibility of system status (immediate feedback that matches severity)
When a message gets flagged, the bot immediately reacts to it and replies. The content of the reply depends on the sender's reputation, where senders with a good reputation get a reply "STOP BEING MEAN", and senders with a poor reputation are sent a more serious "Your reputation is low, so please stop or the mods may step in."

Justification: The elicitation research that we did early on found people banned with the complaint "No warning, No timeout, just deletus" and often never found out why. By providing instant, visible, and gradually more severe warnings, people know right away that the bot noticed the bad message, and the response gets stronger the worse their history is. 
<img width="1534" height="948" alt="image" src="https://github.com/user-attachments/assets/0a73575f-96d3-4ec5-b185-73a1533851c7" />

# Examples where we identified problems during design rather than implementation
## Example 1: Word-based sentiment analysis would flag innocent messages
Before we wrote any code, we knew that judging messages word by word wouldn't work. Our README from October 9 already says that "sentiment analysis word-for-word tends to be inaccurate/harsh." When we did requirements elicitation on October 19, we found the same problem in existing tools. Discord's own moderation guide admits that keyword filters can't account for context. A filter for "ass" also blocks "class" and "assist." Twitter has suspended people for sarcastic tweets like "kill me."

This changed our design in two ways. First, we planned to have an LLM read each message together with the messages before it, so sarcasm, jokes and quotes would be judged in context. Second we planned for moderators to be able to remove a flag they think is unfair since no analysis is truly perfect (e.g., when someone is quoting another person). That second idea ended up in our database as the removed column on flagged messages, which lets a mod undo a flag without deleting the record.
<img width="1920" height="356" alt="image" src="https://github.com/user-attachments/assets/c024606b-6268-448c-8ea6-0a8e63b46e4d" />
<img width="1900" height="1808" alt="image" src="https://github.com/user-attachments/assets/62debed0-3e76-4c7b-b15f-c8ecf01e5156" />

Example 2: Treating every rule-breaker the same is unfair
Most moderation bots react to a message the same way no matter who sent it, so someone who's usually friendly can get banned for one bad message. We wrote this down in our README on October 9 and compared it to how the legal system is less harsh on first-time offenders than on people with a record. Our elicitation also backed this up; for example players banned from the Helldivers 2 Discord complained about "No warning, No timeout, just deletus." PeakBot's moderation guide describes an "escalation ladder" where punishment depends on someone's history, and points out that "a ladder only works if you can see where someone already stands on it."

Because of this, we built rep-bot's enforcement around reputation from the very beginning. Someone with a good rating gets a light warning, someone below the server's cutoff gets a firm warning, and moderators get an alert so a person can review. We didn't implement this (enforcement.py) until late November, about six weeks after we identified the problem.
<img width="1850" height="696" alt="image" src="https://github.com/user-attachments/assets/5f853a7a-c682-4d54-a59b-03c24803651b" />
<img width="1740" height="1772" alt="image" src="https://github.com/user-attachments/assets/a21ace3b-1ab6-4eb8-9fb3-e11e7aae16ad" />

