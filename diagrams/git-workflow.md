# Git Basic Workflow

## Description
This diagram illustrates the fundamental three-stage workflow in Git: the working directory, the staging area (index), and the local repository. Understanding this flow is crucial for effective version control.

## Diagram

```mermaid
graph LR
    A[Working Directory] -->|git add| B[Staging Area]
    B -->|git commit| C[Local Repository]
    C -->|git checkout| A
    B -->|git restore --staged| A
    C -->|git reset| A

    style A fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px

    subgraph "Your Computer"
    A
    B
    C
    end
```

## Detailed Workflow

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant SA as Staging Area
    participant LR as Local Repository

    Note over WD: Create/Edit files
    WD->>SA: git add filename
    Note over SA: Changes staged for commit
    SA->>LR: git commit -m "message"
    Note over LR: Changes permanently saved
    LR-->>WD: git checkout (restore old version)
    SA-->>WD: git restore --staged (unstage)
```

## What This Diagram Shows

This diagram demonstrates the three-stage architecture of Git:

1. **Working Directory**: Where you create, edit, and delete files. This is your actual project folder.

2. **Staging Area (Index)**: A intermediate area where you prepare changes before committing them. This allows you to selectively choose which changes to include in the next commit.

3. **Local Repository**: Where Git permanently stores committed snapshots of your project. Each commit creates a point in history you can return to.

### Key Commands:

- **`git add`**: Moves changes from working directory to staging area
- **`git commit`**: Saves staged changes to the local repository
- **`git restore --staged`**: Removes changes from staging area (back to working directory)
- **`git checkout`** or **`git restore`**: Retrieves files from repository to working directory

## When to Refer to This Diagram

Use this diagram when:

- Explaining Git basics to beginners
- Someone is confused about `git add` vs `git commit`
- Troubleshooting why changes aren't being committed
- Teaching the concept of staging/unstaging files
- Understanding where files exist at different points in the workflow
- Explaining how to undo changes at different stages

## Common Scenarios

**Scenario 1: Making your first commit**
1. Edit files in working directory
2. `git add` to stage changes
3. `git commit` to save to repository

**Scenario 2: Staged wrong file**
1. File is in staging area
2. Use `git restore --staged filename` to unstage
3. File returns to working directory (changes preserved)

**Scenario 3: Want to discard changes**
1. Changes in working directory
2. Use `git restore filename` to discard changes
3. File reverts to last committed version
