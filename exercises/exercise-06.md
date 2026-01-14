# Exercise 06: Making a Pull Request

## Objective

Learn the complete Pull Request (PR) workflow, which is the standard way to contribute to projects and collaborate with teams. Master forking, creating PRs, code review, and the entire contribution process.

**Time Estimate:** 40 minutes

**Difficulty:** Intermediate

## What You'll Learn

- How to fork a repository
- How to clone your fork
- How to keep fork synchronized
- How to create a Pull Request
- How to respond to code review
- How to update a PR with changes
- Pull Request best practices
- Understanding upstream vs origin

## Prerequisites

- [ ] Completed Exercise 03-05
- [ ] GitHub account
- [ ] Understanding of branches and merging
- [ ] Comfortable with push and pull

## Understanding Pull Requests

**Pull Request (PR):** A request to merge your changes into someone else's repository.

**When to use PRs:**
- Contributing to open source
- Team code reviews
- Proposing changes you don't have direct access to merge

**PR Workflow:**
```
Fork → Clone → Branch → Commit → Push → PR → Review → Merge
```

## Step-by-Step Instructions

### Part 1: Practicing with Your Own Repository

Let's start by creating a PR in your own repository to understand the process.

### Step 1: Create a New Branch in Your Repository

```bash
cd recipe-website

# Make sure you're on main and up to date
git checkout main
git pull

# Create a feature branch
git checkout -b feature-search-box
```

### Step 2: Make Changes

Add a search box to `index.html` (after navigation):

```html
<nav>
    <!-- existing nav -->
</nav>

<div class="search-container">
    <input type="text" id="search" placeholder="Search recipes...">
    <button onclick="searchRecipes()">Search</button>
</div>
```

Add styling to `styles.css`:

```css
.search-container {
    text-align: center;
    margin: 20px 0;
    padding: 20px;
    background-color: #f5f5f5;
    border-radius: 8px;
}

.search-container input {
    padding: 10px;
    width: 300px;
    font-size: 16px;
    border: 2px solid #ddd;
    border-radius: 4px;
}

.search-container button {
    padding: 10px 20px;
    font-size: 16px;
    background-color: #333;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    margin-left: 10px;
}

.search-container button:hover {
    background-color: #555;
}
```

### Step 3: Commit Your Changes

```bash
git add index.html styles.css

git commit -m "Add search box feature

- Created search input field
- Added search button
- Styled search container
- Placeholder JavaScript function
- Responsive design maintained"
```

### Step 4: Push Branch to GitHub

```bash
git push -u origin feature-search-box
```

### Step 5: Create Pull Request on GitHub

1. Go to your repository on GitHub
2. You'll see a yellow banner: "feature-search-box had recent pushes"
3. Click "Compare & pull request"

**OR manually:**
1. Click "Pull requests" tab
2. Click "New pull request"
3. Change "base" to `main` and "compare" to `feature-search-box`
4. Click "Create pull request"

### Step 6: Fill Out PR Description

**Title:**
```
Add search box feature to recipe website
```

**Description:**
```markdown
## Description
Added a search box component to enable recipe searching functionality.

## Changes
- Added search input field to the header area
- Created search button with styling
- Implemented responsive design
- Added placeholder for search function

## Type of Change
- [x] New feature
- [ ] Bug fix
- [ ] Documentation update

## Screenshots
[If you have screenshots, add them here]

## Testing
- [x] Tested on Chrome
- [x] Tested responsive design
- [x] HTML validation passed
- [x] CSS validated

## Checklist
- [x] Code follows style guidelines
- [x] Commits are well-organized
- [x] Documentation updated
- [x] No merge conflicts
```

Click "Create pull request"

### Step 7: Review Your Own PR

Look at the PR page:

- **Conversation:** Comments and discussion
- **Commits:** All commits in this PR
- **Files changed:** Visual diff of all changes

**Review the diff:**
- Green lines = added
- Red lines = removed
- You can comment on specific lines

### Step 8: Merge Your Pull Request

Since this is your repository:

1. Click "Merge pull request"
2. Choose merge type:
   - **Create a merge commit** (default)
   - **Squash and merge** (combine commits)
   - **Rebase and merge** (linear history)
3. Click "Confirm merge"
4. Optionally: Delete the branch on GitHub

### Step 9: Update Local Repository

```bash
# Switch to main
git checkout main

# Pull the merged changes
git pull

# Delete local branch
git branch -d feature-search-box

# Your changes are now in main!
git log --oneline
```

## Part 2: Contributing to Another Repository

Now let's practice the full fork workflow.

### Step 10: Find a Repository to Practice

**Option A:** Use a practice repository
- Search GitHub for "first-contributions"
- Fork the repository

**Option B:** Create a practice repo with a partner
- Have a friend create a repository
- Practice contributing to each other's repos

**For this exercise, we'll simulate forking your own recipe-website.**

### Step 11: Fork the Repository

1. Go to the repository on GitHub
2. Click "Fork" button (top right)
3. Choose your account
4. Wait for fork to complete

**Result:** You now have `yourusername/recipe-website` (fork)
**Original:** `originalowner/recipe-website` (upstream)

### Step 12: Clone Your Fork

```bash
# Clone YOUR fork (not the original)
cd ~/Desktop
git clone https://github.com/YOURUSERNAME/recipe-website.git recipe-fork
cd recipe-fork
```

### Step 13: Add Upstream Remote

```bash
# Add original repository as "upstream"
git remote add upstream https://github.com/ORIGINALOWNER/recipe-website.git

# Verify remotes
git remote -v
```

**Expected output:**
```
origin    https://github.com/YOURUSERNAME/recipe-website.git (fetch)
origin    https://github.com/YOURUSERNAME/recipe-website.git (push)
upstream  https://github.com/ORIGINALOWNER/recipe-website.git (fetch)
upstream  https://github.com/ORIGINALOWNER/recipe-website.git (push)
```

**Understanding:**
- **origin** = your fork
- **upstream** = original repository

### Step 14: Create Feature Branch

```bash
# Always start from latest main
git checkout main
git pull upstream main

# Create feature branch
git checkout -b add-recipe-smoothie
```

### Step 15: Make Your Contribution

Add a new recipe to `index.html`:

```html
<article>
    <h3>Green Smoothie</h3>
    <p>Healthy and refreshing green smoothie.</p>
    <h4>Ingredients:</h4>
    <ul>
        <li>2 cups spinach</li>
        <li>1 banana</li>
        <li>1 cup almond milk</li>
        <li>1 tbsp honey</li>
        <li>Ice cubes</li>
    </ul>
</article>
```

### Step 16: Commit and Push to Your Fork

```bash
git add index.html

git commit -m "Add green smoothie recipe

- Added healthy smoothie recipe
- Included ingredient list
- Follows existing recipe format"

# Push to YOUR fork (origin)
git push -u origin add-recipe-smoothie
```

### Step 17: Create Pull Request to Upstream

1. Go to YOUR fork on GitHub
2. Click "Pull requests" tab
3. Click "New pull request"
4. Click "compare across forks"
5. Set:
   - **base repository:** original/recipe-website
   - **base branch:** main
   - **head repository:** yourname/recipe-website
   - **compare branch:** add-recipe-smoothie
6. Click "Create pull request"

**Fill out the PR:**

```markdown
## Description
Added a new green smoothie recipe to the recipe collection.

## Motivation
This adds a healthy drink option to complement the existing recipes.

## Changes
- Added green smoothie recipe with ingredients
- Follows the existing HTML structure
- Maintains consistency with other recipes

## Checklist
- [x] Recipe tested and works
- [x] HTML is valid
- [x] Follows project style
- [x] No conflicts with main
```

### Step 18: Respond to Code Review

The maintainer might comment:

**Example review comment:**
> "Could you add preparation instructions in addition to ingredients?"

**How to respond:**

1. Make the changes locally:

```html
<article>
    <h3>Green Smoothie</h3>
    <p>Healthy and refreshing green smoothie.</p>
    <h4>Ingredients:</h4>
    <ul>
        <li>2 cups spinach</li>
        <li>1 banana</li>
        <li>1 cup almond milk</li>
        <li>1 tbsp honey</li>
        <li>Ice cubes</li>
    </ul>
    <h4>Instructions:</h4>
    <ol>
        <li>Add spinach and banana to blender</li>
        <li>Pour in almond milk</li>
        <li>Add honey and ice</li>
        <li>Blend until smooth</li>
        <li>Serve immediately</li>
    </ol>
</article>
```

2. Commit the changes:

```bash
git add index.html
git commit -m "Add preparation instructions to smoothie recipe"
```

3. Push to same branch:

```bash
git push
```

**The PR automatically updates!** No need to create a new PR.

4. Reply to the review comment on GitHub:

> "Thanks for the feedback! I've added step-by-step preparation instructions."

### Step 19: Wait for Merge

Once approved, the maintainer will merge your PR.

**After merge:**

```bash
# Update your fork's main branch
git checkout main
git pull upstream main
git push origin main

# Delete the feature branch
git branch -d add-recipe-smoothie
git push origin --delete add-recipe-smoothie
```

## Expected Outcome

After completing this exercise:

1. Created a Pull Request in your repository
2. Merged your own PR
3. Forked a repository
4. Created PR from fork to upstream
5. Responded to code review
6. Updated PR with changes
7. Understand fork workflow

**Verify:**

```bash
# Check remotes in forked repo
git remote -v

# Verify main is up to date
git status

# See merged changes
git log --oneline
```

## Pull Request Best Practices

### Writing Good PR Descriptions

**Good PR description includes:**
- Clear title (50 characters max)
- What changed
- Why it changed
- How to test it
- Screenshots (for UI changes)
- Related issues (e.g., "Fixes #123")

**Template:**

```markdown
## Summary
Brief description of changes

## Changes
- Bullet point list
- Of what changed

## Motivation
Why this change is needed

## Testing
How to test this PR

## Screenshots
[If applicable]

## Related Issues
Fixes #123
Related to #456
```

### PR Size Guidelines

**Good PR:**
- Focused on one feature/fix
- Under 400 lines changed
- Easy to review in 20 minutes

**PR too large?**
- Split into multiple PRs
- Break down the feature
- Review in stages

### Commit Messages in PRs

**Good:**
```
Add user authentication system

- Implement login endpoint
- Add password hashing
- Create session management
- Add authentication middleware
```

**Bad:**
```
fixed stuff
wip
changes
update
```

### Responding to Reviews

**Good responses:**
- Thank reviewers
- Ask clarifying questions
- Push requested changes
- Mark conversations as resolved

**Example:**
```
Thanks for the feedback! I've:
1. Fixed the typo in line 45
2. Added error handling as suggested
3. Extracted the common logic into a helper function

Let me know if you'd like any other changes!
```

## Common PR Workflows

### Workflow 1: Fork and PR (Open Source)

```
1. Fork repository
2. Clone your fork
3. Add upstream remote
4. Create branch
5. Make changes
6. Push to fork
7. Create PR to upstream
8. Address feedback
9. Wait for merge
10. Sync fork with upstream
```

### Workflow 2: Branch and PR (Team Project)

```
1. Clone repository (direct access)
2. Create branch
3. Make changes
4. Push branch
5. Create PR
6. Request reviewers
7. Address feedback
8. Merge (or wait for approval)
```

### Workflow 3: Draft PRs

For work in progress:

```
1. Create PR
2. Mark as "Draft"
3. Continue working
4. Push updates (PR updates automatically)
5. Mark "Ready for review" when done
6. Request reviewers
```

## Troubleshooting

### Problem: Can't create PR, no changes shown

**Solution:** Make sure you're comparing the right branches:
- Base: upstream/main
- Compare: your-fork/feature-branch

### Problem: PR has merge conflicts

**Solution:**

```bash
# Update your branch with latest main
git checkout feature-branch
git fetch upstream
git merge upstream/main
# Resolve conflicts
git add .
git commit
git push
```

### Problem: Pushed wrong commits

**Solution 1: Add fix commit**
```bash
git revert <wrong-commit>
git push
```

**Solution 2: Force push (if no one reviewed yet)**
```bash
git reset HEAD~1
git push --force-with-lease
```

⚠️ **Warning:** Only force push to PR branches, never to main!

### Problem: Fork is out of date

**Solution:**

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

### Problem: Can't push to someone else's repository

**Error:** "Permission denied"

**Solution:** You can't push directly. You need to:
1. Fork the repository
2. Push to your fork
3. Create PR from your fork

### Problem: PR shows too many commits

**Solution:** Squash commits:

```bash
# Squash last 3 commits
git rebase -i HEAD~3

# Change 'pick' to 'squash' for commits to combine
# Save and exit
# Edit combined commit message
# Force push
git push --force-with-lease
```

## Bonus Challenges

### Challenge 1: Add PR Template

Create `.github/pull_request_template.md` in your repository:

```markdown
## Description
[Describe your changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass
- [ ] Documentation updated
```

### Challenge 2: Request Specific Reviewers

When creating PR:
1. Click "Reviewers" on the right
2. Select team members
3. They'll be notified

### Challenge 3: Link Issues

In PR description:

```markdown
Fixes #123
Closes #456
Related to #789
```

GitHub automatically links and can close issues when PR merges.

### Challenge 4: Add Labels

Organize PRs with labels:
- `bug`
- `feature`
- `documentation`
- `help wanted`
- `good first issue`

### Challenge 5: Use PR Checks

Set up GitHub Actions to run tests on PRs:

Create `.github/workflows/pr-check.yml`:

```yaml
name: PR Check
on: [pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Validate HTML
        run: echo "Validation passed"
```

## Real-World Applications

Professional developers use PRs for:

1. **Code Review:** Get feedback before merging
2. **Quality Control:** Ensure code meets standards
3. **Knowledge Sharing:** Team learns from each other
4. **Documentation:** PR descriptions document decisions
5. **Testing:** Run automated tests on proposed changes
6. **Discussion:** Debate approaches and solutions

## Quick Reference

```bash
# Fork workflow
git clone <your-fork-url>
git remote add upstream <original-repo-url>
git checkout -b feature-branch
# Make changes
git push -u origin feature-branch
# Create PR on GitHub

# Update PR
# Make changes
git add .
git commit -m "Address review feedback"
git push

# Sync fork
git checkout main
git pull upstream main
git push origin main

# Keep PR updated with main
git checkout feature-branch
git merge main
git push
```

## Next Steps

Fantastic work! You now understand:
- How to fork repositories
- The complete PR workflow
- How to respond to code review
- Best practices for PRs
- Professional collaboration

**Continue to:** [Exercise 07: Using .gitignore](exercise-07.md)

Learn how to keep your repository clean by ignoring unnecessary files!

---

**Excellent!** You're now ready to contribute to real open-source projects!
