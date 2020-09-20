# Setup
Here we will make our first command. This command will be as simple and boring as possible. All it's gonna do is say hi back.

We will create a separate file for our commands named `Commands.cs`.

![](https://github.com/SoupyzInc/Discord.Net-Guide/blob/master/WikiImages/%5BCreatingACommand%5DCommandsPicture.png)

Here we will add our namespaces, these allow us access to methods that we will need to make our commands

```
using Discord;
using Discord.Commands;
using System;
using System.Collections.Generic;
using System.Linq;
```

In our class declaration we need to inherit from `ModuleBase<SocketCommandContext>`

# Creating the Command

