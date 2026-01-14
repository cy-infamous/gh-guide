# Module 3: Branches & Merging

## Learning Objectives

By the end of this module, you will be able to:
- Explain what branches are and why they're important
- Create and list branches
- Switch between branches
- Make commits on different branches
- Merge branches together
- Resolve merge conflicts
- Follow best practices for branching workflows

---

## 1. What Are Branches?

### The Concept

Think of a **branch** as a separate timeline for your project. It lets you work on new features or experiments without affecting your main code.

### Real-World Analogy

Imagine you're writing a book:

```
Main Story (main branch)
├── Chapter 1 ✓
├── Chapter 2 ✓
└── Chapter 3 ✓

You want to try two different endings:

Main Story              Happy Ending Branch      Twist Ending Branch
├── Chapter 1 ✓        ├── Chapter 1 ✓          ├── Chapter 1 ✓
├── Chapter 2 ✓        ├── Chapter 2 ✓          ├── Chapter 2 ✓
├── Chapter 3 ✓        ├── Chapter 3 ✓          ├── Chapter 3 ✓
│                      ├── Chapter 4 (happy)    └── Chapter 4 (twist)
│                      └── Chapter 5 (happy)
│
└── Pick the best ending and merge it into the main story!
```

### Visual Representation

```
Time ────────────────────────────────────>

main:     A─────B─────C─────D─────E
                      │
                      └─F─────G    ← feature branch
```

- `A, B, C, D, E` are commits on the main branch
- At commit `C`, we created a new branch
- `F, G` are commits on the feature branch
- Both branches exist simultaneously!

---

## 2. Why Use Branches?

### Benefits

1. **Safety**: Your main code stays stable while you experiment
2. **Organization**: Different features in different branches
3. **Collaboration**: Multiple people can work without conflicts
4. **Testing**: Test new features before adding to main code
5. **Flexibility**: Easy to switch between tasks

### Real Development Scenarios

**Scenario 1: Adding a New Feature**
```
main branch: Stable, working code (always deployable)
feature-login branch: Working on new login system
```

You can develop the login feature without breaking the stable version.

**Scenario 2: Bug Fix**
```
main branch: Live website with a bug
hotfix-payment branch: Fixing payment bug urgently
```

Fix the critical bug while other work continues.

**Scenario 3: Team Collaboration**
```
main branch: Production code
alice-profile branch: Alice working on user profiles
bob-search branch: Bob working on search feature
```

No one steps on each other's toes!

---

## 3. Understanding the Default Branch

### What is 'main'?

When you initialize a repository, Git creates a default branch. This is usually called:
- `main` (modern standard)
- `master` (older standard)

```
git init

Creates:
main
└── (your first commit will go here)
```

The **main branch** is typically:
- The "official" version of your project
- The most stable code
- What gets deployed to production

---

## 4. git branch - Working with Branches

### Listing Branches

```bash
git branch
```

**Output:**
```
* main
```

The `*` indicates your current branch.

### Creating a New Branch

```bash
git branch feature-navbar
```

This creates a new branch but **doesn't switch to it**.

**Visual:**
```
Before:                         After:
main                            main
└── A─B─C                      └── A─B─C
                                    ↑
                                    feature-navbar
                                    (both point to same commit C)
```

Check your branches now:

```bash
git branch
```

**Output:**
```
  feature-navbar
* main
```

You're still on `main` (note the `*`).

### Creating AND Switching (Shortcut)

```bash
git checkout -b feature-navbar
```

Or with the newer syntax:

```bash
git switch -c feature-navbar
```

Both commands:
1. Create the branch
2. Switch to it immediately

### Deleting a Branch

After you're done with a branch:

```bash
git branch -d feature-navbar
```

**Note:** You can't delete the branch you're currently on. Switch first!

```bash
git switch main                # Switch away first
git branch -d feature-navbar   # Now delete it
```

Force delete (if unmerged changes):

```bash
git branch -D feature-navbar
```

---

## 5. git checkout / git switch - Moving Between Branches

### The Older Way: checkout

```bash
git checkout main
git checkout feature-navbar
```

### The Newer Way: switch

```bash
git switch main
git switch feature-navbar
```

**Recommendation**: Use `git switch` - it's clearer and less confusing (checkout does many things).

### What Happens When You Switch?

```
You're on main:                 Switch to feature:
Working Directory:              Working Directory:
├── index.html (v1)            ├── index.html (v2)
├── style.css                   ├── style.css
└── app.js                      ├── app.js
                                └── new-feature.js

Git updates your files automatically!
```

### Important Rules

1. **Commit or stash changes first**

```bash
# This will ERROR if you have uncommitted changes:
git switch feature-navbar

# Solution 1: Commit first
git add .
git commit -m "Work in progress"
git switch feature-navbar

# Solution 2: Stash (temporary save)
git stash
git switch feature-navbar
git stash pop    # Restore later
```

2. **The files in your directory change**

When you switch branches, Git physically changes the files in your working directory. Don't panic - your work is safe on the other branch!

---

## 6. Making Commits on Different Branches

### Practical Example

Let's build a website with two features.

**Step 1: Start with main branch**

```bash
mkdir my-website
cd my-website
git init
echo "<h1>Welcome</h1>" > index.html
git add index.html
git commit -m "Initial website"
```

**Current state:**
```
main: A (Initial website)
```

**Step 2: Create a branch for header feature**

```bash
git switch -c feature-header
echo "<header>My Site</header>" >> index.html
git add index.html
git commit -m "Add header"
```

**Current state:**
```
main:           A
                │
feature-header: A─B (Add header)
```

**Step 3: Switch back and create footer branch**

```bash
git switch main                        # Back to original
git switch -c feature-footer           # New branch from main
echo "<footer>© 2024</footer>" >> index.html
git add index.html
git commit -m "Add footer"
```

**Current state:**
```
main:           A
                ├─B (feature-header: Add header)
                └─C (feature-footer: Add footer)
```

**Step 4: Check what's in each branch**

```bash
# On feature-header
git switch feature-header
cat index.html
```
**Output:**
```html
<h1>Welcome</h1>
<header>My Site</header>
```

```bash
# On feature-footer
git switch feature-footer
cat index.html
```
**Output:**
```html
<h1>Welcome</h1>
<footer>© 2024</footer>
```

Notice: Each branch has different content!

---

## 7. git merge - Combining Branches

### What is Merging?

**Merging** takes the changes from one branch and combines them into another.

```
Before merge:                   After merge:

main:     A─────B               main:     A─────B─────D (merge commit)
                │                                     ╱
feature:        └─C                       feature:  C
```

### Types of Merges

#### Type 1: Fast-Forward Merge

When the main branch hasn't changed:

```
Before:                         After:
main:     A─B                   main:     A─B─C─D
          │                               (feature merged)
feature:  └─C─D
```

Git just "fast-forwards" main to point to the latest commit.

#### Type 2: Three-Way Merge

When both branches have new commits:

```
Before:                         After:
main:     A─B─D                 main:     A─B─D─M
          │                                   │╱
feature:  └─C                   feature:      C
```

Git creates a new "merge commit" (M) that combines both changes.

### How to Merge

**Step 1: Switch to the branch you want to merge INTO**

```bash
git switch main
```

**Think**: "I'm on main, and I want to bring changes from feature-header into here"

**Step 2: Merge the other branch**

```bash
git merge feature-header
```

**Output (Fast-forward):**
```
Updating a1b2c3d..e4f5g6h
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

**Output (Three-way merge):**
```
Merge made by the 'recursive' strategy.
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

### Complete Merge Example

```bash
# Start on main
git switch main

# Merge the header feature
git merge feature-header
# Success! Header is now in main

# Merge the footer feature
git merge feature-footer
# Success! Footer is now in main

# Check the result
cat index.html
```

**Output:**
```html
<h1>Welcome</h1>
<header>My Site</header>
<footer>© 2024</footer>
```

Both features are now combined in main!

---

## 8. Handling Merge Conflicts

### What is a Merge Conflict?

A **conflict** happens when Git can't automatically combine changes because the same part of a file was modified differently in both branches.

```
main branch:                    feature branch:
<h1>Welcome to My Site</h1>    <h1>Welcome to Our Site</h1>
                                        ↓
                                Same line, different changes!
                                  CONFLICT!
```

### When Do Conflicts Happen?

```
Common scenarios:

✓ NO CONFLICT: Different files modified
  main: changed index.html
  feature: changed style.css

✓ NO CONFLICT: Different parts of same file
  main: changed line 5
  feature: changed line 20

✗ CONFLICT: Same lines in same file
  main: changed line 10
  feature: changed line 10
```

### Creating a Conflict (Educational Example)

**Step 1: Setup**

```bash
git init
echo "Line 1" > file.txt
git add file.txt
git commit -m "Initial commit"
```

**Step 2: Make change on main**

```bash
echo "Line 2 from main" >> file.txt
git add file.txt
git commit -m "Add line from main"
```

**Step 3: Go back and make conflicting change**

```bash
git checkout HEAD~1              # Go back one commit
git switch -c feature            # Create branch from old commit
echo "Line 2 from feature" >> file.txt
git add file.txt
git commit -m "Add line from feature"
```

**Current state:**
```
main:     A─B (Line 2 from main)
          │
feature:  └─C (Line 2 from feature)
```

**Step 4: Try to merge**

```bash
git switch main
git merge feature
```

**Output:**
```
Auto-merging file.txt
CONFLICT (content): Merge conflict in file.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Understanding Conflict Markers

Open the conflicted file:

```bash
cat file.txt
```

**What you'll see:**
```
Line 1
<<<<<<< HEAD
Line 2 from main
=======
Line 2 from feature
>>>>>>> feature
```

**Breaking it down:**

```
Line 1                          ← No conflict here

<<<<<<< HEAD                    ← Start of conflict
Line 2 from main                ← Version from current branch (main)
=======                         ← Separator
Line 2 from feature             ← Version from merging branch (feature)
>>>>>>> feature                 ← End of conflict
```

### Resolving the Conflict

**Option 1: Keep main's version**

```
Line 1
Line 2 from main
```

**Option 2: Keep feature's version**

```
Line 1
Line 2 from feature
```

**Option 3: Keep both**

```
Line 1
Line 2 from main
Line 2 from feature
```

**Option 4: Write something new**

```
Line 1
Line 2 - combined version
```

### Step-by-Step Resolution

**Step 1: Open the file in your editor**

```bash
code file.txt    # or nano, vim, etc.
```

**Step 2: Edit the file to resolve conflicts**

Remove the conflict markers and keep what you want:

```
Line 1
Line 2 - combined version
```

**Step 3: Stage the resolved file**

```bash
git add file.txt
```

**Step 4: Complete the merge**

```bash
git commit -m "Merge feature branch, resolve conflicts"
```

Or simply:

```bash
git commit    # Git will provide a default merge message
```

**Step 5: Verify**

```bash
git log --oneline --graph
```

**Output:**
```
*   a1b2c3d (HEAD -> main) Merge feature branch
|\
| * e4f5g6h (feature) Add line from feature
* | h7i8j9k Add line from main
|/
* k0l1m2n Initial commit
```

### Aborting a Merge

If you want to give up and start over:

```bash
git merge --abort
```

This returns everything to the state before the merge.

---

## 9. Practical Conflict Example

Let's work through a realistic scenario.

### Scenario: Two People Edit the Same File

**Setup:**

```bash
mkdir team-project
cd team-project
git init

cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Team Project</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
EOF

git add index.html
git commit -m "Initial HTML"
```

**Alice's Work (main branch):**

```bash
# Alice improves the title
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Our Amazing Team Project</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
EOF

git add index.html
git commit -m "Improve page title"
```

**Bob's Work (feature branch):**

```bash
# Go back to original
git checkout HEAD~1
git switch -c bob-feature

# Bob also changes the title
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Team Project - Home</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
EOF

git add index.html
git commit -m "Add Home to title"
```

**Merge Conflict:**

```bash
git switch main
git merge bob-feature
```

**Conflict in index.html:**

```html
<!DOCTYPE html>
<html>
<head>
<<<<<<< HEAD
    <title>Our Amazing Team Project</title>
=======
    <title>Team Project - Home</title>
>>>>>>> bob-feature
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

**Resolution:**

Combine both ideas:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Our Amazing Team Project - Home</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

**Complete the merge:**

```bash
git add index.html
git commit -m "Merge bob-feature: combine title improvements"
```

---

## 10. Best Practices for Branching

### Naming Conventions

Use descriptive, lowercase names with hyphens:

```
Good:
✓ feature-user-authentication
✓ bugfix-payment-error
✓ hotfix-security-patch
✓ refactor-database-queries

Bad:
✗ stuff
✗ test
✗ branch1
✗ MyNewFeature (avoid camelCase)
```

### Branch Prefixes

Organize with prefixes:

```
feature/    - New features
    feature/login
    feature/search
    feature/notifications

bugfix/     - Bug fixes
    bugfix/checkout-error
    bugfix/broken-link

hotfix/     - Urgent production fixes
    hotfix/security-vulnerability

refactor/   - Code improvements (no new features)
    refactor/cleanup-api
```

### Keep Branches Small

```
Good:
feature-add-login-button
├── 3 files changed
└── 2 commits

Bad:
feature-complete-redesign
├── 47 files changed
└── 23 commits

Break it into:
├── feature-new-header
├── feature-new-sidebar
└── feature-new-footer
```

### Merge or Delete Often

```
Don't:
✗ Keep 20 old branches around
✗ Let branches get too far behind main

Do:
✓ Merge when feature is complete
✓ Delete merged branches
✓ Keep branches up-to-date with main
```

### The Golden Rule

```
main branch should ALWAYS be deployable!

✓ Only merge tested, working code
✓ Keep main stable
✓ Do risky experiments in branches
```

---

## 11. Common Workflow: Feature Branches

### The Feature Branch Workflow

This is the most common workflow in real projects.

```
Step 1: Create branch from main
Step 2: Work on feature
Step 3: Merge back to main
Step 4: Delete branch
```

### Complete Example

**Step 1: Start on main, pull latest**

```bash
git switch main
git pull    # Get latest changes from team
```

**Step 2: Create feature branch**

```bash
git switch -c feature-user-profile
```

**Step 3: Work on feature**

```bash
# Create new file
echo "User Profile Page" > profile.html
git add profile.html
git commit -m "Add profile page structure"

# Add more changes
echo "Profile styles" > profile.css
git add profile.css
git commit -m "Add profile styles"
```

**Step 4: Test your feature**

```bash
# Run tests, check in browser, etc.
```

**Step 5: Update from main (optional but recommended)**

```bash
git switch main
git pull
git switch feature-user-profile
git merge main    # Bring in any new changes from main
```

**Step 6: Merge feature to main**

```bash
git switch main
git merge feature-user-profile
```

**Step 7: Push to GitHub**

```bash
git push
```

**Step 8: Clean up**

```bash
git branch -d feature-user-profile    # Delete local branch
```

### Visualization

```
Time ──────────────────────────────────────────>

main:     A───B───────────────E───F
              │                 ╱
feature:      └───C───D───────┘
                 ↑           ↑
              Work here    Merge back
```

---

## 12. Advanced: Visualizing Branch History

### Using git log with graph

```bash
git log --graph --oneline --all
```

**Example output:**
```
*   d1e2f3g (HEAD -> main) Merge feature-profile
|\
| * a4b5c6d (feature-profile) Add profile styles
| * e7f8g9h Add profile page
|/
* h1i2j3k (origin/main) Update README
* k4l5m6n Initial commit
```

### Understanding the Graph

```
*   ← Merge commit
|\
| * ← Commits on feature branch
| *
|/  ← Branch rejoins main
*   ← Commits on main
*
```

### Aliases for Better Visualization

Add to your `~/.gitconfig`:

```bash
git config --global alias.tree "log --graph --oneline --all --decorate"
```

Now you can use:

```bash
git tree
```

---

## Common Mistakes & Troubleshooting

### Mistake 1: Forgot Which Branch You're On

**Problem:**
```bash
# Made changes on main instead of feature branch!
```

**Solution:**
```bash
# Check current branch
git branch

# If you haven't committed:
git stash                        # Save changes temporarily
git switch feature-branch        # Switch to correct branch
git stash pop                    # Restore changes
```

### Mistake 2: Can't Switch Branches

**Error:**
```
error: Your local changes to the following files would be overwritten by checkout:
    index.html
Please commit your changes or stash them before you switch branches.
```

**Solution:**
```bash
# Option 1: Commit your changes
git add .
git commit -m "Work in progress"

# Option 2: Stash (temporary save)
git stash
git switch other-branch
# Later: git stash pop
```

### Mistake 3: Merged Wrong Branch

**Problem:**
```bash
git switch main
git merge experimental-branch    # Oops! This wasn't ready!
```

**Solution:**
```bash
# Undo the merge (if you haven't pushed)
git reset --hard HEAD~1

# Or: Revert the merge (safer if you pushed)
git revert -m 1 HEAD
```

### Mistake 4: Conflicts Are Scary

**Problem:** You see conflict markers and panic.

**Solution:**
```bash
# Take a breath! Conflicts are normal.

# 1. See which files have conflicts
git status

# 2. Open each file, look for <<<<<<< markers
# 3. Edit to fix
# 4. Remove the markers
# 5. git add <file>
# 6. git commit

# If it's too complex:
git merge --abort    # Start over
```

### Mistake 5: Deleted Branch Too Soon

**Problem:**
```bash
git branch -d feature-login
# Oops! I needed that!
```

**Solution:**
```bash
# Find the commit hash
git reflog

# Output:
# a1b2c3d HEAD@{0}: checkout: moving from feature-login to main
# e4f5g6h HEAD@{1}: commit: Add login feature

# Recreate the branch
git branch feature-login e4f5g6h
```

---

## Hands-On Exercises

### Exercise 1: Basic Branching

1. Create a new repository
2. Make an initial commit with a README
3. Create a branch called `feature-about`
4. Switch to the branch
5. Add an `about.txt` file
6. Commit the change
7. Switch back to main
8. Merge the feature branch
9. Delete the feature branch

**Success criteria:** Your about.txt file is in main, and the feature branch is gone.

### Exercise 2: Multiple Branches

1. Start with a simple HTML file on main
2. Create `feature-header` branch, add a header
3. Create `feature-footer` branch (from main), add a footer
4. Merge both branches into main
5. Verify the HTML has both header and footer

### Exercise 3: Create and Resolve a Conflict

1. Create a file with a title on main
2. Create a branch and change the title
3. Go back to main and change the title differently
4. Try to merge - you should get a conflict!
5. Resolve the conflict by combining both ideas
6. Complete the merge

**Success criteria:** You successfully resolved a real merge conflict!

### Exercise 4: Feature Branch Workflow

Simulate a real workflow:

1. Start on main with a simple project
2. Create `feature-dark-mode` branch
3. Make 2-3 commits adding dark mode
4. Switch to main, make a different change
5. Merge feature-dark-mode into main
6. Handle any conflicts
7. Clean up by deleting the feature branch

### Exercise 5: Visualize Your History

1. Create several branches and commits
2. Merge them in different ways
3. Use `git log --graph --oneline --all` to visualize
4. Take a screenshot of your branch graph

---

## Quick Reference

### Branch Commands

```bash
# Create
git branch <branch-name>           # Create branch
git switch -c <branch-name>        # Create and switch

# List
git branch                         # List local branches
git branch -a                      # List all branches

# Switch
git switch <branch-name>           # Switch to branch
git checkout <branch-name>         # Older syntax

# Delete
git branch -d <branch-name>        # Delete (safe)
git branch -D <branch-name>        # Force delete

# Merge
git merge <branch-name>            # Merge into current branch
git merge --abort                  # Cancel merge
```

### Conflict Resolution

```bash
# During conflict
git status                         # See conflicted files
git merge --abort                  # Give up, start over

# After fixing conflicts
git add <file>                     # Stage resolved file
git commit                         # Complete merge
```

### Visualization

```bash
git log --graph --oneline          # Visual branch history
git log --graph --oneline --all    # Include all branches
```

---

## Summary

In this module, you learned:

- **Branches** let you work on multiple features simultaneously
- **git branch** creates and lists branches
- **git switch/checkout** moves between branches
- **git merge** combines branches
- **Merge conflicts** happen when the same code is changed differently
- **Resolving conflicts** involves editing files and choosing the correct version
- **Best practices** include descriptive names, small branches, and keeping main stable

### Key Concepts

```
Branch:       Independent line of development
Merge:        Combining branches
Conflict:     When Git can't auto-merge
Feature Branch: Branch for a single feature
main:         The primary, stable branch
```

### What's Next?

In **Module 4: Collaboration**, you'll learn:
- Pull Requests (PRs)
- Code review process
- Forking repositories
- Contributing to open source
- Team workflows

---

## Additional Resources

- [Git Branching - Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Visualizing Git Concepts](https://learngitbranching.js.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Atlassian Git Branching Tutorial](https://www.atlassian.com/git/tutorials/using-branches)

---

**Remember**: Branching is one of Git's most powerful features. Don't be afraid to create branches - they're cheap and easy to delete. Experiment freely!
