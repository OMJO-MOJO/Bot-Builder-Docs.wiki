
When creating a bot, it will return a promise that responds with a Bot Instance and it will automatically start the bot, so no need to manually start the bot when created.

``` js
BotBuilder.create(userId, {

   // Required
   username: "Bot's Username",

   // Optional
   description: "Bot's description",

   // Optional
   features: ["music"],

   // Optional
   // Default: fetches one from the token list in the token's path
   token: "BOT_TOKEN",

})

.then((botInstance) => {
   // The bot has been created and is now online
   // Use the botInstance to access the information about the newly created bot
})

.catch((err) => {
   // Returns an error message in string format
   console.log(err)
});
```
> The features in the Create options are the features that the user selects for their bot.

### Result of the create method
``` js
BotInstance {
   config: {
      id: null,
      userId: '12345',
      username: 'username',
      description: 'description',
      features: [ 'features' ],
      token: '',
      iconURL: 'https://cdn.discordapp.com/attachments/855212186041319455/1011933282096648192/default-icon.png',
      timestamps: { username: 0, avatar: 0 }
   },
   client: {
      // Normal Discord Client
      // https://discord.js.org/#/docs/main/stable/class/Client
   }
} 
```