There are two ways for installation. First option is to add my bot, second would be to host your own.

## Use the link below to add my bot to your discord server
[Add](https://discord.com/oauth2/authorize?client_id=1311288678517178409&permissions=431846059072&integration_type=0&scope=bot)

## Hosting your own:

1. Clone this project.
2. Run `npm i` in a terminal in the projects folder.
3. Add inside the `/data/` folder a config.json.
   It should have the following structure:
```
{
	"type": "module",
	"discordToken": "",
	"clientId": "",
	"guildId": "",
	"serverChannel": "",
	"tenorToken": "",
	"mistralToken": "",
}
```
I assume if you're running your own you know how to get all the fields required (they're also all free).

4. Run `node index.js` to start the bot.
