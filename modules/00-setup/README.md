# Module 0: Setup & Terminal Basics

Welcome to your GitHub journey! This module will help you set up everything you need to start using Git and GitHub. Don't worry if you've never used a terminal before - we'll start from the very beginning.

## Learning Objectives

By the end of this module, you will be able to:
- Install Git on your computer
- Create and configure a GitHub account
- Open and navigate using the terminal/command line
- Use basic terminal commands confidently
- Configure Git with your personal information

---

## Part 1: Installing Git

Git is the software that runs on your computer to track changes in your code. Let's install it!

### Windows Installation

1. **Download Git for Windows**
   - Visit: https://git-scm.com/download/win
   - The download should start automatically (64-bit version)
   - Look for a file named something like `Git-2.43.0-64-bit.exe` in your Downloads folder

2. **Run the Installer**
   - Double-click the downloaded file
   - If Windows asks "Do you want to allow this app to make changes?" click **Yes**

3. **Installation Wizard Steps**
   - **License**: Click **Next**
   - **Destination Location**: Keep the default path, click **Next**
   - **Components**: Keep all defaults checked, click **Next**
   - **Start Menu Folder**: Keep default, click **Next**
   - **Default Editor**: Choose "Use Visual Studio Code" if you have it, otherwise "Use Notepad", click **Next**
   - **Adjusting PATH**: Select "Git from the command line and also from 3rd-party software", click **Next**
   - **HTTPS**: Keep "Use the OpenSSL library", click **Next**
   - **Line Endings**: Keep "Checkout Windows-style, commit Unix-style", click **Next**
   - **Terminal Emulator**: Select "Use MinTTY", click **Next**
   - **Git Pull**: Keep "Default (fast-forward or merge)", click **Next**
   - **Credential Helper**: Keep "Git Credential Manager", click **Next**
   - **Extra Options**: Keep defaults, click **Next**
   - **Experimental Options**: Leave unchecked, click **Install**

4. **Finish Installation**
   - Wait for the installation to complete
   - Uncheck "View Release Notes"
   - Click **Finish**

### Mac Installation

1. **Open Terminal** (we'll explain what this is in Part 3!)
   - Press `Command (⌘) + Space` to open Spotlight
   - Type "Terminal" and press Enter

2. **Install Homebrew** (if you don't have it)
   - Copy and paste this command into Terminal:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   - Press Enter and follow the prompts
   - You may need to enter your Mac password (it won't show as you type - this is normal!)

3. **Install Git**
   - In Terminal, type:
   ```bash
   brew install git
   ```
   - Press Enter and wait for it to finish

**Alternative Method for Mac:**
- Download the installer from: https://git-scm.com/download/mac
- Open the downloaded `.dmg` file and follow the installer

### Linux Installation

Open your terminal and use your distribution's package manager:

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install git
```

**Fedora:**
```bash
sudo dnf install git
```

**Arch Linux:**
```bash
sudo pacman -S git
```

### Verify Git Installation

Let's make sure Git installed correctly! Open your terminal (see Part 3 if you need help) and type:

```bash
git --version
```

You should see something like:
```
git version 2.43.0
```

If you see a version number, congratulations! Git is installed successfully.

---

## Part 2: Setting Up Your GitHub Account

GitHub is a website where you can store your Git projects online and collaborate with others. Think of it as Google Drive, but specifically designed for code.

### Creating Your Account

1. **Visit GitHub**
   - Go to: https://github.com
   - Click the **Sign up** button (top right corner)

2. **Enter Your Email**
   - Use your personal or school email
   - Click **Continue**

3. **Create a Password**
   - Choose a strong password (at least 15 characters, or 8+ with a number and lowercase letter)
   - Click **Continue**

4. **Choose a Username**
   - This will be your public identity on GitHub
   - Choose something professional (you might use this for job applications!)
   - Good examples: `john-smith`, `jsmith-dev`, `johnsmith92`
   - Avoid: `coolcoder123`, `xxhacker99xx`
   - Click **Continue**

5. **Email Preferences**
   - Choose whether you want product updates (you can select "n" for no)
   - Click **Continue**

6. **Verify Your Account**
   - Complete the puzzle/verification challenge
   - Click **Create account**

7. **Verify Your Email**
   - Check your email inbox
   - Look for an email from GitHub
   - Click the verification link or enter the code shown

8. **Personalize Your Experience** (Optional)
   - GitHub will ask about your experience level and interests
   - You can skip this or fill it out - it's just for customization
   - Click **Skip personalization** or complete the survey

### Important: Understanding Your Profile

- Your GitHub profile URL will be: `https://github.com/your-username`
- This is public - anyone can see your public projects!
- Keep your profile professional as employers often check GitHub

---

## Part 3: Terminal Basics

### What is a Terminal?

The **terminal** (also called **command line**, **command prompt**, or **shell**) is a text-based way to interact with your computer. Instead of clicking buttons and icons, you type commands.

**Why use it?**
- Git works through terminal commands
- It's faster once you learn it
- Many developer tools use the terminal
- It makes you look cool (just kidding... sort of)

**Don't be intimidated!** Everyone finds the terminal scary at first. You'll get comfortable with practice.

### Opening the Terminal

**Windows:**
1. Press `Windows Key + R`
2. Type `cmd` or `powershell` and press Enter

OR
1. Click Start menu
2. Type "Command Prompt" or "PowerShell"
3. Click on the app

**Mac:**
1. Press `Command (⌘) + Space` (opens Spotlight)
2. Type "Terminal"
3. Press Enter

OR
1. Open Finder
2. Go to Applications → Utilities → Terminal

**Linux:**
- Press `Ctrl + Alt + T`

OR
- Search for "Terminal" in your applications menu

### Understanding the Terminal Window

When you open the terminal, you'll see something like this:

**Windows (Command Prompt):**
```
C:\Users\YourName>
```

**Windows (PowerShell):**
```
PS C:\Users\YourName>
```

**Mac/Linux:**
```
YourName@computer:~$
```

This is called the **prompt**. It shows:
- Your current location in the file system
- Where your next command will run

The blinking cursor means the terminal is ready for your command!

### Basic Terminal Commands

Let's learn the essential commands. Don't worry about memorizing everything - you'll practice!

#### 1. `pwd` - Print Working Directory

**What it does:** Shows you where you currently are in your file system.

**Think of it as:** "Where am I?"

**How to use:**
```bash
pwd
```

**Example output (Mac/Linux):**
```
/Users/yourname
```

**Example output (Windows - use this instead):**
```bash
cd
```
Output:
```
C:\Users\yourname
```

**Note for Windows users:** Use `cd` without any arguments to see your current location.

---

#### 2. `ls` (Mac/Linux) or `dir` (Windows) - List Directory Contents

**What it does:** Shows all files and folders in your current location.

**Think of it as:** "What's in this folder?"

**How to use:**

**Mac/Linux:**
```bash
ls
```

**Windows:**
```cmd
dir
```

**Example output:**
```
Documents    Downloads    Desktop    Pictures    Music
```

**Useful variations:**

**Mac/Linux:**
```bash
ls -l    # Shows detailed information (permissions, size, date)
ls -a    # Shows hidden files (files starting with .)
ls -la   # Combines both!
```

**Windows:**
```cmd
dir /a   # Shows all files including hidden ones
```

---

#### 3. `cd` - Change Directory

**What it does:** Moves you to a different folder.

**Think of it as:** "Take me to this folder."

**How to use:**
```bash
cd FolderName
```

**Examples:**

Go into a folder:
```bash
cd Documents
```

Go up one level (to parent folder):
```bash
cd ..
```

Go to your home directory:

**Mac/Linux:**
```bash
cd ~
```

**Windows:**
```cmd
cd %USERPROFILE%
```

Go to a specific path:

**Mac/Linux:**
```bash
cd /Users/yourname/Documents
```

**Windows:**
```cmd
cd C:\Users\yourname\Documents
```

**Common mistakes:**
- ❌ `cd documents` (case matters on Mac/Linux!)
- ✅ `cd Documents`
- ❌ `cd my folder` (spaces need special handling)
- ✅ `cd "my folder"` (use quotes for names with spaces)

---

#### 4. `mkdir` - Make Directory

**What it does:** Creates a new folder.

**Think of it as:** "Create a new folder here."

**How to use:**
```bash
mkdir FolderName
```

**Example:**
```bash
mkdir my-first-project
```

Create multiple folders at once:
```bash
mkdir folder1 folder2 folder3
```

Create nested folders (create parent folders if they don't exist):

**Mac/Linux:**
```bash
mkdir -p projects/web-dev/my-site
```

**Windows:**
```cmd
mkdir projects\web-dev\my-site
```

---

#### 5. `clear` (Mac/Linux) or `cls` (Windows) - Clear Screen

**What it does:** Clears all the text from your terminal screen.

**Think of it as:** "Give me a fresh start."

**How to use:**

**Mac/Linux:**
```bash
clear
```

**Windows:**
```cmd
cls
```

**Tip:** This doesn't delete anything - it just cleans up your view!

---

### Practice Exercise: Terminal Navigation

Let's practice! Follow these steps exactly:

1. **Open your terminal**

2. **Check where you are:**
   ```bash
   pwd  # (Mac/Linux)
   cd   # (Windows)
   ```

3. **See what's in this location:**
   ```bash
   ls   # (Mac/Linux)
   dir  # (Windows)
   ```

4. **Create a new folder for your Git projects:**
   ```bash
   mkdir git-projects
   ```

5. **Verify the folder was created:**
   ```bash
   ls   # (Mac/Linux) - you should see git-projects
   dir  # (Windows) - you should see git-projects
   ```

6. **Move into that folder:**
   ```bash
   cd git-projects
   ```

7. **Confirm you're in the new folder:**
   ```bash
   pwd  # (Mac/Linux)
   cd   # (Windows)
   ```

8. **Create a test folder inside:**
   ```bash
   mkdir test-project
   ```

9. **Go into the test folder:**
   ```bash
   cd test-project
   ```

10. **Go back up one level:**
    ```bash
    cd ..
    ```

11. **Go back to your home directory:**
    ```bash
    cd ~           # (Mac/Linux)
    cd %USERPROFILE%  # (Windows)
    ```

**Congratulations!** You just navigated your file system using only the terminal!

---

## Part 4: Configuring Git

Now that you have Git installed and know how to use the terminal, let's configure Git with your information.

### Why Configure Git?

Every time you save your work (called a "commit" in Git), Git records who made the change. This is important for:
- Tracking who did what in team projects
- Taking credit for your work
- GitHub knowing who you are

### Setting Your Username

This is the name that will appear on your commits.

**Command:**
```bash
git config --global user.name "Your Name"
```

**Example:**
```bash
git config --global user.name "Sarah Johnson"
```

**Important notes:**
- Use your real name (or the professional name you go by)
- Use quotes if your name has spaces
- The `--global` flag means this applies to all your Git projects

---

### Setting Your Email

Use the same email you used for GitHub.

**Command:**
```bash
git config --global user.email "your.email@example.com"
```

**Example:**
```bash
git config --global user.email "sarah.johnson@university.edu"
```

**Pro tip for GitHub:** If you want to keep your email private:
1. Go to GitHub Settings → Emails
2. Check "Keep my email addresses private"
3. GitHub will show you a special email like: `123456+username@users.noreply.github.com`
4. Use that email in your Git config instead

---

### Setting Your Default Branch Name

Modern Git projects use `main` as the default branch name (we'll learn about branches later).

**Command:**
```bash
git config --global init.defaultBranch main
```

---

### Optional but Recommended: Set Default Editor

When Git needs you to write longer messages, it opens a text editor. Let's set a simple one:

**For Windows (using Notepad):**
```bash
git config --global core.editor notepad
```

**For Mac (using TextEdit):**
```bash
git config --global core.editor "open -e -W -n"
```

**For Linux (using nano - a simple terminal editor):**
```bash
git config --global core.editor nano
```

**If you have VS Code installed (any OS):**
```bash
git config --global core.editor "code --wait"
```

---

### Verify Your Configuration

Let's check that everything is set up correctly!

**See all your settings:**
```bash
git config --list
```

**See a specific setting:**
```bash
git config user.name
git config user.email
```

**Example output:**
```
Sarah Johnson
sarah.johnson@university.edu
```

If you see your name and email, you're all set!

---

### Configuration Files: Where is This Stored?

Git stores your global configuration in a file on your computer:

**Location:**
- **Windows:** `C:\Users\YourName\.gitconfig`
- **Mac/Linux:** `~/.gitconfig`

You can edit this file directly, but using `git config` commands is safer!

---

## Common Setup Errors and Solutions

### Error: "git is not recognized as an internal or external command"

**Problem:** Your computer can't find Git.

**Solution:**
1. Make sure Git is installed (try reinstalling)
2. **Windows:** You may need to restart your terminal or computer after installation
3. **Windows:** Check if Git was added to your PATH during installation (re-run installer if needed)

---

### Error: "Permission denied"

**Problem:** You don't have permission to run a command.

**Solution:**
- **Mac/Linux:** Try adding `sudo` before the command: `sudo git config...`
- You'll need to enter your computer password
- **Windows:** Run Command Prompt or PowerShell as Administrator (right-click → "Run as administrator")

---

### Error: Terminal commands don't work

**Problem:** You might be in the wrong terminal type.

**Solution:**
- **Windows:** Some commands work in Command Prompt but not PowerShell (or vice versa)
- Try using Git Bash instead (installed with Git for Windows)
- Open Git Bash: Start Menu → Git → Git Bash

---

## Quick Reference Card

Print this out or keep it handy!

### Terminal Navigation

| Command | Windows | Mac/Linux | What it does |
|---------|---------|-----------|--------------|
| Where am I? | `cd` | `pwd` | Shows current directory |
| List files | `dir` | `ls` | Shows files and folders |
| Change directory | `cd FolderName` | `cd FolderName` | Moves to a folder |
| Go up one level | `cd ..` | `cd ..` | Goes to parent folder |
| Go home | `cd %USERPROFILE%` | `cd ~` | Goes to home directory |
| Make folder | `mkdir FolderName` | `mkdir FolderName` | Creates new folder |
| Clear screen | `cls` | `clear` | Cleans up terminal |

### Git Configuration

| Command | What it does |
|---------|--------------|
| `git --version` | Check if Git is installed |
| `git config --global user.name "Name"` | Set your name |
| `git config --global user.email "email"` | Set your email |
| `git config --list` | View all settings |
| `git config user.name` | View specific setting |

---

## Practice Exercises

### Exercise 1: Terminal Scavenger Hunt

1. Open your terminal
2. Navigate to your Documents folder
3. Create a folder called `github-workshop`
4. Inside `github-workshop`, create three folders: `module-1`, `module-2`, `module-3`
5. List the contents to verify they were created
6. Navigate into `module-1`
7. Check where you are using `pwd` or `cd`

### Exercise 2: Git Configuration Check

1. Open terminal
2. Check your Git version
3. View your Git username
4. View your Git email
5. View all your Git settings
6. If anything is missing, set it up now!

### Exercise 3: Terminal Challenge

Write down the commands to do the following (don't run them yet):

1. Go to your home directory
2. Create a folder called `practice`
3. Go inside the `practice` folder
4. Create a file called `hello.txt` (Hint: We haven't learned this yet! Google "create file terminal [your OS]")
5. Go back to your home directory

**Bonus:** Try running your commands to see if they work!

---

## Troubleshooting Tips

1. **Command not found?**
   - Check for typos
   - Make sure Git is installed
   - Restart your terminal

2. **Can't find a folder?**
   - Folder names are case-sensitive on Mac/Linux
   - Use `ls` or `dir` to see available folders
   - Use quotes around names with spaces: `cd "My Folder"`

3. **Lost in the terminal?**
   - Type `cd ~` (Mac/Linux) or `cd %USERPROFILE%` (Windows) to go home
   - Don't panic! You can't break anything with basic commands

4. **Made a mistake?**
   - Press `Ctrl + C` to cancel the current command
   - Use Up Arrow to see previous commands
   - Use Tab to auto-complete folder names

---

## Next Steps

Excellent work! You now have:
- Git installed on your computer
- A GitHub account ready to use
- Basic terminal skills
- Git configured with your information

**In Module 1**, you'll learn:
- What version control actually means
- How to create your first Git repository
- How to track and save changes to your code
- The three areas of Git (working directory, staging, repository)

Take a break, grab some water, and when you're ready, move on to Module 1!

---

## Additional Resources

- **Git Official Documentation:** https://git-scm.com/doc
- **GitHub Guides:** https://guides.github.com
- **Terminal Cheat Sheet:** https://www.git-tower.com/blog/command-line-cheat-sheet
- **Practice Terminal Skills:** https://www.learnenough.com/command-line-tutorial

---

## Questions?

Feeling stuck? That's completely normal! Here are some things to try:

1. Re-read the section slowly
2. Try the commands again
3. Google the error message
4. Ask a classmate or instructor
5. Check Stack Overflow (many people have had the same question!)

Remember: Every developer was once exactly where you are right now. Keep going!

---

**Module 0 Complete!** ✓

When you're ready, continue to: **[Module 1: Git Fundamentals](../01-git-fundamentals/README.md)**
