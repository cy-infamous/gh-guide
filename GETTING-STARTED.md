# Getting Started - Absolute First Steps

Welcome! This guide will walk you through the very first steps before diving into Module 0. If you've never used a terminal before, this is for you.

---

## Table of Contents

1. [Before You Begin](#before-you-begin)
2. [Understanding What You'll Learn](#understanding-what-youll-learn)
3. [Opening the Terminal](#opening-the-terminal)
4. [Your First Commands](#your-first-commands)
5. [Checking If Git Is Installed](#checking-if-git-is-installed)
6. [Quick Terminal Primer](#quick-terminal-primer)
7. [How to Navigate This Course](#how-to-navigate-this-course)
8. [Tips for Success](#tips-for-success)
9. [What to Do If You Get Stuck](#what-to-do-if-you-get-stuck)

---

## Before You Begin

### What You Need Right Now

At this very moment, you need:

- **Your computer** (with power!)
- **An internet connection**
- **30 minutes** of uninterrupted time
- **A positive attitude** - you've got this!

### What You'll Set Up Later

Don't worry about these now - Module 0 will guide you through:

- Installing Git
- Creating a GitHub account
- Installing a text editor
- Configuring your environment

---

## Understanding What You'll Learn

### What is Git?

**Git** is a tool that tracks changes in your code. Think of it like:

- **Track Changes in Microsoft Word** - but for code
- **Time machine for your projects** - go back to any previous version
- **Collaboration tool** - work with others without stepping on toes
- **Safety net** - never lose work or break things permanently

### What is GitHub?

**GitHub** is a website where you store your code online. Think of it like:

- **Google Drive** - but specifically for code
- **Social network for developers** - showcase your work
- **Backup service** - your code is safe in the cloud
- **Collaboration platform** - work with teams worldwide

### Why Learn This?

After completing this workshop, you'll be able to:

- **Track every change** you make to your code
- **Collaborate** with others on projects
- **Contribute** to open source projects
- **Showcase** your work to potential employers
- **Never lose work** to accidental deletions
- **Experiment freely** knowing you can always go back

These are **essential skills** for any developer. Companies expect you to know Git and GitHub.

---

## Opening the Terminal

The terminal (also called command line, console, or shell) is a text-based way to interact with your computer. It looks intimidating at first, but it's just another way to tell your computer what to do.

### On Windows

**Option 1: Git Bash (Recommended - install with Git in Module 0)**
1. Search for "Git Bash" in the Start menu
2. Click to open

**Option 2: PowerShell (Built-in)**
1. Press `Win + X`
2. Select "Windows PowerShell" or "Windows Terminal"

**Option 3: Command Prompt**
1. Press `Win + R`
2. Type `cmd`
3. Press Enter

### On macOS

**Option 1: Terminal (Built-in)**
1. Press `Cmd + Space` to open Spotlight
2. Type "Terminal"
3. Press Enter

**Option 2: iTerm2 (Enhanced terminal - optional)**
1. Download from [iterm2.com](https://iterm2.com/)
2. Install and open

### On Linux

**Option 1: Terminal (Built-in)**
1. Press `Ctrl + Alt + T`
2. Or search for "Terminal" in your applications menu

**Option 2: Depends on your desktop environment**
- GNOME: GNOME Terminal
- KDE: Konsole
- XFCE: XFCE Terminal

### What You'll See

When you open the terminal, you'll see something like:

**Windows (PowerShell):**
```
PS C:\Users\YourName>
```

**macOS/Linux:**
```
YourName@Computer:~$
```

**Git Bash (Windows):**
```
YourName@Computer MINGW64 ~
$
```

This is called the **prompt**. It's waiting for you to type a command.

**Don't panic!** This is normal. The cursor is blinking, ready for you to type.

---

## Your First Commands

Let's try some harmless commands to get comfortable. Type these exactly as shown and press Enter after each one.

### Command 1: Where Am I?

**On Windows (PowerShell):**
```bash
pwd
```

**On macOS/Linux/Git Bash:**
```bash
pwd
```

**What it does:** "Print Working Directory" - shows you which folder you're currently in.

**You'll see something like:**
- Windows: `C:\Users\YourName`
- Mac: `/Users/YourName`
- Linux: `/home/YourName`

### Command 2: What's Here?

**On Windows (PowerShell/Command Prompt):**
```bash
dir
```

**On macOS/Linux/Git Bash:**
```bash
ls
```

**What it does:** Lists all files and folders in your current location.

**You'll see:** A list of folders like Documents, Downloads, Desktop, etc.

### Command 3: What Day Is It?

**All systems:**
```bash
date
```

**What it does:** Shows the current date and time.

**You'll see:** Today's date and time.

### Congratulations!

You just ran three terminal commands! Notice how:

1. You typed a command
2. Pressed Enter
3. The computer did something
4. The prompt came back, waiting for the next command

That's all there is to it. Every command follows this pattern.

---

## Checking If Git Is Installed

Before Module 0, let's see if Git is already on your computer.

### Check Git Installation

Type this command:

```bash
git --version
```

### Possible Outcomes

**Outcome 1: Git is installed**
```
git version 2.39.1
```

Great! You have Git. The exact version number doesn't matter much. Proceed to Module 0 to configure it.

**Outcome 2: Git is not installed**

Windows:
```
'git' is not recognized as an internal or external command
```

Mac:
```
git: command not found
```

Or macOS might say:
```
The "git" command requires the command line developer tools.
Would you like to install the tools now?
```

Linux:
```
git: command not found
```

**Don't worry!** Module 0 will guide you through installation. This is completely normal if you've never installed Git before.

### If macOS Offers to Install

If you're on macOS and it offers to install developer tools:

1. Click "Install"
2. Wait for the installation (10-15 minutes)
3. Try `git --version` again

---

## Quick Terminal Primer

Here are the essential concepts you need to understand:

### The File System

Your computer organizes files in a hierarchy:

```
C:\ (or / on Mac/Linux)
└── Users
    └── YourName
        ├── Documents
        ├── Downloads
        ├── Desktop
        └── Pictures
```

The terminal is always "in" one of these folders. That's your **current directory** or **working directory**.

### Basic Terminal Concepts

**Prompt:** The text that appears waiting for your command
```bash
$
```

**Command:** What you type to make the computer do something
```bash
ls
```

**Output:** What the computer shows you after running the command
```bash
Documents  Downloads  Desktop
```

**Arguments:** Extra information you give to a command
```bash
ls Documents
    ↑      ↑
 command argument
```

**Flags/Options:** Modify how a command works (start with `-` or `--`)
```bash
ls -l
   ↑
  flag
```

### The Most Important Commands

You'll use these constantly:

**See where you are:**
```bash
pwd
```

**See what's in this folder:**
```bash
ls          # Mac/Linux/Git Bash
dir         # Windows PowerShell/CMD
```

**Move to a different folder:**
```bash
cd FolderName
```

**Go up one level:**
```bash
cd ..
```

**Go to your home folder:**
```bash
cd ~
```

**Create a new folder:**
```bash
mkdir FolderName
```

**Clear the screen:**
```bash
clear       # Mac/Linux/Git Bash
cls         # Windows CMD/PowerShell
```

### Understanding File Paths

**Absolute path:** Full address from the root
```bash
C:\Users\YourName\Documents\project
/Users/YourName/Documents/project
```

**Relative path:** Address from where you are now
```bash
Documents/project          # Go into Documents, then project
../Downloads              # Go up one level, then into Downloads
```

**Special shortcuts:**
```bash
~          # Your home directory
.          # Current directory
..         # Parent directory (one level up)
```

### Tips for Using the Terminal

**Tip 1: Tab Completion**
- Type the first few letters of a file/folder name
- Press `Tab`
- The terminal completes it for you
- If nothing happens, press `Tab` twice to see options

**Tip 2: Command History**
- Press `↑` (up arrow) to see previous commands
- Press `↓` (down arrow) to go forward
- Press `Enter` to run the command again

**Tip 3: Copy and Paste**
- **Copy:** Usually `Ctrl+C` (or `Cmd+C` on Mac)
- **Paste:** Usually `Ctrl+V` or `Right-click → Paste`
- **Note:** `Ctrl+C` in terminal often means "cancel command"

**Tip 4: Cancel a Command**
- Press `Ctrl+C` to cancel/stop a running command
- The prompt will return immediately

**Tip 5: Read Error Messages**
- Don't panic when you see red text
- Read it carefully - it usually tells you what's wrong
- Google the error message if you don't understand it

---

## How to Navigate This Course

### Course Structure

```
gh-guide/
├── README.md              ← Overview of the entire workshop
├── GETTING-STARTED.md     ← You are here!
└── modules/
    ├── 00-setup/          ← Start here
    ├── 01-git-fundamentals/
    ├── 02-github-essentials/
    ├── 03-branches-merging/
    ├── 04-collaboration/
    └── 05-advanced/
```

### How to Progress

**Step 1: Read GETTING-STARTED.md** (you're doing it!)
- Understand the basics
- Get comfortable with the terminal
- Check if Git is installed

**Step 2: Complete Module 0 - Setup**
- Install Git if needed
- Create GitHub account
- Configure your environment
- Learn essential terminal commands

**Step 3: Work Through Modules 1-5 Sequentially**
- Read explanations carefully
- Type commands yourself (don't copy-paste)
- Complete exercises
- Don't rush - understanding is more important than speed

**Step 4: Practice, Practice, Practice**
- Create your own projects
- Experiment with commands
- Make mistakes (that's how you learn!)

### Reading the Modules

Each module includes:

**Learning Objectives**
```
By the end of this module, you will be able to:
- Understand version control concepts
- Initialize a Git repository
- Make your first commit
```

**Explanations**
- Clear descriptions of concepts
- Why things work the way they do
- Real-world analogies

**Visual Diagrams**
```
Before:                    After:
file.txt (unsaved)  →  file.txt (saved in Git)
```

**Step-by-Step Tutorials**
```bash
# Step 1: Navigate to your project
cd my-project

# Step 2: Initialize Git
git init
```

**Exercises**
- Hands-on practice
- Apply what you learned
- Build real projects

### Pace Yourself

**Don't Rush:** It's better to understand Module 1 completely than to speed through all modules without comprehension.

**Take Breaks:** Every 45-60 minutes, take a 10-minute break. Your brain needs time to process.

**Repeat When Needed:** If something doesn't make sense, go back and re-read. Try the commands again.

**Create Real Projects:** Don't just follow tutorials. Apply what you learn to your own code.

---

## Tips for Success

### 1. Type Commands Yourself

**Don't copy-paste!** Type every command yourself. It seems tedious, but this is how you build muscle memory and truly learn.

### 2. Experiment Fearlessly

You cannot break your computer with Git. The worst that happens is confusion in your project folder, which is always fixable. So experiment!

### 3. Read Error Messages

When you see red text:
1. Don't panic
2. Read the message carefully
3. It usually tells you exactly what's wrong
4. Google the error if you don't understand

### 4. Make Mistakes

Mistakes are learning opportunities. You'll learn more from fixing errors than from following tutorials perfectly.

### 5. Use Multiple Resources

- This workshop is comprehensive, but not the only resource
- Watch YouTube videos on concepts you find confusing
- Read the official Git documentation
- Ask questions on forums

### 6. Practice with Real Projects

Theory is important, but you learn by doing:
- Create a project for something you're learning
- Use Git to track a paper you're writing
- Put homework assignments in Git repositories
- Build a personal website and host it on GitHub

### 7. Join the Community

- Follow developers on GitHub
- Read code from projects you use
- Ask questions (everyone was a beginner once!)
- Help others when you can

### 8. Keep a Cheat Sheet

Write down commands you use often:
```
Common Commands:
git status         - check what changed
git add .          - stage all changes
git commit -m ""   - save changes
git push           - upload to GitHub
```

### 9. Be Patient with Yourself

Learning Git takes time. You will:
- Feel confused sometimes (normal!)
- Make mistakes (expected!)
- Need to look things up (everyone does!)
- Gradually get better (guaranteed!)

Most people need 2-3 weeks of regular practice to feel comfortable. Give yourself time.

### 10. Celebrate Progress

Completed a module? Made your first commit? Pushed code to GitHub?

That's awesome! Acknowledge your progress. Learning this skill is a big achievement.

---

## What to Do If You Get Stuck

### Step 1: Check Your Status

```bash
git status
```

This shows you what state your repository is in. It often hints at what to do next.

### Step 2: Read the Error Message

Error messages usually tell you:
- What went wrong
- Where it went wrong
- Sometimes how to fix it

### Step 3: Use Git's Help

```bash
git help <command>
git <command> --help
```

Example:
```bash
git help commit
```

### Step 4: Check the Module

- Re-read the relevant section
- Check the "Common Mistakes" section
- Review the Quick Reference

### Step 5: Google It

Copy the error message and Google it. Chances are, someone else had the same issue.

### Step 6: Ask for Help

- Open an issue in this repository
- Ask on [Stack Overflow](https://stackoverflow.com/questions/tagged/git)
- Use the [GitHub Community Forum](https://github.community/)

### Emergency Commands

**I'm lost, where am I?**
```bash
pwd
```

**What's happening in Git?**
```bash
git status
```

**I need to start over**
```bash
cd ~
cd Documents
mkdir fresh-start
cd fresh-start
```

**I want to exit this screen**
```bash
# Press 'q' to quit
# Or Ctrl+C to cancel
```

**I typed something wrong**
```bash
# Press Ctrl+C to cancel
# Then type the command again
```

---

## Common First-Time Confusions

### "I typed a command and nothing happened"

If you see the prompt again with no output, the command probably worked! Some commands (like `cd`) don't show output when successful.

Check with:
```bash
pwd       # Where am I?
ls        # What's here?
```

### "I'm stuck in a weird screen"

You're probably in a text editor (like vim) or a pager (like less).

**To exit:**
- Press `q` (for quit)
- Or `:q` + Enter (if in vim)
- Or `Ctrl+X` (if in nano)

### "My terminal shows weird characters"

You might be on a non-English keyboard. Try:
```bash
# Switch to English keyboard layout
# Or type commands from the module carefully
```

### "I can't see what I'm typing"

You're probably in a password prompt. The characters are hidden for security. Just type and press Enter.

### "Nothing works!"

Close the terminal and open it again. This fixes many issues.

---

## Setting Expectations

### What This Course Is

- **Comprehensive:** Covers beginner to intermediate Git/GitHub
- **Hands-on:** Heavy emphasis on practice
- **Beginner-friendly:** Assumes zero prior knowledge
- **Practical:** Focuses on real-world workflows

### What This Course Is Not

- **A programming course:** You need to know some programming
- **Exhaustive Git reference:** We cover what you need, not everything
- **A GitHub-only guide:** We teach Git fundamentals first
- **A quick tutorial:** This takes time and practice

### By the End, You Will

- ✅ Understand version control concepts
- ✅ Use Git confidently for personal projects
- ✅ Collaborate on GitHub repositories
- ✅ Create pull requests and review code
- ✅ Handle branches and merges
- ✅ Contribute to open source projects

### By the End, You Won't

- ❌ Know every Git command (no one does!)
- ❌ Never make mistakes (everyone does!)
- ❌ Be an expert (that takes years of practice)

But you'll have the foundation to grow into an expert.

---

## Your Next Steps

### Right Now

1. **Bookmark this page** for easy reference
2. **Make sure you can open a terminal** (see "Opening the Terminal" above)
3. **Try the "Your First Commands"** section above
4. **Check if Git is installed** with `git --version`

### In the Next Hour

1. **Read the main [README.md](README.md)** to understand the full course structure
2. **Start [Module 0: Setup](modules/00-setup/README.md)**
3. **Install Git** if it's not already installed
4. **Create a GitHub account** if you don't have one

### This Week

1. **Complete Modules 0-2**
2. **Practice commands multiple times**
3. **Create your first repository**
4. **Push code to GitHub**

### This Month

1. **Complete all modules**
2. **Create several repositories**
3. **Make your first pull request**
4. **Contribute to an open source project**

---

## Final Encouragement

Learning Git and GitHub might seem overwhelming at first. That's completely normal. Every developer you admire went through this exact same learning process.

Here's the truth:

- **Week 1:** Everything feels confusing
- **Week 2:** Basic commands start making sense
- **Week 3:** You can work independently
- **Month 2:** Git feels natural
- **Month 6:** You wonder why it ever seemed hard

The key is consistency. Practice a little bit every day, and it will click.

**Remember:**
- You can't break your computer
- Mistakes are part of learning
- Everyone forgets commands (use cheat sheets!)
- The community is here to help
- You've got this!

---

## Ready to Begin?

Take a deep breath. Open your terminal. Let's start this journey.

**Next step:** [Start Module 0 - Setup & Terminal Basics](modules/00-setup/README.md)

**Questions?** That's great! Questions mean you're thinking. Open an issue or ask in the discussions.

**Feeling nervous?** That's okay too. Everyone feels this way at first. Just start with one command, then another. Before you know it, you'll be comfortable.

---

**Welcome to the Git and GitHub community. Let's do this!**

---

*If you found this helpful, star the repository and share it with others who are learning!*
