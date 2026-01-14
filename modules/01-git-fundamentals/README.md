# Module 1: Git Fundamentals

Welcome to Module 1! Now that you have Git set up, it's time to learn how to actually use it. This module will teach you the core concepts and commands you'll use every day as a developer.

## Learning Objectives

By the end of this module, you will be able to:
- Explain what version control is and why it matters
- Create a new Git repository
- Track changes to your files
- Save snapshots of your work with commits
- Understand the three areas of Git: working directory, staging area, and repository
- Use the 5 essential Git commands confidently

---

## Part 1: What is Version Control?

### The Problem

Imagine you're writing a research paper. You start with `essay.docx`, then:
- Make changes → save as `essay_v2.docx`
- More changes → save as `essay_final.docx`
- Professor gives feedback → save as `essay_final_REAL.docx`
- More edits → save as `essay_final_REAL_v2.docx`
- Last minute changes → save as `essay_final_ACTUALLY_FINAL.docx`

Sound familiar? This gets messy fast! And what if:
- You want to see what you changed between versions?
- You need to go back to an earlier version?
- You're working with a team and everyone is editing different parts?
- You want to try something experimental without breaking your working version?

This is chaos!

### The Solution: Version Control

**Version control** is a system that records changes to files over time so you can:
- See what changed, when, and by whom
- Go back to previous versions anytime
- Work on multiple versions simultaneously (like trying new features without breaking your main code)
- Collaborate with others without overwriting each other's work

Think of it like:
- **A time machine** for your code
- **Track Changes** in Microsoft Word, but way more powerful
- **A save point system** in video games
- **An infinite undo button** that remembers everything

### Why Git?

**Git** is the most popular version control system because it:
- Works offline (everything is on your computer)
- Is incredibly fast
- Makes collaboration easy
- Is free and open source
- Is used by virtually every tech company

**GitHub** is a website that hosts Git repositories online, making it easy to:
- Back up your code
- Share your projects
- Collaborate with others
- Show off your work to employers

**Important distinction:**
- **Git** = The version control software on your computer
- **GitHub** = A website for hosting Git projects (like how Gmail is a website for email)

---

## Part 2: Understanding Repositories

### What is a Repository?

A **repository** (or "repo" for short) is a folder that Git is tracking. It contains:
- Your project files (code, documents, images, etc.)
- A hidden `.git` folder where Git stores the history

Think of a repository as:
- A project folder with superpowers
- A folder that remembers every change ever made
- Your project + its entire history

### Types of Changes Git Tracks

Git can track:
- Files created or deleted
- Lines added or removed from files
- Files renamed or moved
- Who made each change
- When each change was made
- Why each change was made (if you write a good commit message!)

### What Should You Track with Git?

**Do track:**
- Source code (`.js`, `.py`, `.java`, `.cpp`, etc.)
- Configuration files
- Documentation
- Text-based files

**Don't track:**
- Large binary files (videos, large images)
- Generated/compiled files (`.exe`, compiled code)
- Dependencies (like `node_modules` folder)
- Sensitive information (passwords, API keys)
- Personal settings or temporary files

We'll learn how to tell Git to ignore certain files later!

---

## Part 3: The Three Areas of Git

Before we learn the commands, you need to understand how Git organizes your work. Git has three main areas:

### 1. Working Directory

**What it is:** The normal folder you see with your files. This is where you actually edit your files.

**Think of it as:** Your desk where you're actively working.

**Example:** You open `index.html` in your editor and add some code.

---

### 2. Staging Area (Index)

**What it is:** A holding area where you prepare files before saving them permanently. You choose which changes to include in your next save.

**Think of it as:** A box where you gather things before sending them in the mail.

**Why it exists:** Maybe you changed 5 files, but only want to save 2 of them together because they're related. You "stage" those 2 files.

**Example:** You've edited `index.html`, `style.css`, and `script.js`, but you only stage `index.html` and `style.css` because they go together.

---

### 3. Repository (History)

**What it is:** The permanent record of all your saved versions. Each save is called a "commit."

**Think of it as:** A photo album of your project over time. Each photo (commit) captures what your project looked like at that moment.

**Example:** After staging `index.html` and `style.css`, you commit them with a message "Add navigation bar." This is now permanently in your history.

---

### The Git Workflow: A Visual Analogy

Let's use a photography analogy:

```
Working Directory  →  Staging Area  →  Repository
(Making changes)      (Choosing        (Taking the
                      what to save)     snapshot)

Your messy desk  →  Arranged items  →  Final photo
                    for the photo       in album
```

**The process:**
1. **Edit files** in your working directory (make changes)
2. **Stage files** you want to save (choose what to include)
3. **Commit** the staged files (take the snapshot and add it to history)

---

## Part 4: Essential Git Commands

Now let's learn the 5 commands you'll use constantly!

---

### Command 1: `git init`

**What it does:** Turns a regular folder into a Git repository. This is how you start tracking a project.

**When to use it:** Once, at the beginning of a new project.

**Syntax:**
```bash
git init
```

**Step-by-step example:**

1. Create a new project folder and go into it:
   ```bash
   mkdir my-first-repo
   cd my-first-repo
   ```

2. Initialize Git:
   ```bash
   git init
   ```

3. You'll see:
   ```
   Initialized empty Git repository in /path/to/my-first-repo/.git/
   ```

**What just happened?**
- Git created a hidden `.git` folder in your directory
- This folder stores all the version history
- Your folder is now a Git repository!

**To verify:**

**Mac/Linux:**
```bash
ls -la
```

**Windows:**
```cmd
dir /a
```

You should see a `.git` folder (the `a` flag shows hidden files).

**Warning:** Don't delete the `.git` folder! If you do, you'll lose all your history.

---

### Command 2: `git status`

**What it does:** Shows the current state of your repository. This is your "what's going on?" command.

**When to use it:** ALL THE TIME! Use this before and after other commands to understand what's happening.

**Syntax:**
```bash
git status
```

**What it tells you:**
- Which files have changed
- Which files are staged (ready to commit)
- Which files are untracked (Git doesn't know about them yet)
- Which branch you're on (we'll cover branches later)

**Example output (brand new repo):**
```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

**Translation:** You're on the main branch, you haven't saved anything yet, and there are no files to track.

**Let's create a file and check status again:**

1. Create a file:

   **Mac/Linux:**
   ```bash
   echo "Hello Git!" > readme.txt
   ```

   **Windows (Command Prompt):**
   ```cmd
   echo Hello Git! > readme.txt
   ```

   **Or just:** Open a text editor, create a file called `readme.txt`, type "Hello Git!", and save it in your repo folder.

2. Check status:
   ```bash
   git status
   ```

3. Output:
   ```
   On branch main

   No commits yet

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
           readme.txt

   nothing added to commit but untracked files present (use "git add" to track)
   ```

**Translation:** Git sees `readme.txt` but isn't tracking it yet. The file is in your working directory, but not staged or committed.

**Pro tip:** Get in the habit of running `git status` constantly. It's like checking your map when navigating!

---

### Command 3: `git add`

**What it does:** Moves files from the working directory to the staging area. You're telling Git "I want to include these changes in my next commit."

**When to use it:** After you've made changes and you're ready to prepare them for saving.

**Syntax:**

Add a specific file:
```bash
git add filename.txt
```

Add multiple specific files:
```bash
git add file1.txt file2.txt file3.txt
```

Add all changed files in current directory:
```bash
git add .
```

Add all changed files in the entire repository:
```bash
git add -A
```

**Example:**

1. Add the file we created:
   ```bash
   git add readme.txt
   ```

2. Check status:
   ```bash
   git status
   ```

3. Output:
   ```
   On branch main

   No commits yet

   Changes to be committed:
     (use "git rm --cached <file>..." to unstage)
           new file:   readme.txt
   ```

**Translation:** `readme.txt` is now staged (in the staging area) and ready to be committed. It's in the "box" waiting to be saved permanently.

**What if you staged something by mistake?**

Unstage a file:
```bash
git restore --staged filename.txt
```

Or (older Git versions):
```bash
git reset HEAD filename.txt
```

---

### Command 4: `git commit`

**What it does:** Saves the staged changes to the repository. This creates a permanent snapshot in your project's history.

**When to use it:** After staging files with `git add`, when you're ready to save that set of changes.

**Syntax:**

Basic commit with message:
```bash
git commit -m "Your commit message here"
```

**Important:** Every commit MUST have a message explaining what you changed and why.

**Example:**

1. Commit the staged file:
   ```bash
   git commit -m "Add readme file with greeting"
   ```

2. Output:
   ```
   [main (root-commit) a1b2c3d] Add readme file with greeting
    1 file changed, 1 insertion(+)
    create mode 100644 readme.txt
   ```

3. Check status:
   ```bash
   git status
   ```

4. Output:
   ```
   On branch main
   nothing to commit, working tree clean
   ```

**Translation:** Your changes are saved! The working directory matches the repository - everything is in sync.

---

### Writing Good Commit Messages

Your commit messages are how you'll remember (and explain to others) what you did. Make them count!

**Good commit messages:**
- Start with a verb (Add, Update, Fix, Remove, Refactor)
- Are specific and descriptive
- Explain WHAT and WHY (not HOW - the code shows HOW)
- Are written in present tense

**Examples:**

**Good:**
```bash
git commit -m "Add login form to homepage"
git commit -m "Fix bug causing crash on empty input"
git commit -m "Update header styling for mobile devices"
git commit -m "Remove deprecated payment API code"
```

**Bad:**
```bash
git commit -m "changes"           # Too vague
git commit -m "asdf"              # Meaningless
git commit -m "Fixed stuff"       # Not specific
git commit -m "Updated everything" # Not helpful
git commit -m "hopefully this works" # Unprofessional
```

**Pro tip:** If you can't write a clear commit message, your commit might be doing too many things at once. Break it into smaller commits!

---

### The Complete Workflow So Far

Let's put it all together! Here's a typical workflow:

```bash
# 1. Create and navigate to project folder
mkdir my-project
cd my-project

# 2. Initialize Git repository
git init

# 3. Check status (nothing yet)
git status

# 4. Create/edit some files
# (Use your text editor here)

# 5. Check what changed
git status

# 6. Stage the files you want to commit
git add filename.txt
# or add everything: git add .

# 7. Check status again (see what's staged)
git status

# 8. Commit the staged changes
git commit -m "Descriptive message about what you did"

# 9. Check status (should be clean)
git status

# 10. Make more changes and repeat steps 4-9!
```

**Remember:** `git status` is your friend. Use it between every step!

---

### Command 5: Viewing Your History

While not one of the "main 5," here's a super useful command:

**`git log` - View Commit History**

**What it does:** Shows a list of all your commits.

**Syntax:**
```bash
git log
```

**Example output:**
```
commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0 (HEAD -> main)
Author: Sarah Johnson <sarah.johnson@university.edu>
Date:   Mon Jan 13 14:23:45 2026 -0500

    Add readme file with greeting

commit b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1
Author: Sarah Johnson <sarah.johnson@university.edu>
Date:   Mon Jan 13 14:15:22 2026 -0500

    Initial commit
```

**Simpler view (one line per commit):**
```bash
git log --oneline
```

**Output:**
```
a1b2c3d Add readme file with greeting
b2c3d4e Initial commit
```

**To exit log view:** Press `q` (for quit)

---

## Part 5: Hands-On Practice

Let's practice everything you've learned! Follow along step-by-step.

### Exercise 1: Your First Repository

**Goal:** Create a repository and make your first commit.

**Steps:**

1. **Open your terminal**

2. **Navigate to where you want to create your project:**
   ```bash
   cd ~  # Go to home directory
   mkdir git-practice
   cd git-practice
   ```

3. **Initialize a Git repository:**
   ```bash
   git init
   ```

   Expected output: `Initialized empty Git repository...`

4. **Check status:**
   ```bash
   git status
   ```

   Expected: "No commits yet"

5. **Create a file called `about.txt`:**
   - Open your text editor
   - Create a new file
   - Add this content:
     ```
     My name is [Your Name]
     I am learning Git and GitHub
     This is my first repository!
     ```
   - Save it as `about.txt` in the `git-practice` folder

6. **Check status again:**
   ```bash
   git status
   ```

   You should see `about.txt` as an untracked file

7. **Stage the file:**
   ```bash
   git add about.txt
   ```

8. **Check status:**
   ```bash
   git status
   ```

   You should see `about.txt` under "Changes to be committed"

9. **Commit the file:**
   ```bash
   git commit -m "Add about file with personal information"
   ```

10. **Check status:**
    ```bash
    git status
    ```

    Should say "nothing to commit, working tree clean"

11. **View your history:**
    ```bash
    git log
    ```

    You should see your commit!

**Congratulations!** You just created your first Git repository and made your first commit!

---

### Exercise 2: Making Multiple Commits

**Goal:** Practice the full workflow multiple times.

**Steps:**

1. **Edit `about.txt`:**
   - Open it in your text editor
   - Add a new line: `I am studying Computer Science`
   - Save the file

2. **Check status:**
   ```bash
   git status
   ```

   Should show `about.txt` as modified

3. **Stage and commit:**
   ```bash
   git add about.txt
   git commit -m "Add field of study to about file"
   ```

4. **Create a new file `hobbies.txt`:**
   - Content: List 3 of your hobbies
   - Save it

5. **Check status:**
   ```bash
   git status
   ```

   Should show `hobbies.txt` as untracked

6. **Stage and commit:**
   ```bash
   git add hobbies.txt
   git commit -m "Add hobbies file"
   ```

7. **Create another file `goals.txt`:**
   - Content: Write 2-3 learning goals for this workshop
   - Save it

8. **Edit `about.txt` again:**
   - Add your graduation year or current year in school
   - Save it

9. **Check status:**
   ```bash
   git status
   ```

   Should show BOTH files as changed/untracked

10. **Stage BOTH files:**
    ```bash
    git add goals.txt about.txt
    ```

    Or:
    ```bash
    git add .
    ```

11. **Commit both together:**
    ```bash
    git commit -m "Add goals file and update about with school year"
    ```

12. **View your history:**
    ```bash
    git log --oneline
    ```

    You should see 4 commits!

**Excellent work!** You're getting the hang of it!

---

### Exercise 3: Understanding the Three Areas

**Goal:** Visualize and understand the three areas of Git.

**Steps:**

1. **Create a file `test.txt` with some content**

2. **Check status:**
   ```bash
   git status
   ```

   **Question:** Which area is `test.txt` in?

   **Answer:** Working directory (untracked)

3. **Stage it:**
   ```bash
   git add test.txt
   ```

4. **Check status:**
   ```bash
   git status
   ```

   **Question:** Which area is `test.txt` in now?

   **Answer:** Staging area

5. **Before committing, edit `test.txt` again:**
   - Add more content
   - Save it

6. **Check status:**
   ```bash
   git status
   ```

   **Interesting!** You'll see `test.txt` TWICE:
   - Once under "Changes to be committed" (staged version)
   - Once under "Changes not staged" (new edits in working directory)

7. **This shows you can have different versions in different areas!**

8. **Stage the new changes:**
   ```bash
   git add test.txt
   ```

9. **Now commit:**
   ```bash
   git commit -m "Add test file"
   ```

10. **Check status:**
    ```bash
    git status
    ```

    **Question:** Where is `test.txt` now?

    **Answer:** All three areas are in sync! The version in working directory, staging, and repository are all the same.

**Key takeaway:** You can have different versions of the same file in each area!

---

## Part 6: The Git Status Output Explained

Let's decode what `git status` is telling you. Here's a typical output with annotations:

```
On branch main                          ← Which branch you're on
Your branch is up to date with 'origin/main'.  ← Sync status with remote (we'll learn this later)

Changes to be committed:                ← STAGING AREA
  (use "git restore --staged <file>..." to unstage)
        new file:   index.html          ← New file, staged
        modified:   style.css           ← Existing file changed, staged

Changes not staged for commit:          ← WORKING DIRECTORY (modified but not staged)
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   script.js           ← Changed but not staged yet

Untracked files:                        ← WORKING DIRECTORY (new files Git doesn't know about)
  (use "git add <file>..." to include in what will be committed)
        images/
        config.json

nothing to commit, working tree clean   ← OR this if everything is committed
```

**Color coding** (in your terminal):
- **Green** = Staged (ready to commit)
- **Red** = Not staged (changes in working directory)
- **White/default** = Untracked files

---

## Common Mistakes and How to Fix Them

### Mistake 1: Forgetting to Stage Files

**Symptom:** You run `git commit` and Git says "nothing to commit"

**Cause:** You forgot to `git add` your files first.

**Solution:**
```bash
git add filename.txt    # Stage the file
git commit -m "message" # Then commit
```

---

### Mistake 2: Committing Without a Message

**Symptom:** Git opens a text editor asking for a message, and you're confused.

**Cause:** You typed `git commit` without the `-m` flag.

**Solution:**
- **If you're in the editor:** Type your message, save, and close the editor
- **To avoid this:** Always use `git commit -m "message"`
- **To exit without committing:** In vim (common Git editor), type `:q!` and press Enter

---

### Mistake 3: Typos in Commands

**Symptom:** "git is not recognized" or "command not found"

**Cause:** Typo in the command

**Solution:**
- Check spelling: `git` not `gti`
- Check spaces: `git status` not `gitstatus`
- Use Tab to autocomplete file names

---

### Mistake 4: Not Being in a Git Repository

**Symptom:** "fatal: not a git repository"

**Cause:** You're trying to use Git commands in a folder that isn't a repository.

**Solution:**
1. Check where you are: `pwd` or `cd`
2. Navigate to your repository: `cd path/to/repo`
3. Or initialize Git in current folder: `git init`

---

### Mistake 5: Staging the Wrong Files

**Symptom:** You ran `git add .` and added files you didn't want.

**Solution:**

Unstage everything:
```bash
git restore --staged .
```

Unstage specific file:
```bash
git restore --staged filename.txt
```

Then re-add only what you want:
```bash
git add file1.txt file2.txt
```

---

## Real-World Analogy: Git as a Timeline

Think of your Git repository as a timeline of your project:

```
Commit 1         Commit 2         Commit 3         Commit 4
   |                |                |                |
   |                |                |                |
[Start]---[Added login]---[Fixed bug]---[New feature]---[You are here]
```

Each commit is a save point you can return to. If you break something, you can always go back!

**Your current workflow:**
1. Make changes (working directory)
2. Choose what to save (staging area)
3. Save the snapshot (commit to repository)
4. Repeat!

**Later you'll learn how to:**
- Go back to previous commits
- Create alternate timelines (branches)
- Merge timelines together
- Share your timeline with others (GitHub)

---

## Quick Command Reference

### The Essential Five

| Command | What it does | When to use it |
|---------|--------------|----------------|
| `git init` | Create a new repository | Once at project start |
| `git status` | Check current state | ALL THE TIME |
| `git add <file>` | Stage files | After making changes |
| `git commit -m "msg"` | Save staged changes | After staging |
| `git log` | View history | To see past commits |

### The Workflow

```bash
# 1. Make changes to files (use your editor)

# 2. Check what changed
git status

# 3. Stage files
git add filename.txt
# or stage everything:
git add .

# 4. Commit with a message
git commit -m "Description of changes"

# 5. Repeat!
```

---

## Practice Challenges

Try these on your own to reinforce your learning!

### Challenge 1: Personal Website Repo

Create a repository for a personal website:

1. Initialize a new repo called `personal-site`
2. Create these files:
   - `index.html` (add HTML boilerplate or any content)
   - `style.css` (add any CSS)
   - `about.html` (add content about yourself)
3. Stage and commit the HTML files together with message: "Add HTML structure"
4. Stage and commit the CSS separately with message: "Add styling"
5. View your log to confirm both commits

---

### Challenge 2: Daily Journal

Create a repository for daily journal entries:

1. Initialize repo called `my-journal`
2. Create a file for today: `2026-01-14.txt` (use today's actual date)
3. Write a short entry about what you learned today
4. Stage and commit with message: "Add journal entry for [date]"
5. Create entries for the past 3 days (even if fictional)
6. Commit each day separately with appropriate messages
7. Use `git log --oneline` to see your timeline

---

### Challenge 3: Multi-File Project

Practice working with multiple files:

1. Initialize repo called `recipe-book`
2. Create:
   - `pancakes.txt` (write a pancake recipe)
   - `cookies.txt` (write a cookie recipe)
   - `pasta.txt` (write a pasta recipe)
3. Add and commit all three together: "Add initial recipes"
4. Edit `pancakes.txt` to add a note
5. Create `brownies.txt`
6. Stage ONLY the new file (not the edited one)
7. Commit with: "Add brownie recipe"
8. Now stage and commit the pancake changes: "Update pancake recipe with notes"
9. Check your log - you should have 3 commits!

---

### Challenge 4: Experiment with Staging

Practice the three areas:

1. Initialize repo called `staging-practice`
2. Create `file1.txt` with content "Version 1"
3. Add and commit it
4. Edit `file1.txt` to say "Version 2"
5. Stage it
6. BEFORE committing, edit it again to say "Version 3"
7. Run `git status` - what do you see?
8. Run `git add file1.txt` again
9. Run `git status` - what changed?
10. Commit the final version

**Question:** What versions existed in each area at step 7?
- Working directory: ___________
- Staging area: ___________
- Repository: ___________

---

## Troubleshooting Guide

### Problem: "fatal: not a git repository"

**Solution:**
```bash
# Check if you're in the right folder
pwd  # or cd on Windows

# Navigate to your repo
cd path/to/your/repo

# Or initialize Git here
git init
```

---

### Problem: "Changes not staged for commit"

**Solution:**
```bash
# You forgot to add your changes
git add filename.txt

# Or add everything
git add .

# Then commit
git commit -m "Your message"
```

---

### Problem: "nothing to commit, working tree clean"

**Meaning:** Everything is already committed! This is actually good news.

**If you expected changes:**
- Did you save your files in the editor?
- Are you in the right directory? Use `ls` or `dir` to check

---

### Problem: Git opened a confusing text editor

**You're probably in Vim or Nano.**

**To exit Vim:**
- Press `Esc`
- Type `:q!`
- Press Enter

**To exit Nano:**
- Press `Ctrl + X`

**To avoid this:**
- Always use `git commit -m "message"` with the `-m` flag
- Or set your default editor (see Module 0)

---

## Key Concepts Summary

### Version Control
A system that tracks changes to files over time, allowing you to:
- View history
- Revert changes
- Collaborate with others
- Experiment safely

### Repository
A folder tracked by Git, containing your files and their complete history.

### The Three Areas
1. **Working Directory** - Where you edit files
2. **Staging Area** - Where you prepare files for committing
3. **Repository** - Where commits are permanently stored

### Commit
A snapshot of your project at a specific point in time, including:
- What changed
- Who made the change
- When it happened
- Why it happened (your commit message)

### The Workflow
Edit → Stage (add) → Commit → Repeat

---

## What's Next?

Congratulations! You now understand the fundamentals of Git. You can:
- Create repositories
- Track your changes
- Save your work with commits
- View your project history

**In Module 2, you'll learn:**
- How to connect your local repository to GitHub
- How to push your code to the cloud
- How to clone existing projects
- How to collaborate with others
- What branches are and how to use them

**Before moving on:**
- Make sure you've completed at least 2-3 practice exercises
- Feel comfortable with the 5 essential commands
- Understand the difference between the three areas
- Can explain what a commit is

---

## Additional Resources

### Official Documentation
- **Git Basics:** https://git-scm.com/book/en/v2/Getting-Started-Git-Basics
- **Git Tutorial:** https://git-scm.com/docs/gittutorial

### Interactive Learning
- **Learn Git Branching:** https://learngitbranching.js.org (visual, interactive)
- **Git Immersion:** https://gitimmersion.com (hands-on labs)

### Quick References
- **Git Cheat Sheet:** https://education.github.com/git-cheat-sheet-education.pdf
- **Visual Git Reference:** https://marklodato.github.io/visual-git-guide/index-en.html

### Videos
- **Git Tutorial for Beginners** (search on YouTube)
- **Git and GitHub for Poets** (friendly, non-technical explanations)

---

## Final Tips

1. **Use `git status` constantly** - It's your GPS for Git
2. **Commit often** - Small, frequent commits are better than large, infrequent ones
3. **Write good commit messages** - Your future self will thank you
4. **Don't be afraid to experiment** - You can't break anything with basic commands
5. **When stuck, Google it** - Millions of developers have had the same questions
6. **Practice regularly** - Use Git for all your projects, even small ones

---

## Self-Assessment Quiz

Before moving to Module 2, test your knowledge:

1. What's the difference between Git and GitHub?
2. What are the three areas of Git?
3. What command creates a new repository?
4. What command shows the current state of your repo?
5. What's the command to stage a file?
6. What's the command to commit staged files?
7. In what order do files move through the three areas?
8. What should every commit have?
9. How do you view your commit history?
10. Why is version control useful?

**Answers:**
1. Git = software on your computer; GitHub = website for hosting repos
2. Working directory, staging area, repository
3. `git init`
4. `git status`
5. `git add filename` or `git add .`
6. `git commit -m "message"`
7. Working directory → Staging area → Repository
8. A clear, descriptive commit message
9. `git log` or `git log --oneline`
10. Tracks history, enables collaboration, allows reverting changes, provides backup

How did you do? If you got 8+ correct, you're ready for Module 2!

---

## Getting Help

### Within Git
```bash
git help           # General help
git help commit    # Help for specific command
git commit --help  # Alternative syntax
```

### Online Communities
- **Stack Overflow:** Search for "git [your question]"
- **r/git:** Reddit community for Git questions
- **GitHub Community:** https://github.community

### When to Ask for Help
- After you've tried to solve it yourself
- After Googling the error message
- When you've been stuck for more than 20 minutes

### How to Ask for Help
Include:
1. What you're trying to do
2. What command you ran
3. What error you got (exact message)
4. What you've already tried

---

**Module 1 Complete!** ✓

Great work! You've learned the core concepts that everything else builds on. Take a break, practice the exercises, and when you're ready:

**Continue to: Module 2: Working with GitHub** (coming soon)

Remember: Everyone finds Git confusing at first. You're doing great! Keep practicing, and it will become second nature.

Happy coding!
