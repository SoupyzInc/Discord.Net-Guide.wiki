# Disclaimer
I do not consider my self qualified enough to explain the start up file in detail. If you wish to know how it works, you can go to the [Discord.Net Documentation](https://discord.foxbot.me/stable/guides/getting_started/first-bot.html) to read up on it. If you feel that you are qualified enough to talk about it, then please add it here!

# Setting up the StartUp file
For those who either already know how it works, or simply do not care, we will now cover how to get the template start up file functioning. Launch Visual Studio and right click on your solution. Hit "Copy Path". In File Explorer paste the path into the directory (Boxed in red).

![](https://cdn.discordapp.com/attachments/756953114065633321/757376959004016680/file_explorer_edit.png)

Make sure to delete the `.sln` part of the path:

❌ Wrong - `C:\Users\user\source\repos\ExampleBot\ExampleBot.sln` //This will end up opening the `.sln` file.

✔️ Correct - `C:\Users\user\source\repos\ExampleBot` //This will open the project solutions folder.

You should now be inside your project solutions folder. Copy paste `StartUp.cs` and `token.txt` from the `src` folder of [this repository](https://github.com/SoupyzInc/Discord.Net-Guide/tree/master/src), into your project solutions folder.

Open `token.txt` and replace "Copy paste your token here." with your bot token. _Note: your bot token is like your bot's password. Do not share this with anyone. You can get your bot token from the [Discord Developer Portal](https://discord.com/developers/applications).

Open your Visual Studio project, In `StartUp.cs`, on line 92, in between `"` and `\` of ``@"\token.txt"`` put in your file path to the project solutions folder.

Ex.

`string token = System.IO.File.ReadAllText(@"\token.txt");`

Should become

`string token = System.IO.File.ReadAllText(@"C:\Users\user\source\repos\ExampleBot\token.txt");`

Your project should now be fully prepared to begin coding in your commands!