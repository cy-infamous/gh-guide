# Exercise 08: Undoing Changes

## Objective

Master the various ways to undo changes in Git safely. Learn when to use `git restore`, `git reset`, `git revert`, and understand the differences between these powerful commands.

**Time Estimate:** 30 minutes

**Difficulty:** Intermediate

## What You'll Learn

- How to discard changes in working directory
- How to unstage files
- How to undo commits locally
- How to revert commits safely
- Difference between reset, restore, and revert
- When to use each undo method
- How to recover from mistakes

## Prerequisites

- [ ] Completed previous exercises
- [ ] Understanding of commits and staging
- [ ] Comfortable with git log

## Understanding Undo Options

| Command | What It Does | Safe? | Use When |
|---------|--------------|-------|----------|
| `git restore` | Discard changes | Yes | Undo edits in working directory |
| `git restore --staged` | Unstage files | Yes | Remove from staging area |
| `git reset --soft` | Undo commit, keep changes | Yes | Recommit with better message |
| `git reset --mixed` | Undo commit & unstage | Yes | Reorganize commits |
| `git reset --hard` | Undo commit & discard | **No** | Completely undo changes |
| `git revert` | Create undo commit | Yes | Undo pushed commits |

## Step-by-Step Instructions

### Part 1: Undoing Working Directory Changes

### Step 1: Set Up Practice Repository

```bash
mkdir undo-practice
cd undo-practice
git init
```

Create initial files:

```bash
echo "# My Project" > README.md
echo "function hello() {}" > app.js
echo "body { margin: 0; }" > style.css

git add .
git commit -m "Initial commit"
```

### Step 2: Make Changes and Discard Them

Edit `app.js`:

```bash
echo "console.log('broken code');" >> app.js
echo "syntax error here" >> app.js
```

**Check changes:**

```bash
git diff app.js
```

**Oops, we made mistakes! Let's undo:**

```bash
# Restore file to last committed version
git restore app.js

# Check the file
cat app.js
```

**Result:** All changes discarded! File is back to original state.

**Alternative (older command):**

```bash
git checkout -- app.js
```

### Step 3: Discard All Changes

Make changes to multiple files:

```bash
echo "changes" >> README.md
echo "changes" >> app.js
echo "changes" >> style.css

git status
```

**Discard all changes:**

```bash
# Restore all files
git restore .

# Or specific files
git restore README.md app.js

# Verify
git status
```

**Clean working directory!**

### Part 2: Unstaging Files

### Step 4: Stage Files Then Unstage

Make and stage changes:

```bash
echo "New content" >> README.md
git add README.md

git status
```

**Output:**
```
Changes to be committed:
  modified: README.md
```

**Unstage the file:**

```bash
# Modern command
git restore --staged README.md

# Verify
git status
```

**Output:**
```
Changes not staged for commit:
  modified: README.md
```

**File is unstaged but changes preserved!**

**Alternative (older command):**

```bash
git reset HEAD README.md
```

### Step 5: Unstage All Files

```bash
# Stage everything
echo "change1" >> README.md
echo "change2" >> app.js
echo "change3" >> style.css
git add .

# Unstage everything
git restore --staged .

# Verify
git status
```

### Part 3: Undoing Commits

### Step 6: Undo Last Commit (Keep Changes)

Make a commit:

```bash
echo "## New Section" >> README.md
git add README.md
git commit -m "Add new section"

# View history
git log --oneline
```

**Undo the commit but keep changes:**

```bash
git reset --soft HEAD~1

# Check status
git status
```

**Output:**
```
Changes to be committed:
  modified: README.md
```

**Result:**
- Commit is gone
- Changes still staged
- Can make a better commit

**Use case:** Fix commit message or reorganize changes

```bash
# Make new commit with better message
git commit -m "Add new section to README with better explanation"
```

### Step 7: Undo Last Commit (Unstage Changes)

```bash
# Make another commit
echo "## Another Section" >> README.md
git add README.md
git commit -m "Add another section"

# Undo commit and unstage
git reset --mixed HEAD~1
# OR just
git reset HEAD~1

# Check status
git status
```

**Output:**
```
Changes not staged for commit:
  modified: README.md
```

**Result:**
- Commit is gone
- Changes exist but unstaged
- Can reorganize what to commit

### Step 8: Undo Last Commit (Discard Everything)

**Warning:** This permanently deletes changes!

```bash
# Make a commit
echo "Temporary changes" >> app.js
git add app.js
git commit -m "Temporary commit"

# Completely undo (DANGEROUS!)
git reset --hard HEAD~1

# Check
git status
cat app.js
```

**Result:**
- Commit is gone
- Changes are GONE
- File reverted to previous state

**Only use when you're absolutely sure!**

### Step 9: Undo Multiple Commits

```bash
# Make several commits
echo "commit 1" >> test1.txt
git add test1.txt
git commit -m "Commit 1"

echo "commit 2" >> test2.txt
git add test2.txt
git commit -m "Commit 2"

echo "commit 3" >> test3.txt
git add test3.txt
git commit -m "Commit 3"

# View history
git log --oneline
```

**Undo last 3 commits:**

```bash
# Soft reset (keep changes staged)
git reset --soft HEAD~3

# Or hard reset (discard everything)
git reset --hard HEAD~3

# Check history
git log --oneline
```

### Part 4: Reverting Commits

### Step 10: Revert a Pushed Commit

Reverting creates a new commit that undoes previous changes. Safe for shared branches!

```bash
# Make commits
echo "Feature A" >> feature.txt
git add feature.txt
git commit -m "Add feature A"

echo "Feature B" >> feature.txt
git add feature.txt
git commit -m "Add feature B"

# View log
git log --oneline
```

**Revert the last commit:**

```bash
git revert HEAD

# Git opens editor for revert commit message
# Save and close
```

**Result:**
- New commit created
- Previous commit's changes removed
- History preserved (shows what happened)

**Check the file:**

```bash
cat feature.txt
```

"Feature B" is gone, but "Feature A" remains!

### Step 11: Revert Specific Commit

```bash
# View history with hashes
git log --oneline
```

**Output:**
```
abc1234 Revert "Add feature B"
def5678 Add feature B
ghi9012 Add feature A
```

**Revert "Add feature A":**

```bash
git revert ghi9012
```

**Result:** Creates a revert commit for that specific commit.

### Step 12: Revert Without Auto-Commit

```bash
# Revert but don't commit yet
git revert --no-commit HEAD

# Review changes
git status
git diff --cached

# Commit when ready
git commit -m "Revert feature with additional fixes"
```

## Understanding Reset vs Revert

### Reset (Local Changes)

```
Before:
A---B---C---D (HEAD)

After git reset --hard B:
A---B (HEAD)
(C and D are gone!)
```

**Use when:**
- Changes not pushed yet
- Working on local branch
- Want to clean up history

**Don't use when:**
- Already pushed to shared branch
- Others might have pulled your changes

### Revert (Shared Changes)

```
Before:
A---B---C---D (HEAD)

After git revert D:
A---B---C---D---D' (HEAD)
(D' undoes D)
```

**Use when:**
- Changes already pushed
- Shared branch (main, develop)
- Want to preserve history
- Need to undo but keep record

## Common Scenarios

### Scenario 1: Typo in Last Commit Message

```bash
git commit --amend -m "Corrected commit message"
```

### Scenario 2: Forgot to Add File to Last Commit

```bash
git add forgotten-file.txt
git commit --amend --no-edit
```

### Scenario 3: Completely Undo Last Commit

```bash
git reset --hard HEAD~1
```

### Scenario 4: Undo Pushed Commit

```bash
git revert HEAD
git push
```

### Scenario 5: Discard All Local Changes

```bash
# Discard working directory changes
git restore .

# Discard untracked files too
git clean -fd
```

### Scenario 6: Go Back to Specific Commit

```bash
# Find the commit hash
git log --oneline

# Reset to that commit
git reset --hard abc1234
```

## Expected Outcome

After completing this exercise:

1. Can discard working directory changes
2. Can unstage files safely
3. Understand different types of reset
4. Know when to use revert vs reset
5. Can recover from common mistakes

**Verify:**

```bash
# Clean working directory
git status

# Can view history
git log --oneline

# Understand reflog (safety net)
git reflog
```

## Safety Net: Reflog

Git keeps a log of all reference changes. You can recover "lost" commits!

```bash
# View reflog
git reflog
```

**Output:**
```
abc1234 HEAD@{0}: reset: moving to HEAD~1
def5678 HEAD@{1}: commit: Add feature
ghi9012 HEAD@{2}: commit: Initial commit
```

**Recover a "lost" commit:**

```bash
# Accidentally deleted a commit?
git reset --hard def5678

# Or create a branch from it
git branch recovered def5678
```

## Best Practices

### 1. Use Restore Over Checkout

```bash
# Modern (clear intent)
git restore file.txt
git restore --staged file.txt

# Older (confusing - does multiple things)
git checkout file.txt
git reset HEAD file.txt
```

### 2. Never Reset Pushed Commits

```bash
# Bad (if already pushed)
git reset --hard HEAD~1
git push --force

# Good (if already pushed)
git revert HEAD
git push
```

### 3. Always Check Status First

```bash
git status  # What will be affected?
git log --oneline  # Which commits?
# Then perform undo operation
```

### 4. Use Soft Reset to Recommit

```bash
# Undo commit but keep changes
git reset --soft HEAD~1

# Make better commit
git commit -m "Better organized commit"
```

### 5. Test Dangerous Operations

```bash
# Create backup branch before destructive operation
git branch backup

# Now safe to experiment
git reset --hard HEAD~5

# If needed, recover
git reset --hard backup
```

## Troubleshooting

### Problem: Lost commits after reset

**Solution:** Use reflog to find them:

```bash
git reflog
git reset --hard HEAD@{2}  # Go back to before reset
```

### Problem: Want to undo reset

```bash
# Check reflog
git reflog

# Find the commit before reset
git reset --hard HEAD@{1}
```

### Problem: Revert creates conflicts

```bash
git revert abc1234
# Conflicts occur

# Resolve conflicts
# Edit files
git add .
git revert --continue
```

### Problem: Accidentally did hard reset

**Solution:**

```bash
# Find the lost commit
git reflog

# Recover it
git reset --hard abc1234

# Or create branch from it
git branch recovery abc1234
```

### Problem: Uncommitted changes blocking checkout

```bash
# Stash changes temporarily
git stash

# Do your operation
git checkout other-branch

# Restore changes
git stash pop
```

## Bonus Challenges

### Challenge 1: Interactive Rebase

Edit last 3 commits:

```bash
git rebase -i HEAD~3

# In editor, can:
# - Reorder commits
# - Squash commits together
# - Edit commit messages
# - Drop commits
```

### Challenge 2: Undo Merge

```bash
# After a merge
git merge feature-branch

# Undo the merge
git reset --hard HEAD~1

# Or if already committed
git reset --hard ORIG_HEAD
```

### Challenge 3: Recover Deleted Branch

```bash
# Deleted branch
git branch -D feature-branch

# Find it in reflog
git reflog

# Recreate it
git branch feature-branch abc1234
```

### Challenge 4: Clean Untracked Files

```bash
# See what would be deleted
git clean -n

# Delete untracked files
git clean -f

# Delete untracked files and directories
git clean -fd

# Include ignored files
git clean -fdx
```

### Challenge 5: Cherry-Pick Specific Changes

```bash
# Apply specific commit to current branch
git cherry-pick abc1234

# Cherry-pick without committing
git cherry-pick --no-commit abc1234
```

## Real-World Applications

Professional developers use these daily:

1. **Experimentation:** Try ideas, undo if they don't work
2. **Clean History:** Organize commits before pushing
3. **Bug Fixes:** Revert problematic commits quickly
4. **Code Review:** Clean up commits before PR
5. **Hotfixes:** Undo bad deployments safely

## Quick Reference

```bash
# Discard working directory changes
git restore <file>
git restore .

# Unstage files
git restore --staged <file>

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (unstage changes)
git reset HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Undo pushed commit (safe)
git revert HEAD

# Amend last commit
git commit --amend

# View undo history
git reflog

# Clean untracked files
git clean -fd
```

## Cheat Sheet

| Situation | Command |
|-----------|---------|
| Discard file changes | `git restore file.txt` |
| Discard all changes | `git restore .` |
| Unstage file | `git restore --staged file.txt` |
| Fix last commit message | `git commit --amend` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |
| Undo last commit (discard) | `git reset --hard HEAD~1` |
| Undo pushed commit | `git revert HEAD` |
| Recover lost commit | `git reflog` then `git reset --hard <hash>` |
| Delete untracked files | `git clean -fd` |

## Next Steps

Excellent work! You now know:
- How to safely undo changes at any stage
- Difference between reset, restore, and revert
- When to use each undo method
- How to recover from mistakes with reflog

**Continue to:** [Exercise 09: Collaborative Workflow Simulation](exercise-09.md)

Practice working in a team environment with multiple developers!

---

**Great job!** You can now confidently undo any mistake in Git!
