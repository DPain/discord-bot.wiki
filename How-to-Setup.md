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
1. Navigate to `https://discordapp.com/developers/applications`
   [[https://github.com/DPain/discord-bot/blob/master/wiki/create_app.png|alt=Creating a bot.]]
1. Extract DiscordBot zip file.
2. Import - Maven Project - Select downloaded pom.xml file and create project. (This should download all the dependencies for the project.)
3. Check that the Java version for compiling is JavaSE 1.8. If not, change it.
4. WIP