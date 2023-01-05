## Set up the project
We need to declare a few things before we can start using the Bot Builder, below is an example on setting up the Bot Builder for your main discord bot.
``` js
// Import the package
const { Client, IntentsBitField, Partials } = require("discord.js");
const BotBuilder = require("BotBuilder");

// Create a discord client
const client = new Client({
   intents: [IntentsBitField.Flags.Guilds],
   partials: [Partials.Channel],
});

// Create the Bot Builder
const BotBuilder = new BotBuilder({
   client: client, // required
   botsPath: "./bots", // required
   tokensPath: "./tokens.txt", // required
   features: ["music"], // optional
   logChannelId: "12345", // optional;
});

client.login(config.token)
```
> The features in the Bot Builder options is the list of available features to select from.