# How to build Microsoft Terminal

## # Tools needed  

1. VS2017 or higher with the following packages ("Workloads" tab in Visual Studio Installer)
    - 1.2 Desktop Development with C++
    - 1.3 Universal Windows Platform Development
    - 1.4 If you're running VS2019, you'll also need to install either v141 Toolset or v142 Toolset 
2. Windows 10 SDK (10.0.18362.0) _Make sure you are on the latest insider build of Windows 10_  
3. Git command-line tool  
4. Nuget.exe (Needed in build step 3, can be found in Terminal/dep/nuget)

## # Build Steps
1. git clone this repository, not download .zip file.
2. Run git submodule update --init --recursive in Terminal folder
3. Navigate to the nuget folder
4. Run nuget restore ../../OpenConsole.sln (This step can be skipped, then Visual Studio should warn you that there are packages to restore - then restore)
5. Open OpenConsole.sln with Visual Studio
6. Build whole solution(CTRL+SHIFT+B) with your platform(x86/x64) and release mode

## # Installation
Unfortunately, the generated .appx doesn't have any certificates, so it cannot be installed via double-click or powershell, the only way to install is to deploy the solution in VS.

Open Windows Settings - Upgrade & Security - For Developers, switch App sources to Developer mode
Right click on CascadiaPackage project (under Solution/Terminal), select Deploy Solution to install, then you'll find Windows Terminal (Preview) in start menu

## # Settings
After open the terminal, you can't see any menu buttons.

Just press Ctrl + T to open a new tab, then you'll see a drop-down button in the tab bar.

Click it and select Settings, then you can modify the configuration via opened profiles.json.

## # Add WSL
Create a new session in profiles, with content copied from profiles/cmd
Give it a new guid
Give it a new name, such as WSL
Specify its commandline to wsl.exe
Then you'll find WSL in the drop-down menu of tab bar.

Here're sample codes:

`{`  
    `"guid": "{09dc5eef-6840-4050-ae69-21e55e6a2e62}",`  
    `"name": "WSL",`  
    `"colorscheme": "Campbell",`  
    `"historySize": 9001,`  
    `"snapOnInput": true,`  
    `"cursorColor": "#FFFFFF",`  
    `"cursorShape": "bar",`  
    `"commandline": "wsl.exe",`  
    `"fontFace": "Consolas",`  
    `"fontSize": 12,`  
    `"acrylicOpacity": 0.75,`  
    `"useAcrylic": true,`  
    `"closeOnExit": false,`  
    `"padding": "0, 0, 0, 0"`  
`}`


***

Modified install instructions based on Terminal issue [489](https://github.com/microsoft/terminal/issues/489)  
Thanks to [ZgblKylin](https://github.com/ZgblKylin) for the original post.