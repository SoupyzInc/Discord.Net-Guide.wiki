# Disclaimer
If you are a contributor of FunkyBot for the Funky Zone server and just need to set up the starter file, go [here](https://github.com/SoupyzInc/Discord.Net-Guide/wiki/Start-Up/_edit#template-startup-file). 
I do not consider my self qualified enough to explain the contents of the start up file in detail. If you wish to know how it works, you can go to the [Discord.Net Documentation](https://discord.foxbot.me/stable/guides/getting_started/first-bot.html) to read up on it.

# Template StartUp file
We will now cover how to get the template start up file functioning. Launch Visual Studio and right click on your solution. Hit "Copy Path". In File Explorer paste the path into the directory (Boxed in red).

![](https://cdn.discordapp.com/attachments/756953114065633321/757376959004016680/file_explorer_edit.png)

Make sure to remove the `.sln` project from the path:

❌ Wrong - `C:\Users\user\source\repos\ExampleBot\ExampleBot.sln` This will end up opening the `.sln` file.

✔️ Correct - `C:\Users\user\source\repos\ExampleBot` This will open the project solutions folder.

You should now be inside your project solutions folder. Copy paste `StartUp.cs` and `token.txt` from the `src` folder of [this repository](https://github.com/SoupyzInc/Discord.Net-Guide/tree/master/src) into your project solutions folder.

Open `token.txt` and replace "Copy paste your token here." with your bot token. _Note: your bot token is like your bot's password. Do not share this with anyone._ You can get your bot token from the [Discord Developer Portal](https://discord.com/developers/applications) under the application the bot is in, under the bot tab.

Open your Visual Studio project. In `StartUp.cs`, on line 92, put in your file path to the project solutions folder.

Ex.

`string token = System.IO.File.ReadAllText(@"\token.txt");`

Should become

`string token = System.IO.File.ReadAllText(@"C:\Users\user\source\repos\ExampleBot\token.txt");`

Your project should now be fully prepared to begin coding in your commands!