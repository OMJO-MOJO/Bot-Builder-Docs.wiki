Below is a step-by-step on how to create the bot builder.

# File Structure
You will need to set up some folders and files before we start, below is the recommended file structure:
```
📦src
 ┣ 📂bots
 ┃ ┗ 📂template
 ┃ ┃ ┣ 📜config.json
 ┃ ┃ ┗ 📜index.js
 ┣ 📂util
 ┃ ┗ 📜tokens.txt
 ┗ 📜index.js
```
The file structure is obviously flexible and you can make your own structure but you must have at least of the 3 items below:
- A bots folder
- A template bot folder in the bots folder
- A token.txt file

# Starting the Project
We need to declare a few things before we can start using the Bot Builder, below is an example of setting up the Bot Builder for your main discord bot.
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
   client: client,
   botsPath: "./bots",
   tokensPath: "./tokens.txt",
   features: ["music"],
   logChannelId: "12345",
});

client.login(config.token)
```
> The features in the Bot Builder options are the list of available features to select from.

## Bot Builder Options
You need to pass a few options through the bot builder in order for it to understand what's going on. Below you can find a detailed description of each option.
``` js
const BotBuilder = new BotBuilder({

   // Required
   client: client,

   // Required
   // Bots path is the directory where you are going to store all the users' bots
   botsPath: "./bots",

   // Required
   // Tokens path is the directory where you are storing all the available tokens for new bots
   tokensPath: "./tokens.txt",

   // Optional
   // The features are a list of all available features that the users can select from for their bot.
   features: ["music"],

   // Optional
   // The log channel id is the channel id to which you want to send logging messages when users create, edit or delete their bot.
   logChannelId: "12345",

});
```