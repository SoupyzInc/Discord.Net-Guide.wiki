# The Dumb Way
This method will just build a Linux executable application of your C# code. You can then run this Linux executable on your Raspberry Pi. Note that this method allows to take any C# project and run it on any Linux machine.

## How to Run a .NET Core App on Linux
1. Build (Run) your app in Visual Studio.
2. In the cmd prompt, navigate to the folder containing your project's csproj file.
3. Run `dotnet publish -c release -r linux-arm --self-contained`
4. In the cmd prompt, it will tell you where the new folder "publish" was published.
5. Copy the "publish" folder onto your Raspberry Pi.
6. On your Raspberry Pi, open cmd prompt and navigate inside your "publish" folder.
7. Run `chmod +x ./AppName` (replace"AppName" with the name of your application)
8. Run `./AppName` (replace "AppName" with the name of your application)