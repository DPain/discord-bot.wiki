# How to Setup
## Materials
### Hardware
First, you want to get yourself a web server. A Raspberry Pi 3 Model B can be nice if you want yourself a 24/7 running local server. Amazon Free Tier EC2 servers can be nice if you want a virtual server running in the Cloud. I personally tried both options and they seem to work fine for both.
### Software
* Java 8 - You can easily download Java 8 on windows. Openjdk 8 is fine on Linux as well.
* Tmux (if you're on Linux.) - Lets you easily run the script via SSH connection and just keep the SSH session going.
* DPain/DiscordBot (this software. Duh?) - Since I don't really have a team I just push unstable builds as well. Its best to get the released builds over [here](https://github.com/DPain/DiscordBot/releases).
* Other dependency libraries can be downloaded with a Maven setup.

***
## 

## Steps

### Create Bot Application in Discord Developer page.
1. Navigate to `https://discordapp.com/developers/applications` and click the create the "New Application" button.
   [[https://github.com/DPain/discord-bot/blob/master/wiki/create_app.png|alt=Creating an app.]]
2. Name the bot and click "Create".
   [[https://github.com/DPain/discord-bot/blob/master/wiki/naming_app.png|alt=Naming the app.]]
3. Click "Bot" on Settings and click the "Add Bot", then click "Yes, do it!"
   [[https://github.com/DPain/discord-bot/blob/master/wiki/create_bot.png|alt=Creating the bot.]]
4. Click "Click to Reveal Token" and copy the bot token. We will paste this into the bot.properties file later.
   [[https://github.com/DPain/discord-bot/blob/master/wiki/bot_setting_1.png|alt=Setting the bot.]]
5. If you want a private bot, uncheck Public Bot. If not, just leave it.
6. Navigate to OAuth2 and tick the "bot" checkbox and enter the link that gets regenerated. This link will be the invite link for your bot.
   [[https://github.com/DPain/discord-bot/blob/master/wiki/bot_setting_2.png|alt=Setting the bot.]]
7. Choose the server you want to add, then click "Authorize".
   [[https://github.com/DPain/discord-bot/blob/master/wiki/invite_bot.png|alt=Invite the bot.]]

### Setup the Bot program and run it.
1. Go to `https://github.com/DPain/discord-bot/releases` and download the latest release (v0.5.1 at the time of writing) of the bot.
   [[https://github.com/DPain/discord-bot/blob/master/wiki/release_page.png|alt=Release page.]]
2. Either download the runnable jar file if provided or download the source to manually build the binary. (Instructions on setting up Eclipse workspace are below.)
3. Run `java -jar DiscordBot.jar` to initially setup the bot. Folders and bot.properties file will be created where the jar file is located at.
   [[https://github.com/DPain/discord-bot/blob/master/wiki/init_workspace.png|alt=The initial workspace.]]
4. Open the `bot.properties` file and paste the bot token, that was in the Discord Developer page, which we copied back in __Create Bot Application in Discord Developer page, Step #4__. This is the only required setting to run the bot. The rest can be filled out later on.
5. Re-run the command: `java -jar DiscordBot.jar` to run the bot with the new settings.
### Setting up Eclipse Workspace.
1. Extract DiscordBot zip file.
2. Import - Maven Project - Select downloaded pom.xml file and create project. (This should download all the dependencies for the project.)
3. Check that the Java version for compiling is JavaSE 1.8. If not, change it.
4. WIP