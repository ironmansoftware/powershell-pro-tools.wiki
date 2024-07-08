This guide will instruct you on how to build the PowerShell Pro Tools for Visual Studio Code extension 

## Requirements

You will need the following installed. 

- [VS Code](https://code.visualstudio.com/)
- [NodeJS](https://nodejs.org/en)
- [.NET](https://dotnet.microsoft.com/en-us/download)
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/community/)
- [InvokeBuild](https://github.com/nightroman/Invoke-Build)

## Build Process 

You can use the `./vscode/vscode.build.ps1` build script to build the extension. It will install the necessary NPM packages, build the .NET libraries and package the VSIX. 

```powershell
Set-Location ./vscode
Invoke-Build 
```

## Debugging 

You will need to run the `./vscode/vscode.build.ps1` script once to ensure all the proper binaries are generated. Once this is done, you can open VS Code in the `./vscode/powershellprotools` directory. 

```powershell
code ./vscode/powershellprotools
```

Once open, you can begin debugging by pressing `F5`. You can set breakpoints and step through the extension. 