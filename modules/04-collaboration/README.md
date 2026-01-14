# Module 4: Collaboration Workflows

## Learning Objectives

By the end of this module, you will be able to:
- Fork and clone repositories to contribute to projects
- Create and manage Pull Requests
- Perform code reviews and provide constructive feedback
- Keep your fork synchronized with the original repository
- Use GitHub Issues to track and discuss work
- Follow best practices for collaborative development
- Contribute to open source projects with confidence

---

## Table of Contents

1. [Forking Repositories](#forking-repositories)
2. [Cloning Your Fork](#cloning-your-fork)
3. [Making Changes and Pushing](#making-changes-and-pushing)
4. [Creating Pull Requests](#creating-pull-requests)
5. [Code Review Basics](#code-review-basics)
6. [Commenting on Pull Requests](#commenting-on-pull-requests)
7. [Keeping Your Fork Updated](#keeping-your-fork-updated)
8. [GitHub Issues Basics](#github-issues-basics)
9. [Collaborative Workflow Example](#collaborative-workflow-example)
10. [Best Practices for Commit Messages](#best-practices-for-commit-messages)
11. [GitHub Etiquette](#github-etiquette)
12. [Practice Projects](#practice-projects)

---

## Forking Repositories

### What is a Fork?

A **fork** is your personal copy of someone else's repository. It lives in your GitHub account and allows you to freely experiment with changes without affecting the original project.

### Why Fork?

```
Original Repository (upstream)
         |
         | Fork (creates copy)
         v
Your Fork (origin)
         |
         | Clone (downloads locally)
         v
Your Local Machine
```

**Reasons to fork:**
- Contribute to projects you don't have write access to
- Use someone's project as a starting point for your own idea
- Experiment with changes before proposing them
- Learn from existing code by modifying it

### How to Fork a Repository

**Step-by-step:**

1. Navigate to the repository you want to fork on GitHub
2. Click the **Fork** button in the top-right corner
3. Select where to fork (your personal account or organization)
4. Wait a few seconds for GitHub to create your fork

**Real-world scenario:**
You found a great portfolio template on GitHub that you want to customize for yourself.

```bash
# On GitHub: Navigate to https://github.com/original-owner/portfolio-template
# Click "Fork" button
# Now you have: https://github.com/your-username/portfolio-template
```

### Understanding the Relationship

```
upstream (original)  ←--→  origin (your fork)  ←--→  local (your computer)
```

- **upstream**: The original repository you forked from
- **origin**: Your fork on GitHub
- **local**: Your copy on your computer

---

## Cloning Your Fork

After forking, you need to download (clone) your fork to work on it locally.

### Basic Clone Command

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git

# Navigate into the directory
cd REPOSITORY-NAME
```

### Verify Your Remote

```bash
# Check remote repositories
git remote -v

# Output:
# origin  https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git (fetch)
# origin  https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git (push)
```

### Adding the Upstream Remote

This is crucial for keeping your fork updated:

```bash
# Add the original repository as "upstream"
git remote add upstream https://github.com/ORIGINAL-OWNER/REPOSITORY-NAME.git

# Verify it was added
git remote -v

# Output now shows:
# origin    https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git (fetch)
# origin    https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git (push)
# upstream  https://github.com/ORIGINAL-OWNER/REPOSITORY-NAME.git (fetch)
# upstream  https://github.com/ORIGINAL-OWNER/REPOSITORY-NAME.git (push)
```

### Common Pitfall

**Mistake:** Cloning the original repository instead of your fork
**Problem:** You won't be able to push changes
**Solution:** Always clone YOUR fork, then add upstream as a remote

---

## Making Changes and Pushing

### The Standard Workflow

```bash
# 1. Create a new branch for your changes
git checkout -b feature/add-dark-mode

# 2. Make your changes in your editor
# Edit files...

# 3. Check what you've changed
git status

# 4. Stage your changes
git add .

# 5. Commit with a descriptive message
git commit -m "Add dark mode toggle to navigation"

# 6. Push to YOUR fork
git push origin feature/add-dark-mode
```

### Real-world Example: Fixing a Typo

```bash
# You found a typo in the documentation

# 1. Create a branch
git checkout -b fix/readme-typo

# 2. Fix the typo in README.md
# Change "developement" to "development"

# 3. Stage and commit
git add README.md
git commit -m "Fix typo in README: developement -> development"

# 4. Push to your fork
git push origin fix/readme-typo
```

### Pushing Your First Branch

The first time you push a new branch:

```bash
git push -u origin feature/new-feature

# -u (or --set-upstream) sets the branch to track the remote branch
# After this, you can just use: git push
```

---

## Creating Pull Requests

### What is a Pull Request (PR)?

A Pull Request is a way to propose your changes to the original repository. It's called a "request" because you're requesting that the maintainers "pull" your changes into their project.

### Step-by-Step: Creating a PR

**1. Push Your Changes (as shown above)**

```bash
git push origin feature/add-login-page
```

**2. Open GitHub**

Navigate to your fork on GitHub. You'll see a banner:

```
branch feature/add-login-page had recent pushes
[Compare & pull request]
```

**3. Click "Compare & pull request"**

**4. Fill Out the PR Form:**

```
Title: Add user login page with authentication

Description:
## What does this PR do?
Adds a new login page with:
- Username and password fields
- Form validation
- JWT authentication

## Why is this change needed?
Addresses issue #42 - users need to authenticate to access features

## How has this been tested?
- Manual testing with valid/invalid credentials
- Added unit tests for validation logic

## Screenshots (if applicable)
[Include images of the login page]

## Related Issues
Closes #42
```

**5. Select the Base and Compare Branches:**

- **Base repository**: `original-owner/repo` (where you want changes to go)
- **Base branch**: Usually `main` or `develop`
- **Head repository**: `your-username/repo` (your fork)
- **Compare branch**: `feature/add-login-page` (your feature branch)

**6. Review the Changes**

Scroll down to see the diff (what you've changed)

**7. Click "Create Pull Request"**

### PR Templates

Many projects use PR templates. GitHub will auto-fill the description with:

```markdown
## Description
<!-- Describe your changes -->

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] I have tested my changes
- [ ] I have updated the documentation
- [ ] My code follows the project's style guidelines
```

### Common Pitfalls

**Pitfall 1:** Creating PR from wrong branch
- **Solution:** Always create a new branch for each feature

**Pitfall 2:** Too many unrelated changes in one PR
- **Solution:** Keep PRs focused on a single feature or fix

**Pitfall 3:** No description
- **Solution:** Always explain WHAT you changed and WHY

---

## Code Review Basics

### What is Code Review?

Code review is the process of examining someone's code changes before merging them. It helps:
- Catch bugs before they reach production
- Maintain code quality and consistency
- Share knowledge across the team
- Ensure best practices are followed

### As a Reviewer: What to Look For

**1. Functionality**
- Does the code do what it's supposed to?
- Are there any obvious bugs?

**2. Code Quality**
- Is the code readable and maintainable?
- Are variables and functions well-named?
- Is there unnecessary complexity?

**3. Testing**
- Are there adequate tests?
- Do all tests pass?

**4. Documentation**
- Are comments helpful (not redundant)?
- Is the README updated if needed?

**5. Style**
- Does it follow the project's coding conventions?
- Is formatting consistent?

### Review Checklist

```markdown
- [ ] Code works as described
- [ ] No obvious bugs or security issues
- [ ] Code is readable and well-organized
- [ ] Tests are included and passing
- [ ] Documentation is updated
- [ ] Follows project conventions
- [ ] No unnecessary changes (formatting, unrelated files)
```

### How to Conduct a Review

**1. Read the PR Description First**
- Understand what the PR is trying to accomplish
- Check if there are specific areas to focus on

**2. Look at the Big Picture**
- Review the overall approach before diving into details
- Check if there's a simpler way to accomplish the goal

**3. Examine the Code**
- Read through each file
- Check for potential issues
- Note anything unclear

**4. Test Locally (if needed)**
```bash
# Fetch the PR branch
git fetch upstream pull/123/head:pr-123
git checkout pr-123

# Test the changes
npm test
npm start
```

---

## Commenting on Pull Requests

### Types of Comments

**1. Inline Comments**
- Comment on specific lines of code
- Click the "+" icon next to the line number

**2. General Comments**
- Comment on the overall PR
- Use the main comment box at the bottom

**3. Review Comments**
- Submit all comments together as a review
- Choose: Comment, Approve, or Request Changes

### Writing Effective Comments

**Good Comments:**

```
✅ Consider using `const` instead of `let` since this value
doesn't change. This prevents accidental reassignment.

✅ Great addition! However, have you considered what happens
if the API returns null? We might want to add error handling here.

✅ This is clever! Could you add a comment explaining the
algorithm? It'll help future maintainers.

✅ Nitpick: Missing semicolon at the end of line 42.
```

**Poor Comments:**

```
❌ This is wrong.
(Not specific, not helpful)

❌ I don't like this approach.
(No explanation or alternative)

❌ Why did you do it this way?
(Sounds accusatory instead of curious)

❌ Everyone knows you should use const here.
(Condescending, not everyone knows everything)
```

### The "Yes, and..." Approach

Instead of just pointing out problems, suggest solutions:

```
I see the concern with performance here. What if we cached
the results? Something like:

const cache = new Map();
function getData(id) {
  if (cache.has(id)) return cache.get(id);
  const data = fetchData(id);
  cache.set(id, data);
  return data;
}

What do you think?
```

### Handling Feedback as the PR Author

**1. Don't Take It Personally**
- Reviews are about the code, not you
- Everyone's code gets reviewed, even senior developers

**2. Respond to All Comments**
```
✅ "Good catch! Fixed in 1a2b3c4"
✅ "I considered that, but went with this approach because..."
✅ "Interesting idea! Let me try that."
```

**3. Ask for Clarification**
```
"I'm not sure I understand. Could you explain what you mean by...?"
"Could you provide an example of how you'd approach this?"
```

**4. Make Changes in New Commits**
```bash
# Make the requested changes
git add .
git commit -m "Address review feedback: improve error handling"
git push origin feature-branch

# Your PR automatically updates!
```

### Emoji Conventions (optional but common)

```
🎉 Great work! Excited about this feature
🐛 This might be a bug
💭 Thinking/question/discussion point
🔧 Minor fix/nitpick
🚀 Performance improvement suggestion
📝 Documentation suggestion
⚠️  Warning/important concern
✅ Approved/looks good to me
```

---

## Keeping Your Fork Updated

### Why Keep Your Fork Updated?

```
Upstream (original repo)
   |
   |--> New commits
   |--> Bug fixes
   |--> New features

Your Fork
   |
   |--> Your old code (outdated!)
   |--> Missing new features
   |--> Might have conflicts later
```

### The Sync Workflow

**Step 1: Fetch Changes from Upstream**

```bash
# Fetch the latest changes from the original repo
git fetch upstream

# See what branches are available
git branch -r
```

**Step 2: Merge Upstream Changes**

```bash
# Switch to your main branch
git checkout main

# Merge upstream changes into your main branch
git merge upstream/main

# Or use rebase (more on this later)
# git rebase upstream/main
```

**Step 3: Push to Your Fork**

```bash
# Update your fork on GitHub
git push origin main
```

### Complete Example

```bash
# Starting point: You forked a repo 2 weeks ago
# The original repo has new changes

# 1. Make sure you're on main
git checkout main

# 2. Fetch upstream changes
git fetch upstream

# Output:
# remote: Counting objects: 50, done.
# remote: Compressing objects: 100% (30/30), done.
# remote: Total 50 (delta 20), reused 50 (delta 20)
# Unpacking objects: 100% (50/50), done.

# 3. Merge upstream into your main
git merge upstream/main

# Output:
# Updating a1b2c3d..e4f5g6h
# Fast-forward
#  README.md | 10 +++++++---
#  src/app.js | 5 +++--
#  2 files changed, 10 insertions(+), 5 deletions(-)

# 4. Push to your fork
git push origin main

# Output:
# To https://github.com/your-username/repo.git
#    a1b2c3d..e4f5g6h  main -> main
```

### Updating a Feature Branch

If you're working on a feature branch while upstream changes:

```bash
# You're working on: feature/add-search
# Upstream/main has new changes

# 1. Update your local main first
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# 2. Update your feature branch
git checkout feature/add-search
git merge main

# Or rebase for cleaner history:
# git rebase main

# 3. Push your updated feature branch
git push origin feature/add-search
```

### Using GitHub's Sync Fork Button

GitHub now has a "Sync fork" button:

```
On your fork's page:
[Sync fork] ▼
"This branch is 5 commits behind original-owner:main"
[Update branch]
```

**Pros:**
- Quick and easy
- No command line needed

**Cons:**
- Only syncs the default branch (main)
- Your local copy is still out of date

**Still need to:**
```bash
git checkout main
git pull origin main
```

---

## GitHub Issues Basics

### What are Issues?

Issues are a way to track:
- Bugs
- Feature requests
- Questions
- Documentation improvements
- Project tasks

### Anatomy of an Issue

```
Title: [Bug] Login button not responding on mobile devices

Labels: bug, mobile, high-priority

Description:
## Description
When accessing the login page on mobile (tested iOS Safari
and Chrome), the login button does not respond to taps.

## Steps to Reproduce
1. Open site on mobile device
2. Navigate to /login
3. Fill in username and password
4. Tap the login button
5. Nothing happens

## Expected Behavior
Should submit form and redirect to dashboard

## Actual Behavior
Button doesn't respond to touch

## Environment
- Device: iPhone 12
- OS: iOS 15.2
- Browser: Safari 15.2

## Screenshots
[Include screenshot]

## Possible Solution
Might be related to z-index on the overlay div. The button
might be hidden behind another element.
```

### Creating an Issue

**1. Navigate to the Issues Tab**

```
repository → Issues → New Issue
```

**2. Choose a Template (if available)**

Many repos have templates:
- Bug Report
- Feature Request
- Question
- Custom

**3. Fill in Details**

Be specific and provide context:
```markdown
## Problem
Cannot install dependencies on Windows 10

## What I Tried
npm install

## Error Message
ENOENT: no such file or directory, open 'package.json'

## Environment
- OS: Windows 10
- Node: v16.13.0
- npm: 8.1.0
```

**4. Add Labels, Assignees, Projects (if you have permission)**

### Working with Issues

**Referencing Issues in Commits:**

```bash
git commit -m "Fix mobile login button issue (#123)"

# When this is pushed, it automatically links to issue #123
```

**Closing Issues Automatically:**

```bash
git commit -m "Add error handling for API calls

Fixes #45
Closes #67
Resolves #89"

# When merged to main, these issues close automatically
```

**In Pull Requests:**

```markdown
## Related Issues
Closes #123
Addresses #456
```

### Issue Labels

Common labels and their meanings:

```
bug             - Something isn't working
enhancement     - New feature or request
documentation   - Improvements or additions to docs
good first issue - Good for newcomers
help wanted     - Extra attention is needed
question        - Further information is requested
wontfix         - This will not be worked on
duplicate       - This issue already exists
invalid         - This doesn't seem right
```

### Issue Best Practices

**Do:**
- Search for existing issues before creating a new one
- Provide complete information
- Be respectful and patient
- Update the issue if you find new information

**Don't:**
- Create issues for support questions (use Discussions instead)
- Be vague ("It doesn't work")
- Demand immediate fixes
- Hijack existing issues with unrelated problems

---

## Collaborative Workflow Example

Let's walk through a complete real-world scenario: Contributing to an open source project.

### Scenario: Contributing to a Portfolio Template

You found a portfolio template project and want to add a dark mode feature.

### Complete Workflow

**Step 1: Find and Fork the Repository**

```
1. Go to: github.com/awesome-dev/portfolio-template
2. Click "Fork" → Select your account
3. You now have: github.com/your-username/portfolio-template
```

**Step 2: Clone Your Fork**

```bash
# Clone your fork
git clone https://github.com/your-username/portfolio-template.git
cd portfolio-template

# Add upstream remote
git remote add upstream https://github.com/awesome-dev/portfolio-template.git

# Verify
git remote -v
```

**Step 3: Create an Issue (Optional but Recommended)**

```
Navigate to ORIGINAL repo: awesome-dev/portfolio-template
Click: Issues → New Issue

Title: Feature Request: Add Dark Mode Toggle

Description:
I'd like to add a dark mode feature to improve accessibility
and user preference. This would include:
- Toggle button in the navigation
- Dark color scheme
- Persistent preference (localStorage)

I'm happy to work on this. Would this be a welcome addition?
```

Wait for maintainer response:
```
Maintainer: "This sounds great! Please go ahead. Make sure
to test on multiple browsers."
```

**Step 4: Create a Feature Branch**

```bash
# Make sure you're on main
git checkout main

# Pull latest changes
git pull upstream main

# Create feature branch
git checkout -b feature/dark-mode
```

**Step 5: Develop the Feature**

```bash
# Create/edit files
# - Add dark mode CSS
# - Add toggle button
# - Add JavaScript for switching

# Check your changes
git status

# Stage changes
git add css/dark-mode.css
git add js/theme-toggle.js
git add index.html

# Commit with descriptive message
git commit -m "Add dark mode toggle with persistent preference

- Implement dark color scheme in CSS
- Add toggle button to navigation
- Store user preference in localStorage
- Add smooth transition animations

Addresses #123"
```

**Step 6: Test Thoroughly**

```bash
# Test in different browsers
# - Chrome ✓
# - Firefox ✓
# - Safari ✓

# Test different scenarios
# - Toggle works ✓
# - Preference persists on reload ✓
# - Accessible (keyboard navigation) ✓
```

**Step 7: Push to Your Fork**

```bash
git push -u origin feature/dark-mode
```

**Step 8: Create Pull Request**

```
1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. Fill out the PR template:

Title: Add dark mode toggle with persistent preference

Description:
## What does this PR do?
Adds a dark mode feature with:
- Toggle button in navigation bar
- Complete dark color scheme
- Persistent user preference (localStorage)
- Smooth transitions

## Why is this needed?
Addresses #123 - Improves accessibility and user experience

## How has it been tested?
- ✅ Tested on Chrome, Firefox, Safari
- ✅ Toggle functionality works
- ✅ Preference persists across sessions
- ✅ Keyboard accessible
- ✅ No console errors

## Screenshots
[Before] [After - Light] [After - Dark]

## Related Issues
Closes #123

4. Click "Create Pull Request"
```

**Step 9: Respond to Review Feedback**

```
Reviewer comment:
"Great work! Could you add a media query to respect
prefers-color-scheme?"

Your response:
"Good idea! I'll add that."

# Make the changes
git add css/dark-mode.css
git commit -m "Add prefers-color-scheme media query"
git push origin feature/dark-mode

# PR automatically updates!
```

**Step 10: PR Gets Merged!**

```
Maintainer: "This looks great! Merging now. Thanks for
your contribution!"

[Merged by awesome-dev]
```

**Step 11: Clean Up**

```bash
# Switch back to main
git checkout main

# Update from upstream (now includes your changes!)
git pull upstream main

# Push to your fork
git push origin main

# Delete the feature branch
git branch -d feature/dark-mode
git push origin --delete feature/dark-mode

# 🎉 You're now an open source contributor!
```

---

## Best Practices for Commit Messages

### Why Good Commit Messages Matter

```bash
# Bad commit messages
git log --oneline
a1b2c3d update
e4f5g6h fix
h7i8j9k changes
k0l1m2n stuff

# Good commit messages
git log --oneline
a1b2c3d Add user authentication with JWT tokens
e4f5g6h Fix navbar overflow on mobile devices
h7i8j9k Update README with installation instructions
k0l1m2n Remove deprecated API endpoints
```

Good commit messages help:
- Understand what changed without reading code
- Track down when bugs were introduced
- Generate changelogs automatically
- Review pull requests efficiently

### The 7 Rules of a Great Commit Message

**1. Separate subject from body with a blank line**

```bash
git commit -m "Fix login validation" -m "
The login form was not validating email format correctly.
Added regex pattern to check for valid email structure.

Fixes #234"
```

**2. Limit the subject line to 50 characters**

```bash
✅ Add dark mode toggle to settings page
✅ Fix navbar overflow on mobile devices
❌ This commit adds a new feature to the settings page that allows users to toggle between light and dark mode themes
```

**3. Capitalize the subject line**

```bash
✅ Add user profile page
❌ add user profile page
```

**4. Do not end the subject line with a period**

```bash
✅ Update dependencies to latest versions
❌ Update dependencies to latest versions.
```

**5. Use the imperative mood in the subject line**

Think: "This commit will [your subject line]"

```bash
✅ Add feature
✅ Fix bug
✅ Update documentation
✅ Remove deprecated code

❌ Added feature
❌ Fixing bug
❌ Updates documentation
❌ Removed deprecated code
```

**6. Wrap the body at 72 characters**

```bash
git commit -m "Add email notification system" -m "
Implement email notifications for:
- New user registration
- Password reset requests
- Account changes

Uses SendGrid API for delivery. Email templates are
located in /templates/emails/.

Closes #456"
```

**7. Use the body to explain what and why, not how**

```bash
# Good
git commit -m "Switch from axios to fetch API" -m "
Reduce bundle size by removing axios dependency (32KB).
Fetch API is now supported in all target browsers.

This change reduces initial load time by ~200ms."

# Bad - The code shows HOW
git commit -m "Switch from axios to fetch API" -m "
Changed axios.get() to fetch().
Changed axios.post() to fetch() with POST method.
Updated all error handling to use .catch()."
```

### Conventional Commits

A popular commit message convention:

```bash
type(scope): subject

body

footer
```

**Types:**
```bash
feat:     New feature
fix:      Bug fix
docs:     Documentation changes
style:    Code style (formatting, semicolons, etc.)
refactor: Code change that neither fixes a bug nor adds a feature
perf:     Performance improvement
test:     Adding or updating tests
build:    Build system or dependencies
ci:       CI/CD changes
chore:    Other changes that don't modify src or test files
```

**Examples:**

```bash
feat(auth): add password reset functionality

fix(navbar): resolve mobile menu not closing on link click

docs(readme): update installation instructions for Windows

style(button): fix inconsistent spacing in button component

refactor(api): simplify error handling logic

perf(images): implement lazy loading for gallery

test(auth): add unit tests for login validation

build(deps): upgrade React from 17 to 18

ci(actions): add automated testing workflow

chore(cleanup): remove unused imports
```

### Commit Message Templates

Create a template file:

```bash
# ~/.gitmessage
# 50-character subject line

# 72-character wrapped longer description
# - What changed
# - Why it changed
# - Impact of the change

# Related issues: #
# Closes: #
```

Configure git to use it:

```bash
git config --global commit.template ~/.gitmessage
```

Now `git commit` opens your editor with the template.

### Real-world Examples

**Example 1: Bug Fix**

```bash
git commit -m "Fix memory leak in WebSocket connection" -m "
The WebSocket connection was not being properly closed when
the component unmounted, causing memory leaks in long-running
sessions.

Added cleanup function to close connection and remove event
listeners on component unmount.

Fixes #789"
```

**Example 2: Feature Addition**

```bash
git commit -m "feat(search): add fuzzy search with highlighting" -m "
Implement fuzzy search algorithm for better search results.
Highlights matching characters in search results.

- Uses Fuse.js for fuzzy matching
- Highlights up to 3 best matches per result
- Configurable threshold (default: 0.4)

Closes #345"
```

**Example 3: Breaking Change**

```bash
git commit -m "feat(api)!: update authentication to use OAuth2" -m "
BREAKING CHANGE: Replace custom JWT authentication with OAuth2

Migration guide:
1. Update API_KEY to OAUTH_CLIENT_ID in .env
2. Replace login() with authenticateOAuth()
3. Update token refresh logic

Old API endpoints are deprecated and will be removed in v3.0.

Closes #567"
```

---

## GitHub Etiquette

### General Principles

**Be Respectful**
- Remember there are humans behind the code
- Avoid harsh criticism
- Assume good intentions

**Be Patient**
- Maintainers often work in their free time
- Responses may take days or weeks
- Your issue is not the only one

**Be Helpful**
- Provide complete information
- Search before asking
- Share your solutions if you fix it yourself

### Do's and Don'ts

### When Opening Issues

**Do:**
```markdown
✅ Search for existing issues first
✅ Provide complete reproduction steps
✅ Include environment information
✅ Use issue templates if provided
✅ Add screenshots or error logs
✅ Suggest possible solutions
```

**Don't:**
```markdown
❌ Write "This doesn't work" without details
❌ Demand immediate fixes
❌ Post duplicate issues
❌ Use issues for support questions
❌ Go off-topic in existing issues
```

### When Creating Pull Requests

**Do:**
```markdown
✅ Create issue first for major changes
✅ Keep PRs focused and small
✅ Write descriptive PR descriptions
✅ Test your changes thoroughly
✅ Follow the project's style guide
✅ Update documentation if needed
✅ Respond to review feedback promptly
```

**Don't:**
```markdown
❌ Submit massive PRs with many changes
❌ Include unrelated changes
❌ Ignore CI failures
❌ Force push after reviews started
❌ Take review feedback personally
❌ Submit untested code
```

### When Reviewing Code

**Do:**
```markdown
✅ Be constructive and specific
✅ Explain why, not just what
✅ Suggest alternatives
✅ Acknowledge good work
✅ Ask questions instead of commanding
✅ Approve when satisfied
```

**Don't:**
```markdown
❌ Be condescending or rude
❌ Nitpick unnecessarily
❌ Block PRs for style preferences
❌ Review too quickly without understanding
❌ Ghost the author after requesting changes
```

### Communication Examples

**Asking for Help:**

```markdown
❌ Bad:
"It's broken. Fix it!"

✅ Good:
"I'm experiencing an issue with [feature]. I've tried [X, Y, Z]
but I'm still getting [error]. Here's my environment: [details]

Could someone point me in the right direction?"
```

**Proposing Changes:**

```markdown
❌ Bad:
"Your code is terrible. I rewrote it."

✅ Good:
"I noticed [issue] in [location]. I think we could improve
performance by [suggestion]. I've implemented this in PR #123.

What do you think?"
```

**Disagreeing:**

```markdown
❌ Bad:
"You're wrong. This is the way to do it."

✅ Good:
"I see your point about [X], though I'm concerned about [Y].
Have you considered [alternative]? Maybe we could discuss the
trade-offs?"
```

### Cultural Considerations

**Timezone Awareness**
```
Instead of: "Why haven't you responded?"
Use: "Hope you're well! Just following up when you have a chance."
```

**Language Barriers**
```
Instead of: Assuming everyone speaks perfect English
Use: Clear, simple language. Be patient with grammar/spelling.
```

**Acknowledge Contributors**
```
"Thanks for taking the time to contribute!"
"Great catch! This would have been a nasty bug."
"This is a really clever solution!"
```

### Handling Disagreements

**1. Assume Positive Intent**
```
Instead of: "You obviously didn't read the docs"
Think: "Maybe they missed this part of the docs"
Say: "The documentation covers this in section X"
```

**2. Focus on the Problem, Not the Person**
```
Instead of: "You made a mistake"
Use: "There's an issue with this approach"
```

**3. Propose Solutions**
```
Instead of: "This won't work"
Use: "This might cause issues with X. What if we tried Y instead?"
```

**4. Know When to Take Discussions Offline**
```
"This is getting complex. Would you like to hop on a call to
discuss?"
```

### Being a Good Maintainer

**Acknowledge Contributions**
```
"Thanks for reporting this!"
"Appreciate the PR!"
"This is helpful context."
```

**Provide Clear Feedback**
```
Instead of: "Changes needed"
Use: "Could you update X and Y? Specifically: [detailed feedback]"
```

**Set Expectations**
```
"I'm traveling this week, will review when I'm back"
"This might take a few days - in the queue behind #45 and #67"
"Looking for 2 approvals before merging"
```

**Close Gracefully**
```
"Thanks for the idea, but this doesn't fit our current roadmap"
"We've decided to go a different direction, but we appreciate
your effort"
"This is a duplicate of #123, but your input is valuable"
```

---

## Practice Projects

### Project 1: First Open Source Contribution

**Objective:** Make your first contribution to an open source project

**Tasks:**
1. Find a repository with "good first issue" label
2. Fork and clone the repository
3. Fix the issue
4. Create a pull request
5. Respond to any feedback

**Recommended sites:**
- [github.com/topics/good-first-issue](https://github.com/topics/good-first-issue)
- [firstcontributions.github.io](https://firstcontributions.github.io/)
- [goodfirstissue.dev](https://goodfirstissue.dev/)

### Project 2: Collaborative Portfolio Site

**Objective:** Practice the fork-PR workflow with friends

**Setup:**
1. Create a portfolio template repository
2. Have friends fork it
3. Each person creates their own version
4. Create PRs to add links to everyone's portfolios
5. Review each other's PRs

### Project 3: Documentation Sprint

**Objective:** Improve documentation for a real project

**Tasks:**
1. Find a project with incomplete docs
2. Fork the repository
3. Improve documentation (README, comments, examples)
4. Create a PR with your improvements

**Focus on:**
- Clarity
- Completeness
- Examples
- Beginner-friendliness

### Project 4: Issue Triage Practice

**Objective:** Learn to manage issues effectively

**Tasks:**
1. Create a sample project repository
2. Open various types of issues:
   - Bug report
   - Feature request
   - Question
   - Documentation request
3. Practice labeling, assigning, and organizing
4. Close issues with appropriate messages

### Project 5: Code Review Simulation

**Objective:** Practice giving and receiving feedback

**Setup:**
1. Partner with someone
2. Each create a simple feature
3. Review each other's PRs
4. Provide constructive feedback
5. Make requested changes
6. Merge when approved

**Review for:**
- Code quality
- Best practices
- Potential bugs
- Documentation

---

## Common Pitfalls and Solutions

### Pitfall 1: Merge Conflicts

**Problem:**
```bash
git merge upstream/main
# CONFLICT (content): Merge conflict in index.html
```

**Solution:**
```bash
# 1. Open the conflicting file
# 2. Look for conflict markers:
<<<<<<< HEAD
Your changes
=======
Upstream changes
>>>>>>> upstream/main

# 3. Decide what to keep
# 4. Remove conflict markers
# 5. Stage and commit
git add index.html
git commit -m "Resolve merge conflict with upstream"
```

### Pitfall 2: Pushing to Wrong Remote

**Problem:**
```bash
git push upstream main
# ERROR: Permission denied
```

**Solution:**
```bash
# Always push to origin (your fork)
git push origin main

# Never push to upstream (you don't have permission)
```

### Pitfall 3: Outdated Fork

**Problem:**
Your PR shows conflicts with the base branch

**Solution:**
```bash
# Update your fork first
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# Update your feature branch
git checkout feature-branch
git merge main
git push origin feature-branch
```

### Pitfall 4: Too Many Commits

**Problem:**
Your PR has 47 commits like "fix typo", "update", "oops"

**Solution:**
```bash
# Squash commits before PR
git rebase -i HEAD~47

# In editor, change "pick" to "squash" for commits to combine
# Or squash when merging (if maintainer allows)
```

### Pitfall 5: Working on Main Branch

**Problem:**
You made changes directly on main

**Solution:**
```bash
# Create a branch from current state
git checkout -b feature-branch

# Reset main to upstream
git checkout main
git reset --hard upstream/main
git push origin main --force
```

---

## Resources for Further Learning

### Documentation
- [GitHub Docs - Collaborating](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [Git Book - Distributed Git](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)
- [Pro Git Book](https://git-scm.com/book/en/v2)

### Practice Platforms
- [First Contributions](https://github.com/firstcontributions/first-contributions)
- [GitHub Learning Lab](https://lab.github.com/)
- [Learn Git Branching](https://learngitbranching.js.org/)

### Finding Projects to Contribute To
- [Good First Issue](https://goodfirstissue.dev/)
- [Up For Grabs](https://up-for-grabs.net/)
- [CodeTriage](https://www.codetriage.com/)
- [GitHub Explore](https://github.com/explore)

### Style Guides
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Angular Commit Guidelines](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

### Articles and Tutorials
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)

### Videos
- [Git & GitHub Crash Course For Beginners](https://www.youtube.com/watch?v=SWYqp7iY_Tc)
- [How to Contribute to Open Source Projects](https://www.youtube.com/watch?v=yzeVMecydCE)

---

## Summary

In this module, you learned:

- ✅ How to fork repositories and understand the fork relationship
- ✅ The complete workflow for contributing to projects
- ✅ How to create effective Pull Requests
- ✅ Code review best practices
- ✅ Keeping your fork synchronized with upstream
- ✅ Using GitHub Issues for collaboration
- ✅ Writing professional commit messages
- ✅ GitHub etiquette and communication

**Key Takeaways:**

1. **Fork → Clone → Branch → Commit → Push → PR** is the standard contribution workflow
2. Good commit messages and PR descriptions are essential
3. Code review is about collaboration, not criticism
4. Keep your fork updated to avoid conflicts
5. Be respectful, patient, and helpful in all interactions

**Next Steps:**

1. Make your first open source contribution
2. Practice the complete workflow multiple times
3. Review code from others to learn different approaches
4. Join open source communities
5. Continue to Module 5: Advanced Git Topics

---

**You're now ready to collaborate effectively on GitHub!**

[← Previous: Module 3 - Branches & Merging](../03-branches-merging/README.md) | [Next: Module 5 - Advanced Topics →](../05-advanced/README.md)
