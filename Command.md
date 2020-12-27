## Slash Command
#### constructor 
```javascript
new Slash.Command(data);
```
#### data
###### name - name of command
###### description - description of command
###### permissions - required permissions to execute command
###### options - options for command
###### execute - function to be executed, will not be executed if permissions are not met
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