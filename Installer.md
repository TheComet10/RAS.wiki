# The RAS Installer
### What is an installer:
An installer, for those who didn't knew before reading that, is an executable that installs a more complex program without any external files needed.

### How can I use an installer?
Just click on it...


### How do I install the RAS installer?
Very simple, it's already on GitHub, right here: [Installer](https://github.com/TheComet10/RAS/releases/tag/Installer) .

## Common Problems of RAS Installer:
The installer can have some issues that can be mostly resolved by using Administrator privileges.
One known issue is that it doesn't install Runtime .NET8, but sends you to the distributors web page to download it. You have to do so, otherwise the launcher can't work. I promise I'll improve it the future, so that it can be a part of the installer's installation.

### Not Starting Problem:
It seems that when you try launching the Launcher after the installation, it does nothing. That happens because you install the launcher on the ProgramFiles folder, that is a system folder. It's suggested to install the program in a different folder.

> How to fix

You have to delete the desktop connection and remove the RAS from start; after that you have to acces this path: `C:\Program Files (x86)\Comet Industries\RAS Installer\Launcher`, select `RAS_AppLauncer.exe` (Yeah, I have to fix this) and add this to start and create a connection, than tranfer it to the desktop. Doing this you'll fix the problem.

**REMEMBER TO OPEN AS AN ADMINISTRATOR THE FIRST TIME**