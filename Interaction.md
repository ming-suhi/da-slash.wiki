## Slash Interaction
#### constructor
```javascript
new Slash.Interaction(discord_client, interaction)
```
#### methods
###### .sendMessage(content) - sends a message
###### .sendEphemeral(content) - sends an ephemeral(user-visible only) message
###### .sendEmbed(discord_embed) - sends an embed
#### usage
```javascript
commandTwo.js
module.exports = new Slash.Command({
  name: 'invisible',
  description: 'sends a hello world message visible to user only',
  permissions: ["SEND_MESSAGES"],
  execute(interaction) {
  
    interaction.sendEphemeral("Hello World")
    
  }
})
```