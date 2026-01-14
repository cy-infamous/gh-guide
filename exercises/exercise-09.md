# Exercise 09: Collaborative Workflow Simulation

## Objective

Simulate a real team development environment where multiple developers work on the same project. Learn how to coordinate work, handle conflicts, review code, and maintain a clean shared repository.

**Time Estimate:** 45 minutes

**Difficulty:** Advanced

## What You'll Learn

- Complete team workflow
- Handling concurrent development
- Resolving team conflicts
- Code review process
- Branch protection strategies
- Communication in teams
- Pull-before-push workflow
- Feature integration process

## Prerequisites

- [ ] Completed Exercises 01-08
- [ ] Understanding of branches and merging
- [ ] Comfortable with conflicts and PRs
- [ ] GitHub account

## Simulating Multiple Developers

We'll simulate 2-3 developers working on the same project by using different directories to represent different team members' local repositories.

## Step-by-Step Instructions

### Part 1: Project Setup (Team Lead)

### Step 1: Create Team Repository

**On GitHub:**

1. Create new repository: `team-blog-project`
2. Description: "Team blog project for collaboration practice"
3. Public or Private
4. Initialize with README
5. Create repository

### Step 2: Set Up Initial Project Structure

```bash
# Clone the repository
git clone https://github.com/YOURUSERNAME/team-blog-project.git
cd team-blog-project
```

**Create initial project files:**

```bash
# Create project structure
mkdir css js posts

# Create main files
echo "<!DOCTYPE html>
<html>
<head>
    <title>Team Blog</title>
    <link rel='stylesheet' href='css/style.css'>
</head>
<body>
    <h1>Team Blog</h1>
    <div id='posts'></div>
    <script src='js/app.js'></script>
</body>
</html>" > index.html

echo "body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}" > css/style.css

echo "console.log('Team Blog App');" > js/app.js

# Create README
echo "# Team Blog Project

A collaborative blog application built by our team.

## Team Members
- Team Lead
- Developer 1
- Developer 2

## Features
- [ ] Homepage
- [ ] Blog posts
- [ ] Navigation
- [ ] Comments

## Development Guidelines
1. Always pull before starting work
2. Create feature branches
3. Make descriptive commits
4. Create PRs for review
5. Resolve conflicts promptly

## Setup
\`\`\`bash
git clone <repo-url>
cd team-blog-project
# Open index.html in browser
\`\`\`" > README.md

# .gitignore
echo ".DS_Store
Thumbs.db
.vscode/
*.log" > .gitignore
```

**Commit and push:**

```bash
git add .
git commit -m "Initial project setup

- Created basic HTML structure
- Added CSS styling framework
- Set up JavaScript entry point
- Added README with guidelines
- Created .gitignore"

git push origin main
```

### Part 2: Developer 1 - Working on Navigation

### Step 3: Clone Repository (as Developer 1)

```bash
# Simulate Developer 1 by cloning to different directory
cd ~/Desktop
git clone https://github.com/YOURUSERNAME/team-blog-project.git dev1-blog
cd dev1-blog
```

### Step 4: Create Feature Branch

```bash
git checkout -b feature-navigation

# Check you're on the feature branch
git branch
```

### Step 5: Implement Navigation

**Edit `index.html` (add after `<h1>`):**

```html
<nav>
    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#posts">Posts</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>
```

**Style in `css/style.css`:**

```css
nav {
    background-color: #333;
    padding: 10px 0;
    margin: -20px -20px 20px -20px;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    gap: 20px;
    justify-content: center;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 5px 10px;
}

nav a:hover {
    background-color: #555;
}
```

### Step 6: Commit and Push

```bash
git add index.html css/style.css

git commit -m "Add navigation menu

- Created responsive navigation bar
- Added Home, Posts, About, Contact links
- Styled with dark theme
- Mobile-friendly design"

git push -u origin feature-navigation
```

### Step 7: Create Pull Request

On GitHub:
1. Navigate to the repository
2. Click "Pull requests" > "New pull request"
3. Select `feature-navigation` branch
4. Title: "Add navigation menu"
5. Description:
```markdown
## Description
Added a responsive navigation menu to the blog.

## Changes
- Navigation bar with 4 main links
- Dark theme styling
- Hover effects

## Testing
- [x] Works in Chrome
- [x] Responsive design
- [x] No conflicts with main

## Screenshots
(Add if you have them)
```
6. Create pull request
7. **Don't merge yet** (waiting for review)

### Part 3: Developer 2 - Working on Blog Post Display

### Step 8: Clone Repository (as Developer 2)

```bash
# Simulate Developer 2
cd ~/Desktop
git clone https://github.com/YOURUSERNAME/team-blog-project.git dev2-blog
cd dev2-blog
```

### Step 9: Create Different Feature Branch

```bash
git checkout -b feature-post-display
```

### Step 10: Implement Post Display

**Edit `js/app.js`:**

```javascript
// Sample blog posts
const posts = [
    {
        id: 1,
        title: "Welcome to Our Blog",
        author: "Team Lead",
        date: "2026-01-14",
        content: "Welcome to our collaborative blog project!"
    },
    {
        id: 2,
        title: "Learning Git Together",
        author: "Developer 1",
        date: "2026-01-15",
        content: "Git is an essential tool for team development."
    }
];

// Display posts
function displayPosts() {
    const postsContainer = document.getElementById('posts');
    postsContainer.innerHTML = posts.map(post => `
        <article class="post">
            <h2>${post.title}</h2>
            <p class="meta">By ${post.author} on ${post.date}</p>
            <p>${post.content}</p>
        </article>
    `).join('');
}

// Load posts when page loads
document.addEventListener('DOMContentLoaded', displayPosts);
```

**Style in `css/style.css`:**

```css
.post {
    background: #f9f9f9;
    padding: 20px;
    margin: 20px 0;
    border-left: 4px solid #333;
}

.post h2 {
    margin-top: 0;
    color: #333;
}

.post .meta {
    color: #666;
    font-size: 0.9em;
    margin: 5px 0;
}
```

### Step 11: Commit and Push

```bash
git add js/app.js css/style.css

git commit -m "Add blog post display functionality

- Created post data structure
- Implemented displayPosts function
- Added post styling
- Loads posts on page load"

git push -u origin feature-post-display
```

### Step 12: Create Second Pull Request

Create PR on GitHub with title "Add blog post display functionality"

**Now we have 2 open PRs!**

### Part 4: Handling Merge Conflicts

### Step 13: Merge First PR (Navigation)

**As Team Lead:**

1. Review the navigation PR
2. Add a comment: "Looks great! Merging."
3. Click "Merge pull request"
4. Confirm merge
5. Delete branch

### Step 14: Try to Merge Second PR (Conflict!)

1. Go to the post display PR
2. Try to merge
3. **GitHub shows: "This branch has conflicts that must be resolved"**

**Why?** Both branches modified `css/style.css` and are now out of sync.

### Step 15: Resolve Conflict (as Developer 2)

```bash
cd ~/Desktop/dev2-blog

# Update local main with latest changes
git checkout main
git pull origin main

# Merge main into your feature branch
git checkout feature-post-display
git merge main
```

**Conflict in `css/style.css`:**

```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

<<<<<<< HEAD
.post {
    background: #f9f9f9;
    padding: 20px;
    margin: 20px 0;
    border-left: 4px solid #333;
}

.post h2 {
    margin-top: 0;
    color: #333;
}

.post .meta {
    color: #666;
    font-size: 0.9em;
    margin: 5px 0;
}
=======
nav {
    background-color: #333;
    padding: 10px 0;
    margin: -20px -20px 20px -20px;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    gap: 20px;
    justify-content: center;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 5px 10px;
}

nav a:hover {
    background-color: #555;
}
>>>>>>> main
```

**Resolve by keeping both:**

```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

/* Navigation styles */
nav {
    background-color: #333;
    padding: 10px 0;
    margin: -20px -20px 20px -20px;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    gap: 20px;
    justify-content: center;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 5px 10px;
}

nav a:hover {
    background-color: #555;
}

/* Post styles */
.post {
    background: #f9f9f9;
    padding: 20px;
    margin: 20px 0;
    border-left: 4px solid #333;
}

.post h2 {
    margin-top: 0;
    color: #333;
}

.post .meta {
    color: #666;
    font-size: 0.9em;
    margin: 5px 0;
}
```

**Commit the resolution:**

```bash
git add css/style.css

git commit -m "Merge main and resolve CSS conflicts

- Kept both navigation and post styles
- Organized with comments
- No functionality lost"

git push
```

**Now the PR can be merged!**

### Part 5: Simultaneous Development

### Step 16: Multiple Developers Work Simultaneously

**Developer 1 - Adding a footer:**

```bash
cd ~/Desktop/dev1-blog

# Pull latest changes
git checkout main
git pull

# New feature
git checkout -b feature-footer

# Edit index.html (before </body>)
echo "    <footer>
        <p>&copy; 2026 Team Blog. All rights reserved.</p>
    </footer>" >> index.html

# Style in css/style.css
echo "
footer {
    margin-top: 40px;
    padding: 20px 0;
    text-align: center;
    border-top: 2px solid #ddd;
    color: #666;
}" >> css/style.css

git add .
git commit -m "Add footer with copyright"
git push -u origin feature-footer
```

**Developer 2 - Adding search functionality:**

```bash
cd ~/Desktop/dev2-blog

# Pull latest changes
git checkout main
git pull

# New feature
git checkout -b feature-search

# Edit index.html (after nav)
# Add search functionality in js/app.js
echo "
function searchPosts(query) {
    const filtered = posts.filter(post =>
        post.title.toLowerCase().includes(query.toLowerCase()) ||
        post.content.toLowerCase().includes(query.toLowerCase())
    );
    displayFilteredPosts(filtered);
}

function displayFilteredPosts(filteredPosts) {
    const postsContainer = document.getElementById('posts');
    postsContainer.innerHTML = filteredPosts.map(post => \`
        <article class=\"post\">
            <h2>\${post.title}</h2>
            <p class=\"meta\">By \${post.author} on \${post.date}</p>
            <p>\${post.content}</p>
        </article>
    \`).join('');
}" >> js/app.js

git add .
git commit -m "Add search functionality"
git push -u origin feature-search
```

### Step 17: Create and Review PRs

**Both developers create PRs simultaneously.**

**Team Lead reviews:**

1. Review footer PR - approve and merge
2. Review search PR - request changes
   - "Could you add a search input field in the HTML?"
3. Developer 2 adds the input, pushes update
4. Team Lead approves and merges

### Step 18: Everyone Syncs

**All developers pull latest:**

```bash
git checkout main
git pull origin main
```

**Everyone now has all features!**

## Expected Outcome

After completing this exercise:

1. Simulated multi-developer workflow
2. Handled merge conflicts in team setting
3. Reviewed and merged pull requests
4. Coordinated simultaneous development
5. Kept repository in sync across team

**Verify:**

```bash
# Latest main has all features
git log --oneline --graph --all

# Clean working directory
git status

# All branches merged
git branch -a
```

## Team Workflow Best Practices

### 1. Communication

**Before starting work:**
- Announce what you're working on
- Check if anyone else is working on same files
- Coordinate with team

**During work:**
- Push regularly
- Update team on progress
- Ask for help when stuck

**After work:**
- Create PRs promptly
- Respond to reviews quickly
- Update team on completion

### 2. Pull Before Push

```bash
# Always pull latest before starting
git checkout main
git pull

# Create branch from latest main
git checkout -b feature-name

# Before pushing, update with main
git checkout main
git pull
git checkout feature-name
git merge main  # Resolve conflicts locally
git push
```

### 3. Small, Focused PRs

**Good PR:**
- One feature or fix
- Under 400 lines
- Clear description
- Easy to review

**Bad PR:**
- Multiple unrelated changes
- Thousands of lines
- No description
- Touches everything

### 4. Code Review Etiquette

**As Author:**
- Write clear descriptions
- Respond to all comments
- Don't take feedback personally
- Make requested changes promptly

**As Reviewer:**
- Be constructive and kind
- Explain your reasoning
- Suggest solutions
- Approve or request changes clearly

### 5. Branch Naming Convention

```
feature/short-description    # New features
bugfix/issue-description     # Bug fixes
hotfix/critical-fix          # Urgent fixes
chore/task-description       # Maintenance
docs/documentation-update    # Documentation
```

### 6. Commit Message Convention

```
type: short description

Detailed explanation of what and why

Closes #123
```

**Types:** feat, fix, docs, style, refactor, test, chore

## Common Team Scenarios

### Scenario 1: Two People Edit Same Line

```
Dev 1: changes line 10
Dev 2: changes line 10
Dev 1 merges first
Dev 2 gets conflict → resolves → merges
```

### Scenario 2: Stale Branch

```
Feature branch is 20 commits behind main
→ git merge main into feature branch
→ Resolve conflicts
→ Create PR
```

### Scenario 3: PR Needs Changes

```
Reviewer requests changes
→ Author makes changes
→ Commits to same branch
→ Pushes (PR auto-updates)
→ Reviewer re-reviews
→ Approves and merges
```

### Scenario 4: Emergency Hotfix

```
Bug in production
→ Create hotfix branch from main
→ Fix bug
→ Fast-track review
→ Merge immediately
→ All devs pull latest
```

## Troubleshooting Team Issues

### Problem: Constant conflicts

**Solutions:**
- Divide work by files/modules
- Communicate before starting work
- Pull frequently
- Merge main into feature branches regularly

### Problem: PRs are too large

**Solutions:**
- Break features into smaller pieces
- Create multiple sequential PRs
- Use feature flags for incomplete work

### Problem: Slow code reviews

**Solutions:**
- Set team SLA (e.g., review within 24 hours)
- Rotate review responsibilities
- Keep PRs small for faster review

### Problem: Conflicting approaches

**Solutions:**
- Discuss in PR comments
- Have team meeting if needed
- Document decisions in README
- Create style guide

### Problem: Main branch is broken

**Solutions:**
- Use branch protection rules
- Require PR reviews before merge
- Set up CI/CD for automated testing
- Revert breaking commit immediately

## Bonus Challenges

### Challenge 1: Set Up Branch Protection

On GitHub:
1. Settings > Branches
2. Add rule for `main`
3. Enable:
   - Require PR before merge
   - Require approvals
   - Require status checks

### Challenge 2: Code Review Practice

Partner with someone:
- Review each other's PRs
- Leave constructive comments
- Request specific changes
- Approve when ready

### Challenge 3: Simulate Sprint

Create issues for features:
- Issue 1: User authentication
- Issue 2: Comment system
- Issue 3: User profiles

Divide among team, work simultaneously, integrate.

### Challenge 4: Handle Rebase Workflow

```bash
# Instead of merge, rebase
git checkout feature-branch
git rebase main

# Resolve conflicts during rebase
git add .
git rebase --continue

# Force push (only to feature branch!)
git push --force-with-lease
```

### Challenge 5: Use Git Hooks

Set up pre-commit hook:

```bash
# .git/hooks/pre-commit
#!/bin/sh
npm run lint
npm test
```

Runs checks before every commit.

## Real-World Team Workflow

```
1. Morning:
   - Check Slack/email
   - Pull latest main
   - Review assigned PRs

2. During Day:
   - Work on assigned feature/issue
   - Commit frequently with good messages
   - Push branch regularly
   - Create PR when feature complete

3. Code Review:
   - Review teammates' PRs
   - Leave constructive feedback
   - Approve or request changes

4. Respond to Reviews:
   - Address feedback on your PRs
   - Update code as requested
   - Resolve conversations

5. End of Day:
   - Push all work
   - Update team on progress
   - Note any blockers
```

## Quick Reference

```bash
# Daily workflow
git checkout main
git pull
git checkout -b feature-name
# Work and commit
git push -u origin feature-name
# Create PR on GitHub

# Sync feature with main
git checkout feature-name
git merge main
# Resolve conflicts if any
git push

# After PR merged
git checkout main
git pull
git branch -d feature-name

# Review others' work
# On GitHub: Comment, approve, request changes
```

## Next Steps

Excellent work! You now understand:
- Real team collaboration workflows
- Handling concurrent development
- Code review processes
- Conflict resolution in teams
- Best practices for team projects

**Continue to:** [Exercise 10: Build Your Portfolio Repo](exercise-10.md)

Create a complete portfolio repository showcasing your Git skills!

---

**Amazing!** You're ready to work in any development team!
