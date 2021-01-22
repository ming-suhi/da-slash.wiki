## GuildCommand extends Command
#### constructor 
```javascript
new Slash.Command({data});
```
| Parameter   | Type          | Description                                  | required |
|-------------|---------------|----------------------------------------------|----------|
| name        | string        | name of command                              | true     |
| description | string        | description of command                       | true     |
| guilds      | array strings | id of guilds to register command             | true     |
| permissions | array strings | required user permissions to execute command | true     |
| options     | array objects | options for command                          | false    |
| execute     | function      | function to be executed                      | true     |
***
#### properties
###### `.name` - command name
> ###### type: string
###### `.descriptions` - command descriptions
> ###### type: string
###### `.guilds` - guilds the command is used in
> ###### type: array strings
###### `.permssions` - required user permissions
> ###### type: array strings
###### `.options` - command options
> ##### type: array objects
***
#### methods
###### `.expressionCheck(name)` - check command name
###### returns Promise \<...command, pass\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| name 	        | string 	| name of command 	| true     	|
###### `.permissionCheck(user)` - check user permissions
###### returns Promise \<...command, pass\>
| Parameter 	| Type        	| Description    	| required 	|
|-----------	|-------------	|----------------	|----------	|
| user      	| GuildMember 	| a guild member 	| true     	|
###### `.securityCheck(interaction)` - combination of expressionCheck and permissionCheck
###### returns Promise \<...command, pass\>
| Parameter   	| Type        	| Description              	| required 	|
|-------------	|-------------	|--------------------------	|----------	|
| interaction 	| Interaction 	| a slash interaction 	| true     	|
###### `.id(client)` - check command name
###### returns Promise \<commandGuilds\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | Client 	| a discord client	| true     	|
###### `.post(client)` - posts command
###### returns Promise \<command\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | Client 	| a discord client	| true     	|
###### `.delete(client)` - deletes command
###### returns Promise \<command\>
| Parameter   	| Type   	| Description     	| required 	|
|-------------	|--------	|-----------------	|----------	|
| client        | Client 	| a discord client	| true     	|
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