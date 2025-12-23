# Git Professional Reference Guide



Git & GitHub Crash Course for Beginners [2026]
https://www.youtube.com/watch?v=mAFoROnOfHs



Complete GitHub Actions Course - From BEGINNER to PRO
https://www.youtube.com/watch?v=Xwpi0ITkL3U


> A comprehensive guide to Git commands for professional development workflows.

---

## Table of Contents

1. [Initial Setup](#initial-setup)
2. [Repository Basics](#repository-basics)
3. [Staging & Committing](#staging--committing)
4. [Branching Strategies](#branching-strategies)
5. [Merging & Rebasing](#merging--rebasing)
6. [Remote Repositories](#remote-repositories)
7. [Stashing Changes](#stashing-changes)
8. [Viewing History & Logs](#viewing-history--logs)
9. [Undoing Changes](#undoing-changes)
10. [Tagging Releases](#tagging-releases)
11. [Advanced Commands](#advanced-commands)
12. [Best Practices](#best-practices)

---

## Initial Setup

### Configure Git Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### View Configuration
git
```bash
git config --list
git config --global --list
```

### Set Default Branch Name

```bash
git config --global init.defaultBranch main
```

### Set Default Editor

```bash
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "vim"          # Vim
```

---

## Repository Basics

### Initialize a New Repository

```bash
git init
git init <project-name>  # Create new directory with repo
```

### Clone an Existing Repository

```bash
git clone <repository-url>
git clone <repository-url> <directory-name>
git clone --depth 1 <repository-url>  # Shallow clone (latest commit only)
```

### Check Repository Status

```bash
git status
git status -s  # Short format
```

---

## Staging & Committing

### Stage Files

```bash
git add <file>              # Stage specific file
git add .                   # Stage all changes in current directory
git add -A                  # Stage all changes (including deletions)
git add -p                  # Interactive staging (patch mode)
git add *.js                # Stage files by pattern
```

### Unstage Files

```bash
git restore --staged <file>
git reset HEAD <file>       # Alternative method
```

### Commit Changes

```bash
git commit -m "Descriptive commit message"
git commit -am "Message"    # Stage tracked files and commit
git commit --amend          # Modify last commit
git commit --amend -m "New message"  # Change last commit message
git commit --no-verify      # Skip pre-commit hooks
```

### Commit Message Best Practices

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```
feat(auth): add OAuth2 login support

- Implement Google OAuth2 provider
- Add session management
- Update user model with provider field

Closes #123
```

---

## Branching Strategies

### Create & Switch Branches

```bash
git branch <branch-name>           # Create branch
git checkout <branch-name>         # Switch to branch
git checkout -b <branch-name>      # Create and switch (shorthand)
git switch <branch-name>           # Modern way to switch
git switch -c <branch-name>        # Modern way to create and switch
```

### List Branches

```bash
git branch                  # Local branches
git branch -r               # Remote branches
git branch -a               # All branches (local + remote)
git branch -v               # Branches with last commit
git branch --merged         # Branches merged into current
git branch --no-merged      # Branches not yet merged
```

### Delete Branches

```bash
git branch -d <branch-name>        # Delete (safe - only if merged)
git branch -D <branch-name>        # Force delete
git push origin --delete <branch>  # Delete remote branch
```

### Rename Branch

```bash
git branch -m <old-name> <new-name>
git branch -m <new-name>           # Rename current branch
```

### Common Branch Naming Conventions

```
feature/user-authentication
bugfix/login-error
hotfix/security-patch
release/v1.2.0
dev/eric_k8s
```

---

## Merging & Rebasing

### Merge Branches

```bash
git merge <branch-name>
git merge --no-ff <branch-name>    # Create merge commit (no fast-forward)
git merge --squash <branch-name>   # Squash all commits into one
git merge --abort                  # Abort merge in progress
```

### Rebase

```bash
git rebase <branch-name>
git rebase -i HEAD~3               # Interactive rebase (last 3 commits)
git rebase --continue              # Continue after resolving conflicts
git rebase --abort                 # Abort rebase
```

### Resolve Conflicts

```bash
git diff                           # View conflicts
git add <resolved-file>            # Mark as resolved
git commit                         # Complete merge
```

---

## Remote Repositories

### Manage Remotes

```bash
git remote -v                              # List remotes
git remote add origin <url>                # Add remote
git remote rename origin upstream          # Rename remote
git remote remove <name>                   # Remove remote
git remote set-url origin <new-url>        # Change remote URL
```

### Fetch & Pull

```bash
git fetch                          # Fetch all remotes
git fetch origin                   # Fetch specific remote
git fetch --prune                  # Remove deleted remote branches
git pull                           # Fetch and merge
git pull --rebase                  # Fetch and rebase
git pull origin <branch>           # Pull specific branch
```

### Push Changes

```bash
git push
git push origin <branch>
git push -u origin <branch>        # Set upstream and push
git push --force                   # Force push (use with caution!)
git push --force-with-lease        # Safer force push
git push --tags                    # Push all tags
```

---

## Stashing Changes

### Save Work in Progress

```bash
git stash                          # Stash changes
git stash save "WIP: feature X"    # Stash with message
git stash -u                       # Include untracked files
git stash -a                       # Include ignored files
```

### Manage Stashes

```bash
git stash list                     # List all stashes
git stash show                     # Show stash changes
git stash show -p                  # Show stash diff
git stash pop                      # Apply and remove latest stash
git stash apply                    # Apply without removing
git stash apply stash@{2}          # Apply specific stash
git stash drop stash@{0}           # Delete specific stash
git stash clear                    # Delete all stashes
```

---

## Viewing History & Logs

### View Commit History

```bash
git log
git log --oneline                  # Compact view
git log --graph                    # ASCII graph
git log --graph --oneline --all    # Full branch visualization
git log -n 5                       # Last 5 commits
git log --author="Name"            # Filter by author
git log --since="2024-01-01"       # Filter by date
git log --grep="keyword"           # Search commit messages
git log -p                         # Show patches
git log --stat                     # Show file statistics
git log <file>                     # History of specific file
```

### View Changes

```bash
git diff                           # Unstaged changes
git diff --staged                  # Staged changes
git diff <branch1>..<branch2>      # Compare branches
git diff HEAD~3..HEAD              # Last 3 commits
git diff <commit-hash>             # Changes since commit
```

### Blame & Show

```bash
git blame <file>                   # Who changed each line
git blame -L 10,20 <file>          # Blame specific lines
git show <commit-hash>             # Show commit details
git show <commit-hash>:<file>      # Show file at commit
```

---

## Undoing Changes

### Discard Working Directory Changes

```bash
git restore <file>                 # Discard changes
git restore .                      # Discard all changes
git checkout -- <file>             # Alternative method
git clean -fd                      # Remove untracked files/dirs
git clean -fdn                     # Dry run (preview)
```

### Reset Commits

```bash
git reset --soft HEAD~1            # Undo commit, keep staged
git reset --mixed HEAD~1           # Undo commit, unstage (default)
git reset --hard HEAD~1            # Undo commit, discard changes
git reset --hard origin/main       # Reset to remote state
```

### Revert Commits (Safe for Shared History)

```bash
git revert <commit-hash>           # Create new commit that undoes
git revert HEAD                    # Revert last commit
git revert --no-commit HEAD~3..    # Revert multiple commits
```

### Recover Lost Commits

```bash
git reflog                         # View all HEAD movements
git checkout <commit-hash>         # Recover to specific state
git cherry-pick <commit-hash>      # Apply specific commit
```

---

## Tagging Releases

### Create Tags

```bash
git tag v1.0.0                     # Lightweight tag
git tag -a v1.0.0 -m "Release 1.0" # Annotated tag
git tag -a v1.0.0 <commit-hash>    # Tag specific commit
```

### Manage Tags

```bash
git tag                            # List tags
git tag -l "v1.*"                  # Filter tags
git show v1.0.0                    # Show tag details
git tag -d v1.0.0                  # Delete local tag
git push origin --delete v1.0.0   # Delete remote tag
git push origin v1.0.0             # Push specific tag
git push origin --tags             # Push all tags
```

---

## Advanced Commands

### Cherry-Pick

```bash
git cherry-pick <commit-hash>      # Apply specific commit
git cherry-pick <hash1> <hash2>    # Multiple commits
git cherry-pick --no-commit <hash> # Apply without committing
```

### Bisect (Find Bug-Introducing Commit)

```bash
git bisect start
git bisect bad                     # Current commit is bad
git bisect good <commit-hash>      # Known good commit
# Git will checkout commits for you to test
git bisect good                    # Mark as good
git bisect bad                     # Mark as bad
git bisect reset                   # End bisect
```

### Worktrees (Multiple Working Directories)

```bash
git worktree add ../hotfix hotfix-branch
git worktree list
git worktree remove ../hotfix
```

### Submodules

```bash
git submodule add <repo-url> <path>
git submodule init
git submodule update
git submodule update --init --recursive
```

### Archive

```bash
git archive --format=zip HEAD > project.zip
git archive --format=tar.gz --prefix=project/ HEAD > project.tar.gz
```

---

## Best Practices

### Commit Guidelines

- **Commit often**: Small, focused commits are easier to review and revert
- **Write meaningful messages**: Describe *what* and *why*, not *how*
- **One logical change per commit**: Don't mix unrelated changes
- **Test before committing**: Ensure code works before pushing

### Branch Workflow

```
main (production)
  └── develop (integration)
        ├── feature/user-auth
        ├── feature/payment-gateway
        └── bugfix/login-error
```

### Pull Request Workflow

```bash
# 1. Create feature branch
git checkout -b feature/new-feature

# 2. Make changes and commit
git add .
git commit -m "feat: implement new feature"

# 3. Push to remote
git push -u origin feature/new-feature

# 4. Create PR on GitHub/GitLab

# 5. After merge, clean up
git checkout main
git pull
git branch -d feature/new-feature
```

### Useful Aliases

Add to `~/.gitconfig`:

```ini
[alias]
    st = status -s
    co = checkout
    br = branch
    ci = commit
    lg = log --oneline --graph --all
    last = log -1 HEAD
    unstage = reset HEAD --
    amend = commit --amend --no-edit
    undo = reset --soft HEAD~1
    wip = stash save "WIP"
    unwip = stash pop
```

---

## Quick Reference Card

| Action | Command |
|--------|---------|
| Initialize repo | `git init` |
| Clone repo | `git clone <url>` |
| Stage all | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| Pull | `git pull` |
| Create branch | `git checkout -b <name>` |
| Switch branch | `git checkout <name>` |
| Merge branch | `git merge <name>` |
| View status | `git status` |
| View log | `git log --oneline` |
| Stash changes | `git stash` |
| Apply stash | `git stash pop` |

---

*Last updated: December 2024*