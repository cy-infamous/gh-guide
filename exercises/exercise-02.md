# Exercise 02: Multiple Commits with Meaningful Messages

## Objective

Master the art of making multiple, well-organized commits with clear, meaningful commit messages. Learn best practices for commit frequency, message structure, and maintaining a clean project history.

**Time Estimate:** 20 minutes

**Difficulty:** Beginner

## What You'll Learn

- How to write effective commit messages
- When to make commits (commit frequently vs. large commits)
- How to organize changes into logical commits
- Best practices for commit messages
- How to review changes before committing
- Understanding atomic commits

## Prerequisites

- [ ] Completed Exercise 01: First Commit
- [ ] Understanding of `git add` and `git commit`
- [ ] Text editor available

## Step-by-Step Instructions

### Step 1: Create a New Project

Let's start a small web project to practice multiple commits:

```bash
# Create and navigate to project folder
mkdir recipe-website
cd recipe-website

# Initialize Git
git init
```

### Step 2: Create Initial Project Structure

Create a basic HTML file:

```bash
# Create the file
touch index.html  # Mac/Linux
# OR
type nul > index.html  # Windows
```

Edit `index.html` with this content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Recipe Collection</title>
</head>
<body>
    <h1>My Recipe Collection</h1>
</body>
</html>
```

**Commit this:**

```bash
git add index.html
git commit -m "Initial commit: Create basic HTML structure"
```

**Why this message is good:**
- Clear and descriptive
- Explains what was added
- Uses present tense ("Create" not "Created")
- Starts with capital letter

### Step 3: Add Recipe Section

Now add a recipe section to your HTML (add inside `<body>` tag):

```html
<body>
    <h1>My Recipe Collection</h1>

    <section id="recipes">
        <h2>Recipes</h2>
        <article>
            <h3>Chocolate Chip Cookies</h3>
            <p>A classic cookie recipe that everyone loves.</p>
        </article>
    </section>
</body>
```

**Before committing, review your changes:**

```bash
git diff
```

This shows exactly what changed (lines added/removed).

**Commit this feature:**

```bash
git add index.html
git commit -m "Add recipe section with first recipe

- Created recipes section with semantic HTML
- Added chocolate chip cookies as first recipe
- Used article tags for recipe content"
```

**Note:** This is a multi-line commit message. The first line is the summary, then a blank line, then detailed bullet points.

### Step 4: Create a Separate Styles File

Create a CSS file:

```bash
touch styles.css  # Mac/Linux
# OR
type nul > styles.css  # Windows
```

Add CSS content:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    padding: 20px;
    max-width: 800px;
    margin: 0 auto;
}

h1 {
    color: #333;
    margin-bottom: 20px;
}
```

**Link CSS in HTML** (add to `<head>` section):

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Recipe Collection</title>
    <link rel="stylesheet" href="styles.css">
</head>
```

**Check what changed:**

```bash
git status
```

You'll see both `styles.css` (new file) and `index.html` (modified).

**Commit both files together (they're related):**

```bash
git add styles.css index.html
git commit -m "Add stylesheet and link to HTML

- Created styles.css with basic styling
- Added reset CSS for consistency
- Defined typography and layout styles
- Linked stylesheet in HTML head section"
```

### Step 5: Add More Recipe Content

Add another recipe to `index.html`:

```html
<article>
    <h3>Chocolate Chip Cookies</h3>
    <p>A classic cookie recipe that everyone loves.</p>
    <h4>Ingredients:</h4>
    <ul>
        <li>2 cups flour</li>
        <li>1 cup butter</li>
        <li>1 cup chocolate chips</li>
        <li>2 eggs</li>
    </ul>
</article>

<article>
    <h3>Banana Bread</h3>
    <p>Moist and delicious banana bread.</p>
    <h4>Ingredients:</h4>
    <ul>
        <li>3 ripe bananas</li>
        <li>2 cups flour</li>
        <li>1/2 cup sugar</li>
        <li>1/3 cup melted butter</li>
    </ul>
</article>
```

**Commit this:**

```bash
git add index.html
git commit -m "Add ingredients to existing recipe and new banana bread recipe"
```

### Step 6: Style the Recipe Cards

Update `styles.css` to style the recipes:

```css
/* Add to end of styles.css */

section {
    margin: 30px 0;
}

article {
    background: #f4f4f4;
    padding: 20px;
    margin: 15px 0;
    border-radius: 5px;
    border-left: 4px solid #333;
}

article h3 {
    color: #555;
    margin-bottom: 10px;
}

ul {
    margin-left: 20px;
    margin-top: 10px;
}
```

**Commit styling separately:**

```bash
git add styles.css
git commit -m "Style recipe cards with background and borders"
```

### Step 7: Add README Documentation

Create a README file:

```bash
echo "# Recipe Website" > README.md
```

Add content to README.md:

```markdown
# Recipe Website

A simple recipe collection website built with HTML and CSS.

## Features

- Clean, responsive design
- Recipe cards with ingredients
- Easy to navigate

## Files

- `index.html` - Main HTML structure
- `styles.css` - Styling and layout
- `README.md` - Project documentation

## How to Use

1. Clone this repository
2. Open `index.html` in your browser
3. Browse the recipes!

## Future Enhancements

- Add more recipes
- Include preparation instructions
- Add images
- Create recipe categories
```

**Commit documentation:**

```bash
git add README.md
git commit -m "Add README with project documentation

- Described project purpose
- Listed features and files
- Added usage instructions
- Included future enhancement ideas"
```

### Step 8: Review Your Commit History

View your complete history:

```bash
# Detailed view
git log

# Concise view
git log --oneline

# With file changes
git log --stat

# Graphical view
git log --oneline --graph --all
```

**You should see approximately 6 commits:**

```
abc1234 Add README with project documentation
def5678 Style recipe cards with background and borders
ghi9012 Add ingredients to existing recipe and new banana bread recipe
jkl3456 Add stylesheet and link to HTML
mno7890 Add recipe section with first recipe
pqr1234 Initial commit: Create basic HTML structure
```

### Step 9: View a Specific Commit

See what changed in a specific commit:

```bash
# View latest commit details
git show

# View a specific commit (use hash from your log)
git show abc1234

# View specific commit with file changes
git show abc1234 --stat
```

### Step 10: Practice Fixing a "Mistake"

Oops, we forgot to add author information! Let's add it:

Add to the bottom of `index.html` (before `</body>`):

```html
    <footer>
        <p>Created by [Your Name] | 2026</p>
    </footer>
```

Style it in `styles.css`:

```css
footer {
    margin-top: 40px;
    padding-top: 20px;
    border-top: 2px solid #ddd;
    text-align: center;
    color: #777;
}
```

**Check what changed:**

```bash
git status
git diff
```

**Since these changes are related, commit them together:**

```bash
git add index.html styles.css
git commit -m "Add footer with author information"
```

## Expected Outcome

After completing this exercise, you should have:

1. A recipe website project with multiple files
2. At least 7 well-structured commits
3. A clean, readable commit history
4. Understanding of when and how to commit

**Verify:**

```bash
# Should show 7+ commits
git log --oneline

# Each commit should be focused and clear
git log

# Working directory should be clean
git status
```

## Commit Message Best Practices

### The Golden Rules

1. **First line: Brief summary (50 characters or less)**
   - Use imperative mood ("Add feature" not "Added feature")
   - Start with capital letter
   - No period at the end

2. **Blank line after summary**

3. **Body: Detailed explanation (optional)**
   - Wrap at 72 characters
   - Explain what and why, not how
   - Use bullet points for multiple items

### Good vs. Bad Examples

#### Bad Examples

```bash
# Too vague
git commit -m "fixes"
git commit -m "update"
git commit -m "changes"

# Past tense
git commit -m "Fixed the bug"
git commit -m "Updated styles"

# Too long (hard to read in logs)
git commit -m "Updated the recipe page with new recipes and also added some styles and fixed some bugs in the layout and also updated the readme file"
```

#### Good Examples

```bash
# Clear and concise
git commit -m "Fix navigation menu alignment on mobile"

# With detailed body
git commit -m "Add user authentication system

- Implemented login and logout functionality
- Created user session management
- Added password hashing for security
- Updated database schema for user table"

# Bug fix with context
git commit -m "Fix recipe card overflow on small screens

The recipe cards were extending beyond the viewport on mobile
devices. Added max-width and proper padding to fix the issue."
```

### Commit Message Template

```
<type>: <short summary>

<detailed description>

<additional notes>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code formatting (not CSS)
- `refactor:` Code restructuring
- `test:` Adding tests
- `chore:` Maintenance tasks

## When to Commit

### Commit Frequency

**Good times to commit:**
- After completing a logical unit of work
- After fixing a bug
- After adding a feature
- Before switching tasks
- At the end of a coding session
- When tests pass

**Atomic Commits:**
Each commit should be:
- **Self-contained**: One logical change
- **Working**: Code should run after each commit
- **Focused**: Not mixing unrelated changes
- **Documented**: Clear commit message

### Example Workflow

**Instead of this (one large commit):**
```
Commit: "Update website"
- Added new recipes
- Fixed styling issues
- Updated documentation
- Refactored HTML structure
- Added new images
```

**Do this (multiple focused commits):**
```
Commit 1: "Add three new recipes to collection"
Commit 2: "Fix recipe card alignment issues"
Commit 3: "Update README with new recipes list"
Commit 4: "Refactor HTML to use semantic elements"
Commit 5: "Add recipe images with captions"
```

## Troubleshooting

### Problem: Committed too early

**Issue:** Made commit but forgot to include a file.

**Solution 1: Amend the last commit** (only if not pushed!)
```bash
git add forgotten-file.txt
git commit --amend --no-edit
```

**Solution 2: Make a new commit**
```bash
git add forgotten-file.txt
git commit -m "Add forgotten file to previous feature"
```

### Problem: Commit message has typo

**Solution: Amend commit message** (only if not pushed!)
```bash
git commit --amend -m "Corrected commit message"
```

### Problem: Made commits in wrong order

**Issue:** Commits don't tell a logical story.

**Solution:** For now, don't worry about it. You'll learn about reordering commits in advanced exercises. Focus on making good commits going forward.

### Problem: Commit is too large

**Issue:** One commit changes many unrelated things.

**Solution for next time:** Use `git add -p` to stage partial changes:
```bash
git add -p filename
```

This lets you stage specific chunks of changes.

### Problem: Can't think of commit message

**Issue:** Not sure what to write.

**Solution:** Ask yourself:
- What did I change?
- Why did I make this change?
- What problem does this solve?

If you can't answer these, your commit might be too large or unfocused.

## Bonus Challenges

### Challenge 1: Multi-line Messages

Practice writing detailed commit messages:

```bash
# Add a new feature
echo '<p class="motto">Cook with love!</p>' >> index.html

# Commit with detailed message (without -m to open editor)
git add index.html
git commit

# In the editor, write:
# Add site motto to homepage
#
# - Created motto paragraph with custom class
# - Positioned below main heading
# - Will be styled in next commit
```

### Challenge 2: Selective Staging

Make multiple changes but commit them separately:

```bash
# Make two unrelated changes to index.html
# (e.g., add a recipe AND fix a typo)

# Stage and commit just the recipe
git add index.html
git commit -m "Add pasta recipe"

# Stage and commit the typo fix
git add index.html
git commit -m "Fix typo in cookie recipe title"
```

### Challenge 3: Commit History Analysis

Analyze your commit history:

```bash
# Count your commits
git rev-list --count HEAD

# See which files changed most
git log --name-only

# See contribution statistics
git shortlog -sn

# See commit activity
git log --graph --oneline --all
```

### Challenge 4: Viewing File History

See the history of a specific file:

```bash
# See all commits that changed index.html
git log index.html

# See actual changes to index.html over time
git log -p index.html

# See who changed what in index.html
git blame index.html
```

### Challenge 5: Comparing Commits

Compare different versions:

```bash
# Compare current version with 2 commits ago
git diff HEAD~2 HEAD

# Compare two specific commits
git diff abc1234 def5678

# Compare specific file between commits
git diff abc1234 def5678 index.html
```

## Real-World Applications

Professional developers use these skills daily:

1. **Code Reviews**: Clear commit messages help reviewers understand changes
2. **Bug Hunting**: Good history helps find when bugs were introduced
3. **Release Notes**: Commit messages become release notes
4. **Collaboration**: Team members understand your work
5. **Documentation**: History documents decision-making
6. **Rollbacks**: Easy to revert specific changes

## Quick Reference

### Commit Message Structure

```
Short summary (50 chars max)

Optional detailed explanation wrapped at 72 characters.
Explain what and why, not how.

- Use bullet points if needed
- Keep commits focused
- Make messages meaningful
```

### Useful Commands

```bash
# Commit with message
git commit -m "message"

# Commit with detailed message
git commit  # Opens editor

# Stage and commit all tracked files
git commit -am "message"

# Amend last commit
git commit --amend

# View history
git log
git log --oneline
git log --stat
git log -p

# View specific commit
git show <commit-hash>

# Compare commits
git diff <commit1> <commit2>
```

## Next Steps

Excellent work! You now understand:
- How to write meaningful commit messages
- When to make commits
- How to organize your work into logical commits
- How to review commit history

**Continue to:** [Exercise 03: Pushing to GitHub](exercise-03.md)

In the next exercise, you'll learn how to share your work by pushing commits to GitHub.

---

**Great job!** Your commit history is now clean, organized, and tells a clear story of your project's development.
