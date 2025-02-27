## Commands

### Birthdays
- Users can add a birthday
- A birthday board can be shown, listing all birthdays.
- The bot will automatically wish users happy birthday.

### Quotes
- Reacting (💬) will add a message to the quote database.
- Sending .q will fetch a random quote. Can have arguements: @user and quote number.
- /displayquote will show a quote.
- /addquote is for manually adding a quote.
- /deletequote will remove the quote as specified with a quote number.
- /leaderboard will show the amount of quotes each user has.
- /searchquote will look for quotes similar to your search query.

### Utility
Ontop of basic discord provided commands there is also:
- /purgebot which will remove only messages sent by bots, it looks in up to 100 messages for messages from bots.
- /nick will allow you to change someones nickname, as long as the bot has the permissions.

### Python Commands (prefix !p)
These where added mostly as a proof of concept, I will make them slash commands at somepoint.
- !p greet will reply Hi!
- !p echo <text> will echo what you say back to you.

## Other

### Ai
Jarvis
- Saying jarvis <something> will send the sentence to Mistral Ai which will attempt to interpret what command you want to run.
  - Currently there is only really gif commands working

Reposts
- There is also Ai repost detection, this will attempt to determine if a message with an embed is a repost or not.

### Misc

- Saying *certain* words will trigger the bot to send an emoji. Currently implemented:
  - uwu
  - blahaj