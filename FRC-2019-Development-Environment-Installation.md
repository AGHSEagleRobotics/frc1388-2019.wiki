These are the steps to follow to install the FRC 2019 development environment.

Components:
* [OpenJDK 11](#openjdk-11)
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* [FRC Update Suite (National Instrument Software)](#frc-update-suite-national-instrument-software) (2019)
* [Development tools](#development-tools) for Java and C++
* [Vendor Libraries](#vendor-libraries)
* [Building robot code](#building-robot-code)

***
# OpenJDK 11
Java Development Kit

**NOTE:** OpenJDK is included with WPILib Installation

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
# FRC Update Suite (National Instrument Software)
**FRC software for 2019 install**

Installation instructions from [Installing the FRC Update Suite (All Languages)](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/1027504-installing-the-frc-update-suite-all-languages).

1. Recommended to uninstall old versions of National Instrument (from previous years/pre-season).

1. Download the FRC 2019 Update Suite from [here](http://www.ni.com/download/first-robotics-software-2017/7904/en/).
   * Note: Installing the FRC 2019 Update Suite is same thing as installing the National Instrument software

1. Run the installer:
   * Make sure all products listed are selected to install when asked.

   * When asked if whether the user would like to search for important messages and updates on National Instrument 
   Products, 
   the FRC Instruction page recommends to uncheck the box.

   * When asked to enter a Full Name, Organization, and Serial Number, enter:
      * Name: **AGHS Eagle Robotics Team 1388**
      * Organization: **Eagle Robotics Team 1388**
      * Serial Number: **B04P64594**

   * Accept the next following license agreements.

   * Make sure to check the box to "Run License Manager to activate the products".

   * The National Instrument Activation Wizard should open up, enter login information, and continue.
       * Email: **aghseaglerobotics@gmail.com**
       * Password: **Team1388**

   * Within the next window, the serial number should appear in all boxes, and finally activate, and continue to finish.

***
# Development tools
**Installing the development tools for Java and C++ (WPI Library)**

Installation instructions from [Installing C++ and Java Development Tools for FRC](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/1027503-installing-c-and-java-development-tools-for-frc).

1. If on Windows 7, the FRC Instruction page states to install the NI Update or .NET Version 4.62 (or later) before proceeding with the install of VSCode for FRC. The stand alone .NET installer is [here](https://support.microsoft.com/en-us/help/3151800/the-net-framework-4-6-2-offline-installer-for-windows).

1. Download the appropriate installer (32 bit or 64 bit) from [GitHub](https://github.com/wpilibsuite/allwpilib/releases).

1. Run the installer:
   * Choose whether to install on the machine for all users, or current user.

   * **IMPORTANT:** Always select the existing VS code download. This lets us use the FRC version of VS Code. Select the 
      zip folder: OfflineVsCodeFiles-1.30.1.zip

   * Make sure all boxes are checked before executing install.

***
# Vendor Libraries
Vendor Libraries for software use (CTRE)

**CTRE Installation**

**_NOTE: This section is incomplete.
Please consult [CTRE documentation](https://phoenix-documentation.readthedocs.io/en/latest/index.html) for installation and setup of CTRE development software, device firmware and RoboRIO drivers._**

Instructions from [Chief Delphi](https://www.chiefdelphi.com/t/2019-kickoff-release-of-ctre-phoenix/335724):

1. Download the CTRE Phoenix Framework Installer from [CTRE page](http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources). As of writing this, the current version of the CTRE Phoenix Framework installer is version **5.12.0.1.**

1. Run the installer:

   * Make sure the box for C++/Java is checked

   * Agree to terms/licensing

***
# Building robot code

**Steps to successfully build the robot code on FRC VS Code**

1. In VS Code, use the command WPILib: Create a new project
1. In the New Project Creator:
   1. Select project type: Template
   1. Select language: Java
   1. Select project base: Command Robot
   1. Select a new project folder:  C:\Users\Programming\workspace
   1. Enter a project name - your choice, but make it identifiable as your personal project
   1. Enter team number: 1388
   1. Generate Project
1. After generating the project, open the project folder.
1. Within VS Code, right click **build.gradle** and click **Manage vendor libraries**
1. Click **Install new libraries (offline)** at the top
1. Check the box for CTRE and hit OK.
