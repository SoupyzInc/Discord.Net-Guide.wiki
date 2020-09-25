If you are a contributor of FunkyBot for the Funky Zone server and just need to set up the starter file, go [here](https://github.com/SoupyzInc/Discord.Net-Guide/wiki/Start-Up-File#template-startup-file). 

In [`StartUp.cs`](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/src/StartUp.cs) are comments that came with the file, and ones that I have added. They give you a general feel for how the start up file works. You can find the file in the [`src` folder of this repository](https://github.com/SoupyzInc/Discord.Net-Guide/tree/master/src). If you wish to know more, you can go to the [Discord.Net Documentation](https://discord.foxbot.me/docs/guides/concepts/logging.html) to read up on it.

# Template StartUp File
We will now cover how to get the template start up file functioning. Launch Visual Studio and right click on your solution. Hit "Copy Path". In File Explorer paste the path into the directory (Boxed in red).

![](https://cdn.discordapp.com/attachments/756953114065633321/757376959004016680/file_explorer_edit.png)

Make sure to remove the `.sln` project from the path:

❌ Wrong - `C:\Users\user\source\repos\ExampleBot\ExampleBot.sln` This will end up opening the `.sln` file.

✔️ Correct - `C:\Users\user\source\repos\ExampleBot` This will open the project solutions folder.

You should now be inside your project solutions folder. Copy paste `StartUp.cs` and `token.txt` from the [`src` folder of this repository](https://github.com/SoupyzInc/Discord.Net-Guide/tree/master/src) into your project solutions folder.

Open `token.txt` and replace "Copy paste your token here." with your bot token. _Note: your bot token is like your bot's password. Do not share this with anyone._ You can get your bot token from the [Discord Developer Portal](https://discord.com/developers/applications) under the application the bot is in, under the bot tab.

Open your Visual Studio project. In `StartUp.cs`, on line 95, put in your file path to the project solutions folder.

Ex.

`string token = System.IO.File.ReadAllText(@"\token.txt");`

Should become

`string token = System.IO.File.ReadAllText(@"C:\Users\user\source\repos\ExampleBot\token.txt");`

Your project should now be fully prepared to begin coding in your commands!