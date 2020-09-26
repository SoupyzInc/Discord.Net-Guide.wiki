# Installation
In this tutorial we will use [Visual Studio 2019 Community Edition](https://visualstudio.microsoft.com/) as our IDE of choice. Once Visual Studio is installed, let's make a new project. Open Visual Studio and "Create a new project".

Create a project targeting `C# Console App (.NET Core)`, then hit "Next" in the bottom right.

A new screen will pop up asking you to configure your project. Here you can rename your project and change where it is saved to. I will rename my project to "ExampleBot". When you have finished configuring your project, hit "Create" in the bottom right.

We can now install Discord.Net using NuGet. In the top tool bar select "Tools". Then under "NuGet Package Manager", hit "Manage NuGet Packages for Solution...".

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/Installation/NuGetManager.png)

In the top right, make sure you have the Package Source set to "All".

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/Installation/PackageSource.png)

Under the "Browse" tab, search for and install "Discord.Net". Make sure the "Project" box on the right hand side is ticked.

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/Installation/NuGetInstaller.png)

Our Visual Studio Project should now be set up. We can now begin to make the actual bot.

# Creating a Bot
Go to the [Discord Developer Portal](https://discord.com/developers/applications) and hit "New Application". You can name this application whatever you want. On the left side click on "Bot", then on the new screen, click on "Add Bot". Confirm your action. Set the "Username" of the bot to what you want the bot's name to be. If you want others to be able to invite bot's to their servers, turn on "Public Bot".

Now we can add the bot to your server. You must have the `Manage Server` permission in a server in order to invite the bot to that server. I would recommend making a server specifically for testing your bot, as to not annoy your friends. On the left side hit "OAuth2". On the new screen under "Scopes", check "Bot". Under "Bot Permissions" assign the bot any permissions you want it to have. If you are unsure what you want it to have, you can just give it "Administrator". 

![](https://cdn.discordapp.com/attachments/756953114065633321/756970209503477908/unknown.png)

Copy the link and open it. You should see the option to invite the bot to any server where you have the `Manage Server` permission. Invite the bot to the server you intend to use/test it on. 

# Start Up File
In [`StartUp.cs`](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/src/StartUp.cs) are comments that came with the file, and ones that I have added. They give you a general feel for how the start up file works. You can find the file in the [`src` folder of this repository](https://github.com/SoupyzInc/Discord.Net-Guide/tree/master/src). If you wish to know more, you can go to the [Discord.Net Documentation](https://discord.foxbot.me/docs/guides/concepts/logging.html) to read up on it.

## Template StartUp File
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

# Hello World
Create a separate file for our commands named `Commands.cs`.

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/CreatingACommand/CommandsPicture.png)

Here we will add our namespaces, these allow us access the libraries that we will need to make our commands
``` csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Linq;
using Discord;
using Discord.Commands;
```

In our class declaration we need to inherit from `ModuleBase<SocketCommandContext>`. Our file is now set up and should look like the following.
```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Linq;
using Discord;
using Discord.Commands;

namespace ExampleBot
{
    public class Commands : ModuleBase<SocketCommandContext>
    {

    }
}
```

We need to define a `Task` for our command to run in. To do this, create a new `public async Task` method.
```csharp
public class Commands : ModuleBase<SocketCommandContext>
{
    public async Task TestCommand()
    {

    }
}
```

Flag your method with `CommandAttribute`. The `string` of the `CommandAttribute` will be the what the user will type in to call the function. Later on we will use this flag to change other attributes like `RunMode`.
```csharp
[Command("TestCommand")]
```

Your method should now look like the following.
```csharp
[Command("TestCommand")]
public async Task TestCommand()
{

}
```

To have our bot send a message we will use the [`ReplyAsync()`](https://docs.stillu.cc/api/Discord.Commands.ModuleBase-1.html#Discord_Commands_ModuleBase_1_ReplyAsync_System_String_System_Boolean_Discord_Embed_Discord_RequestOptions_Discord_AllowedMentions_) method.
```csharp
await ReplyAsync("This is a test reply");
```
 
The code should now look like the following.
```csharp
[Command("TestCommand")]
public async Task TestCommand()
{
    await ReplyAsync("This is a test reply");
}
```
Congratulations! If you run your bot and send the command with your prefix, you will find that the bot responds with "This is a test reply".

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/CreatingACommand/TestCommandResult.PNG)
