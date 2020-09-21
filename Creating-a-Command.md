# Setup
First create a separate file for our commands named `Commands.cs`.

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

In our class declaration we need to inherit from `ModuleBase<SocketCommandContext>`

Our file is now set up and should look like the following.
```csharp
using Discord;
using Discord.Commands;
using System;
using System.Collections.Generic;
using System.Linq;

namespace ExampleBot
{
    public class Commands : ModuleBase<SocketCommandContext>
    {

    }
}
```

# Creating the Command
To begin creating the command we will first highlight it with a command flag. The `string` content of the flag will be the what the user will type in to call the function (not case sensitive). Later on we will use this flag to change other things like `RunMode`.
```csharp
[Command("TestCommand")]
```

Next we need to define a `Task` for our command to run. To do this create a new `public async Task` with the name of your command.
```csharp
public async Task TestCommand()
{

}
```

The Command block should look like the following.
```csharp
[Command("TestCommand")]
public async Task TestCommand()
{

}
```

Now our environment is set up and we can create a quick command that replies with a message when the user calls the command.
<br/><br/>

To send a message we will use the `ReplyAsync()` method while running it
```csharp
await ReplyAsync("This is a test reply");
```
 
The code should now look like
```csharp
[Command("TestCommand")]
public async Task TestCommand()
{
    await ReplyAsync("This is a test reply");
}
```
Congratulations! If you start your bot and run the command with your prefix you will find that the bot responds with "This is a test reply"

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/CreatingACommand/TestCommandResult.PNG)
