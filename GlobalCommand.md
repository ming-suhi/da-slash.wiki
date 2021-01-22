## Slash GlobalCommand extends Command
#### constructor 
```javascript
new Slash.Command({data});
```
| Parameter   | Type          | Description                                  | required |
|-------------|---------------|----------------------------------------------|----------|
| name        | string        | name of command                              | true     |
| description | string        | description of command                       | true     |
| permissions | array strings | required user permissions to execute command | true     |
| options     | array objects | options for command                          | false    |
| execute     | function      | function to be executed                      | true     |
***
#### properties
###### `.name` - command name
> ###### type: string
###### `.descriptions` - command descriptions
> ###### type: string
###### `.permssions` - required user permissions
> ###### type: array strings
###### `.options` - command options
> ##### type: array objects
***
#### methods
###### `.id(client)` - check command name
###### returns Promise \<id\>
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