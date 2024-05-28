> [!CAUTION]  
> EVEN though this guide and examples shows the bots secrets like APP ID, Public Key, Client ID for clarify and a deeper understanding, these secrets are no longer in use and have been quickly deleted to prevent attacks. NEVER show or share your bots secrets publicly EVER. Doing so will put your bot or even you at risk of being exploited or worse.

If you got stuck or wanted a more in-depth guide of how to create the discord app portion of the bot, this should help you alot.

First open up Discord and navigate to settings and click advanced, the first setting should be labeled "Developer Mode", turn that on and then in the description of that setting should be a link called "Discord API", click that and it should open up a new tab in your browser.

![discordSettings](https://github.com/josephdorman/lucid/blob/main/src/assets/discordSettings.png)

From there click "Applications" that's in the top left corner, and it will probably prompt you to login. Then click on "New Application", then give your bot a name and click "Create".

![discordNewApp](https://github.com/josephdorman/lucid/blob/main/src/assets/discordNewApp.png)

![discordBotName](https://github.com/josephdorman/lucid/blob/main/src/assets/discordBotName.png)

Now we need to set the intents for the bot (what the has permission to see) click on the "Bot" tab in the settings on the right side, scroll down till you see "Privileged Gateway Intents" and in that section enable the setting called "Message Content Intent".

![discordBotIntents](https://github.com/josephdorman/lucid/blob/main/src/assets/discordBotIntents.png)

Then click on OAuth2 located in the list of setting on the left side, once clicked scroll down to the section "OAuth2 URL Generator" and check the bot that says "bot".

![discordOAuthP1](https://github.com/josephdorman/lucid/blob/main/src/assets/discordOAuthP1.png)

After that another section called "bot permissions" will appear below, check the box that says "Administrator" or you can check any of the boxes of this you want the bot to be able to access. At the bottom of that there should be a small section called "Generated URL" that contains a URL, click the copy button on the right side, then past that url into your browser.

![discordOAuthP2](https://github.com/josephdorman/lucid/blob/main/src/assets/discordOAuthP2.png)

Finally after pasting the URL a discord pop-up will appear, select the server you want to add the bot to

![discordOAuthP3](https://github.com/josephdorman/lucid/blob/main/src/assets/discordOAuthP3.png)

Now the bot is officially added to your server.