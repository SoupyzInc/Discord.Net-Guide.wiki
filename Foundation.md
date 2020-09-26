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