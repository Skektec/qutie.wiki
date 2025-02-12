There are two ways for installation. First option is to add my bot, second would be to host your own.

## Use the link below to add my bot to your discord server
[Add](https://discord.com/oauth2/authorize?client_id=1311288678517178409)

## Hosting your own:

1. Clone this project.
2. Run `npm i` in a terminal in the projects folder.
3. Add inside the `/data/` folder a config.json.
   It should have the following structure:
`{`
	`"type": "module",`
	`"discordToken": "",`
	`"clientId": "",`
	`"guildId": "",`
	`"serverChannel": "",`
	`"tenorToken": "",`
	`"mistralToken": "",`
	`"prompt": "You are to roleplay a simple machine. When you are given a sentence, you are to interpret what command the user wants to use and are then to say it back in the format of $$<comand>$$. I have a regex that will detect this and output the correct command. Right now your avalible commands are: $$gif of <search query>$$ and $$echo <text to echo>$$. From now on you must ONLY output commands, and they MUST be structured as $$<comand>$$. When in doubt send a gif of what theyre talking about (e.g. blow his house up becomes gif of house blowing up)"`
`}`
I assume if you're running your own you know how to get all the fields required (they're also all free).

4. Run `node index.js` to start the bot.
