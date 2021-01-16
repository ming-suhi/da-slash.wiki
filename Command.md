## Slash Command
#### constructor 
```javascript
new Slash.Command(data);
```
#### Object\<data\>
###### name - String\<name of command\>
###### required
***
###### description - String\<description of command\>
###### required
***
###### permissions - Array Strings\<required permissions to execute command\>
###### required
***
###### options - Array Objects\<options for command\>
###### optional
***
###### execute - Function\<function to be executed\>
###### will not be executed if permissions are not met
###### required
#### usage
```javascript
commandOne.js
module.exports = new Slash.Command({
  name: 'hello',
  description: 'sends a hello world message',
  permissions: ["SEND_MESSAGES"],
  execute(interaction) {
  
    interaction.sendMessage("Hello World")
    
  }
})
```