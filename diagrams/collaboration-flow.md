# Fork and Pull Request Workflow

## Description
This diagram illustrates the fork and pull request workflow, which is the standard way to contribute to open-source projects or collaborate on projects where you don't have direct write access.

## Fork and PR Overview

```mermaid
graph TB
    subgraph "Original Repository (upstream)"
    O[Original Repo<br/>github.com/owner/project]
    end

    subgraph "Your Fork (origin)"
    F[Your Fork<br/>github.com/yourname/project]
    end

    subgraph "Your Local Machine"
    L[Local Clone]
    end

    O -->|1. Fork| F
    F -->|2. Clone| L
    L -->|3. Work & Commit| L
    L -->|4. Push| F
    F -->|5. Pull Request| O
    O -->|6. Merge PR| O
    O -.->|7. Sync updates| F

    style O fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style F fill:#b3e5fc,stroke:#0277bd,stroke-width:2px
    style L fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

## Detailed Fork Workflow Sequence

```mermaid
sequenceDiagram
    participant U as Upstream (Original)
    participant F as Your Fork
    participant L as Local Repository
    participant C as Contributor (You)

    Note over U: Project exists
    C->>U: Click "Fork" button
    U->>F: Creates fork under your account
    C->>F: git clone fork-url
    F->>L: Repository cloned locally

    Note over L: Create feature branch
    C->>L: git checkout -b feature-name
    C->>L: Make changes & commit
    C->>F: git push origin feature-name

    Note over F: Branch pushed to fork
    C->>U: Create Pull Request
    Note over U: PR opened for review

    Note over U: Maintainer reviews
    U->>U: Maintainer merges PR
    Note over U: Changes integrated

    C->>U: git fetch upstream
    C->>L: git merge upstream/main
    C->>F: git push origin main
    Note over L,F: Fork synced with upstream
```

## Pull Request Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft: Create PR
    Draft --> Open: Mark ready for review
    Open --> UnderReview: Reviewers assigned
    UnderReview --> ChangesRequested: Issues found
    UnderReview --> Approved: Looks good
    ChangesRequested --> Open: Push new commits
    Approved --> Merged: Maintainer merges
    Merged --> [*]

    Open --> Closed: Close without merging
    Closed --> [*]
```

## Team Collaboration Workflow

```mermaid
graph LR
    subgraph "GitHub"
    M[Main Repository]
    end

    subgraph "Team Member A"
    A1[Fork A] --> A2[Local A]
    A2 --> A3[Feature Branch A]
    A3 -->|PR| M
    end

    subgraph "Team Member B"
    B1[Fork B] --> B2[Local B]
    B2 --> B3[Feature Branch B]
    B3 -->|PR| M
    end

    subgraph "Team Member C"
    C1[Fork C] --> C2[Local C]
    C2 --> C3[Feature Branch C]
    C3 -->|PR| M
    end

    M -.->|Sync| A1
    M -.->|Sync| B1
    M -.->|Sync| C1

    style M fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
```

## Complete PR Workflow with Review

```mermaid
flowchart TD
    A[Fork Repository] --> B[Clone to Local]
    B --> C[Create Feature Branch]
    C --> D[Make Changes]
    D --> E[Commit Changes]
    E --> F{More Changes?}
    F -->|Yes| D
    F -->|No| G[Push to Fork]
    G --> H[Create Pull Request]
    H --> I[Code Review]
    I --> J{Approved?}
    J -->|Changes Needed| K[Address Feedback]
    K --> E
    J -->|Approved| L[Maintainer Merges]
    L --> M[Delete Branch]
    M --> N[Sync Fork]
    N --> O[End]

    style A fill:#e3f2fd
    style H fill:#fff9c4
    style I fill:#ffccbc
    style L fill:#c8e6c9
```

## What This Diagram Shows

This diagram illustrates the collaborative workflow using forks and pull requests:

### Key Concepts:

1. **Upstream Repository**: The original project repository (not owned by you)

2. **Fork (Origin)**: Your personal copy of the repository on GitHub

3. **Local Clone**: The repository on your computer

4. **Pull Request (PR)**: A request to merge your changes into the upstream repository

5. **Code Review**: Process where maintainers review your changes before merging

### Key Commands:

```bash
# 1. Fork on GitHub (use the Fork button)

# 2. Clone your fork
git clone https://github.com/YOURNAME/project.git
cd project

# 3. Add upstream remote
git remote add upstream https://github.com/ORIGINAL/project.git

# 4. Create feature branch
git checkout -b feature-name

# 5. Make changes and commit
git add .
git commit -m "Description of changes"

# 6. Push to your fork
git push origin feature-name

# 7. Create PR on GitHub (use the web interface)

# 8. Keep fork synced with upstream
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

## When to Refer to This Diagram

Use this diagram when:

- Contributing to open-source projects
- Teaching collaboration workflows
- Explaining the difference between fork and clone
- Setting up team collaboration
- Troubleshooting PR issues
- Understanding upstream vs origin
- Planning contribution guidelines
- Onboarding new contributors

## Common Scenarios

**Scenario 1: First-time contribution**
1. Fork the repository on GitHub
2. Clone your fork locally
3. Create a feature branch
4. Make your changes
5. Push to your fork
6. Create a PR through GitHub
7. Wait for review and respond to feedback

**Scenario 2: Keeping fork updated**
```bash
# Fetch latest changes from upstream
git fetch upstream

# Merge into your main
git checkout main
git merge upstream/main

# Push updates to your fork
git push origin main
```

**Scenario 3: PR needs changes**
1. Reviewer requests changes
2. Make changes on the same branch locally
3. Commit the changes
4. Push to the same branch
5. PR automatically updates
6. Notify reviewers

**Scenario 4: Multiple PRs**
```bash
# Create separate branches for each PR
git checkout main
git checkout -b feature-1
# Work on feature-1, push, create PR

git checkout main
git checkout -b feature-2
# Work on feature-2, push, create another PR
```

## Best Practices

### For Contributors:

1. **Fork before cloning**: Always fork first, then clone your fork
2. **Keep fork synced**: Regularly pull from upstream to avoid conflicts
3. **One PR per feature**: Don't mix unrelated changes
4. **Descriptive PR titles**: Clearly explain what the PR does
5. **Write good descriptions**: Explain why the change is needed
6. **Respond to feedback**: Be responsive to reviewer comments
7. **Keep PRs small**: Smaller PRs are easier to review
8. **Test before submitting**: Make sure your code works

### For Maintainers:

1. **Review promptly**: Don't leave contributors waiting
2. **Be constructive**: Provide helpful, kind feedback
3. **Explain rejections**: If declining a PR, explain why
4. **Set guidelines**: Have CONTRIBUTING.md with clear instructions
5. **Use PR templates**: Provide template for consistent PRs
6. **Label PRs**: Use labels to organize (bug, feature, etc.)

## Pull Request Template Example

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update

## Testing
How did you test this?

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass
- [ ] Documentation updated
```

## Troubleshooting

**"Can't push to upstream"**
- You don't have write access to the original repo
- Push to your fork (origin), not upstream

**"Fork is behind"**
- Fetch and merge from upstream
- Keep fork synced regularly

**"Merge conflicts in PR"**
- Sync your branch with upstream/main
- Resolve conflicts locally
- Push to update PR

**"PR has too many commits"**
- Consider squashing commits
- Create cleaner history for maintainers
