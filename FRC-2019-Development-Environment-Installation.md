# **THESE STEPS HAVE BEEN COPIED FROM THE BETA INSTRUCTIONS, AND NEED TO BE UPDATED**


These are the steps to follow to install the FRC 2019 Beta development environment.
These instructions are based on the documentation at http://wpilib.screenstepslive.com/s/currentCS/m/79833.
There is an announcement on [Chief Delphi](https://www.chiefdelphi.com/forums/showthread.php?t=166071).

Components:
* [OpenJDK 11](#openjdk-11)
* [VS Code](#vs-code)
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* FRC Software - both FRC Update Suite(#frc-update-suite-(2019)) and Development tools(#development-tools-for-java-and-c++)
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

***
# FRC Update Suite (2019)
FRC software for 2019 install

Installation instructions from [Installing the FRC Update Suite (All Languages)](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/1027504-installing-the-frc-update-suite-all-languages).

1. Recommended to uninstall old versions of National Instrument (from previous years/pre-season)

2 Download the FRC 2019 Update Suite from [here](http://www.ni.com/download/first-robotics-software-2017/7904/en/)
* Note: The download requires the decryption key from the FRC kick-off broadcast: $Robots&in#SPACE!!

3. Run the installer:
* Make sure all products listed are selected to install when asked

* When asked if whether the user would like to search for important messages and updates on National Instrument Products, the FRC Instruction page recommends to uncheck the box

* When asked to enter a Full Name, Organization, and Serial Number, the FRC Instruction pages says to enter the name, organization, and serial number from the Team Registration System (in the Password/Voucher code section).

* Accept the next following license agreements

* Make sure to check the box to "Run License Manager to activate the products"

* The National Instrument Activation Wizard should open up, enter login information, and continue

* Within the next window, the serial number should appear in all boxes, and finally activate, and continue to finish

***
# Development tools for Java and C++
Installing the development tools for Java and C++ (WPI Library)

Installation instructions from [Installing C++ and Java Development Tools for FRC](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/1027503-installing-c-and-java-development-tools-for-frc).

1. If on Windows 7, the FRC Instruction page states to install the NI Update or .NET Version 4.62 (or later) before proceeding with the install of VSCode for FRC. The stand alone .NET installer is [here](https://support.microsoft.com/en-us/help/3151800/the-net-framework-4-6-2-offline-installer-for-windows).

2. Download the appropriate installer (32 bit or 64 bit) from [GitHub](https://github.com/wpilibsuite/allwpilib/releases).

3. Run the installer:
* Choose whether to install on the machine for all users, or current user

* Choose whether to install VS Code (if user currently does not have it) or select the existing VS code download

* Make sure all boxes are checked before executing install

***
# Vendor Libraries
Vendor Libraries for software use (CTRE, Mindsensors)

* CTRE Installation

 Instructions from [Chief Delphi](https://www.chiefdelphi.com/t/2019-kickoff-release-of-ctre-phoenix/335724):

 1. Download the CTRE Phoenix Framework Installer from [CTRE page](http://www.ctr-electronics.com/control- 
 system/hro.html#product_tabs_technical_resources)

 2. Run the installer:

  * Make sure the box for C++/Java is checked

  * Agree to terms/licensing

* Mindsensors Installation

**NEEDS TO BE RESEARCHED**

