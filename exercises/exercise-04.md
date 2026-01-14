# Exercise 04: Creating and Merging Branches

## Objective

Master Git branching to work on multiple features simultaneously without affecting the main codebase. Learn to create, switch between, merge, and delete branches effectively.

**Time Estimate:** 30 minutes

**Difficulty:** Intermediate

## What You'll Learn

- What branches are and why they're important
- How to create and switch between branches
- How to merge branches
- How to delete branches after merging
- Best practices for branch naming
- Fast-forward vs three-way merges
- Working on multiple features in parallel

## Prerequisites

- [ ] Completed Exercise 03: Pushing to GitHub
- [ ] Understanding of commits and git history
- [ ] Repository connected to GitHub

## Step-by-Step Instructions

### Step 1: Understand Your Current Branch

Check which branch you're on:

```bash
cd recipe-website  # Navigate to your project

git branch
```

**Expected output:**
```
* main
```

The `*` shows your current branch.

**View all branches (including remote):**

```bash
git branch -a
```

**Expected output:**
```
* main
  remotes/origin/main
```

### Step 2: Create Your First Feature Branch

Let's add a navigation menu as a new feature.

```bash
# Create a new branch
git branch feature-navigation

# Verify it was created
git branch
```

**Expected output:**
```
  feature-navigation
* main
```

**Notice:** You're still on `main` (indicated by `*`).

### Step 3: Switch to the New Branch

```bash
git checkout feature-navigation

# Or use the newer command
git switch feature-navigation
```

**Expected output:**
```
Switched to branch 'feature-navigation'
```

**Verify:**
```bash
git branch
```

**Output:**
```
* feature-navigation
  main
```

**Pro tip:** Create and switch in one command:

```bash
git checkout -b feature-navigation
# OR
git switch -c feature-navigation
```

### Step 4: Make Changes on the Feature Branch

Add a navigation menu to `index.html` (add after opening `<body>` tag):

```html
<body>
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#recipes">Recipes</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <h1>My Recipe Collection</h1>
    <!-- rest of your content -->
```

**Style the navigation** in `styles.css`:

```css
/* Add at the top of your CSS file */
nav {
    background-color: #333;
    padding: 10px 0;
    margin: -20px -20px 20px -20px;
}

nav ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
    gap: 30px;
}

nav li {
    margin: 0;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 10px 15px;
    display: block;
    transition: background-color 0.3s;
}

nav a:hover {
    background-color: #555;
    border-radius: 5px;
}
```

### Step 5: Commit Changes on the Feature Branch

```bash
git status

git add index.html styles.css

git commit -m "Add navigation menu

- Created responsive navigation bar
- Added links for Home, Recipes, About, Contact
- Styled with dark theme and hover effects"
```

**Check your history:**

```bash
git log --oneline --graph --all
```

You'll see the branch structure visually.

### Step 6: Switch Back to Main Branch

```bash
git checkout main
# OR
git switch main
```

**Important:** Open `index.html` - the navigation is gone! That's because the changes only exist on the feature branch.

```bash
git log --oneline
```

You won't see the navigation commit here either.

### Step 7: Merge the Feature Branch into Main

```bash
# Make sure you're on main
git branch

# Merge the feature branch
git merge feature-navigation
```

**Expected output:**
```
Updating abc1234..def5678
Fast-forward
 index.html  | 8 ++++++++
 styles.css  | 23 +++++++++++++++++++++++
 2 files changed, 31 insertions(+)
```

**Verify the merge:**

```bash
# Check the files
cat index.html  # Navigation should be back!

# Check the log
git log --oneline
```

The navigation commit is now in main's history.

### Step 8: Delete the Merged Branch

Once merged, the feature branch is no longer needed:

```bash
git branch -d feature-navigation
```

**Expected output:**
```
Deleted branch feature-navigation (was def5678).
```

**Verify:**
```bash
git branch
```

Only `main` should remain.

**Important:** `-d` is safe deletion (only deletes if merged). Use `-D` to force delete unmerged branches.

### Step 9: Create Another Feature Branch

Let's add a contact section:

```bash
# Create and switch in one command
git checkout -b feature-contact-section
```

**Add contact section** to `index.html` (before footer):

```html
    <section id="contact">
        <h2>Contact Us</h2>
        <p>Have a recipe to share or a question?</p>
        <p>Email: recipes@example.com</p>
        <p>Follow us on social media: @recipewebsite</p>
    </section>
```

**Style it** in `styles.css`:

```css
#contact {
    background-color: #e8f5e9;
    padding: 30px;
    border-radius: 8px;
    margin: 30px 0;
    text-align: center;
}

#contact h2 {
    color: #2e7d32;
    margin-bottom: 15px;
}

#contact p {
    margin: 10px 0;
    color: #555;
}
```

**Commit the changes:**

```bash
git add index.html styles.css
git commit -m "Add contact section with email and social media links"
```

### Step 10: Push Feature Branch to GitHub

You can push feature branches to GitHub:

```bash
git push -u origin feature-contact-section
```

**On GitHub:**
1. Go to your repository
2. You'll see a message about the new branch
3. Click "Compare & pull request" (we'll do this in a later exercise)

For now, just observe that the branch exists on GitHub.

### Step 11: Work on Multiple Branches

Let's simulate working on two features at once.

**Create another feature:**

```bash
# Switch back to main first
git checkout main

# Create new branch for about section
git checkout -b feature-about-section
```

**Add about section** to `index.html`:

```html
    <section id="about">
        <h2>About This Site</h2>
        <p>Welcome to my recipe collection! This site is dedicated to sharing delicious, easy-to-follow recipes.</p>
        <p>All recipes are tested and loved by family and friends.</p>
    </section>
```

**Commit:**

```bash
git add index.html
git commit -m "Add about section with site description"
```

**Now you have two active feature branches:**

```bash
git branch
```

**Output:**
```
* feature-about-section
  feature-contact-section
  main
```

### Step 12: Merge Both Features

```bash
# Switch to main
git checkout main

# Merge contact section
git merge feature-contact-section

# Merge about section
git merge feature-about-section

# Delete both branches
git branch -d feature-contact-section
git branch -d feature-about-section
```

### Step 13: Push All Changes to GitHub

```bash
git push
```

**Verify on GitHub:** All changes should be visible.

## Expected Outcome

After completing this exercise:

1. Created multiple feature branches
2. Made commits on different branches
3. Merged branches into main
4. Deleted merged branches
5. Pushed branches to GitHub
6. Understand branch workflow

**Verify:**

```bash
# Only main branch locally
git branch

# Clean working directory
git status

# All commits in history
git log --oneline --graph

# Synced with GitHub
git push
```

## Understanding Branches

### What Are Branches?

Branches are parallel versions of your code. Think of them as:

- Alternate timelines for your project
- Isolated workspaces
- Ways to experiment safely
- Tools for organizing work

### Why Use Branches?

1. **Isolation:** Work without affecting main code
2. **Experimentation:** Try ideas safely
3. **Parallel Work:** Multiple features simultaneously
4. **Organization:** Separate concerns clearly
5. **Collaboration:** Team members work independently

### Branch Workflow

```
main:       A---B---C-------G---H
                 \         /
feature:          D---E---F
```

- A, B, C: Commits on main
- D, E, F: Commits on feature branch
- G: Merge commit (combines feature into main)
- H: New commit on main

### Types of Merges

**Fast-Forward Merge:**
```
Before:
main:     A---B---C
               \
feature:        D---E

After:
main:     A---B---C---D---E
```

No divergence, just moves pointer forward.

**Three-Way Merge:**
```
Before:
main:     A---B---C---F
               \
feature:        D---E

After:
main:     A---B---C---F---G
               \           /
feature:        D---E-----/
```

Creates merge commit when branches diverged.

## Best Practices

### Branch Naming Conventions

**Good names:**
```
feature-user-authentication
feature-payment-integration
bugfix-login-error
bugfix-typo-in-header
hotfix-security-vulnerability
experiment-new-ui
```

**Pattern:** `type-description-in-kebab-case`

**Types:**
- `feature-` - New features
- `bugfix-` - Bug fixes
- `hotfix-` - Urgent production fixes
- `experiment-` - Experimental changes
- `refactor-` - Code improvements

**Bad names:**
```
test
stuff
new-branch
branch1
```

### When to Create Branches

**Create a branch for:**
- Each new feature
- Each bug fix
- Experiments
- Major refactoring
- Documentation updates

**Don't create branches for:**
- Tiny typo fixes (commit to main)
- Emergency hotfixes (sometimes, depending on team policy)

### Branching Strategy

**Small Projects:**
```
main (production-ready code)
  └── feature branches (one per feature)
```

**Larger Projects:**
```
main (production)
  ├── develop (integration)
  │     ├── feature-A
  │     ├── feature-B
  │     └── bugfix-C
  └── hotfix (urgent fixes)
```

## Troubleshooting

### Problem: "Already on branch"

**Message:**
```
Already on 'feature-navigation'
```

**Solution:** You tried to switch to the branch you're already on. Not a problem, just informational.

### Problem: "Error: pathspec 'branch-name' did not match"

**Solution:** Branch doesn't exist. Create it first:

```bash
git branch feature-name
git checkout feature-name
```

### Problem: Can't switch branches with uncommitted changes

**Error:**
```
error: Your local changes to the following files would be overwritten by checkout:
    index.html
Please commit your changes or stash them before you switch branches.
```

**Solution 1: Commit changes**
```bash
git add .
git commit -m "Work in progress"
git checkout other-branch
```

**Solution 2: Stash changes** (advanced)
```bash
git stash
git checkout other-branch
# Later: git stash pop
```

### Problem: Deleted branch by mistake

**Solution:** Recover it if you know the commit hash:

```bash
# Find the commit
git reflog

# Recreate branch
git branch feature-name <commit-hash>
```

### Problem: Want to rename a branch

```bash
# Rename current branch
git branch -m new-name

# Rename different branch
git branch -m old-name new-name
```

### Problem: Forgot which branch I'm on

```bash
# Simple check
git branch

# Or in status
git status
```

## Bonus Challenges

### Challenge 1: Create a Feature with Multiple Commits

```bash
git checkout -b feature-recipes-page

# Make first commit
echo "<h2>New Recipe Category</h2>" >> index.html
git add index.html
git commit -m "Add recipe category heading"

# Make second commit
echo "color: blue;" >> styles.css
git add styles.css
git commit -m "Style recipe categories"

# Make third commit
echo "## Categories" >> README.md
git add README.md
git commit -m "Document recipe categories in README"

# Merge everything
git checkout main
git merge feature-recipes-page
git branch -d feature-recipes-page
```

### Challenge 2: Visualize Branch History

```bash
# Beautiful graph view
git log --graph --oneline --all --decorate

# Create an alias for this
git config --global alias.tree "log --graph --oneline --all --decorate"

# Now use it
git tree
```

### Challenge 3: Compare Branches

```bash
# See difference between branches
git diff main feature-branch

# See commits in feature but not in main
git log main..feature-branch

# See which branches contain a specific commit
git branch --contains <commit-hash>
```

### Challenge 4: Work on Multiple Features

```bash
# Start two features
git checkout -b feature-gallery
echo "Gallery coming soon" >> index.html
git add index.html
git commit -m "Add gallery placeholder"

git checkout main
git checkout -b feature-newsletter
echo "Newsletter signup" >> index.html
git add index.html
git commit -m "Add newsletter signup"

# Merge both
git checkout main
git merge feature-gallery
git merge feature-newsletter

# Clean up
git branch -d feature-gallery feature-newsletter
```

### Challenge 5: Branch from a Branch

```bash
# Create feature branch
git checkout -b feature-advanced-search

# Create sub-feature from it
git checkout -b feature-search-filters

# Make changes and commit
echo "Filters" >> search.html
git add search.html
git commit -m "Add search filters"

# Merge back to feature branch
git checkout feature-advanced-search
git merge feature-search-filters

# Then merge to main
git checkout main
git merge feature-advanced-search
```

## Real-World Applications

Professional teams use branches for:

1. **Feature Development:** Each developer works on their own branch
2. **Code Review:** Feature branches reviewed before merging
3. **Testing:** Test features in isolation
4. **Release Management:** Release branches for each version
5. **Hotfixes:** Quick fixes without disrupting development
6. **Experimentation:** Try new approaches safely

## Quick Reference

```bash
# Create and manage branches
git branch <name>              # Create branch
git branch                     # List branches
git branch -a                  # List all (including remote)
git checkout <name>            # Switch branch
git switch <name>              # Switch branch (newer)
git checkout -b <name>         # Create and switch
git switch -c <name>           # Create and switch (newer)

# Merge branches
git merge <branch>             # Merge branch into current
git merge --no-ff <branch>     # Force merge commit

# Delete branches
git branch -d <name>           # Delete merged branch
git branch -D <name>           # Force delete

# Branch info
git branch -v                  # Show last commit per branch
git branch --merged            # Show merged branches
git branch --no-merged         # Show unmerged branches
```

## Next Steps

Great work! You now understand:
- How to create and manage branches
- When to use branches
- How to merge branches safely
- Branch best practices

**Continue to:** [Exercise 05: Fixing a Merge Conflict](exercise-05.md)

Learn what happens when merges don't go smoothly and how to resolve conflicts!

---

**Excellent!** You're now using one of Git's most powerful features. Branches enable true parallel development.
