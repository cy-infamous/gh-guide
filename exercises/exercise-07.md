# Exercise 07: Using .gitignore

## Objective

Learn how to use `.gitignore` to keep your repository clean by excluding temporary files, sensitive data, dependencies, and other files that shouldn't be tracked by Git.

**Time Estimate:** 20 minutes

**Difficulty:** Beginner

## What You'll Learn

- What `.gitignore` is and why it's important
- How to create and use `.gitignore`
- Common patterns and wildcards
- Platform-specific ignores
- How to untrack already-committed files
- `.gitignore` templates for different projects
- Global vs local `.gitignore`

## Prerequisites

- [ ] Completed previous exercises
- [ ] Understanding of git add and commit
- [ ] Basic file system knowledge

## Why Use .gitignore?

**Files you should NOT commit:**
- Dependencies (node_modules, venv, vendor)
- Build output (dist, build, *.exe)
- IDE settings (.vscode, .idea, *.swp)
- OS files (.DS_Store, Thumbs.db)
- Sensitive data (.env, secrets.json, *.key)
- Temporary files (*.log, *.tmp, cache)
- Large binaries

**Benefits:**
- Keeps repository size small
- Prevents accidental commits of secrets
- Reduces noise in git status
- Makes diffs cleaner
- Improves clone/pull speed

## Step-by-Step Instructions

### Step 1: Create a Project with Various Files

```bash
mkdir gitignore-practice
cd gitignore-practice
git init
```

Create a project structure:

```bash
# Main files
echo "# My Project" > README.md
echo "console.log('Hello');" > app.js

# Create some files we DON'T want to track

# OS files
echo "cache" > .DS_Store        # Mac
echo "cache" > Thumbs.db        # Windows

# Environment variables (sensitive!)
echo "API_KEY=secret123" > .env
echo "PASSWORD=admin" > config.txt

# Logs
echo "error log" > app.log
echo "debug info" > debug.log

# Build output
mkdir dist
echo "compiled code" > dist/bundle.js

# Dependencies
mkdir node_modules
echo "dependency" > node_modules/package1.js
echo "dependency" > node_modules/package2.js

# IDE files
mkdir .vscode
echo "{settings}" > .vscode/settings.json
```

### Step 2: Check Status Before .gitignore

```bash
git status
```

**Output shows ALL files:**
```
Untracked files:
  .DS_Store
  .env
  .vscode/
  Thumbs.db
  README.md
  app.js
  app.log
  config.txt
  debug.log
  dist/
  node_modules/
```

**This is messy!** We want to track only `README.md` and `app.js`.

### Step 3: Create .gitignore File

```bash
touch .gitignore
# OR on Windows:
type nul > .gitignore
```

Edit `.gitignore` with this content:

```gitignore
# Environment variables and secrets
.env
config.txt
*.key
*.pem

# Dependencies
node_modules/
vendor/
bower_components/

# Build output
dist/
build/
*.exe
*.out

# Logs
*.log
logs/

# OS files
.DS_Store
Thumbs.db
desktop.ini

# IDE and editor files
.vscode/
.idea/
*.swp
*.swo
*~

# Temporary files
*.tmp
*.temp
cache/
.cache/
```

### Step 4: Check Status After .gitignore

```bash
git status
```

**Output is now clean:**
```
Untracked files:
  .gitignore
  README.md
  app.js
```

**Perfect!** Only the files we want to track are shown.

### Step 5: Commit .gitignore and Project Files

```bash
git add .gitignore README.md app.js

git commit -m "Initial commit with .gitignore

- Added .gitignore to exclude unwanted files
- Ignoring dependencies, logs, and OS files
- Ignoring sensitive environment variables"
```

### Step 6: Verify Ignored Files

Create a new log file:

```bash
echo "new error" > error.log
git status
```

**Notice:** `error.log` doesn't show up! It's being ignored.

**To see ignored files:**

```bash
git status --ignored
```

**Output:**
```
Ignored files:
  .DS_Store
  .env
  Thumbs.db
  app.log
  config.txt
  debug.log
  error.log
  dist/
  node_modules/
  .vscode/
```

### Step 7: Practice Pattern Matching

Let's understand `.gitignore` patterns.

Create test files:

```bash
# Create various test files
echo "test" > test1.txt
echo "test" > test2.txt
echo "test" > important.test
echo "test" > data.json
echo "test" > data.backup.json
```

Update `.gitignore`:

```gitignore
# Ignore all .txt files
*.txt

# But track important.txt
!important.txt

# Ignore all .json files in root
/*.json

# Ignore any file named backup
*backup*
```

**Check status:**

```bash
git status
```

**Result:**
- `test1.txt` and `test2.txt` - ignored (*.txt)
- `important.test` - tracked (different extension)
- `data.json` - ignored (/*.json in root)
- `data.backup.json` - ignored (*backup*)

### Step 8: Untrack Already Committed Files

**Scenario:** You accidentally committed a file that should be ignored.

```bash
# Accidentally commit .env file
echo "SECRET=password" > .env
git add .env
git commit -m "Accidentally committed .env"

# Now add it to .gitignore
echo ".env" >> .gitignore

# Check status
git status
```

**Problem:** `.env` is still tracked! Adding to `.gitignore` doesn't untrack existing files.

**Solution: Untrack the file**

```bash
# Remove from Git but keep local file
git rm --cached .env

# Commit the removal
git commit -m "Remove .env from tracking"
```

Now `.env` is untracked but still exists locally.

**Verify:**

```bash
git status  # .env not shown
ls          # .env still exists
```

## Understanding .gitignore Patterns

### Basic Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| `file.txt` | Exact filename | `file.txt` |
| `*.log` | All .log files | `app.log`, `error.log` |
| `temp/` | Directory | `temp/` and all contents |
| `/root.txt` | File in root only | `/root.txt` not `/sub/root.txt` |
| `**/foo` | foo in any directory | `a/foo`, `a/b/foo` |
| `foo/**` | Everything in foo/ | All files under `foo/` |

### Wildcards

| Wildcard | Meaning | Example |
|----------|---------|---------|
| `*` | Any characters | `*.txt` matches `file.txt` |
| `?` | Single character | `?.log` matches `a.log` |
| `**` | Any directories | `**/tmp` matches `a/tmp`, `a/b/tmp` |
| `[abc]` | One of the characters | `file[123].txt` |

### Negation

```gitignore
# Ignore all .txt files
*.txt

# But track important.txt
!important.txt

# Ignore all files in logs/ except errors/
logs/*
!logs/errors/
```

### Comments

```gitignore
# This is a comment

*.log  # Inline comment (not recommended)

# TODO: Add more patterns later
```

## Common .gitignore Templates

### Node.js Project

```gitignore
# Dependencies
node_modules/
npm-debug.log
yarn-error.log
package-lock.json

# Environment
.env
.env.local
.env.*.local

# Build
dist/
build/
*.tsbuildinfo

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### Python Project

```gitignore
# Virtual environment
venv/
env/
ENV/
.venv

# Python cache
__pycache__/
*.py[cod]
*$py.class
*.so

# Distribution
dist/
build/
*.egg-info/

# Environment
.env
.venv

# IDE
.vscode/
.idea/
*.swp

# Testing
.pytest_cache/
.coverage
htmlcov/
```

### Java Project

```gitignore
# Compiled class file
*.class

# Package Files
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# Build
target/
build/
out/

# IDE
.idea/
*.iml
.vscode/

# OS
.DS_Store
```

### Web Project

```gitignore
# Dependencies
node_modules/

# Environment
.env
.env.local

# Build
dist/
build/
*.bundle.js

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/
```

## Global .gitignore

Create a global `.gitignore` for OS and IDE files:

```bash
# Create global .gitignore
touch ~/.gitignore_global

# Configure Git to use it
git config --global core.excludesfile ~/.gitignore_global
```

**Edit `~/.gitignore_global`:**

```gitignore
# OS Files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db
desktop.ini

# Editor Files
.vscode/
.idea/
*.swp
*.swo
*~
.sublime-project
.sublime-workspace

# Personal Notes
TODO.md
NOTES.md
scratch.txt
```

**Benefits:**
- Apply to all repositories
- Don't need to add OS files to every project
- Keep project `.gitignore` focused on project-specific files

## Expected Outcome

After completing this exercise:

1. Created and used `.gitignore` effectively
2. Understand pattern matching
3. Know how to untrack committed files
4. Can create project-specific ignore rules
5. Set up global `.gitignore`

**Verify:**

```bash
# Only intended files tracked
git ls-files

# .gitignore is committed
git log --oneline

# Ignored files not shown in status
git status

# Can view ignored files when needed
git status --ignored
```

## Best Practices

### 1. Create .gitignore Early

Add `.gitignore` in your first commit, before adding other files.

### 2. Use Templates

Start with templates:
- [GitHub's .gitignore templates](https://github.com/github/gitignore)
- gitignore.io - Generate custom .gitignore

### 3. Be Specific

```gitignore
# Bad - too broad
*

# Good - specific
*.log
temp/
.env
```

### 4. Document Your Rules

```gitignore
# Build output - regenerated by 'npm run build'
dist/
build/

# API keys - never commit!
.env
config/secrets.json
```

### 5. Never Commit Secrets

**Always ignore:**
- `.env` files
- API keys
- Passwords
- Private keys (*.pem, *.key)
- Tokens

### 6. Ignore Generated Files

Don't commit files that can be regenerated:
- Dependencies (node_modules)
- Build output (dist, build)
- Compiled code (*.pyc, *.class)

## Troubleshooting

### Problem: .gitignore not working

**Cause:** File already tracked before adding to `.gitignore`

**Solution:**

```bash
# Untrack the file
git rm --cached filename

# Or untrack directory
git rm -r --cached directory/

# Commit the change
git commit -m "Untrack ignored files"
```

### Problem: Need to track a file in ignored directory

**Example:** Want to track `logs/README.md` but ignore other logs

```gitignore
# Ignore logs directory
logs/*

# But track README
!logs/README.md
```

### Problem: .gitignore itself being ignored

**Check:**

```bash
git check-ignore -v .gitignore
```

If output shows it's ignored, you have a pattern catching it. Fix the pattern.

### Problem: Not sure why file is ignored

```bash
# Check which rule is ignoring the file
git check-ignore -v filename
```

**Output:**
```
.gitignore:5:*.log    app.log
```

Shows line 5 in `.gitignore` has `*.log` that matches `app.log`.

### Problem: Want to see all ignored files

```bash
# List all ignored files
git status --ignored

# Or shorter output
git ls-files --others --ignored --exclude-standard
```

### Problem: Accidentally committed secrets

**Immediate action:**

```bash
# Remove from Git
git rm --cached .env

# Add to .gitignore
echo ".env" >> .gitignore

# Commit
git commit -m "Remove secrets from tracking"

# Force push to rewrite history
git push --force
```

**Also:**
- Rotate/change all exposed secrets immediately
- Use tools like `git-secrets` to prevent this
- Consider using environment variable services

## Bonus Challenges

### Challenge 1: Create Project-Specific .gitignore

For a React project:

```gitignore
# Dependencies
node_modules/

# Production
/build

# Testing
/coverage

# Environment
.env.local
.env.development.local
.env.test.local
.env.production.local

# IDE
.vscode/
.idea/

# Misc
.DS_Store
npm-debug.log*
```

### Challenge 2: Use gitignore.io

Visit [gitignore.io](https://www.toptal.com/developers/gitignore)

Generate .gitignore for: Node, Python, VisualStudioCode, macOS

Compare with your manual version.

### Challenge 3: Create Nested .gitignore

You can have `.gitignore` in subdirectories:

```bash
# Root .gitignore
echo "*.log" > .gitignore

# Subdirectory .gitignore
mkdir docs
echo "!important.log" > docs/.gitignore
```

### Challenge 4: Clean Already Tracked Files

Remove all files that should be ignored:

```bash
# Preview what will be removed
git ls-files -i --exclude-standard

# Remove them from Git
git ls-files -i --exclude-standard | xargs git rm --cached

# Commit
git commit -m "Untrack files that should be ignored"
```

### Challenge 5: Create Global .gitignore

```bash
# Create global ignore file
cat > ~/.gitignore_global <<EOF
.DS_Store
.vscode/
.idea/
*.swp
*~
EOF

# Configure Git
git config --global core.excludesfile ~/.gitignore_global
```

## Real-World Applications

Professional projects always have `.gitignore`:

1. **Secrets Management:** Prevent credential leaks
2. **Repository Size:** Keep repos small and fast
3. **Build Artifacts:** Don't commit generated files
4. **Team Consistency:** Everyone ignores the same files
5. **CI/CD:** Ignore deployment configs
6. **Cross-Platform:** Handle OS differences

## Quick Reference

```bash
# Create .gitignore
touch .gitignore

# Untrack file but keep locally
git rm --cached filename

# Untrack directory
git rm -r --cached directory/

# Check why file is ignored
git check-ignore -v filename

# See ignored files
git status --ignored

# Force add ignored file
git add -f filename
```

### Common Patterns

```gitignore
# Match specific file
secret.txt

# Match pattern
*.log

# Match directory
node_modules/

# Match in root only
/config.json

# Negate (don't ignore)
!important.log

# Match in any subdirectory
**/temp

# Match all in directory
logs/**
```

## Next Steps

Great work! You now know:
- How to use `.gitignore` effectively
- Common patterns and wildcards
- How to handle already-tracked files
- Best practices for keeping repos clean

**Continue to:** [Exercise 08: Undoing Changes](exercise-08.md)

Learn how to safely undo mistakes and revert changes!

---

**Excellent!** Your repository is now clean and organized, and you'll never accidentally commit secrets!
