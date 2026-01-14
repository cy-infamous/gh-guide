# Branch and Merge Visualization

## Description
This diagram illustrates Git's branching model, showing how branches diverge from the main line of development and how they merge back together. Branching is one of Git's most powerful features for parallel development.

## Basic Branching Diagram

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Add homepage"
    branch feature-login
    checkout feature-login
    commit id: "Create login form"
    commit id: "Add validation"
    checkout main
    commit id: "Update README"
    merge feature-login
    commit id: "Release v1.0"
```

## Branch Types and Strategy

```mermaid
graph TB
    M[main branch] --> F1[feature/user-auth]
    M --> F2[feature/new-design]
    M --> B1[bugfix/login-error]
    M --> H1[hotfix/security-patch]

    F1 --> M1[Merge back to main]
    F2 --> M1
    B1 --> M1
    H1 --> M1

    style M fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style F1 fill:#b3e5fc,stroke:#0277bd
    style F2 fill:#b3e5fc,stroke:#0277bd
    style B1 fill:#ffccbc,stroke:#d84315
    style H1 fill:#ffcdd2,stroke:#c62828
    style M1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

## Detailed Branching Workflow

```mermaid
sequenceDiagram
    participant M as main branch
    participant F as feature branch
    participant Dev as Developer

    Dev->>M: Start from main
    Dev->>F: git branch feature-name
    Dev->>F: git checkout feature-name
    Note over F: Work on feature
    F->>F: Multiple commits
    Dev->>M: git checkout main
    Dev->>M: git pull (get updates)
    Dev->>M: git merge feature-name
    Note over M: Feature integrated
    Dev->>F: git branch -d feature-name
    Note over F: Branch deleted (cleanup)
```

## Merge Types

```mermaid
graph TB
    subgraph "Fast-Forward Merge"
    A1[main: A] --> B1[main: B]
    B1 --> C1[feature: C]
    C1 --> D1[feature: D]
    D1 -.->|git merge| E1[main: D]
    end

    subgraph "Three-Way Merge"
    A2[main: A] --> B2[main: B]
    B2 --> C2[feature: C]
    B2 --> D2[main: D]
    C2 -.->|git merge| M2[Merge Commit]
    D2 -.->|git merge| M2
    M2 --> E2[main: M]
    end

    style E1 fill:#c8e6c9,stroke:#2e7d32
    style M2 fill:#fff9c4,stroke:#f57f17
    style E2 fill:#c8e6c9,stroke:#2e7d32
```

## Parallel Development Scenario

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"

    branch feature-dashboard
    branch feature-api

    checkout feature-dashboard
    commit id: "Dashboard UI"
    commit id: "Add charts"

    checkout feature-api
    commit id: "API setup"
    commit id: "Add endpoints"

    checkout main
    commit id: "Update docs"

    checkout feature-dashboard
    commit id: "Dashboard tests"

    checkout main
    merge feature-dashboard tag: "Dashboard done"

    checkout feature-api
    commit id: "API tests"

    checkout main
    merge feature-api tag: "API done"

    commit id: "Release v2.0"
```

## What This Diagram Shows

This diagram demonstrates Git's branching and merging capabilities:

### Branch Concepts:

1. **Main Branch**: The primary branch (usually `main` or `master`) containing production-ready code

2. **Feature Branches**: Separate lines of development for new features

3. **Merge**: Combining changes from one branch into another

4. **Branch Types**:
   - **feature/**: New features or enhancements
   - **bugfix/**: Bug fixes
   - **hotfix/**: Urgent production fixes
   - **experiment/**: Experimental changes

### Key Commands:

- **`git branch branch-name`**: Creates a new branch
- **`git checkout branch-name`**: Switches to a branch
- **`git checkout -b branch-name`**: Creates and switches to a branch
- **`git merge branch-name`**: Merges branch into current branch
- **`git branch -d branch-name`**: Deletes a branch (after merging)
- **`git branch -D branch-name`**: Force deletes a branch

## When to Refer to This Diagram

Use this diagram when:

- Teaching branching concepts to beginners
- Planning feature development in teams
- Explaining parallel development workflows
- Troubleshooting merge conflicts
- Deciding when to create a new branch
- Understanding merge commits vs fast-forward merges
- Planning release strategies
- Explaining why branches are better than copying folders

## Common Scenarios

**Scenario 1: New feature development**
```bash
git checkout main
git pull
git checkout -b feature-user-profile
# Make changes, commit multiple times
git checkout main
git merge feature-user-profile
git branch -d feature-user-profile
```

**Scenario 2: Multiple features in parallel**
```bash
# Developer A works on feature-A
git checkout -b feature-A

# Developer B works on feature-B
git checkout -b feature-B

# Both can work simultaneously
# Merge when ready (one at a time)
```

**Scenario 3: Hotfix**
```bash
git checkout main
git checkout -b hotfix-critical-bug
# Fix the bug quickly
git checkout main
git merge hotfix-critical-bug
git push
```

## Best Practices

1. **Branch early, branch often**: Create a branch for each feature or bug fix
2. **Use descriptive names**: `feature-user-login` not `stuff` or `test`
3. **Keep branches short-lived**: Merge within days, not weeks
4. **Always start from main**: Ensure you're branching from the latest code
5. **Delete after merging**: Clean up merged branches
6. **One feature per branch**: Don't mix unrelated changes
7. **Pull before merge**: Update main before merging your feature

## Benefits of Branching

- Work on multiple features simultaneously without conflicts
- Experiment without affecting stable code
- Easily discard failed experiments
- Review changes before merging
- Maintain clean, organized history
- Enable team collaboration without stepping on toes
