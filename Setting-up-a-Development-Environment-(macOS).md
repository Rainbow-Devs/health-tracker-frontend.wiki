1. Preparing your computer
2. Prerequisite utilities
3. Authenticate with GitHub and clone the repository
4. Make changes and contribute!

# Preparing Your Computer

Before we start, please install any and all available macOS software updates available for your machine from within the Settings app on your computer. You may have to manually check for updates, since some updates may be available but your machine hasn't yet prompted you to install them. It's good to check manually before proceeding.

If you are not yet running macOS Ventura, please back up your computer and install macOS Ventura. There are some features that will not work the same if your computer is behind on major version upgrades.

Next, if you have any servers enabled or installed on your development machine, you will either need to disable or remove them. If you decide to remove them, make sure to back up any information you may need from those services. Common services may include:

- web servers (Nginx, Apache; or, as part of an app like MAMP)
- application servers (Tomcat, PHP)
- database servers (MySQL, MariaDB, PostgreSQL, MongoDB)

Then, install all available updates from the App Store. Again, you may have to manually check to make sure no updates are actually available for your computer rather than relying on the indicator to accurately reflect the update status of your machine.

Finally, you will need to uninstall Docker Desktop and Visual Studio Code if you have either installed. Fully quit the applications, drag them to your Trash, and empty the Trash.

## Streamlining for Development

Prune unused apps from your Dock by quitting the applications then dragging the application icons away from the dock until they become translucent. We will be placing additional application icons down here so we need to make room.

Open a new Finder window. If new Finder windows don't open to your home folder, go to the Finder menu at the top-left of your screen, open Settings..., and change the “New Finder windows show:” option to point to your home folder instead. Close this settings window and the Finder window and reopen a new Finder window.

Click "Applications" in the Finder window sidebar, scroll to the bottom of the folder, open the Utilities folder, then drag the Terminal app to the Dock for easy access.

Click the Terminal app icon in your Dock to open a new Terminal window.

First, let's add a new magic subfolder in your home directory:

```bash
mkdir -p ~/Developer
```

Next, let's make sure the most recent version of the Xcode Command Line Developer Tools are installed:

```bash
xcode-select --install
```

This will open a new modal window, if you don't have them installed. (If you do, it will display an error. That's fine. Move to the next step.) Click the install button to install the utilities.

# Prerequisite Utilities

Once that's complete, follow the steps on [brew.sh](https://brew.sh/) to install the Homebrew package manager. (As of writing, the following command is the current command to install Homebrew. Copy and paste the full one-line command to your Terminal window and hit return to install Homebrew.) These steps will take a while. It may ask for your password; don't be alarmed if you don't see anything while typing your password, this is normal.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Once Homebrew has finished installing, let's use it to install some helpful developer-focused utilities. First the command-line tools:

```bash
brew install cask corepack coreutils gh git mas n node python ruby wget zsh
```

Next, we can use one of these new utilities (cask, aka “Homebrew Cask”) to install GUI-based applications for us as well:

```bash
brew install --cask docker github visual-studio-code
```

Finally, let’s set up Node.js. We’ll use the n utility we installed earlier to install the latest LTS version of Node.js and switch to it.

```bash
n lts
```

Once we’ve done that, we need to enable pnpm:

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

## **Performance Tweaks for Docker**

Open the Docker Desktop application we've just installed. (You can find it in the “Applications” folder from earlier, or you can use Spotlight to search for and launch it.) Click the gear icon in the top-right-hand corner of the Docker Desktop window to open Docker's preferences.

(If a window doesn't open and only the Docker whale icon is added to your menu bar, click on the whale, and click “Preferences…”)

Change these settings:

    General -> Uncheck “Include VM in Time Machine backups”
    General -> Select “VirtioFS” under “Choose file sharing implementation…”
    General -> Select “Use Docker Compose V2”
    Resources -> Advanced -> Increase CPUs to 4
    Resources -> Advanced -> Increase RAM to at least 8GB
    Resources -> Advanced -> Set swap to at least 1GB
    Resources -> Advanced -> Set virtual disk limit to at least 64GB
    Software updates -> Select “Automatically check for updates”
    Software updates -> Select “Always download updates”
    Features in development -> Beta features -> Deselect “Use containerd for pulling and storing images” if it is selected

Click “Apply & Restart” in the bottom-right corner of the window. When Docker finishes loading, you can quit Docker.

# GitHub-related Tasks

Let's set up this new development environment to authenticate with your GitHub account. Open Terminal from your dock and run this command:

```bash
gh auth login
```

This will ask you a few questions, which you can respond with “GitHub.com”, “SSH”, and “Y” (to confirm creating an SSH key and adding it to your account; if you already have one, you can upload that instead). Then, open the link it gives you in a web browser and login to your GitHub account to give this command-line tool the ability to perform tasks on GitHub.

## Cloning the Repositories

You’re all set up for development now! You should be able to clone the repositories and start working with each of them.

```bash
cd ~/Developer
gh repo clone Rainbow-Devs/health-tracker-backend
gh repo clone Rainbow-Devs/health-tracker-frontend
code ~/Developer/health-tracker-backend
code ~/Developer/health-tracker-frontend
```

Within Visual Studio Code, you can open terminal windows in each of the workspaces after it installs the recommended extensions.

Read each of the `README.md` documents in each repository for the final steps in getting the development environments running.