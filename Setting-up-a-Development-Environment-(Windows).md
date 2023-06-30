1. Delete any copies of the repositories you already have.
2. Set up WSL2.
3. Configure the WSL2 environment for development.
4. Clone the repositories.
5. Make changes and contribute!

# Getting Started

First, a primer. We’re going to be doing all of our development on Windows… in Linux. This is both for compatibility and performance reasons. There are ways of using open-source tools and toolchains to have the files accessible in the Windows Explorer and contribute that way, but that will often cause issues with performance, line ending mismatches, and more. We’ll be using WSL2 for this, since it’s very well supported by Microsoft and Canonical and made for just this kind of exercise.

If you’re on Windows 8 or before, you’re out of luck. This guide will only work if you’re on Windows 10 or later. You need to be up to date with all of your Windows Updates, *so make sure you have zero available updates by manually checking for and installing updates before proceeding with the rest of this guide*. Then, install all available updates from the Microsoft Store app library screen. Again, you may have to manually check to make sure no updates are actually available for your computer rather than relying on the indicator to accurately reflect the update status of your machine.

(In the most ideal situation, you’ve also already done the free upgrade to Windows 11; the tooling works much better in that version of the operating system. It’s been out for a couple of years and is quite stable now, so you should have no issues with the upgrade. However, as with all major version upgrades, you will want to back up your computer before upgrading, just in case.)

Finally, some of you may need to change your BIOS settings to enable virtualization, if it’s not already enabled. You will run into issues later in the guide if you don’t, as both WSL2 and Docker rely on that technology being enabled.

## Install/Upgrade Dependent Software

We now need to install (or upgrade) some software that we will rely on for the rest of the guide. These commands should work no matter if you are on Windows 10 or Windows 11, but let me know if they don’t.

To install the latest versions of the Windows Package Manager, let’s download it from GitHub and install the package. Open a new PowerShell window (as an administrator!) and copy and paste these commands separately:

```powershell
$ProgressPreference = 'SilentlyContinue'
```

```powershell
Invoke-WebRequest [https://github.com/microsoft/winget-cli/releases/latest/download/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle](https://github.com/microsoft/winget-cli/releases/latest/download/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle) -OutFile $HOME\Downloads\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle
```

```powershell

Add-AppxPackage -path $HOME\Downloads\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle
```

With the new version of the Windows Package Manager, we can install some software in that very same administrator PowerShell. Here are the required packages that we will need:

```powershell
winget install -e --id Microsoft.PowerShell
```

```powershell
winget install -e --id Microsoft.WindowsTerminal
```

Finally, run this command to enable the Virtual Machine Platform that is a prerequisite for running WSL2:

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
```

Reboot your computer when this is done.

# Installing Linux

Once your computer is rebooted, open Windows Terminal Preview as an administrator. While you have it open, follow the steps to set it as the default terminal application. For now, go ahead and set the new version of PowerShell as the default command host as well. (You can tell it's the new one because it has the fancier icon and it just says “PowerShell”.)

Open a new PowerShell tab, and type in the following commands to install Ubuntu, a distribution of Linux:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

```powershell
wsl --install -d Ubuntu-22.04
```

After this installs, you will be prompted to reboot your computer. Do so. When you return, Ubuntu should launch automatically; if not, launch it from the Start menu.

Follow the on-screen prompts to create a user and set a password. These do not have to be the same as the username and password that you use to log into your computer. Do note that when you type in a password for Linux, it will not show the characters as you type, obfuscated or otherwise.

Once you complete that, you will be dropped into a Bash terminal.

# Linux Setup

To run commands as an administrator in Linux, you will use the sudo (superuser do, pronounced *soo-doo*) command. We need to update Ubuntu and install some utilities. When you use sudo the first time, it will ask for your password (and not show as you're typing it), then it will allow you to run the command as the Linux superuser, root.

```bash
sudo apt update && sudo apt dist-upgrade -y
```

This may take some time to update, but it goes by much faster than Windows Updates. Next, we'll need to install some additional software:

```bash
sudo apt install -y build-essential git nodejs npm wget curl vim gojq gh
```

Once that's done, let's make our lives a little easier:

```bash
sudo chown -R $USER /usr/local
```

And we can install the n utility to install and manage our Node.JS versions:

```bash
npm install -g n
```

Let's now use n to install the latest “lts” version of Node.JS automatically for us:

```bash
n lts
```

Node.JS now comes with package managers preinstalled through a utility called corepack, so let's enable access to yarn:

```bash
corepack enable
```

Finally, we need to enable systemd for WSL2. Type the following to create and edit the /etc/wsl.conf configuration file:

```bash
sudo nano /etc/wsl.conf
```

In this file, insert the following lines, then save and exit the editor:

```toml
[boot]
****systemd=true
```

Reboot your computer.

# Development Setup

Once your computer has rebooted, open Terminal Preview again (as a normal user, not as administrator). You can now set Ubuntu as the default command host in Terminal Preview’s settings, and now would be a good time to pin this application to your Taskbar for easy access later.

Open a new Ubuntu tab, then issue the following commands:

```bash
mkdir -p ~/Developer
cd ~/Developer
code .
```

This should launch Visual Studio Code in a new Linux folder called Developer.

 (If it doesn’t, uninstall Visual Studio Code through Windows Settings, then open an administrative PowerShell window and run

```powershell
winget install -e --id Microsoft.VisualStudioCode
```

It should now work in both Windows and WSL2.)

You should work out of this folder (~/Developer) whenever you're doing development work, creating a folder for each new project you work on, hopefully corresponding to each git repository it's a clone of.

(You can close the Visual Studio Code window now.)

As mentioned before, you won't normally be able to see this folder (~/Developer), since it exists only within WSL2 and not in your normal file system. You can access your Windows file system from within Ubuntu, but I don't recommend it because its performance is abysmal. Likewise, accessing your Ubuntu files from within Windows is a sub-par experience, but you can do it:

```bash
explorer.exe ~/Developer
```

For the most part, you'll be doing most of your file and folder manipulation from within the Visual Studio Code window.

## Authenticating with GitHub

Let's set up this new development environment to authenticate with your GitHub account. Open Terminal Preview and open a new Ubuntu shell. At the terminal, run this command:

```bash
gh auth login
```

This will ask you a few questions, which you can respond with “GitHub.com”, “SSH”, and “Y” (to confirm creating an SSH key and adding it to your account). Then, open the link it gives you in a web browser and login to your GitHub account to give this command-line tool the ability to perform tasks on GitHub.

## Cloning the Repositories

You’re all set up for development now! You should be able to clone the repositories and start working with each of them.

```bash
gh repo clone Rainbow-Devs/health-tracker-backend
gh repo clone Rainbow-Devs/health-tracker-frontend
code ~/Developer/health-tracker-backend
code ~/Developer/health-tracker-frontend
```

Within Visual Studio Code, you can open terminal windows in each of the workspaces after it installs the recommended extensions. You may want to set your default terminal to an “Ubuntu” terminal.

Read each of the `README.md` documents in each repository for the final steps in getting the development environments running.