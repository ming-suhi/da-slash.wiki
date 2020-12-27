## Slash Client
#### constructor 
```javascript
new Slash.Client(discord_client, config);
```
#### methods
###### .getCommands() - Returns a map of commands
###### .postCommands() - Posts/updates all commands
###### .deleteCommand(guild, command_id_here) - Deletes chosen command from a certain guild
###### .matchCommand(interaction) - runs through all commands and executes match
#### usage
```javascript
index.js

const config = {
"commands": {
    "directory": "/path/to/commands", //path to commands folder
    "subcategories": "false" //if commands are divided by folders change to "true"
  },
  "bot": {
    "token": "bot_token_here"
  }    
}

const Discord = require('discord.js');
const client = new Discord.Client();
const Slash = require('da-slash');
const slash = new Slash.Client(client, config);

client.once('ready', () => {
  //updates Commands
  slash.postCommands();
  
  //deletes Command
  let guild = client.guilds.cache.get(guild_id_here);
  slash.deleteCommand(guild, command_id_here)
})

client.on('guildCreate', guild => {
  //refreshes Commands to show changes at new guild
  slash.postCommands();
})

//emitted when a slash command is detected
client.ws.on('INTERACTION_CREATE', async request => {
  const interaction = new Slash.Interaction(client, request);
  //finds the matching slash command and executes it
  slash.matchCommand(interaction); 
})

client.login(config.bot.token);
```
