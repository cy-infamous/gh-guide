# Complete GitHub Workflow

## Description
This diagram shows the complete workflow from local development to remote collaboration on GitHub. It illustrates how local repositories interact with remote repositories and how changes flow between them.

## Diagram

```mermaid
graph TB
    subgraph "Your Computer (Local)"
    A[Working Directory] -->|git add| B[Staging Area]
    B -->|git commit| C[Local Repository]
    end

    subgraph "GitHub (Remote)"
    D[Remote Repository]
    end

    C -->|git push| D
    D -->|git pull| C
    D -->|git fetch| C
    D -->|git clone| A

    style A fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style D fill:#f8bbd0,stroke:#c2185b,stroke-width:3px
```

## Complete Workflow Sequence

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant LR as Local Repository
    participant GH as GitHub Remote

    Note over GH: Repository exists on GitHub
    GH->>WD: git clone (first time)
    Note over WD: Edit files locally
    WD->>LR: git add + git commit
    LR->>GH: git push
    Note over GH: Changes uploaded

    Note over GH: Someone else pushes changes
    GH->>LR: git pull (fetch + merge)
    Note over WD,LR: Local repo updated
```

## Collaborative Workflow

```mermaid
graph LR
    subgraph "Developer A"
    A1[Local Repo A]
    end

    subgraph "GitHub"
    R[Remote Repository]
    end

    subgraph "Developer B"
    B1[Local Repo B]
    end

    A1 -->|git push| R
    R -->|git pull| B1
    B1 -->|git push| R
    R -->|git pull| A1

    style A1 fill:#e3f2fd,stroke:#1976d2
    style B1 fill:#e8f5e9,stroke:#388e3c
    style R fill:#fce4ec,stroke:#c2185b,stroke-width:3px
```

## What This Diagram Shows

This diagram extends the basic Git workflow to include GitHub (or any remote repository):

### Local Components:
- **Working Directory**: Your project files
- **Staging Area**: Prepared changes
- **Local Repository**: Your computer's Git history

### Remote Component:
- **GitHub Repository**: Shared repository in the cloud

### Key Commands:

1. **`git clone URL`**: Creates a local copy of a remote repository
2. **`git push`**: Uploads your local commits to the remote repository
3. **`git pull`**: Downloads changes from remote and merges them into your local branch
4. **`git fetch`**: Downloads changes from remote but doesn't merge (safer)

## When to Refer to This Diagram

Use this diagram when:

- Starting a new project with GitHub
- Explaining the difference between local and remote repositories
- Teaching how to sync work with team members
- Troubleshooting push/pull issues
- Understanding why `git commit` alone doesn't update GitHub
- Explaining the collaborative nature of Git
- Teaching the difference between `git pull` and `git fetch`

## Common Scenarios

**Scenario 1: First time setup**
1. Create repo on GitHub
2. `git clone` to your computer
3. Make changes locally
4. `git add`, `git commit`, `git push`

**Scenario 2: Daily workflow**
1. `git pull` to get latest changes
2. Make your changes
3. `git add`, `git commit`
4. `git push` to share your work

**Scenario 3: Collaborating**
1. Team member pushes changes
2. You `git pull` to get their changes
3. You make your changes
4. `git push` your changes
5. Cycle continues

## Important Notes

- **Always `git pull` before starting work** to avoid conflicts
- **Commit locally, push when ready** - commits are local until pushed
- **GitHub doesn't auto-update** - you must explicitly push
- **`git push` requires internet** - local commits work offline
