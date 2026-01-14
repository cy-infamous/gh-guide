# Exercise 05: Fixing a Merge Conflict

## Objective

Learn how to identify, understand, and resolve merge conflicts. Understand why conflicts occur and develop confidence in handling them when collaborating with others or working on multiple branches.

**Time Estimate:** 35 minutes

**Difficulty:** Intermediate

## What You'll Learn

- What merge conflicts are and why they happen
- How to identify conflicts
- How to read conflict markers
- How to resolve conflicts manually
- How to complete a merge after resolving conflicts
- Strategies to minimize conflicts
- Using merge tools

## Prerequisites

- [ ] Completed Exercise 04: Creating and Merging Branches
- [ ] Understanding of branches and merging
- [ ] Comfortable with git add and commit

## What is a Merge Conflict?

A merge conflict occurs when:
- Two branches modify the same line in a file
- One branch modifies a file and another deletes it
- Changes in two branches can't be automatically combined

**Git can't decide which change to keep, so it asks you to choose.**

## Step-by-Step Instructions

### Step 1: Set Up for Conflict

Create a new project to practice conflicts:

```bash
mkdir conflict-practice
cd conflict-practice
git init
```

Create a file called `poem.txt`:

```bash
echo "Roses are red" > poem.txt
echo "Violets are blue" >> poem.txt
echo "Git is awesome" >> poem.txt
echo "And so are you" >> poem.txt
```

**Commit it:**

```bash
git add poem.txt
git commit -m "Initial commit: Add poem"
```

### Step 2: Create Conflicting Changes on Branch 1

```bash
# Create first feature branch
git checkout -b feature-romantic
```

**Edit `poem.txt`** (change line 3):

```
Roses are red
Violets are blue
Love is eternal
And so are you
```

**Commit:**

```bash
git add poem.txt
git commit -m "Make poem more romantic"
```

### Step 3: Create Conflicting Changes on Branch 2

```bash
# Go back to main
git checkout main

# Create second feature branch
git checkout -b feature-funny
```

**Edit `poem.txt`** (change the same line 3):

```
Roses are red
Violets are blue
Pizza is better
And so are you
```

**Commit:**

```bash
git add poem.txt
git commit -m "Make poem funnier"
```

### Step 4: Merge First Branch (No Conflict)

```bash
# Go to main
git checkout main

# Merge romantic version
git merge feature-romantic
```

**Expected output:**
```
Updating abc1234..def5678
Fast-forward
 poem.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

**No conflict yet!** The file now says "Love is eternal".

### Step 5: Attempt to Merge Second Branch (Conflict!)

```bash
# Try to merge funny version
git merge feature-funny
```

**Expected output:**
```
Auto-merging poem.txt
CONFLICT (content): Merge conflict in poem.txt
Automatic merge failed; fix conflicts and then commit the result.
```

**Congratulations!** You've created your first merge conflict!

### Step 6: Identify the Conflict

**Check status:**

```bash
git status
```

**Output:**
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   poem.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Git tells you:
- You're in the middle of a merge
- `poem.txt` has conflicts
- What to do next

### Step 7: Examine the Conflict Markers

**Open `poem.txt`:**

```bash
cat poem.txt  # Mac/Linux
type poem.txt # Windows
```

**You'll see:**

```
Roses are red
Violets are blue
<<<<<<< HEAD
Love is eternal
=======
Pizza is better
>>>>>>> feature-funny
And so are you
```

**Understanding conflict markers:**

```
<<<<<<< HEAD
[Current branch's version]
=======
[Incoming branch's version]
>>>>>>> branch-name
```

- `<<<<<<< HEAD`: Start of conflict, shows your current branch's version
- `=======`: Separator between versions
- `>>>>>>> feature-funny`: End of conflict, shows incoming branch's version

### Step 8: Resolve the Conflict

You have several options:

**Option 1: Keep current version (HEAD)**
```
Roses are red
Violets are blue
Love is eternal
And so are you
```

**Option 2: Keep incoming version (feature-funny)**
```
Roses are red
Violets are blue
Pizza is better
And so are you
```

**Option 3: Keep both**
```
Roses are red
Violets are blue
Love is eternal
Pizza is better
And so are you
```

**Option 4: Write something new**
```
Roses are red
Violets are blue
Git is powerful
And now I know it too
```

**Let's choose Option 4!** Edit `poem.txt`:

```
Roses are red
Violets are blue
Git is powerful
And now I know it too
```

**Important:** Remove ALL conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).

### Step 9: Mark as Resolved

```bash
# Stage the resolved file
git add poem.txt

# Check status
git status
```

**Output:**
```
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
        modified:   poem.txt
```

### Step 10: Complete the Merge

```bash
git commit -m "Merge feature-funny: Resolve poem conflict

Resolved conflict by choosing a new version that celebrates
learning Git instead of the romantic or funny versions."
```

**Expected output:**
```
[main abc1234] Merge feature-funny: Resolve poem conflict
```

**Verify:**

```bash
# Check the file
cat poem.txt

# Check history
git log --oneline --graph --all
```

You'll see a merge commit in the history.

### Step 11: Clean Up

```bash
# Delete the feature branches
git branch -d feature-romantic
git branch -d feature-funny

# Check final state
git status
```

## Practice with More Complex Conflicts

### Exercise: Multiple File Conflicts

Let's create a more realistic scenario:

```bash
# Start fresh
git checkout -b feature-style
```

Create `style.css`:

```css
body {
    background-color: white;
    color: black;
    font-size: 16px;
}

h1 {
    color: blue;
}
```

**Commit:**

```bash
git add style.css
git commit -m "Add base styles"
```

**Go to main and merge:**

```bash
git checkout main
git merge feature-style
```

**Create two conflicting branches:**

```bash
# Branch 1: Dark theme
git checkout -b theme-dark

# Edit style.css
echo "body { background-color: #1a1a1a; color: #ffffff; }" > style.css
echo "h1 { color: #00ff00; }" >> style.css

git add style.css
git commit -m "Add dark theme"

# Branch 2: Colorful theme
git checkout main
git checkout -b theme-colorful

echo "body { background-color: #ffebcd; color: #8b4513; }" > style.css
echo "h1 { color: #ff6347; }" >> style.css

git add style.css
git commit -m "Add colorful theme"
```

**Create conflict:**

```bash
git checkout main
git merge theme-dark    # This works
git merge theme-colorful # This conflicts!
```

**Resolve it:** Choose your preferred theme or create a new one.

```bash
# After editing style.css
git add style.css
git commit -m "Merge themes: Resolve by choosing custom theme"
```

## Expected Outcome

After completing this exercise:

1. Created and resolved merge conflicts
2. Understand conflict markers
3. Can identify files with conflicts
4. Know how to abort or complete merges
5. Comfortable resolving conflicts manually

**Verify:**

```bash
# No pending merges
git status

# Clean history
git log --oneline --graph

# All branches merged or deleted
git branch
```

## Common Conflict Scenarios

### Scenario 1: Same Line, Different Changes

**Most common conflict type**

```
<<<<<<< HEAD
const API_URL = "https://api.production.com";
=======
const API_URL = "https://api.staging.com";
>>>>>>> feature-branch
```

**Resolution:** Choose correct environment or make configurable.

### Scenario 2: One Side Deleted, Other Modified

```
<<<<<<< HEAD
[Content deleted]
=======
function calculateTotal() {
    return price * quantity;
}
>>>>>>> feature-branch
```

**Resolution:** Decide if function is needed.

### Scenario 3: Both Sides Added Different Content

```
<<<<<<< HEAD
import { ComponentA } from './ComponentA';
=======
import { ComponentB } from './ComponentB';
>>>>>>> feature-branch
```

**Resolution:** Often keep both imports.

### Scenario 4: Multiple Conflicts in One File

```
<<<<<<< HEAD
const version = "1.0.0";
=======
const version = "2.0.0";
>>>>>>> feature-branch

// ... more code ...

<<<<<<< HEAD
function oldMethod() { }
=======
function newMethod() { }
>>>>>>> feature-branch
```

**Resolution:** Resolve each conflict individually.

## Strategies to Minimize Conflicts

### 1. Pull Frequently

```bash
# Before starting work
git pull

# Before merging
git checkout main
git pull
git merge feature-branch
```

### 2. Keep Branches Short-Lived

- Merge within days, not weeks
- Smaller changes = fewer conflicts

### 3. Communicate with Team

- Tell team what you're working on
- Coordinate on shared files

### 4. Divide Work by Files

- Work on different files when possible
- Split large files into modules

### 5. Use Feature Toggles

Instead of long-lived branches, use feature flags:

```javascript
if (FEATURE_NEW_UI) {
    // New code
} else {
    // Old code
}
```

## Troubleshooting

### Problem: Confused by conflict markers

**Solution:** Remember the pattern:

```
<<<<<<< HEAD (YOUR current changes)
Your version
======= (SEPARATOR)
Their version
>>>>>>> branch-name (THEIR changes)
```

### Problem: Accidentally deleted too much

**Solution:** Abort and start over:

```bash
git merge --abort
git merge feature-branch  # Try again
```

### Problem: Can't find conflicts

**Solution:**

```bash
# List conflicted files
git diff --name-only --diff-filter=U

# Or search for markers
grep -r "<<<<<<< HEAD" .
```

### Problem: Resolved but git won't commit

**Error:** "You have not concluded your merge"

**Solution:** Make sure you staged the files:

```bash
git add .
git commit
```

### Problem: Conflict in binary file

**Example:** Images, PDFs

**Solution:** Choose one version:

```bash
# Keep yours
git checkout --ours image.png

# Keep theirs
git checkout --theirs image.png

git add image.png
git commit
```

### Problem: Too many conflicts, want to start over

```bash
# Abort merge
git merge --abort

# Or reset to before merge
git reset --hard HEAD
```

## Using Merge Tools

### VS Code

VS Code has built-in merge conflict resolution:

1. Open conflicted file
2. See conflict markers highlighted
3. Click options:
   - "Accept Current Change"
   - "Accept Incoming Change"
   - "Accept Both Changes"
   - "Compare Changes"

### Command Line Tools

```bash
# Set up VS Code as merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Use it
git mergetool
```

**Other tools:**
- `vimdiff`
- `meld`
- `kdiff3`
- `p4merge`

## Bonus Challenges

### Challenge 1: Three-Way Conflict

Create a conflict involving three branches:

```bash
git checkout main
git checkout -b feature-A
echo "Version A" > file.txt
git add file.txt
git commit -m "Add version A"

git checkout main
git checkout -b feature-B
echo "Version B" > file.txt
git add file.txt
git commit -m "Add version B"

git checkout main
git merge feature-A
git merge feature-B  # Conflict!
```

### Challenge 2: Conflict with Multiple Files

```bash
# Create files
echo "File 1 content" > file1.txt
echo "File 2 content" > file2.txt
git add .
git commit -m "Add files"

# Branch 1
git checkout -b branch-1
echo "Branch 1 change" > file1.txt
echo "Branch 1 change" > file2.txt
git add .
git commit -m "Changes on branch 1"

# Branch 2
git checkout main
git checkout -b branch-2
echo "Branch 2 change" > file1.txt
echo "Branch 2 change" > file2.txt
git add .
git commit -m "Changes on branch 2"

# Merge and resolve both files
git checkout main
git merge branch-1
git merge branch-2  # Conflicts in both files!
```

### Challenge 3: Practice Aborting

```bash
# Create conflict
git merge conflicting-branch

# Examine it
git status
cat conflicted-file.txt

# Decide it's too complex, abort
git merge --abort

# Clean state restored
git status
```

### Challenge 4: Keep Both Sides

Practice merging both versions creatively:

```bash
# After creating conflict, edit to keep both:
<<<<<<< HEAD
function calculateA() { return a; }
=======
function calculateB() { return b; }
>>>>>>> branch

# Resolve to:
function calculateA() { return a; }
function calculateB() { return b; }
```

### Challenge 5: Partial File Acceptance

Use `git checkout` to accept entire files:

```bash
# Keep your version of specific file
git checkout --ours README.md

# Keep their version of specific file
git checkout --theirs style.css

# Still need to add and commit
git add .
git commit
```

## Real-World Applications

Developers face conflicts when:

1. **Team Collaboration:** Multiple people edit same files
2. **Long-lived Branches:** Feature branches get out of sync
3. **Hotfixes:** Emergency fixes conflict with ongoing work
4. **Rebasing:** Replaying commits creates conflicts
5. **Reverting:** Undoing changes conflicts with recent work

## Quick Reference

```bash
# During conflict
git status                    # See conflicted files
git diff                      # See conflicts
git merge --abort             # Cancel merge

# Resolving
# 1. Edit files, remove markers
# 2. git add <file>
# 3. git commit

# Helpful commands
git checkout --ours <file>    # Keep your version
git checkout --theirs <file>  # Keep their version
git mergetool                 # Open merge tool

# After resolution
git add <resolved-files>
git commit -m "Resolve merge conflicts"
```

## Next Steps

Excellent work! You now know:
- What causes merge conflicts
- How to read conflict markers
- How to resolve conflicts manually
- When to abort vs resolve
- Tools to help with conflicts

**Continue to:** [Exercise 06: Making a Pull Request](exercise-06.md)

Learn the professional workflow for contributing to projects!

---

**Great job!** Conflicts are no longer scary. You're ready for real collaboration!
