## Slash Interaction
#### constructor
```javascript
new Slash.Interaction(discord_client, interaction)
```
#### properties
###### .client - get discord client
###### Type Object
***
###### .config - the bot settings
###### Type Object
***
###### .responseType - the InteractionResponseType
###### Type Integer
#### methods
###### .author() - get command user
###### returns Promise \<guildMember\>
***
###### .guild() - get guild of command user
###### returns Promise \<guild\>
***
###### .channel() - get the channel the command was from
###### returns Promise \<channel\>
***
###### .bot() - gets the bot that handles this command
###### returns Promise \<botGuildMember\>
***
###### .sendMessage(content) - sends a message
###### returns Promise \<messageData\>

***

###### .sendEphemeral(content) - sends an ephemeral(user-visible only) message
###### returns Promise \<messageData\>


***

###### .sendEmbed(discord_embed) - sends an embed
###### returns Promise \<messageData\>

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