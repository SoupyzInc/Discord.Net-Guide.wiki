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

# Creating the Command
We need to define a `Task` for our command to run in. To do this, create a new `public async Task` method.
```csharp
public class Commands : ModuleBase<SocketCommandContext>
{
    public async Task TestCommand()
    {

    }
}
```

Flag your method with `CommandAttribute`. The `string` of the `CommandAttribute` will be the what the user will type in to call the function (not case sensitive). Later on we will can use this flag to change other attributes like `RunMode`.
```csharp
[Command("TestCommand")]
```

The Command block should now look like the following.
```csharp
[Command("TestCommand")]
public async Task TestCommand()
{

}
```

To have our bot send a message we will use the `ReplyAsync()` method.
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
Congratulations! If you start your bot and run the command with your prefix, you will find that the bot responds with "This is a test reply".

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/CreatingACommand/TestCommandResult.PNG)
