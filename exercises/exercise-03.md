# Exercise 03: Pushing to GitHub

## Objective

Learn how to connect your local Git repository to GitHub and push your commits to a remote repository. Understand the relationship between local and remote repositories and how to keep them synchronized.

**Time Estimate:** 25 minutes

**Difficulty:** Beginner

## What You'll Learn

- How to create a repository on GitHub
- How to connect local repository to GitHub
- Understanding remote repositories
- How to push commits to GitHub
- How to pull changes from GitHub
- Understanding `origin` and remote branches
- SSH vs HTTPS authentication

## Prerequisites

- [ ] Completed Exercise 02: Multiple Commits
- [ ] GitHub account created
- [ ] Local repository with commits
- [ ] Internet connection

## Step-by-Step Instructions

### Step 1: Create a GitHub Account (If Needed)

If you don't have a GitHub account:

1. Go to [github.com](https://github.com)
2. Click "Sign up"
3. Follow the registration process
4. Verify your email address

### Step 2: Create a New Repository on GitHub

1. Log in to GitHub
2. Click the "+" icon in the top right
3. Select "New repository"

**Repository settings:**
- **Repository name:** `recipe-website` (or your project name)
- **Description:** "A simple recipe collection website"
- **Visibility:** Public (or Private if you prefer)
- **DO NOT initialize with:**
  - README (we already have one)
  - .gitignore
  - License

4. Click "Create repository"

**Why we don't initialize:**
We already have a local repository with files. Initializing would create conflicts.

### Step 3: Copy the Repository URL

After creating the repository, GitHub shows a "Quick setup" page.

You'll see two URL options:

**HTTPS:**
```
https://github.com/yourusername/recipe-website.git
```

**SSH:**
```
git@github.com:yourusername/recipe-website.git
```

**For this exercise, use HTTPS** (easier for beginners).

Copy the HTTPS URL.

### Step 4: Add GitHub as a Remote

In your local repository terminal:

```bash
# Make sure you're in your project directory
cd recipe-website

# Add GitHub as remote named "origin"
git remote add origin https://github.com/yourusername/recipe-website.git
```

Replace `yourusername` with your actual GitHub username.

**Verify the remote:**

```bash
git remote -v
```

**Expected output:**
```
origin  https://github.com/yourusername/recipe-website.git (fetch)
origin  https://github.com/yourusername/recipe-website.git (push)
```

**What happened:**
- `origin` is the default name for your remote repository
- We told Git where to push/pull from
- No data has been transferred yet

### Step 5: Push Your Commits to GitHub

Push your local commits to GitHub:

```bash
git push -u origin main
```

**Explanation of the command:**
- `git push` - Send commits to remote
- `-u` - Set upstream (remember this branch relationship)
- `origin` - Name of the remote
- `main` - Name of the branch to push

**What happens:**
You'll be prompted for GitHub credentials:
- **Username:** Your GitHub username
- **Password:** Your GitHub Personal Access Token (NOT your GitHub password)

**Expected output:**
```
Enumerating objects: 21, done.
Counting objects: 100% (21/21), done.
Delta compression using up to 8 threads
Compressing objects: 100% (15/15), done.
Writing objects: 100% (21/21), 2.34 KiB | 2.34 MiB/s, done.
Total 21 (delta 3), reused 0 (delta 0), pack-reused 0
To https://github.com/yourusername/recipe-website.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

### Step 6: Set Up Authentication (If Needed)

#### Option A: Personal Access Token (Recommended)

GitHub no longer accepts passwords for Git operations. You need a Personal Access Token (PAT).

**Create a Personal Access Token:**

1. Go to GitHub Settings
2. Navigate to Settings > Developer settings > Personal access tokens > Tokens (classic)
3. Click "Generate new token" > "Generate new token (classic)"
4. Give it a note: "Git operations"
5. Select expiration: 90 days (or your preference)
6. Select scopes:
   - [x] repo (full control of private repositories)
7. Click "Generate token"
8. **COPY THE TOKEN** (you won't see it again!)

**Use the token:**
When prompted for password, paste the token.

**Save credentials (optional):**

```bash
# Cache credentials for 15 minutes
git config --global credential.helper cache

# Cache for 1 hour
git config --global credential.helper 'cache --timeout=3600'

# Store permanently (less secure)
git config --global credential.helper store
```

#### Option B: SSH Keys (Advanced)

SSH is more secure but requires setup. We'll cover this in the bonus section.

### Step 7: Verify on GitHub

1. Go to your repository on GitHub
2. Refresh the page
3. You should see:
   - All your files (index.html, styles.css, README.md)
   - Your commit history
   - Your README displayed at the bottom

**Click on "Commits"** to see your full history.

**Click on individual files** to see their contents.

### Step 8: Make a Change and Push Again

Let's practice the workflow:

**Add a new recipe locally:**

Edit `index.html` and add:

```html
<article>
    <h3>Pancakes</h3>
    <p>Fluffy breakfast pancakes.</p>
    <h4>Ingredients:</h4>
    <ul>
        <li>2 cups flour</li>
        <li>2 eggs</li>
        <li>1 cup milk</li>
        <li>2 tbsp sugar</li>
    </ul>
</article>
```

**Commit the change:**

```bash
git add index.html
git commit -m "Add pancakes recipe"
```

**Push to GitHub:**

```bash
git push
```

**Notice:** We don't need `-u origin main` anymore! Git remembers.

**Expected output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 389 bytes | 389.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
To https://github.com/yourusername/recipe-website.git
   abc1234..def5678  main -> main
```

**Verify:** Refresh GitHub page and see the new commit.

### Step 9: Make a Change on GitHub

Let's see how to pull changes from GitHub.

**Edit file on GitHub:**

1. Go to your repository on GitHub
2. Click on `README.md`
3. Click the pencil icon (Edit)
4. Add a line: "## Contributors\n\n- [Your Name]"
5. Scroll down to "Commit changes"
6. Write commit message: "Add contributors section to README"
7. Click "Commit changes"

**Now GitHub has commits that your local repository doesn't have!**

### Step 10: Pull Changes from GitHub

Back in your terminal:

```bash
# Check status
git status
```

It says everything is up to date (but it's not! Git doesn't know yet).

**Fetch changes from GitHub:**

```bash
git pull
```

**Expected output:**
```
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/yourusername/recipe-website
   def5678..ghi9012  main       -> origin/main
Updating def5678..ghi9012
Fast-forward
 README.md | 4 ++++
 1 file changed, 4 insertions(+)
```

**Verify:** Check your local README.md - it should have the changes!

```bash
cat README.md  # Mac/Linux
type README.md  # Windows
```

## Expected Outcome

After completing this exercise:

1. Your local repository is connected to GitHub
2. Your commits are backed up on GitHub
3. You can push local changes to GitHub
4. You can pull remote changes to your local machine
5. You understand the local/remote relationship

**Verify:**

```bash
# Check remote connection
git remote -v

# See remote branches
git branch -a

# Check branch tracking
git branch -vv

# View last few commits
git log --oneline -5
```

## Understanding Local vs Remote

### The Relationship

```
Your Computer (Local)          GitHub (Remote)
├── Working Directory
├── Staging Area
├── Local Repository    <--->  Remote Repository
    └── main branch            └── main branch
```

### Key Concepts

**Local Repository:**
- On your computer
- All your commits
- Can work offline
- Your personal copy

**Remote Repository (origin):**
- On GitHub servers
- Shared with team
- Requires internet
- Backup of your work

**Commands:**

| Command | Direction | Purpose |
|---------|-----------|---------|
| `git push` | Local → Remote | Upload commits |
| `git pull` | Remote → Local | Download commits |
| `git fetch` | Remote → Local | Download without merging |
| `git clone` | Remote → Local | Copy repository |

## Common Workflows

### Daily Development Workflow

```bash
# 1. Start work - get latest changes
git pull

# 2. Make changes
# Edit files...

# 3. Stage changes
git add .

# 4. Commit changes
git commit -m "Description of changes"

# 5. Push to GitHub
git push

# Repeat!
```

### Multiple Commits Before Push

```bash
# Make several commits locally
git add file1.txt
git commit -m "Add feature A"

git add file2.txt
git commit -m "Add feature B"

git add file3.txt
git commit -m "Add feature C"

# Push all at once
git push
```

### Sync After Others' Changes

```bash
# Try to push
git push

# Error: Updates were rejected

# Pull first (get others' changes)
git pull

# Now push
git push
```

## Troubleshooting

### Problem: "Repository not found"

**Error:**
```
fatal: repository 'https://github.com/username/repo.git/' not found
```

**Solutions:**
1. Check the URL is correct: `git remote -v`
2. Verify repository exists on GitHub
3. Check repository name spelling
4. Ensure you have access (for private repos)

**Fix wrong URL:**
```bash
git remote set-url origin https://github.com/correct-username/correct-repo.git
```

### Problem: "Authentication failed"

**Error:**
```
fatal: Authentication failed
```

**Solutions:**
1. Use Personal Access Token, not password
2. Generate new token if expired
3. Check username is correct
4. Consider using credential helper

### Problem: "Updates were rejected"

**Error:**
```
error: failed to push some refs to 'github.com:username/repo.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
```

**Solution:**
```bash
# Pull the changes first
git pull

# Then push
git push
```

### Problem: "Remote origin already exists"

**Error:**
```
fatal: remote origin already exists.
```

**Solution:**
```bash
# View existing remotes
git remote -v

# Remove existing remote
git remote remove origin

# Add correct remote
git remote add origin <correct-url>
```

### Problem: "src refspec main does not match any"

**Error:**
```
error: src refspec main does not match any
```

**Solutions:**
1. Check branch name: `git branch` (might be `master` not `main`)
2. Make sure you have commits: `git log`
3. Use correct branch name:
```bash
git push -u origin master  # if branch is named master
```

### Problem: Git asks for password every time

**Solution: Save credentials**

```bash
# Cache for 1 hour
git config --global credential.helper 'cache --timeout=3600'

# Or store permanently
git config --global credential.helper store
```

## Bonus Challenges

### Challenge 1: Set Up SSH Keys

SSH is more secure and convenient than HTTPS.

**Generate SSH key:**

```bash
# Generate new SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# Press Enter for default location
# Enter passphrase (optional)

# Copy public key
# Mac:
cat ~/.ssh/id_ed25519.pub | pbcopy

# Linux:
cat ~/.ssh/id_ed25519.pub

# Windows:
type %USERPROFILE%\.ssh\id_ed25519.pub
```

**Add to GitHub:**
1. GitHub Settings > SSH and GPG keys
2. Click "New SSH key"
3. Paste your public key
4. Click "Add SSH key"

**Change remote to SSH:**

```bash
git remote set-url origin git@github.com:username/recipe-website.git
```

**Test:**
```bash
ssh -T git@github.com
git push
```

### Challenge 2: Create a New Repository from Scratch

Practice the entire workflow:

```bash
# Create new project
mkdir my-new-project
cd my-new-project
git init

# Create files
echo "# My New Project" > README.md
git add README.md
git commit -m "Initial commit"

# Create repo on GitHub (via web interface)

# Connect and push
git remote add origin <your-repo-url>
git push -u origin main
```

### Challenge 3: Clone an Existing Repository

```bash
# Clone your recipe website to a different location
cd ~/Desktop
git clone https://github.com/yourusername/recipe-website.git recipe-clone

# Navigate into it
cd recipe-clone

# Make a change
echo "## License\n\nMIT" >> README.md

# Commit and push
git add README.md
git commit -m "Add license section"
git push
```

### Challenge 4: Work with Multiple Remotes

```bash
# View remotes
git remote -v

# Add a second remote (e.g., backup)
git remote add backup https://github.com/yourusername/recipe-backup.git

# Push to specific remote
git push origin main
git push backup main

# Push to all remotes
git push --all
```

### Challenge 5: Explore GitHub Features

On your GitHub repository:

1. **Explore the Insights tab:** See contribution graphs
2. **Check the Network graph:** Visualize branches
3. **Try the Blame view:** See who changed what
4. **Use the Search:** Find specific code
5. **Create a Release:** Tag a version

## Real-World Applications

These skills enable:

1. **Backup:** Your code is safe on GitHub
2. **Collaboration:** Team members access the same code
3. **Portfolio:** Showcase projects to employers
4. **Open Source:** Contribute to projects
5. **Deployment:** Many services deploy from GitHub
6. **CI/CD:** Automated testing and deployment

## Quick Reference

```bash
# Setup (one time)
git remote add origin <url>

# Daily workflow
git pull          # Get updates
git add .         # Stage changes
git commit -m ""  # Commit
git push          # Upload to GitHub

# Managing remotes
git remote -v              # List remotes
git remote add <name> <url> # Add remote
git remote remove <name>   # Remove remote
git remote set-url <name> <url> # Change URL

# Branches
git push -u origin <branch>  # Push new branch
git branch -a                 # See all branches
```

## Next Steps

Excellent work! You now know:
- How to create GitHub repositories
- How to push and pull changes
- The relationship between local and remote
- How to authenticate with GitHub

**Continue to:** [Exercise 04: Creating and Merging Branches](exercise-04.md)

Learn how to work on multiple features simultaneously using branches!

---

**Congratulations!** Your code is now backed up and accessible from anywhere.
