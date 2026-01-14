# Module 5: Advanced Git Topics

## Learning Objectives

By the end of this module, you will be able to:
- Navigate and analyze repository history with git log
- Compare changes between commits, branches, and files
- Undo changes safely using various Git commands
- Temporarily save work with git stash
- Create and manage tags and releases
- Automate workflows with GitHub Actions
- Deploy websites with GitHub Pages
- Set up and use SSH keys for authentication
- Create useful Git aliases to boost productivity
- Apply advanced Git techniques in real-world scenarios

---

## Table of Contents

1. [Git Log - Viewing History](#git-log---viewing-history)
2. [Git Diff - Comparing Changes](#git-diff---comparing-changes)
3. [Undoing Changes](#undoing-changes)
4. [Stashing Changes](#stashing-changes)
5. [Tags and Releases](#tags-and-releases)
6. [GitHub Actions Introduction](#github-actions-introduction)
7. [GitHub Pages Basics](#github-pages-basics)
8. [SSH Keys Setup](#ssh-keys-setup)
9. [Useful Git Aliases](#useful-git-aliases)
10. [Pro Tips and Tricks](#pro-tips-and-tricks)
11. [Practice Projects](#practice-projects)

---

## Git Log - Viewing History

### Why View History?

Understanding your project's history helps you:
- Find when bugs were introduced
- See who made specific changes and why
- Understand how the project evolved
- Create changelogs for releases

### Basic git log

```bash
# View commit history
git log

# Output:
commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0 (HEAD -> main, origin/main)
Author: Jane Doe <jane@example.com>
Date:   Mon Jan 13 14:32:10 2025 -0500

    Add user authentication feature

    Implemented JWT-based authentication with login and signup endpoints.

    Closes #123

commit u1v2w3x4y5z6a7b8c9d0e1f2g3h4i5j6k7l8m9n0
Author: John Smith <john@example.com>
Date:   Sun Jan 12 09:15:45 2025 -0500

    Fix navbar responsive layout
```

### One-Line Log

```bash
# Compact view - one commit per line
git log --oneline

# Output:
a1b2c3d Add user authentication feature
u1v2w3x Fix navbar responsive layout
4f5g6h7 Update README with API docs
8i9j0k1 Initial commit
```

### Graphical Log

```bash
# Show branch structure visually
git log --oneline --graph --all --decorate

# Output:
* a1b2c3d (HEAD -> main, origin/main) Add user authentication
| * b2c3d4e (feature/dark-mode) Add dark mode toggle
|/
* u1v2w3x Fix navbar layout
* 4f5g6h7 Update README
* 8i9j0k1 Initial commit
```

### Filtering Logs

**By Number of Commits:**

```bash
# Show last 5 commits
git log -5

# Show last 3 commits with oneline format
git log --oneline -3
```

**By Author:**

```bash
# Show commits by specific author
git log --author="Jane Doe"

# Multiple authors (regex)
git log --author="Jane\|John"
```

**By Date:**

```bash
# Commits since specific date
git log --since="2025-01-01"

# Commits in date range
git log --since="2 weeks ago" --until="yesterday"

# More date formats
git log --since="2024-12-01" --until="2024-12-31"
git log --since="1 month ago"
git log --after="2025-01-01" --before="2025-01-14"
```

**By Message:**

```bash
# Search commit messages
git log --grep="fix"

# Case-insensitive search
git log --grep="bug" --regexp-ignore-case

# Multiple patterns
git log --grep="feature" --grep="add" --all-match
```

**By File:**

```bash
# Show commits that modified specific file
git log -- src/app.js

# Show commits for multiple files
git log -- src/app.js src/utils.js

# Show commits in a directory
git log -- src/components/
```

**By Content Changes:**

```bash
# Find commits that added or removed a string
git log -S "function login"

# Find commits that changed matching regex
git log -G "login.*password"
```

### Formatted Output

**Custom Format:**

```bash
# Custom format string
git log --pretty=format:"%h - %an, %ar : %s"

# Output:
a1b2c3d - Jane Doe, 2 days ago : Add user authentication
u1v2w3x - John Smith, 3 days ago : Fix navbar layout
```

**Format Placeholders:**

```
%H  - Commit hash (full)
%h  - Commit hash (short)
%an - Author name
%ae - Author email
%ad - Author date
%ar - Author date (relative)
%cn - Committer name
%s  - Commit subject
%b  - Commit body
%d  - Ref names (branches, tags)
```

**Pretty Formats:**

```bash
# Full details
git log --pretty=full

# Fuller details
git log --pretty=fuller

# Raw format
git log --pretty=raw
```

### Showing File Changes

```bash
# Show which files changed in each commit
git log --name-only

# Show files with status (added, modified, deleted)
git log --name-status

# Output:
commit a1b2c3d
Author: Jane Doe <jane@example.com>
Date:   Mon Jan 13 14:32:10 2025

    Add user authentication

M   src/app.js
A   src/auth.js
D   src/old-auth.js

# Show statistics (insertions/deletions)
git log --stat

# Output:
commit a1b2c3d
Author: Jane Doe <jane@example.com>

    Add user authentication

 src/app.js      | 15 ++++++++++-----
 src/auth.js     | 142 +++++++++++++++++++++++++++++++++++++++++++++
 src/old-auth.js |  89 -----------------------------
 3 files changed, 152 insertions(+), 94 deletions(-)
```

### Advanced Log Options

```bash
# Show commits unique to current branch
git log main..feature-branch

# Show commits that changed specific lines in a file
git log -L 15,30:src/app.js

# Show commits with patches (full diff)
git log -p

# Show last commit with full changes
git log -1 -p

# Exclude merge commits
git log --no-merges

# Only show merge commits
git log --merges
```

### Real-World Examples

**Example 1: Find when a bug was introduced**

```bash
# You know the bug is in login.js
# Search commits that modified it
git log --oneline -- src/login.js

# Output:
a1b2c3d Refactor login validation
e4f5g6h Add remember me feature
i7j8k9l Initial login implementation

# View details of suspicious commit
git show a1b2c3d
```

**Example 2: Create a changelog**

```bash
# Get commits since last release
git log v1.0.0..HEAD --oneline --no-merges

# Group by type (if using conventional commits)
git log v1.0.0..HEAD --oneline --grep="^feat"
git log v1.0.0..HEAD --oneline --grep="^fix"
```

**Example 3: Find who wrote specific code**

```bash
# Find who added the "calculateTotal" function
git log -S "function calculateTotal" --source --all

# More details with patch
git log -S "function calculateTotal" -p
```

### Useful Log Aliases

```bash
# Add to ~/.gitconfig
[alias]
    lg = log --oneline --graph --decorate --all
    ll = log --pretty=format:"%C(yellow)%h%Creset %C(blue)%ad%Creset %C(green)%an%Creset - %s" --date=short
    last = log -1 HEAD --stat
    history = log --follow -p --
```

---

## Git Diff - Comparing Changes

### What is Git Diff?

`git diff` shows differences between:
- Working directory and staging area
- Staging area and last commit
- Two commits
- Two branches

### Basic Diff Commands

**Unstaged Changes:**

```bash
# Show changes not yet staged
git diff

# Example output:
diff --git a/src/app.js b/src/app.js
index a1b2c3d..e4f5g6h 100644
--- a/src/app.js
+++ b/src/app.js
@@ -10,7 +10,7 @@ function login(username, password) {
   }

-  const token = generateToken(username);
+  const token = generateSecureToken(username, password);
   return token;
 }
```

**Understanding Diff Output:**

```
--- a/src/app.js        (old version)
+++ b/src/app.js        (new version)
@@ -10,7 +10,7 @@      (line numbers: old start, old count, new start, new count)
-  removed line         (red, starts with -)
+  added line           (green, starts with +)
   unchanged line       (no prefix)
```

**Staged Changes:**

```bash
# Show changes that are staged
git diff --staged

# or
git diff --cached
```

**All Changes:**

```bash
# Show both staged and unstaged changes
git diff HEAD
```

### Comparing Specific Files

```bash
# Diff specific file
git diff src/app.js

# Diff multiple files
git diff src/app.js src/utils.js

# Diff directory
git diff src/components/
```

### Comparing Commits

```bash
# Compare two commits
git diff a1b2c3d e4f5g6h

# Compare with previous commit
git diff HEAD~1 HEAD

# Compare with 5 commits ago
git diff HEAD~5 HEAD

# Compare specific file across commits
git diff a1b2c3d e4f5g6h -- src/app.js
```

### Comparing Branches

```bash
# Compare current branch with main
git diff main

# Compare two branches
git diff main feature-branch

# Compare specific file across branches
git diff main feature-branch -- src/app.js

# Show only file names that differ
git diff --name-only main feature-branch

# Show file names with status
git diff --name-status main feature-branch
```

### Diff Output Formats

**Summary Only:**

```bash
# Show just statistics
git diff --stat

# Output:
 src/app.js      | 15 ++++++++++-----
 src/auth.js     | 142 ++++++++++++++++++++++++++++++++++++
 src/old-auth.js |  89 -------------------------------
 3 files changed, 152 insertions(+), 94 deletions(-)
```

**Short Format:**

```bash
# Compact summary
git diff --shortstat

# Output:
 3 files changed, 152 insertions(+), 94 deletions(-)
```

**Name Only:**

```bash
git diff --name-only

# Output:
src/app.js
src/auth.js
src/old-auth.js
```

### Advanced Diff Options

**Ignore Whitespace:**

```bash
# Ignore whitespace changes
git diff -w

# or
git diff --ignore-all-space

# Ignore whitespace at end of lines
git diff --ignore-space-at-eol
```

**Word Diff:**

```bash
# Show word-by-word diff instead of line-by-line
git diff --word-diff

# Output:
The {+quick brown+} fox jumps over the [-slow-] {+lazy+} dog
```

**Color Words:**

```bash
# Highlight changed words in color
git diff --color-words
```

**Context Lines:**

```bash
# Show more context (default is 3 lines)
git diff -U10

# Show minimal context
git diff -U1
```

### Comparing with Remote

```bash
# Compare with remote branch
git diff origin/main

# See what would be pushed
git diff origin/main..HEAD

# See what would be pulled
git diff HEAD..origin/main
```

### Real-World Examples

**Example 1: Review your changes before committing**

```bash
# What did I change?
git diff

# What did I already stage?
git diff --staged

# All changes including staged
git diff HEAD
```

**Example 2: Check what changed in a file over time**

```bash
# Compare file with version from 1 week ago
git diff HEAD@{1.week.ago} -- src/app.js

# Compare file between two releases
git diff v1.0.0 v2.0.0 -- README.md
```

**Example 3: Find changes between branches before merging**

```bash
# What will change if I merge feature-branch?
git diff HEAD...feature-branch

# Just show which files will change
git diff --name-status HEAD...feature-branch
```

**Example 4: Generate a patch file**

```bash
# Create patch file
git diff > my-changes.patch

# Apply patch later
git apply my-changes.patch
```

### Visual Diff Tools

```bash
# Use configured diff tool (like meld, kdiff3, vimdiff)
git difftool

# Configure diff tool
git config --global diff.tool meld
git config --global difftool.prompt false

# Use specific tool
git difftool --tool=vimdiff
```

### Diff Aliases

```bash
# Add to ~/.gitconfig
[alias]
    d = diff
    ds = diff --staged
    dw = diff --word-diff
    dn = diff --name-only
```

---

## Undoing Changes

### The Three States of Files

```
Working Directory → Staging Area → Repository
     (edit)         (git add)      (git commit)
```

Different commands for undoing at each stage.

### Undoing Working Directory Changes

**Discard changes to a file:**

```bash
# Git 2.23+ (newer)
git restore src/app.js

# Git 2.22 and earlier
git checkout -- src/app.js
```

**Discard all changes:**

```bash
# Restore all files
git restore .

# or
git checkout -- .
```

**Real-world scenario:**

```bash
# You experimented with a feature but want to start over

# Check what you changed
git diff

# Discard changes in one file
git restore src/experiment.js

# Discard everything
git restore .
```

### Unstaging Files

**Remove from staging area (keep changes):**

```bash
# Git 2.23+ (newer)
git restore --staged src/app.js

# Git 2.22 and earlier
git reset HEAD src/app.js
```

**Example:**

```bash
# You staged too many files
git add .
git status

# Unstage one file
git restore --staged src/config.js

# Unstage everything
git restore --staged .
```

### Undoing Commits

**Method 1: Soft Reset (Keep changes staged)**

```bash
# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Your changes are still staged, ready to commit again
```

**Method 2: Mixed Reset (Keep changes unstaged) - DEFAULT**

```bash
# Undo last commit, unstage changes
git reset HEAD~1

# or explicitly
git reset --mixed HEAD~1

# Your changes are still in working directory
```

**Method 3: Hard Reset (Discard everything)**

```bash
# ⚠️ WARNING: This is destructive!
# Undo last commit AND discard all changes
git reset --hard HEAD~1
```

**Visual Comparison:**

```bash
# Starting point
A ← B ← C (HEAD)
    Committed changes

# After --soft reset
A ← B (HEAD)
    Changes staged
    Working directory clean

# After --mixed reset (default)
A ← B (HEAD)
    Changes unstaged
    Working directory has changes

# After --hard reset
A ← B (HEAD)
    Changes gone forever (unless reflog)
    Working directory clean
```

### Reset to Specific Commit

```bash
# Reset to specific commit (keep changes)
git reset abc123

# Reset to specific commit (discard changes)
git reset --hard abc123

# Reset to remote state
git reset --hard origin/main
```

### Revert (Safe Undo)

**Create a new commit that undoes a previous commit:**

```bash
# Revert the last commit
git revert HEAD

# Revert a specific commit
git revert abc123

# Revert without committing (review first)
git revert --no-commit abc123
```

**Why revert instead of reset?**

```bash
# Reset changes history (bad for shared branches)
A ← B ← C
      ↑ HEAD after reset

# Revert preserves history (good for shared branches)
A ← B ← C ← D (reverts C)
          ↑ HEAD
```

### When to Use What

```bash
# Working directory changes (not committed)
git restore file.js              # Discard changes

# Staged changes (not committed)
git restore --staged file.js     # Unstage

# Just committed (not pushed yet, working alone)
git reset --soft HEAD~1          # Keep changes staged
git reset HEAD~1                 # Keep changes unstaged
git reset --hard HEAD~1          # Discard everything

# Already pushed (working with others)
git revert HEAD                  # Safe, creates new commit
```

### Amending Commits

**Fix the last commit:**

```bash
# Forgot to add a file
git add forgotten-file.js
git commit --amend --no-edit

# Change commit message
git commit --amend -m "New message"

# Add more changes to last commit
git add .
git commit --amend
```

**Warning about amend:**

```bash
# ⚠️ Only amend commits that haven't been pushed
# If you've pushed, amending changes history and requires force push
git push --force-with-lease origin branch-name
```

### Recovering Lost Commits

**Using reflog:**

```bash
# View reflog (records HEAD movement)
git reflog

# Output:
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
e4f5g6h HEAD@{1}: commit: Add feature X
i7j8k9l HEAD@{2}: commit: Fix bug Y

# Recover "lost" commit
git cherry-pick e4f5g6h

# Or reset to previous state
git reset --hard HEAD@{1}
```

### Real-World Scenarios

**Scenario 1: Undo last commit but keep changes**

```bash
git reset HEAD~1
# Edit files
git add .
git commit -m "Better commit message"
```

**Scenario 2: Completely undo last 3 commits**

```bash
git reset --hard HEAD~3
```

**Scenario 3: Undo a commit that's already pushed**

```bash
git revert abc123
git push origin main
```

**Scenario 4: Accidentally committed to wrong branch**

```bash
# Currently on main, should be on feature branch
git log --oneline -1  # Copy commit hash (abc123)

# Move to correct branch
git checkout feature-branch
git cherry-pick abc123

# Remove from main
git checkout main
git reset --hard HEAD~1
```

**Scenario 5: Discard all local changes**

```bash
# Throw away everything and match remote
git fetch origin
git reset --hard origin/main
```

### Common Pitfalls

**Pitfall 1: Using reset --hard without thinking**

```bash
# ❌ Lost work forever
git reset --hard HEAD~1

# ✅ Check reflog to recover
git reflog
git reset --hard HEAD@{1}
```

**Pitfall 2: Resetting shared commits**

```bash
# ❌ Don't do this on pushed commits
git reset --hard HEAD~1
git push --force

# ✅ Use revert instead
git revert HEAD
git push
```

**Pitfall 3: Force pushing without lease**

```bash
# ❌ Dangerous - can overwrite others' work
git push --force

# ✅ Safer - fails if remote has new commits
git push --force-with-lease
```

---

## Stashing Changes

### What is Stashing?

Stashing temporarily saves changes so you can work on something else, then reapply them later.

```
Working Directory (with changes)
        ↓ git stash
Stash Stack (saved changes)
        ↓ git stash pop
Working Directory (changes restored)
```

### Basic Stash Commands

**Save changes:**

```bash
# Stash tracked files
git stash

# Stash with a message
git stash save "WIP: working on login feature"

# Stash including untracked files
git stash -u

# Stash including ignored files
git stash -a
```

**List stashes:**

```bash
git stash list

# Output:
stash@{0}: WIP on main: abc123 Add login
stash@{1}: On feature-branch: def456 Experiment with API
```

**Apply stash:**

```bash
# Apply most recent stash and remove it
git stash pop

# Apply most recent stash and keep it
git stash apply

# Apply specific stash
git stash apply stash@{1}
```

**Remove stash:**

```bash
# Remove most recent stash
git stash drop

# Remove specific stash
git stash drop stash@{1}

# Remove all stashes
git stash clear
```

### Real-World Scenarios

**Scenario 1: Quick branch switch**

```bash
# Working on feature, need to fix urgent bug

# Save current work
git stash

# Switch branch and fix bug
git checkout main
# ... fix bug ...
git commit -m "Fix critical bug"

# Return to feature
git checkout feature-branch
git stash pop

# Continue working
```

**Scenario 2: Pull with local changes**

```bash
# You have local changes and need to pull

git stash
git pull origin main
git stash pop

# Resolve any conflicts
```

**Scenario 3: Test without your changes**

```bash
# Is the bug in your changes or was it already there?

git stash
# Test without your changes
# Bug still exists? It was already there.

git stash pop
# Continue working
```

### Advanced Stash Usage

**Stash specific files:**

```bash
# Stash only specific files
git stash push -m "Stash app.js only" src/app.js
```

**Create branch from stash:**

```bash
# Turn stash into a new branch
git stash branch new-branch-name stash@{0}
```

**View stash contents:**

```bash
# Show what's in the stash
git stash show

# Show full diff
git stash show -p

# Show specific stash
git stash show -p stash@{1}
```

**Partial stash:**

```bash
# Interactively choose what to stash
git stash -p

# Git will ask for each change:
# Stash this hunk [y,n,q,a,d,e,?]?
```

### Stash Examples

**Example 1: Working on multiple experiments**

```bash
# Experiment 1
# ... make changes ...
git stash save "Experiment 1: new algorithm"

# Experiment 2
# ... make changes ...
git stash save "Experiment 2: different approach"

# Try experiment 1
git stash apply stash@{1}
# Test...
git restore .

# Try experiment 2
git stash apply stash@{0}
# Test...
```

**Example 2: Stash during rebase**

```bash
git rebase main
# CONFLICT!

# Stash your work
git stash

# Complete the rebase
git rebase --abort  # or fix and continue

# Reapply changes
git stash pop
```

### Common Pitfalls

**Pitfall 1: Forgetting about stashes**

```bash
# Months later...
git stash list
# "What is all this?"

# Solution: Use descriptive messages
git stash save "WIP: user profile page - 2025-01-13"
```

**Pitfall 2: Stash conflicts**

```bash
git stash pop
# CONFLICT!

# Files with conflicts are marked
# Resolve conflicts, then:
git add .
git stash drop  # Manually drop since pop failed
```

**Pitfall 3: Stashing untracked files**

```bash
# Untracked files are NOT stashed by default
git stash

# New file is still there!

# Solution: Include untracked files
git stash -u
```

---

## Tags and Releases

### What are Tags?

Tags are references to specific commits, typically used for marking release versions.

```
Commits:  A ← B ← C ← D ← E ← F
Tags:         v1.0   v1.1    v2.0
```

### Types of Tags

**Lightweight tags (just a pointer):**

```bash
git tag v1.0.0
```

**Annotated tags (recommended - includes metadata):**

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

### Creating Tags

**Tag current commit:**

```bash
# Lightweight
git tag v1.0.0

# Annotated (recommended)
git tag -a v1.0.0 -m "First stable release"
```

**Tag specific commit:**

```bash
git tag -a v1.0.0 abc123 -m "Release v1.0.0"
```

**Tag with detailed message:**

```bash
git tag -a v2.0.0 -m "Version 2.0.0

Major changes:
- Complete UI redesign
- API v2 implementation
- Performance improvements
- Breaking changes in authentication"
```

### Viewing Tags

```bash
# List all tags
git tag

# List tags matching pattern
git tag -l "v1.*"

# Show tag information
git show v1.0.0

# List tags with messages
git tag -n
```

### Pushing Tags

```bash
# Push specific tag
git push origin v1.0.0

# Push all tags
git push origin --tags

# Push commits and tags together
git push origin main --follow-tags
```

### Deleting Tags

```bash
# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0

# Or
git push origin :refs/tags/v1.0.0
```

### Checking Out Tags

```bash
# View code at tagged commit
git checkout v1.0.0

# Warning: This puts you in "detached HEAD" state
# To make changes, create a branch:
git checkout -b version-1.0-fixes v1.0.0
```

### Semantic Versioning

**Format: MAJOR.MINOR.PATCH**

```
v1.0.0 → v1.0.1 → v1.1.0 → v2.0.0
```

**Rules:**
- **MAJOR**: Breaking changes (incompatible API changes)
- **MINOR**: New features (backward-compatible)
- **PATCH**: Bug fixes (backward-compatible)

**Examples:**

```bash
v1.0.0  # Initial release
v1.0.1  # Bug fix
v1.1.0  # New feature added
v1.1.1  # Another bug fix
v2.0.0  # Breaking change
```

### GitHub Releases

Releases are GitHub's way of packaging tagged versions with notes and downloadable files.

**Creating a Release on GitHub:**

1. Navigate to repository
2. Click **Releases** → **Draft a new release**
3. Fill in:
   - **Tag version**: v1.0.0
   - **Release title**: Version 1.0.0 - First Stable Release
   - **Description**:
   ```markdown
   ## What's New
   - User authentication
   - Dashboard UI
   - API integration

   ## Bug Fixes
   - Fixed navbar on mobile
   - Resolved memory leak

   ## Breaking Changes
   - Renamed `login()` to `authenticate()`
   ```
4. Attach binaries if needed
5. Click **Publish release**

**Creating Release via CLI (gh):**

```bash
# Install GitHub CLI first: https://cli.github.com/

# Create release
gh release create v1.0.0 \
  --title "Version 1.0.0" \
  --notes "First stable release"

# Create release with files
gh release create v1.0.0 \
  --title "Version 1.0.0" \
  --notes "First stable release" \
  dist/app.zip dist/app.tar.gz
```

### Automatic Changelog Generation

**Using git log:**

```bash
# Generate changelog between tags
git log v1.0.0..v2.0.0 --oneline --no-merges > CHANGELOG.txt

# Group by type
git log v1.0.0..v2.0.0 --oneline --grep="^feat" > features.txt
git log v1.0.0..v2.0.0 --oneline --grep="^fix" > fixes.txt
```

**Tools for changelog generation:**
- [standard-version](https://github.com/conventional-changelog/standard-version)
- [semantic-release](https://github.com/semantic-release/semantic-release)
- [conventional-changelog](https://github.com/conventional-changelog/conventional-changelog)

### Real-World Example

**Complete release workflow:**

```bash
# 1. Update version number in package.json or similar
# Edit files...

# 2. Commit version bump
git add .
git commit -m "Bump version to 2.0.0"

# 3. Create annotated tag
git tag -a v2.0.0 -m "Version 2.0.0

Features:
- Dark mode support
- Improved performance
- New admin panel

Bug fixes:
- Fixed login timeout issue
- Resolved CSV export bug

Breaking changes:
- Deprecated old API endpoints"

# 4. Push commit and tags
git push origin main --follow-tags

# 5. Create GitHub release
gh release create v2.0.0 \
  --title "Version 2.0.0 - Dark Mode & Performance" \
  --notes-file RELEASE_NOTES.md

# 6. Celebrate! 🎉
```

---

## GitHub Actions Introduction

### What are GitHub Actions?

GitHub Actions automate workflows directly in your repository:
- Run tests on every commit
- Deploy to production
- Build and release packages
- Enforce code quality
- And much more!

### Key Concepts

```
Workflow (YAML file)
    ↓
Triggered by Event (push, PR, schedule)
    ↓
Runs Jobs (build, test, deploy)
    ↓
Each Job has Steps (checkout code, run tests)
    ↓
Steps use Actions (pre-built or custom)
```

### Workflow File Structure

Workflows are defined in `.github/workflows/` directory.

**Basic structure:**

```yaml
name: Workflow Name
on: [events that trigger]
jobs:
  job-name:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1
        uses: action-name
      - name: Step 2
        run: command
```

### Your First Action: Run Tests

Create `.github/workflows/test.yml`:

```yaml
name: Run Tests

# When to run
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

# What to run
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Download code
      - name: Checkout code
        uses: actions/checkout@v3

      # Step 2: Setup Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      # Step 3: Install dependencies
      - name: Install dependencies
        run: npm install

      # Step 4: Run tests
      - name: Run tests
        run: npm test
```

**What happens:**
1. On every push to main or PR
2. GitHub spins up an Ubuntu container
3. Checks out your code
4. Installs Node.js
5. Installs dependencies
6. Runs tests
7. Reports success or failure

### Common Triggers

```yaml
# On push to specific branches
on:
  push:
    branches: [ main, develop ]

# On pull request
on:
  pull_request:
    branches: [ main ]

# On schedule (cron)
on:
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight

# On release
on:
  release:
    types: [published]

# Manual trigger
on:
  workflow_dispatch:

# Multiple triggers
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly
```

### Example: Linting and Testing

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm test

  build:
    needs: [lint, test]  # Only run if lint and test pass
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
```

### Example: Deploy to Production

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Deploy to production
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: |
          echo "Deploying to production..."
          # Your deployment script here
```

**Using Secrets:**

1. Go to repository **Settings**
2. **Secrets and variables** → **Actions**
3. **New repository secret**
4. Name: `DEPLOY_KEY`, Value: your secret
5. Use in workflow: `${{ secrets.DEPLOY_KEY }}`

### Matrix Builds

Test on multiple versions:

```yaml
name: Multi-version Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [16, 18, 20]

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm install
      - run: npm test
```

This creates 9 jobs (3 OS × 3 Node versions).

### Marketplace Actions

Browse pre-built actions: [github.com/marketplace?type=actions](https://github.com/marketplace?type=actions)

**Popular actions:**

```yaml
# Deploy to GitHub Pages
- uses: peaceiris/actions-gh-pages@v3

# Send Slack notification
- uses: 8398a7/action-slack@v3

# Upload artifacts
- uses: actions/upload-artifact@v3

# Cache dependencies
- uses: actions/cache@v3
```

### Viewing Workflow Results

1. Go to repository → **Actions** tab
2. See all workflow runs
3. Click a run to see details
4. View logs for each step
5. See success/failure status

### Real-World Example: Complete CI/CD

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  # Job 1: Check code quality
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run lint
      - run: npm run format:check

  # Job 2: Run tests
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm test
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  # Job 3: Build
  build:
    needs: [quality, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: build
          path: dist/

  # Job 4: Deploy (only on main branch)
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v3
        with:
          name: build
      - name: Deploy to production
        run: |
          echo "Deploying to production..."
          # Your deployment commands
```

---

## GitHub Pages Basics

### What is GitHub Pages?

GitHub Pages hosts static websites directly from your GitHub repository for free.

**Features:**
- Free hosting
- HTTPS support
- Custom domains
- Automatic deployment from repository

**Limitations:**
- Static sites only (HTML, CSS, JavaScript)
- No server-side code (PHP, Python, etc.)
- 1GB repository size limit
- 100GB bandwidth per month

### Types of GitHub Pages Sites

**1. User/Organization Site**
- URL: `username.github.io`
- Repository: `username/username.github.io`
- Source: `main` branch

**2. Project Site**
- URL: `username.github.io/repository-name`
- Repository: Any repository
- Source: `gh-pages` branch or `docs/` folder

### Quick Start: Deploy a Simple Site

**Method 1: From main branch**

1. Create repository
2. Add `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My GitHub Pages Site</title>
</head>
<body>
    <h1>Hello, GitHub Pages!</h1>
    <p>This is my first GitHub Pages site.</p>
</body>
</html>
```

3. Push to GitHub
4. Go to repository **Settings** → **Pages**
5. Source: Select `main` branch
6. Click **Save**
7. Visit `username.github.io/repository-name`

**Method 2: From docs folder**

1. Create `/docs` folder in your repository
2. Add `docs/index.html`
3. Settings → Pages → Source: `main` branch, `/docs` folder

**Method 3: From gh-pages branch**

```bash
# Create orphan branch
git checkout --orphan gh-pages

# Remove all files
git rm -rf .

# Add your site
echo "<!DOCTYPE html><html><body><h1>Hello</h1></body></html>" > index.html

# Commit and push
git add .
git commit -m "Initial GitHub Pages commit"
git push origin gh-pages

# Settings → Pages → Source: gh-pages branch
```

### Deploying with GitHub Actions

Create `.github/workflows/deploy-pages.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Build site
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v2
        with:
          path: ./dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```

**Enable in Settings:**
1. Settings → Pages
2. Source: GitHub Actions

### Custom Domain

**Setup:**

1. Buy a domain (namecheap.com, godaddy.com, etc.)
2. Add DNS records:

```
Type    Host    Value
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     username.github.io
```

3. In repository, create file `CNAME`:

```
yourdomain.com
```

4. Settings → Pages → Custom domain: `yourdomain.com`
5. Enable HTTPS

### Jekyll (Static Site Generator)

GitHub Pages has built-in Jekyll support.

**Basic Jekyll site:**

```
_config.yml       # Site configuration
_layouts/         # HTML templates
  default.html
_posts/           # Blog posts
  2025-01-13-my-first-post.md
index.md          # Home page
```

**_config.yml:**

```yaml
title: My Blog
description: A blog about web development
theme: minima
```

**index.md:**

```markdown
---
layout: default
title: Home
---

# Welcome to My Blog

This is my GitHub Pages site built with Jekyll.
```

**Blog post (_posts/2025-01-13-my-first-post.md):**

```markdown
---
layout: default
title: My First Post
date: 2025-01-13
---

# My First Post

This is my first blog post!
```

### Modern Frameworks

Deploy React, Vue, or other frameworks:

**React Example:**

```bash
# In package.json
{
  "homepage": "https://username.github.io/repository-name",
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
  }
}

# Install gh-pages
npm install --save-dev gh-pages

# Deploy
npm run deploy
```

**Or use GitHub Actions (shown earlier)**

### Real-World Example: Portfolio Site

```bash
# Structure
portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
│   └── profile.jpg
└── projects/
    ├── project1.html
    └── project2.html

# Deploy
git add .
git commit -m "Add portfolio site"
git push origin main

# Enable in Settings → Pages
```

### Troubleshooting

**Site not updating?**
- Check Actions tab for build errors
- Clear browser cache
- Wait a few minutes for propagation

**404 error?**
- Check file paths are correct
- Ensure index.html exists
- Verify Pages is enabled in Settings

**Custom domain not working?**
- Verify DNS settings
- Wait for DNS propagation (up to 24 hours)
- Check CNAME file is in repository root

---

## SSH Keys Setup

### Why SSH Keys?

**Benefits over HTTPS:**
- No need to enter password every time
- More secure
- Required for some Git operations

### Checking Existing Keys

```bash
# Check if you already have SSH keys
ls -al ~/.ssh

# Look for:
# id_rsa.pub (RSA)
# id_ed25519.pub (Ed25519 - recommended)
```

### Generating SSH Keys

**Ed25519 (recommended):**

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"

# Output:
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/you/.ssh/id_ed25519):
[Press enter to accept default]

Enter passphrase (empty for no passphrase):
[Type a secure passphrase or press enter]

Enter same passphrase again:
[Repeat passphrase or press enter]
```

**RSA (if your system doesn't support Ed25519):**

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

### Adding SSH Key to ssh-agent

**On macOS/Linux:**

```bash
# Start ssh-agent
eval "$(ssh-agent -s)"

# Add key to ssh-agent
ssh-add ~/.ssh/id_ed25519

# On macOS, add to keychain
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

**On Windows (Git Bash):**

```bash
# Start ssh-agent
eval $(ssh-agent -s)

# Add key
ssh-add ~/.ssh/id_ed25519
```

### Adding SSH Key to GitHub

**1. Copy your public key:**

```bash
# On macOS
pbcopy < ~/.ssh/id_ed25519.pub

# On Linux
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard

# On Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# Or manually
cat ~/.ssh/id_ed25519.pub
# Copy the output
```

**2. Add to GitHub:**

1. Go to GitHub.com
2. Click profile photo → **Settings**
3. **SSH and GPG keys** → **New SSH key**
4. Title: "My Laptop" (or whatever makes sense)
5. Key: Paste your public key
6. **Add SSH key**

### Testing Connection

```bash
ssh -T git@github.com

# Output:
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

### Using SSH with Git

**Clone with SSH:**

```bash
# SSH URL format
git clone git@github.com:username/repository.git
```

**Switch existing repo from HTTPS to SSH:**

```bash
# Check current remote
git remote -v

# Output (HTTPS):
origin  https://github.com/username/repo.git (fetch)
origin  https://github.com/username/repo.git (push)

# Change to SSH
git remote set-url origin git@github.com:username/repo.git

# Verify
git remote -v

# Output (SSH):
origin  git@github.com:username/repo.git (fetch)
origin  git@github.com:username/repo.git (push)
```

### SSH Config File

Create `~/.ssh/config` for easier management:

```bash
# GitHub
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  AddKeysToAgent yes

# GitHub personal
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_personal

# GitHub work
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_work
```

**Usage with multiple accounts:**

```bash
# Clone with specific identity
git clone git@github-personal:username/repo.git
git clone git@github-work:company/repo.git
```

### Troubleshooting

**Permission denied:**

```bash
# Check ssh-agent is running
eval "$(ssh-agent -s)"

# Add key
ssh-add ~/.ssh/id_ed25519

# Test connection
ssh -T git@github.com
```

**Wrong key being used:**

```bash
# Specify key explicitly
GIT_SSH_COMMAND="ssh -i ~/.ssh/specific_key" git clone git@github.com:user/repo.git
```

**Key not found:**

```bash
# Check key exists
ls ~/.ssh/

# Regenerate if needed
ssh-keygen -t ed25519 -C "your_email@example.com"
```

---

## Useful Git Aliases

### What are Aliases?

Aliases are shortcuts for Git commands. Turn long commands into short ones.

### Setting Up Aliases

**Command line:**

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status

# Now you can use:
git co main
git br -a
git ci -m "message"
git st
```

**Edit config file directly:**

```bash
# Open global config
git config --global --edit

# Add aliases
[alias]
    co = checkout
    br = branch
    ci = commit
    st = status
```

### Essential Aliases

```bash
# Status
alias.st = status
alias.s = status -sb  # Short status with branch

# Checkout
alias.co = checkout
alias.cob = checkout -b  # Checkout new branch

# Commit
alias.ci = commit
alias.cm = commit -m  # Commit with message
alias.ca = commit -a  # Commit all
alias.cam = commit -am  # Commit all with message
alias.amend = commit --amend --no-edit  # Amend last commit

# Branch
alias.br = branch
alias.bra = branch -a  # All branches
alias.brd = branch -d  # Delete branch

# Log
alias.lg = log --oneline --graph --decorate --all
alias.last = log -1 HEAD --stat  # Last commit
alias.hist = log --pretty=format:'%C(yellow)%h%Creset %C(green)%ad%Creset | %s%C(red)%d%Creset %C(blue)[%an]%Creset' --graph --date=short

# Diff
alias.d = diff
alias.ds = diff --staged
alias.dc = diff --cached

# Push/Pull
alias.ps = push
alias.pl = pull
alias.pom = push origin main
alias.plom = pull origin main

# Undo
alias.unstage = restore --staged
alias.undo = reset HEAD~1
alias.discard = restore
```

### Advanced Aliases

```bash
# Show contributors
alias.contributors = shortlog -sn

# Show all aliases
alias.aliases = config --get-regexp alias

# Pretty log with stats
alias.ll = log --stat --abbrev-commit

# Show branches sorted by last modified
alias.recent = for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/heads/

# Find commits by message
alias.find = log --all --oneline --grep

# Delete merged branches
alias.cleanup = !git branch --merged | grep -v '\\*\\|main\\|master' | xargs -n 1 git branch -d

# Interactive rebase
alias.rb = rebase -i

# Stash shortcuts
alias.ss = stash save
alias.sp = stash pop
alias.sl = stash list

# Quick commit all
alias.save = !git add -A && git commit -m 'SAVEPOINT'
alias.wip = !git add -u && git commit -m 'WIP'

# Undo last commit but keep changes
alias.uncommit = reset --soft HEAD~1

# Show files in last commit
alias.files = diff-tree --no-commit-id --name-only -r

# Show changed files
alias.changed = diff --name-only

# List all Git aliases
alias.la = !git config -l | grep alias | cut -c 7-
```

### Function Aliases

More complex aliases using shell functions:

```bash
# Create and checkout branch
alias.cob = "!f() { git checkout -b $1; }; f"

# Commit and push in one command
alias.cap = "!f() { git commit -am \"$1\" && git push; }; f"
# Usage: git cap "commit message"

# Delete branch locally and remotely
alias.nuke = "!f() { git branch -D $1 && git push origin --delete $1; }; f"
# Usage: git nuke branch-name

# Show diff of a specific commit
alias.show-commit = "!f() { git show $1; }; f"

# Pull with rebase
alias.up = pull --rebase --autostash
```

### Project-Specific Aliases

Add to `.git/config` in specific repository:

```bash
# In your project
git config alias.test '!npm test'
git config alias.deploy '!npm run build && npm run deploy'

# Usage
git test
git deploy
```

### Real-World Alias Configuration

Complete example `~/.gitconfig`:

```ini
[alias]
    # Short commands
    co = checkout
    cob = checkout -b
    br = branch
    ci = commit
    st = status
    unstage = restore --staged

    # Logging
    lg = log --oneline --graph --decorate --all
    ll = log --stat --abbrev-commit
    last = log -1 HEAD --stat
    hist = log --pretty=format:'%C(yellow)%h%Creset %C(green)%ad%Creset | %s%C(red)%d%Creset %C(blue)[%an]%Creset' --graph --date=short

    # Workflow
    save = !git add -A && git commit -m 'SAVEPOINT'
    wip = !git add -u && git commit -m 'WIP'
    undo = reset HEAD~1
    amend = commit --amend --no-edit

    # Cleanup
    cleanup = !git branch --merged | grep -v '\\*\\|main\\|master' | xargs -n 1 git branch -d

    # Info
    aliases = config --get-regexp alias
    contributors = shortlog -sn

    # Quick push/pull
    pom = push origin main
    plom = pull origin main
```

### Shell Aliases (Bonus)

Add to `~/.bashrc` or `~/.zshrc`:

```bash
# Git shortcuts
alias g='git'
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git pull'
alias gd='git diff'
alias gco='git checkout'
alias gbr='git branch'
alias glg='git log --oneline --graph --all'

# Complete flow
alias gacp='git add . && git commit -m'  # gacp "message"
```

---

## Pro Tips and Tricks

### 1. Interactive Staging

Stage parts of files instead of entire files:

```bash
git add -p

# Git will show each change and ask:
# Stage this hunk [y,n,q,a,d,e,?]?
# y - yes, stage this
# n - no, don't stage
# q - quit
# a - stage this and all remaining
# d - don't stage this or any remaining
# s - split into smaller hunks
# e - manually edit the hunk
```

### 2. Git Bisect (Find Bad Commits)

Binary search to find which commit introduced a bug:

```bash
# Start bisect
git bisect start

# Mark current as bad
git bisect bad

# Mark known good commit
git bisect good abc123

# Git checks out middle commit
# Test it, then mark:
git bisect good  # or git bisect bad

# Repeat until Git finds the bad commit

# End bisect
git bisect reset
```

### 3. Git Blame (Find Who Changed What)

```bash
# See who last changed each line
git blame src/app.js

# Blame specific lines
git blame -L 10,20 src/app.js

# Ignore whitespace changes
git blame -w src/app.js

# Show commit details
git blame -s src/app.js
```

### 4. Git Grep (Search Code)

```bash
# Search for text in tracked files
git grep "function login"

# Search in specific files
git grep "TODO" -- "*.js"

# Show line numbers
git grep -n "function"

# Show count
git grep -c "import"

# Search in specific commit
git grep "function" abc123
```

### 5. Git Worktree (Multiple Working Directories)

Work on multiple branches simultaneously:

```bash
# Create new worktree
git worktree add ../project-feature feature-branch

# Now you have two directories:
# project/        (main branch)
# project-feature/ (feature-branch)

# List worktrees
git worktree list

# Remove worktree
git worktree remove ../project-feature
```

### 6. Git Hooks

Automate tasks on Git events:

```bash
# Hooks are in .git/hooks/
# pre-commit - runs before commit
# post-commit - runs after commit
# pre-push - runs before push

# Example: .git/hooks/pre-commit
#!/bin/bash
npm run lint
if [ $? -ne 0 ]; then
    echo "Linting failed, commit aborted"
    exit 1
fi

# Make executable
chmod +x .git/hooks/pre-commit
```

### 7. Global .gitignore

Ignore files in all repositories:

```bash
# Create global ignore file
touch ~/.gitignore_global

# Add patterns
echo ".DS_Store" >> ~/.gitignore_global
echo "*.swp" >> ~/.gitignore_global
echo "node_modules/" >> ~/.gitignore_global

# Configure Git to use it
git config --global core.excludesfile ~/.gitignore_global
```

### 8. Git Reflog (Recover Lost Commits)

Reflog records all HEAD movements:

```bash
# View reflog
git reflog

# Output:
abc123 HEAD@{0}: commit: Add feature
def456 HEAD@{1}: reset: moving to HEAD~1
ghi789 HEAD@{2}: commit: Fix bug

# Recover "lost" commit
git cherry-pick ghi789

# Or reset to previous state
git reset --hard HEAD@{2}
```

### 9. Git Clean (Remove Untracked Files)

```bash
# See what would be deleted
git clean -n

# Delete untracked files
git clean -f

# Delete untracked files and directories
git clean -fd

# Include ignored files
git clean -fdx

# Interactive mode
git clean -i
```

### 10. Git Cherry-Pick (Apply Specific Commits)

```bash
# Apply specific commit from another branch
git cherry-pick abc123

# Apply multiple commits
git cherry-pick abc123 def456

# Cherry-pick without committing
git cherry-pick --no-commit abc123
```

### 11. Git Rebase (Rewrite History)

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (edit last 3 commits)
git rebase -i HEAD~3

# In editor, you can:
# pick - use commit
# reword - change commit message
# edit - modify commit
# squash - merge with previous
# drop - remove commit
```

### 12. Git Submodules (Include Other Repos)

```bash
# Add submodule
git submodule add https://github.com/user/repo.git path/to/submodule

# Clone repo with submodules
git clone --recursive https://github.com/user/repo.git

# Update submodules
git submodule update --init --recursive
```

### 13. Find Large Files

```bash
# Find largest files in history
git rev-list --objects --all \
  | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
  | sed -n 's/^blob //p' \
  | sort --numeric-sort --key=2 \
  | tail -n 10
```

### 14. Git Assume Unchanged (Ignore Local Changes)

```bash
# Tell Git to ignore changes to a file
git update-index --assume-unchanged config.json

# Start tracking again
git update-index --no-assume-unchanged config.json

# List assumed unchanged files
git ls-files -v | grep '^h'
```

### 15. Git Archive (Export Code)

```bash
# Create zip of repository
git archive --format=zip HEAD > project.zip

# Export specific branch
git archive --format=zip feature-branch > feature.zip

# Export with prefix directory
git archive --format=zip --prefix=project/ HEAD > project.zip
```

---

## Practice Projects

### Project 1: Advanced Git Workflow

**Objective:** Practice advanced Git commands

**Tasks:**
1. Create a repository with several commits
2. Use `git log` with different options
3. Use `git diff` to compare changes
4. Practice stashing and applying changes
5. Create and manage tags
6. Use `git reflog` to recover a "lost" commit

### Project 2: GitHub Actions CI/CD

**Objective:** Set up automated testing and deployment

**Tasks:**
1. Create a simple project (Node.js, Python, etc.)
2. Add tests
3. Create GitHub Actions workflow:
   - Run linter on every PR
   - Run tests on push
   - Deploy to production on main push
4. Set up status badges in README

### Project 3: GitHub Pages Portfolio

**Objective:** Deploy a portfolio site

**Tasks:**
1. Create a portfolio website
2. Deploy to GitHub Pages
3. Set up custom domain (optional)
4. Automate deployment with GitHub Actions

### Project 4: Mastering Git History

**Objective:** Learn to navigate and modify Git history

**Tasks:**
1. Use `git bisect` to find a bug
2. Rebase commits interactively
3. Squash multiple commits
4. Cherry-pick specific commits
5. Use `git blame` to find code authors

### Project 5: SSH and Multiple Accounts

**Objective:** Configure SSH for multiple GitHub accounts

**Tasks:**
1. Generate separate SSH keys for personal and work
2. Configure `~/.ssh/config`
3. Clone repos with different identities
4. Push to both accounts without entering passwords

---

## Common Pitfalls

### Pitfall 1: Force Pushing Shared Branches

```bash
# ❌ Dangerous
git push --force

# ✅ Safer
git push --force-with-lease
```

### Pitfall 2: Large Files in Repository

```bash
# Problem: Repo gets huge
git clone takes forever

# Solution: Use Git LFS for large files
git lfs track "*.psd"
```

### Pitfall 3: Sensitive Data in History

```bash
# Problem: Committed password, needs to be removed from history

# Solution: BFG Repo-Cleaner or git-filter-repo
# https://rtyley.github.io/bfg-repo-cleaner/
bfg --delete-files passwords.txt
```

### Pitfall 4: Detached HEAD State

```bash
# You checked out a commit
git checkout abc123
# "You are in 'detached HEAD' state"

# Solution: Create a branch
git checkout -b fix-from-old-commit
```

---

## Resources for Further Learning

### Official Documentation
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [GitHub Actions Docs](https://docs.github.com/en/actions)

### Interactive Learning
- [Learn Git Branching](https://learngitbranching.js.org/)
- [GitHub Skills](https://skills.github.com/)
- [Git Immersion](https://gitimmersion.com/)

### Books
- [Pro Git Book](https://git-scm.com/book) (Free)
- Git from the Bottom Up
- Version Control with Git

### Tools
- [GitKraken](https://www.gitkraken.com/) - Git GUI
- [GitHub Desktop](https://desktop.github.com/) - Simple Git UI
- [tig](https://jonas.github.io/tig/) - Terminal Git interface
- [lazygit](https://github.com/jesseduffield/lazygit) - Terminal UI

### Cheat Sheets
- [GitHub Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Atlassian Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

### Videos
- [Git & GitHub for Beginners](https://www.youtube.com/watch?v=RGOj5yH7evk)
- [Advanced Git Tutorials](https://www.youtube.com/playlist?list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB-)

---

## Summary

In this module, you learned:

- ✅ Navigate repository history with `git log`
- ✅ Compare changes with `git diff`
- ✅ Undo changes safely with various Git commands
- ✅ Temporarily save work with `git stash`
- ✅ Create releases with tags
- ✅ Automate workflows with GitHub Actions
- ✅ Deploy websites with GitHub Pages
- ✅ Use SSH keys for secure authentication
- ✅ Boost productivity with Git aliases
- ✅ Apply advanced Git techniques

**Key Takeaways:**

1. Git has powerful tools for exploring history and comparing changes
2. Always understand what a command does before running it, especially reset and rebase
3. Automation with GitHub Actions saves time and reduces errors
4. SSH keys provide secure, password-free authentication
5. Aliases and shortcuts dramatically improve productivity

**Next Steps:**

1. Practice these advanced commands regularly
2. Set up your own aliases
3. Create a CI/CD pipeline for your projects
4. Deploy a site to GitHub Pages
5. Contribute to open source projects using all your new skills

---

**Congratulations! You've completed the Advanced Git Topics module!**

[← Previous: Module 4 - Collaboration Workflows](../04-collaboration/README.md) | [Back to Main Guide](../../README.md)
