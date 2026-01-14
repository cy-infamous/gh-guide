# GitHub Workshop Practice Exercises

This directory contains 10 hands-on exercises designed to build your Git and GitHub skills progressively. Complete them in order for the best learning experience.

## Exercise Overview

| # | Exercise | Difficulty | Time | Skills Covered |
|---|----------|-----------|------|----------------|
| 01 | [First Commit](exercise-01.md) | Beginner | 15 min | Initialize repo, git add, git commit |
| 02 | [Multiple Commits](exercise-02.md) | Beginner | 20 min | Commit messages, git log, best practices |
| 03 | [Pushing to GitHub](exercise-03.md) | Beginner | 25 min | Remote repos, git push, GitHub setup |
| 04 | [Branching & Merging](exercise-04.md) | Intermediate | 30 min | git branch, git checkout, git merge |
| 05 | [Merge Conflicts](exercise-05.md) | Intermediate | 35 min | Resolving conflicts, conflict markers |
| 06 | [Pull Requests](exercise-06.md) | Intermediate | 40 min | Fork, PR creation, code review |
| 07 | [Using .gitignore](exercise-07.md) | Beginner | 20 min | Ignore files, patterns, best practices |
| 08 | [Undoing Changes](exercise-08.md) | Intermediate | 30 min | git restore, git reset, git revert |
| 09 | [Collaborative Workflow](exercise-09.md) | Advanced | 45 min | Team workflow, syncing, collaboration |
| 10 | [Portfolio Project](exercise-10.md) | Advanced | 60 min | Complete project setup and deployment |

## Learning Path

### Level 1: Git Basics (Exercises 1-3)
Start here if you're new to Git. These exercises cover the fundamental commands and concepts you'll use daily.

**After completing Level 1, you should be able to:**
- Initialize a Git repository
- Make commits with good messages
- Push code to GitHub
- View your commit history

### Level 2: Branching & Collaboration (Exercises 4-6)
These exercises introduce Git's powerful branching features and collaborative workflows.

**After completing Level 2, you should be able to:**
- Create and merge branches
- Resolve merge conflicts
- Make pull requests
- Review code on GitHub

### Level 3: Advanced Workflows (Exercises 7-10)
Master professional Git workflows and build a complete project.

**After completing Level 3, you should be able to:**
- Manage repository files properly
- Fix mistakes safely
- Work in a team environment
- Set up and maintain a professional portfolio

## Before You Start

### Prerequisites

1. **Git Installed**: Verify with `git --version`
2. **GitHub Account**: Sign up at [github.com](https://github.com)
3. **Text Editor**: VS Code, Sublime, or any editor
4. **Terminal Access**: Command Prompt, PowerShell, or terminal

### Setup Checklist

- [ ] Git is installed and configured
- [ ] GitHub account created
- [ ] Git username configured: `git config --global user.name "Your Name"`
- [ ] Git email configured: `git config --global user.email "your.email@example.com"`
- [ ] SSH keys set up (optional but recommended)
- [ ] Practice folder created (e.g., `~/git-workshop`)

### Recommended Setup

```bash
# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Set default branch name to main
git config --global init.defaultBranch main

# Better log output
git config --global alias.lg "log --oneline --graph --all"

# Create practice directory
mkdir git-workshop
cd git-workshop
```

## How to Use These Exercises

### For Self-Learners

1. **Read the objective** to understand the goal
2. **Check prerequisites** before starting
3. **Follow step-by-step instructions** carefully
4. **Verify expected outcomes** to ensure success
5. **Try bonus challenges** to deepen understanding
6. **Review troubleshooting** if you get stuck

### For Workshop Instructors

Each exercise includes:
- Clear learning objectives
- Estimated completion time
- Step-by-step instructions
- Expected outcomes for verification
- Common troubleshooting issues
- Bonus challenges for fast learners

**Teaching Tips:**
- Demonstrate each exercise before students start
- Walk around to help students who are stuck
- Encourage students to help each other
- Use bonus challenges to keep advanced students engaged
- Share the troubleshooting section proactively

### For Teams

Use these exercises for:
- Onboarding new developers
- Git skill assessment
- Team workshops and training
- Establishing team Git conventions

## Exercise Completion Checklist

Track your progress:

- [ ] Exercise 01: First Commit
- [ ] Exercise 02: Multiple Commits with Meaningful Messages
- [ ] Exercise 03: Pushing to GitHub
- [ ] Exercise 04: Creating and Merging Branches
- [ ] Exercise 05: Fixing a Merge Conflict
- [ ] Exercise 06: Making a Pull Request
- [ ] Exercise 07: Using .gitignore
- [ ] Exercise 08: Undoing Changes
- [ ] Exercise 09: Collaborative Workflow Simulation
- [ ] Exercise 10: Build Your Portfolio Repo

## Additional Resources

### Reference Materials

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Pro Git Book](https://git-scm.com/book/en/v2) (Free)
- [GitHub Learning Lab](https://lab.github.com/)

### Workshop Diagrams

Refer to these diagrams while completing exercises:
- [Git Workflow](../diagrams/git-workflow.md)
- [GitHub Workflow](../diagrams/github-workflow.md)
- [Branching Strategy](../diagrams/branching-strategy.md)
- [Collaboration Flow](../diagrams/collaboration-flow.md)
- [Repository Structure](../diagrams/repository-structure.md)

### Cheat Sheets

**Essential Commands:**
```bash
# Setup
git init                    # Initialize repository
git clone <url>            # Clone repository

# Basic workflow
git status                 # Check status
git add <file>            # Stage file
git commit -m "message"   # Commit changes
git push                   # Push to remote

# Branching
git branch <name>         # Create branch
git checkout <name>       # Switch branch
git merge <name>          # Merge branch

# Viewing history
git log                   # View commits
git diff                  # View changes
```

## Getting Help

### During Exercises

1. **Check troubleshooting section** in each exercise
2. **Refer to diagrams** for visual understanding
3. **Use `git help <command>`** for command documentation
4. **Ask for help** in your workshop or online community

### Online Resources

- **Stack Overflow**: Search for error messages
- **GitHub Community**: [github.community](https://github.community)
- **Git Documentation**: [git-scm.com](https://git-scm.com)
- **Discord/Slack**: Join Git/GitHub communities

## Tips for Success

1. **Type commands yourself**: Don't copy-paste everything
2. **Read error messages**: They often tell you exactly what's wrong
3. **Use git status often**: Know the state of your repository
4. **Commit frequently**: Small, focused commits are best
5. **Don't fear mistakes**: You can always undo changes
6. **Experiment**: Try things in a test repository
7. **Help others**: Teaching reinforces learning

## What's Next?

After completing all exercises:

1. **Build real projects**: Apply skills to actual development
2. **Contribute to open source**: Practice collaboration
3. **Learn advanced topics**: Rebasing, cherry-picking, submodules
4. **Explore GitHub features**: Actions, Projects, Discussions
5. **Join the community**: Participate in GitHub discussions

## Feedback

Found an issue or have a suggestion? Please let us know!

- Open an issue on the workshop repository
- Suggest improvements to exercises
- Share your experience completing the exercises

## License

These exercises are provided for educational purposes. Feel free to use and share with attribution.

---

Ready to start? Begin with [Exercise 01: First Commit](exercise-01.md)!
