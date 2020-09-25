# Linux Executable
This method will just build a Linux executable application of your C# code. You can then run this Linux executable on your Raspberry Pi. Note that this method allows you to take any C# project and run it on any Linux machine. This method is a little tedious as you must interact with the Raspberry Pi to push changes to the live bot.

## How to Run a .NET Core App on Linux
1. Build (Run) your app in Visual Studio.
2. In the cmd prompt, navigate to the folder containing your project's csproj file.
3. Run `dotnet publish -c release -r linux-arm --self-contained`.
4. In the cmd prompt, it will tell you where the new folder "publish" was published.
5. Copy the "publish" folder onto your Raspberry Pi.
6. On your Raspberry Pi, open cmd prompt and navigate inside your "publish" folder.
7. Run `chmod +x ./AppName` (replace"AppName" with the name of your application).
8. Run `./AppName` (replace "AppName" with the name of your application).

# Windows Executable
Navigate to your project solutions folder. In your project folder, under the folders `bin/Debug/netcoreappX.X`, you should be able to find a Windows executable of your project. If you plan to run your bot without editing the code, you should just run this executable file. It is significantly easier to run the executable file, rather than opening Visual Studio and running the project.

I would recommend pinning your `netcoreappX.x`, `repos`, and project solution folders to your quick access, to be able to easily access these folders.

# Raspberry Pi SSH
If having to move files and interacting with your Raspberry Pi sounds like too much work, there is an alternative solution. I have not used this method my self, so I cannot speak on how to do it or how well it works. However, if I had to choose a tutorial I would pick [this](https://www.gngrninja.com/code/2019/3/7/c-discord-bot-on-raspberry-pi-setting-things-up#started) one by Ginja.

I'll try to use this method when I get time to set it up.