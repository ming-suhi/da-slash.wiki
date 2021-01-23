## Client
#### constructor 
```javascript
new Slash.Client(discordClient, config);
```
| Parameter   	| Type              	| Description         	| required 	|
|-------------	|-------------------	|---------------------	|----------	|
| client      	| [Discord Client](https://discord.js.org/#/docs/main/stable/class/Client)    	| a discord client    	| true     	|
| config  	| [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)        	| bot settings   	| true     	|
###### refer to usage below for config object structure

***

#### properties
###### `.client` - discord client
###### type: [Discord Client](https://discord.js.org/#/docs/main/stable/class/Client)
###### `.config` - bot settings
###### type: [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)

***

#### methods
###### `.commands()` - Gets all commands
###### returns Promise \<[Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)\<[Command](https://github.com/xlyr-on/da-slash/wiki/Command)\>\>
###### `.findCommand(name)` - Get a command by name
###### returns Promise \<[Command](https://github.com/xlyr-on/da-slash/wiki/Command)\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| name 	        | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) 	| name of command 	| true     	|
###### `.matchCommand(interaction)` - Runs through all commands and executes match
###### returns Promise \<[...command](https://github.com/xlyr-on/da-slash/wiki/Command), [securityCheck](https://github.com/xlyr-on/da-slash/wiki/securityCheck)\>
| Parameter   	| Type   	| Description              	| required 	|
|-------------	|--------	|--------------------------	|----------	|
| interaction 	| [Interaction](https://github.com/xlyr-on/da-slash/wiki/Interaction)	| slash interaction object 	| true     	|
###### `.postCommands()` - Posts/updates all commands
###### returns void
***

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
})

//emitted when a slash command is detected
client.ws.on('INTERACTION_CREATE', async request => {
  const interaction = new Slash.Interaction(client, request);
  //finds the matching slash command and executes it
  slash.matchCommand(interaction); 
})

client.login(config.bot.token);
```
