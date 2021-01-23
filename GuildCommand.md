## GuildCommand extends Command
#### constructor 
```javascript
new Slash.GuildCommand({data});
```
| Parameter   | Type          | Description                                  | required |
|-------------|---------------|----------------------------------------------|----------|
| name        | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)        | name of command                              | true     |
| description | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)| description of command                       | true     |
| permissions | [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\> | required user permissions to execute command | true     |
| options     | [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)\> | options for command                          | false    |
| execute     | [function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)      | function to be executed                      | true     |
***
#### properties
###### `.name` - command name
###### type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
###### `.descriptions` - command descriptions
###### type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
###### `.permssions` - required user permissions
###### type: [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\>
###### `.options` - command options
###### type: [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)\>
***
#### methods
###### `.expressionCheck(name)` - check command name
###### returns Promise \<[...command](https://github.com/xlyr-on/da-slash/wiki/Command), [pass](https://github.com/xlyr-on/da-slash/wiki/pass)\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| name 	        | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)| name of command 	| true     	|
###### `.permissionCheck(user)` - check user permissions
###### returns Promise \<[...command](https://github.com/xlyr-on/da-slash/wiki/Command), [pass](https://github.com/xlyr-on/da-slash/wiki/pass)\>
| Parameter 	| Type        	| Description    	| required 	|
|-----------	|-------------	|----------------	|----------	|
| user      	| [GuildMember](https://discord.js.org/#/docs/main/stable/class/GuildMember) 	| a guild member 	| true     	|
###### `.securityCheck(interaction)` - combination of expressionCheck and permissionCheck
###### returns Promise \<[...command](https://github.com/xlyr-on/da-slash/wiki/Command), [pass](https://github.com/xlyr-on/da-slash/wiki/pass)\>
| Parameter   	| Type        	| Description              	| required 	|
|-------------	|-------------	|--------------------------	|----------	|
| interaction 	| [Interaction](https://github.com/xlyr-on/da-slash/wiki/Interaction) 	| a slash interaction 	        | true     	|
###### `.id(client)` - check command name
###### returns Promise \<[Command.id](https://github.com/xlyr-on/da-slash/wiki/Command)\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | [Discord Client](https://discord.js.org/#/docs/main/stable/class/Client)| a discord client	| true     	|
###### `.post(client)` - posts command
###### returns Promise \<[Command](https://github.com/xlyr-on/da-slash/wiki/Command)\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | [Discord Client](https://discord.js.org/#/docs/main/stable/class/Client)| a discord client	| true     	|
###### `.delete(client)` - deletes command
###### returns Promise \<[Command](https://github.com/xlyr-on/da-slash/wiki/Command)\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | [Discord Client](https://discord.js.org/#/docs/main/stable/class/Client)| a discord client	| true     	|
***
### usage
```javascript
commandTwo.js

const Slash = require('da-slash');
module.exports = new Slash.GuildCommand({
  name: 'bye',
  description: 'sends a bye message',
  guilds: ["GuildIdHere"]
  permissions: ["SEND_MESSAGES"],
  execute(interaction) {
    interaction.sendMessage("bye");
  }
})
```