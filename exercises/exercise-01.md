# Exercise 01: First Commit

## Objective

Learn the fundamental Git workflow by creating your first repository and making your first commit. By the end of this exercise, you'll understand how to initialize a repository, stage files, and create commits.

**Time Estimate:** 15 minutes

**Difficulty:** Beginner

## What You'll Learn

- How to initialize a Git repository
- The difference between working directory, staging area, and repository
- How to check repository status
- How to stage files with `git add`
- How to create commits with `git commit`
- How to view commit history

## Prerequisites

- [ ] Git installed on your computer
- [ ] Git configured with your name and email
- [ ] Text editor available
- [ ] Basic command line knowledge

### Verify Prerequisites

```bash
# Check Git version
git --version

# Check Git configuration
git config --global user.name
git config --global user.email
```

If these aren't configured, run:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Step-by-Step Instructions

### Step 1: Create a Project Folder

Open your terminal and create a new folder for your first project:

```bash
# Create a new folder
mkdir my-first-repo

# Navigate into the folder
cd my-first-repo
```

**What's happening:** You're creating a regular folder that will become a Git repository.

### Step 2: Initialize Git Repository

Transform your folder into a Git repository:

```bash
git init
```

**Expected output:**
```
Initialized empty Git repository in /path/to/my-first-repo/.git/
```

**What's happening:** Git creates a hidden `.git` folder that stores all repository data.

**Verify:**
```bash
ls -la  # On Mac/Linux
dir /a  # On Windows
```

You should see a `.git` folder.

### Step 3: Check Repository Status

Check the current state of your repository:

```bash
git status
```

**Expected output:**
```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

**What's happening:** Git tells you that you're on the main branch with no commits yet.

### Step 4: Create a File

Create a simple README file:

```bash
# Using echo (works on all platforms)
echo "# My First Repository" > README.md

# Or create manually in your text editor
```

**File contents (README.md):**
```markdown
# My First Repository

This is my first Git repository!

## What I'm Learning

- How to initialize a Git repository
- How to make my first commit
- Basic Git workflow

## Date

[Today's date]
```

### Step 5: Check Status Again

```bash
git status
```

**Expected output:**
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

**What's happening:** Git sees the new file but isn't tracking it yet. The file is in your working directory.

### Step 6: Stage the File

Add the file to the staging area:

```bash
git add README.md
```

**No output means success!**

**Verify:**
```bash
git status
```

**Expected output:**
```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```

**What's happening:** The file is now staged and ready to be committed.

### Step 7: Create Your First Commit

Create a commit with a descriptive message:

```bash
git commit -m "Initial commit: Add README file"
```

**Expected output:**
```
[main (root-commit) abc1234] Initial commit: Add README file
 1 file changed, 10 insertions(+)
 create mode 100644 README.md
```

**What's happening:** Git creates a permanent snapshot of your staged changes. The commit has a unique identifier (hash).

### Step 8: Verify the Commit

Check your commit history:

```bash
git log
```

**Expected output:**
```
commit abc1234567890abcdef1234567890abcdef12 (HEAD -> main)
Author: Your Name <your.email@example.com>
Date:   [Current date and time]

    Initial commit: Add README file
```

**Shorter view:**
```bash
git log --oneline
```

**Expected output:**
```
abc1234 (HEAD -> main) Initial commit: Add README file
```

### Step 9: Check Status After Commit

```bash
git status
```

**Expected output:**
```
On branch main
nothing to commit, working tree clean
```

**What's happening:** Everything is committed. Your working directory matches your repository.

### Step 10: Make Another Change

Let's practice the workflow again:

```bash
# Add more content to README.md
echo "" >> README.md
echo "## Skills Learned" >> README.md
echo "- Git init" >> README.md
echo "- Git add" >> README.md
echo "- Git commit" >> README.md
```

Or edit manually in your text editor.

### Step 11: Complete the Workflow

```bash
# Check what changed
git status

# See the actual changes
git diff

# Stage the changes
git add README.md

# Commit the changes
git commit -m "Add skills learned section to README"

# View your history
git log --oneline
```

## Expected Outcome

After completing this exercise, you should have:

1. A Git repository initialized in `my-first-repo` folder
2. A README.md file with content
3. At least 2 commits in your repository
4. Understanding of the basic Git workflow

**Verify your success:**

```bash
# Should show 2 commits
git log --oneline

# Should show clean working tree
git status

# Should show your README file
ls  # or dir on Windows
```

## Key Concepts Learned

### Three-Stage Architecture

1. **Working Directory**: Where you edit files
2. **Staging Area**: Where you prepare commits
3. **Repository**: Where commits are stored permanently

### Important Commands

| Command | Purpose |
|---------|---------|
| `git init` | Initialize a repository |
| `git status` | Check repository state |
| `git add <file>` | Stage a file |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git diff` | See unstaged changes |

## Troubleshooting

### Problem: "git: command not found"

**Solution:** Git is not installed or not in your PATH.
- Install Git from [git-scm.com](https://git-scm.com)
- Restart your terminal after installation

### Problem: "Please tell me who you are"

**Error:**
```
Please tell me who you are.
Run:
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
```

**Solution:** Configure your Git identity:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Problem: "Nothing added to commit"

**Issue:** You tried to commit without staging files.

**Solution:** Use `git add` to stage files first:
```bash
git add README.md
git commit -m "Your message"
```

### Problem: Vim editor opens for commit message

**Issue:** Git opened Vim (a terminal text editor) because you forgot `-m`.

**Solution to exit Vim:**
1. Press `Esc`
2. Type `:q!`
3. Press `Enter`

**Prevent this:** Always use `-m` flag:
```bash
git commit -m "Your message"
```

### Problem: "Not a git repository"

**Error:**
```
fatal: not a git repository (or any of the parent directories): .git
```

**Solution:** You're not in a Git repository. Either:
- Navigate to your repository: `cd my-first-repo`
- Initialize the current directory: `git init`

### Problem: Can't see .git folder

**Issue:** Hidden folders aren't visible.

**Solution:**
- Mac/Linux: Use `ls -la`
- Windows: Use `dir /a` or enable "Show hidden files" in File Explorer

## Bonus Challenges

Ready for more? Try these challenges to deepen your understanding:

### Challenge 1: Multiple Files

Create and commit multiple files at once:

```bash
echo "# About Me" > about.md
echo "console.log('Hello Git!');" > script.js
git add about.md script.js
git commit -m "Add about page and JavaScript file"
```

Or add all files at once:
```bash
git add .
```

### Challenge 2: Commit Message Best Practices

Practice writing better commit messages:

```bash
# Create a new file
echo "# Contact" > contact.md

# Stage it
git add contact.md

# Write a detailed commit message (without -m to open editor)
git commit
```

In the editor, write:
```
Add contact page

- Created contact.md with basic structure
- Includes placeholder for email and social links
- Follows project README format
```

### Challenge 3: View Detailed History

Explore different ways to view your history:

```bash
# Default log
git log

# One line per commit
git log --oneline

# With graph
git log --oneline --graph

# Show file changes
git log --stat

# Show actual code changes
git log -p
```

### Challenge 4: Ammend Last Commit

Forgot something in your last commit? Fix it:

```bash
# Make a change
echo "## Updates" >> README.md

# Stage it
git add README.md

# Add to last commit instead of creating new one
git commit --amend -m "Add skills and updates section to README"
```

**Warning:** Only amend commits that haven't been pushed!

### Challenge 5: Ignore Files

Create a `.gitignore` file:

```bash
# Create some files you don't want to track
echo "secret_key=12345" > .env
echo "node_modules/" > .gitignore

# Check status
git status

# Stage and commit .gitignore
git add .gitignore
git commit -m "Add gitignore file"
```

Notice that `.env` is not shown in status because it's ignored.

## Real-World Applications

These skills are used every day by developers:

1. **Starting New Projects**: Initialize Git repo before writing code
2. **Saving Progress**: Commit after completing each feature
3. **Documentation**: Always create README files
4. **Tracking Changes**: Use git log to see project history
5. **Code Reviews**: Commit messages help reviewers understand changes

## Next Steps

You've completed Exercise 01! You now know:
- How to initialize a Git repository
- The basic Git workflow (add → commit)
- How to view your commit history

**Continue to:** [Exercise 02: Multiple Commits with Meaningful Messages](exercise-02.md)

This next exercise will teach you how to write better commit messages and manage multiple commits effectively.

## Quick Reference

```bash
# Initialize repository
git init

# Check status
git status

# Stage files
git add <filename>
git add .                # Stage all files

# Commit
git commit -m "message"

# View history
git log
git log --oneline

# See changes
git diff                 # Unstaged changes
git diff --staged        # Staged changes
```

---

**Congratulations on completing your first Git exercise!** You've taken the first step toward mastering version control.
