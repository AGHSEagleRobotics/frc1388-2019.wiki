# **THESE STEPS HAVE BEEN COPIED FROM THE BETA INSTRUCTIONS, AND NEED TO BE UPDATED**


These are the steps to follow to install the FRC 2019 Beta development environment.
These instructions are based on the documentation at http://wpilib.screenstepslive.com/s/currentCS/m/79833.
There is an announcement on [Chief Delphi](https://www.chiefdelphi.com/forums/showthread.php?t=166071).

Components:
* [OpenJDK 11](#openjdk-11)
* [VS Code](#vs-code)
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* FRC Software - use [last year's software](https://github.com/AGHSEagleRobotics/frc-1388-2018/wiki/Installation-Instructions-and-Notes---FRC-2018#FRC_Software) **## NOT YET VERIFIED ##**
* Vendor Libraries (CTRE, Mindsensors) - use [last year's software](https://github.com/AGHSEagleRobotics/frc-1388-2018/wiki/Installation-Instructions-and-Notes---FRC-2018#Motor_Controller_Libraries) **## NOT YET VERIFIED ##**  
-> [For CTRE, use Phoenix version 5.8.1 or newer.](https://www.chiefdelphi.com/forums/showpost.php?p=1786758&postcount=121)  
-> Mindsensors library integration is not working.  Not sure if the FRC Beta supports it yet.  

***
# OpenJDK 11
Java Development Kit

Download page: https://jdk.java.net/11/  
Download link: https://download.java.net/java/ga/jdk11/openjdk-11_windows-x64_bin.zip  

Installation instructions from [StackOverflow](https://stackoverflow.com/questions/52511778/how-to-install-openjdk-11-on-windows#52531093):

1. Extract the zip file into a folder, e.g. C:\Program Files\Java\ and it will create a jdk-11 folder (where the bin folder is a direct sub-folder). You may need Administrator privileges to extract the zip file to this location.

1. Set a PATH:

   Select Control Panel and then System.  
   Click Advanced and then Environment Variables.  
   Add the location of the bin folder of the JDK installation to the PATH variable in System Variables.  
   The following is a typical value for the PATH variable: C:\WINDOWS\system32;C:\WINDOWS;"C:\Program Files\Java\jdk-11\bin"

1. Set JAVA_HOME:

   Under System Variables, click New.  
   Enter the variable name as JAVA_HOME.  
   Enter the variable value as the installation path of the JDK (without the bin sub-folder).  
   Click OK.  
   Click Apply Changes.  

You are set.

To see if it worked, open up the Command Prompt and type `java -version` and see if it prints your newly installed JDK.

If you want to uninstall - just undo the above steps.

***
# VS Code
Visual Studio Code - Integrated Development Environment (IDE)

FRC instructions: http://wpilib.screenstepslive.com/s/currentCS/m/79833/l/932382-installing-vs-code  
Download page: https://code.visualstudio.com/download  
    -> For programming team laptops, install the 64 bit User Installer

1. Download and install VS Code.  
   _Note: VS Code version 1.25 or later is required to work properly with the WPILib plugin._

2. Install some useful plugins

   The extensions to install are:

   * For C++ coding - `VS Code C++ extension`
   * For Java coding - `VS Code Java extension pack`
   * For all teams - `WPILib vsix file containing the extension`  
   _Note: The WPILib extension will currently issue spurious warnings if only 1 of the two languages is installed.
   If you would like to avoid this, install both regardless of coding language._

   Language extensions are installed via the VS Code extensions library.
   
   WPILib VS Code extension:  
   Download page: https://github.com/wpilibsuite/vscode-wpilib/releases  
   Download a **VSIX** file, for example: [vscode-wpilib-2019.0.0-alpha-4.vsix](https://github.com/wpilibsuite/vscode-wpilib/releases/download/v2019.0.0-alpha-4/vscode-wpilib-2019.0.0-alpha-4.vsix)
   (Your mileage may vary.)  

   To install the WPILib extension:
   * Click on the ... button above the extensions search bar
   * Select "Install from VSIX..."
   * Select the vsix file that was downloaded in the previous step and click "Install" to install the extension.
     After the installation finishes, click "Reload Now" to restart VS Code.

***
# Git for Windows
Git client for windows

Download the latest version of Git for Windows.  
Download page: https://git-scm.com/download/win  

Run the downloaded installer.  
While installing, use defaults _except_:

* In **Select Components**:  
  Unselect `Windows Explorer integration`

* In **Choosing the default editor used by Git**:  
  Select `Use Visual Studio Code`

* In **Configuring the line ending conversions**:  
  Select `Checkout Windows-style, commit Unix-style line endings`  
  (This is the default, but make sure it's set to this!)

***
# TortoiseGit
GUI-based git interface with a Windows-like look and feel

_Note: Install [Git](#git-for-windows) **before** installing [TortoiseGit](https://tortoisegit.org/about/)_

Download the latest version of TortoiseGit.  
Download page: https://tortoisegit.org/download/  
    -> For programming team laptops, download the 64 bit installer

Run the downloaded installer.  
While installing, use all defaults.  

On the final page of the Setup Wizard, make sure `Run first start wizard` is checked, and click `Finish`.

In the First Start Wizard, use defaults _except_:  

* In **Configure git.exe**:  
  Click `Check now` and make sure your git version shows up to the left of the button.  
  -> If the version doesn't show up, Git may not be installed correctly.

* In **Configure user information**:  
  Name: `Team1388`  
  Email: `programming@eaglerobotics.com`  
  _(Note: You should **always** check `Set author` and use your own email address when committing.
  This user information is a default value, which is required by Git.)_