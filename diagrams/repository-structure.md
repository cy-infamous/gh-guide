# How Git Tracks Files

## Description
This diagram explains Git's internal structure and how it tracks files, commits, and history. Understanding this helps demystify what Git is actually doing behind the scenes.

## Repository Structure Overview

```mermaid
graph TB
    subgraph "Your Project Folder"
    WD[Working Directory<br/>Visible files you edit]

    subgraph ".git folder (hidden)"
    OBJ[objects/<br/>All file contents & commits]
    REF[refs/<br/>Branch pointers]
    HEAD[HEAD<br/>Current branch pointer]
    IDX[index<br/>Staging area]
    CFG[config<br/>Repository settings]
    end
    end

    WD -.->|git add| IDX
    IDX -.->|git commit| OBJ
    OBJ -.-> REF
    HEAD -.-> REF

    style WD fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style OBJ fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style REF fill:#fff9c4,stroke:#f57f17
    style HEAD fill:#ffccbc,stroke:#d84315
    style IDX fill:#b3e5fc,stroke:#0277bd
```

## File States in Git

```mermaid
stateDiagram-v2
    [*] --> Untracked: New file created
    Untracked --> Staged: git add
    Staged --> Committed: git commit
    Committed --> Modified: Edit file
    Modified --> Staged: git add
    Staged --> Untracked: git rm --cached
    Modified --> Committed: git commit -a
    Committed --> [*]: File up to date

    note right of Untracked
        Git doesn't know
        about this file
    end note

    note right of Staged
        Changes ready
        for commit
    end note

    note right of Committed
        Saved in Git
        history
    end note

    note right of Modified
        Changes not
        yet staged
    end note
```

## How Git Stores Commits

```mermaid
graph LR
    subgraph "Commit History"
    C1[Commit 1<br/>abc123] --> C2[Commit 2<br/>def456]
    C2 --> C3[Commit 3<br/>ghi789]
    C3 --> C4[Commit 4<br/>jkl012]
    end

    subgraph "Each Commit Contains"
    C4 --> M[Metadata<br/>Author, Date, Message]
    C4 --> T[Tree<br/>Project snapshot]
    C4 --> P[Parent<br/>Previous commit]
    end

    subgraph "Tree Points To"
    T --> F1[File A<br/>blob 1a2b3c]
    T --> F2[File B<br/>blob 4d5e6f]
    T --> D[Folder/<br/>tree 7g8h9i]
    D --> F3[File C<br/>blob 0j1k2l]
    end

    style C4 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style T fill:#fff9c4,stroke:#f57f17
    style F1 fill:#e1f5ff,stroke:#01579b
    style F2 fill:#e1f5ff,stroke:#01579b
    style F3 fill:#e1f5ff,stroke:#01579b
```

## Branch Structure

```mermaid
graph LR
    subgraph "Commits (Immutable)"
    A[Commit A] --> B[Commit B]
    B --> C[Commit C]
    B --> D[Commit D]
    C --> E[Commit E]
    end

    subgraph "Branches (Pointers)"
    MAIN[main] -.->|points to| E
    FEAT[feature] -.->|points to| D
    end

    subgraph "HEAD"
    H[HEAD] -.->|currently on| MAIN
    end

    style A fill:#e8eaf6
    style B fill:#e8eaf6
    style C fill:#e8eaf6
    style D fill:#e8eaf6
    style E fill:#e8eaf6
    style MAIN fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style FEAT fill:#b3e5fc,stroke:#0277bd
    style H fill:#ffccbc,stroke:#d84315,stroke-width:2px
```

## Git Object Model

```mermaid
graph TB
    subgraph "Git Objects (stored in .git/objects/)"

    subgraph "Commit Object"
    CO[Commit<br/>sha1-hash]
    end

    subgraph "Tree Object"
    TO[Tree<br/>Directory structure]
    end

    subgraph "Blob Objects"
    B1[Blob<br/>File content A]
    B2[Blob<br/>File content B]
    B3[Blob<br/>File content C]
    end

    CO -->|points to| TO
    TO -->|contains| B1
    TO -->|contains| B2
    TO -->|contains| B3
    CO -->|parent| CO2[Previous Commit]

    end

    style CO fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TO fill:#fff9c4,stroke:#f57f17
    style B1 fill:#e1f5ff,stroke:#01579b
    style B2 fill:#e1f5ff,stroke:#01579b
    style B3 fill:#e1f5ff,stroke:#01579b
```

## File Tracking Workflow

```mermaid
sequenceDiagram
    participant U as Untracked
    participant M as Modified
    participant S as Staged
    participant C as Committed

    Note over U: Create new file
    U->>S: git add filename
    S->>C: git commit
    Note over C: File tracked

    Note over C: Edit file
    C->>M: File modified
    M->>S: git add filename
    S->>C: git commit
    Note over C: Changes saved

    Note over M: Discard changes
    M->>C: git restore filename
    Note over C: Back to last commit
```

## .gitignore Impact

```mermaid
graph TB
    A[File Created] --> B{In .gitignore?}
    B -->|Yes| C[Ignored<br/>Git won't track]
    B -->|No| D[Untracked<br/>Available to add]
    D -->|git add| E[Staged]
    E -->|git commit| F[Committed]
    C -.->|Can be seen in<br/>git status --ignored| C

    style C fill:#ffcdd2,stroke:#c62828
    style D fill:#fff9c4,stroke:#f57f17
    style E fill:#b3e5fc,stroke:#0277bd
    style F fill:#c8e6c9,stroke:#2e7d32
```

## What This Diagram Shows

This diagram reveals Git's internal structure and file tracking mechanisms:

### Key Concepts:

1. **Working Directory**: Your visible project files

2. **.git Folder**: Hidden folder containing all Git data
   - **objects/**: Stores all content (commits, files)
   - **refs/**: Branch and tag pointers
   - **HEAD**: Points to current branch
   - **index**: Staging area contents
   - **config**: Repository configuration

3. **Git Objects**:
   - **Blob**: File contents
   - **Tree**: Directory structure
   - **Commit**: Snapshot with metadata

4. **File States**:
   - **Untracked**: New files Git doesn't know about
   - **Staged**: Changes ready to commit
   - **Committed**: Saved in repository
   - **Modified**: Changed but not staged

### How Git Stores Data:

- Git stores **snapshots**, not differences
- Each commit is a complete snapshot of your project
- Files are stored as **blobs** (binary large objects)
- Folders are stored as **trees**
- Commits link to trees and parent commits
- Branches are just **pointers** to commits
- **HEAD** points to the current branch

### Key Commands for Understanding Structure:

```bash
# See all objects in repository
git cat-file -p <commit-hash>

# View repository structure
git log --graph --oneline --all

# See file status
git status

# See what's staged
git diff --staged

# See repository config
git config --list

# View commit details
git show <commit-hash>
```

## When to Refer to This Diagram

Use this diagram when:

- Teaching Git internals
- Explaining why Git is fast
- Troubleshooting repository corruption
- Understanding how branches work
- Explaining why commits are immutable
- Teaching the difference between branches and commits
- Understanding .git folder structure
- Explaining file states in Git
- Debugging staging area issues

## Common Questions Answered

**Q: Where are my files actually stored?**
A: In `.git/objects/` as compressed blobs, trees, and commits

**Q: What happens when I commit?**
A: Git creates commit object, tree object, and blob objects for changed files

**Q: Why are branches so lightweight?**
A: They're just pointers (references) to commits, not copies of code

**Q: Can I recover deleted commits?**
A: Yes, commits stay in `.git/objects/` even if no branch points to them (for ~30 days)

**Q: What is HEAD?**
A: A pointer to the current branch, which points to a commit

**Q: How does Git know what changed?**
A: It compares the working directory with the staging area and repository

## File Lifecycle Example

```bash
# 1. Create file (Untracked)
echo "Hello" > file.txt
git status  # Shows untracked file

# 2. Stage file
git add file.txt
git status  # Shows staged file

# 3. Commit file
git commit -m "Add file"
git status  # Working tree clean

# 4. Modify file
echo "World" >> file.txt
git status  # Shows modified file

# 5. Stage and commit
git add file.txt
git commit -m "Update file"
```

## Repository Anatomy

```
my-project/
├── .git/                    # Git's brain (hidden)
│   ├── objects/             # All commits, trees, blobs
│   │   ├── ab/              # First 2 chars of hash
│   │   │   └── cdef123...   # Remaining hash
│   ├── refs/
│   │   ├── heads/           # Local branches
│   │   │   ├── main
│   │   │   └── feature-x
│   │   └── remotes/         # Remote branches
│   │       └── origin/
│   │           └── main
│   ├── HEAD                 # Points to current branch
│   ├── config               # Repo configuration
│   └── index                # Staging area
├── src/                     # Your code (working directory)
├── README.md
└── .gitignore
```

## Best Practices

1. **Don't modify .git manually**: Let Git commands handle it
2. **Understand file states**: Know what's tracked vs untracked
3. **Use .gitignore early**: Prevent tracking unwanted files
4. **Commits are immutable**: Can't change history (without force)
5. **Branches are cheap**: Create them freely
6. **HEAD shows location**: Know which branch you're on

## Advanced Insights

**Why Git is Fast:**
- Commits are snapshots, not diffs (no need to replay history)
- All operations are local (except push/pull)
- Uses efficient compression
- Content-addressed storage (deduplication)

**Why Commits Can't Change:**
- Each commit's hash is based on its content
- Changing content changes the hash
- Child commits reference parent by hash
- Changing history breaks references

**How Branches Work:**
- Just files in `.git/refs/heads/`
- Contain a single commit hash
- Creating a branch is instant (just write a hash to file)
- No code copying needed
