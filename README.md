# Git & GitHub — Complete Notes

*Merged from the JS Mastery Git & GitHub Handbook, personal command notes, and the Git cheat sheet.*

---

## Table of Contents
1. [Why Use Git](#1-why-use-git)
2. [Setup](#2-setup)
3. [Basic Workflow](#3-basic-workflow)
4. [Branching](#4-branching)
5. [History & Undo](#5-history--undo)
6. [Remote / GitHub](#6-remote--github)
7. [Stashing](#7-stashing-save-work-without-committing)
8. [Advanced Commands](#8-advanced-commands)
9. [Resolving Merge Conflicts](#9-resolving-merge-conflicts)
10. [Useful Flags Reference](#10-useful-flags-reference)
11. [Real-World Use Cases](#11-real-world-use-cases)
12. [Branch Naming Conventions](#12-branch-naming-conventions)
13. [General Best Practices](#13-general-best-practices)
14. [Git Architecture (Diagram Notes)](#14-git-architecture-diagram-notes)
15. [End-to-End Project Upload Example](#15-end-to-end-project-upload-example)
16. [Quick Cheat Sheet](#16-quick-cheat-sheet)

---

## 1. Why Use Git

Git is a distributed version control system that tracks changes in code and enables collaboration. Key benefits:

- **Version Control** — full history of changes
- **Staging Area** — review before committing
- **Branching & Merging** — safe experimentation
- **Collaboration** — multiple people, one codebase
- **Undoing Mistakes** — reset/revert to fix errors
- **Distributed System** — every clone is a full backup
- **Integration with Other Tools** — CI/CD, IDEs, etc.
- **Industry Standard** — used almost everywhere

**GitHub** is the world's largest cloud-based developer platform, used to store, manage, track, and share software code. It serves as a central hub for over 180 million developers to collaborate on open-source and private software projects. (Alternatives: **GitLab**, **Gitea**)

---

## 2. Setup

```bash
git init                              # start a new repo
git clone <url>                       # copy a repo locally
git config --global user.name "Name"
git config --global user.email "email"
git config --global color.ui auto     # auto command-line coloring
```

---

## 3. Basic Workflow

```bash
git status                            # see current changes
git add <file>                        # stage a specific file
git add .                             # stage everything
git add -u                            # stage changes to tracked files only (ignores untracked)
git commit -m "message"               # save staged changes
git commit --amend                    # edit the last commit (message or content)
git push origin <branch>              # upload commits to GitHub
git pull origin <branch>              # fetch + merge latest changes
git pull --rebase                     # reapply local commits on top of fetched changes (cleaner history)
```

**Flow:** Working Directory → (`git add`) → Staging Area → (`git commit`) → Local Repository (`.git`) → (`git push`) → Remote Repository (GitHub)

---

## 4. Branching

```bash
git branch                            # list branches (current marked with *)
git branch <name>                     # create a branch
git checkout <name>                   # switch to a branch
git checkout -b <name>                # create + switch in one step
git merge <branch>                    # merge <branch> into current branch
git merge --no-ff <branch>            # force a merge commit, even if fast-forward possible
git branch -d <name>                  # delete a branch
```

> GitHub's default branch name is **"main"** (historically it was "master"). Most modern organizations follow the "main" naming convention (a change adopted around 2020).

**Branch naming examples used in practice:**
- `feature-login`, `feature-payment`, `bugfixes-payment`, `website-design`

No conflicts occur unless two branches modify the **same file**. Benefits of branching:
- Safe experimentation
- Easy rollback
- Easier collaboration
- Protection of production code
- Independent development environments

---

## 5. History & Undo

```bash
git log                               # full commit history
git log --oneline                     # condensed, one line per commit
git log --graph                       # visualize branch structure
git diff <file>                       # unstaged changes vs last commit/staging
git diff --staged                     # diff of what is staged but not yet committed
git reset <file>                      # unstage a file (keeps changes in working dir)
git reset --soft <commit>             # move HEAD only; keeps changes staged
git reset --mixed <commit>            # (default) move HEAD + unstage; working dir untouched
git reset --hard <commit>             # move HEAD + discard ALL changes — use with caution!
git revert <commit>                   # create a new commit that undoes a specific commit (safe, keeps history)
git revert <commit> --no-commit       # apply the revert without committing immediately
git revert <commit> --no-edit         # revert without opening the commit message editor
```

**`reset` vs `revert`:**
- `reset` rewrites history — good for local/unpushed work.
- `revert` adds a new commit undoing changes — safe for shared/pushed history.

---

## 6. Remote / GitHub

```bash
git remote -v                         # show linked remote URLs
git remote add origin <url>           # link local repo to GitHub
git fetch                             # download remote changes without merging
git push --force                      # force-push, overwriting remote history — use with caution!
```

---

## 7. Stashing (save work without committing)

```bash
git stash                             # save changes, clean working directory
git stash push                        # same as above (explicit form)
git stash list                        # see all stashed entries
git stash apply stash@{n}             # reapply a specific stash, keep it in the list
git stash pop                         # reapply the latest stash and remove it from the list
git stash drop stash@{n}              # delete a specific stash entry
```

---

## 8. Advanced Commands

```bash
git cherry-pick <commit>              # apply a specific commit onto the current branch
git bisect                            # binary-search commit history to find a bug's origin
git blame <file>                      # see who last changed each line, and when
git reflog                            # log of all HEAD movements — recover "lost" commits
git worktree                          # work on multiple branches in separate directories at once
git rebase <branch>                   # reapply current branch's commits on top of <branch>
git rebase -i                         # interactively reorder, squash, or edit commits (clean history)
git filter-branch                     # rewrite history across branches (e.g. remove sensitive data)
git merge --squash <branch>           # combine another branch's changes into one commit
git submodule                         # include one repo inside another
git submodule foreach                 # run a command across all submodules
git show [SHA]                        # show any object in Git in human-readable format
git log branchB..branchA              # commits on branchA that are not on branchB
git log --follow [file]               # commits that changed a file, even across renames
```

---

## 9. Resolving Merge Conflicts

**1. A conflict occurs during merge:**
```
CONFLICT (content): Merge conflict in <file>
Automatic merge failed; fix conflicts and then commit the result.
```

**2. Git marks the conflicting section in the file:**
```
<<<<<<< HEAD
your current branch's version
=======
the incoming branch's version
>>>>>>> branch-name
```

**3. Resolve it:**
- Decide what the final code should look like.
- Delete the `<<<<<<<`, `=======`, `>>>>>>>` markers.
- Keep whichever lines are correct (yours, theirs, or a mix of both).

**4. Mark it resolved:**
```bash
git add <file>
```

**5. Complete the merge:**
```bash
git commit
```
(Git auto-fills a merge commit message — you can just save it as-is.)

**Useful commands while resolving:**
```bash
git status                            # see which files still have conflicts
git diff                              # view conflict details
git merge --abort                     # cancel the merge entirely, revert to pre-merge state
```

**Tip:** In VS Code, use the "Accept Current / Accept Incoming / Accept Both" buttons shown above each conflict block — much faster than editing markers manually.

---

## 10. Useful Flags Reference

| Flag | Used with | Effect |
|---|---|---|
| `-m` | `commit` | Provide commit message inline |
| `-u` | `add` | Stage tracked files only |
| `--amend` | `commit` | Modify the last commit |
| `--oneline` | `log` | One line per commit |
| `--graph` | `log` | Visual branch graph |
| `-b` | `checkout` | Create + switch branch |
| `--no-ff` | `merge` | Force a merge commit |
| `--rebase` | `pull` | Reapply local commits on top of fetched changes |
| `--force` | `push` | Overwrite remote history (dangerous) |
| `--hard` | `reset` | Discard all changes |
| `--soft` | `reset` | Keep changes staged |
| `--mixed` | `reset` | (default) Unstage but keep working dir changes |
| `--no-commit` | `revert` | Apply revert without committing |
| `--no-edit` | `revert` | Skip commit message editor |

---

## 11. Real-World Use Cases

| Scenario | Approach | Key Commands |
|---|---|---|
| Team collaborating on a feature | Each dev works on a separate branch, merges when done | `checkout -b`, `merge` |
| Hotfix on a live site | Branch off `main`, fix, merge into both `main` and `dev` | branching, staging, merging |
| Rolling back a buggy release | Revert or reset to a stable commit | `revert`, `reset`, `log` |
| Experimenting with a new feature | Isolate work in a feature branch | `checkout -b`, `merge` |
| Cleaning up commit history before push | Combine small commits into meaningful ones | `rebase -i`, `commit --amend` |

**Typical Git workflow in a company:**
1. Pull the latest code from `main`
2. Create a feature branch
3. Implement the feature
4. Stage and commit changes
5. Push the branch to GitHub
6. Create a Pull Request
7. Code review and automated testing
8. Merge into `main`
9. Delete the feature branch
10. Pull the updated `main` branch before starting any new task

---

## 12. Branch Naming Conventions

- **Use a consistent format:** `feature/`, `bugfix/`, `hotfix/` + short description
  - e.g. `feature/user-authentication`, `bugfix/navbar-alignment`
- **Lowercase + hyphens**, no spaces or capitals
  - e.g. `feature/new-ui-design`, not `Feature/NewUIDesign`
- **Be descriptive but concise** — avoid vague names like `fix` or `update`
  - e.g. `feature/user-profile-page`, not `feature/profile`
- **Include ticket/issue numbers** if using tools like Jira
  - e.g. `feature/JIRA-1234-user-auth`
- **Keep names short** — avoid overly long branch names
  - e.g. `hotfix/critical-bug`, not `hotfix/critical-bug-in-header-footer`
- **Use team/project prefixes** for larger teams
  - e.g. `backend/feature/api-endpoint`, `frontend/feature/user-dashboard`

---

## 13. General Best Practices

- Commit often, with small and meaningful changes.
- Write clear, descriptive commit messages.
- Always branch for new features or fixes — keep `main` stable.
- Use `.gitignore` to exclude dependencies, build files, and local configs.
- Review changes with `git status` / `git diff` before committing.
- Don't fear undoing mistakes — `reset`, `revert`, and `checkout` have you covered.
- Set up Git aliases for frequently used commands (e.g. `git st` → `git status`).
- Learn Git hooks to automate tasks like linting or running tests pre-commit.
- Practice real collaboration (open-source or team projects) to get comfortable with conflicts and workflows.

### Ignoring Patterns

Prevent unintentional staging or committing of files.

```bash
git config --global core.excludesfile [file]   # system-wide ignore pattern for all local repos
```

Save a file with desired patterns as `.gitignore`, using direct string matches or wildcard globs, e.g.:
```
logs/
*.notes
pattern*/
```

---

## 14. Git Architecture (Diagram Notes)

The Git architecture has 4 main areas the code moves through:

```
Working Directory --(git add)--> Staging Area --(git commit)--> Local Repository (.git) --(git push)--> Remote Repository (GitHub)
```

- **Working Directory** — your local files (untracked or modified), e.g. `data_ingestion.py`, `analysis.py`, `dataset.csv`
- **Staging Area** — changes staged for the next commit
- **Local Repository (.git)** — all committed changes stored locally
- **Remote Repository** — where files/folders are uploaded for the project (GitHub)
- `git pull` — downloads and merges all changes from remote into the working directory

**Branching visual concept:** `main` holds production-ready code and progresses through commits (C1, C2, C3...); a feature branch (e.g. `feature/login`) diverges from a common commit (e.g. C3) and progresses independently (F1, F2, F3) until merged back into `main`.

**Common branching commands:**
```bash
# Create and switch to a new branch
git checkout -b feature/login

# Work on the feature (make commits)
git commit -m "Add login page"

# Switch back to main branch
git checkout main

# Merge feature branch into main
git merge feature/login
```

**Key takeaways:**
- **Safe Development** — work on features in isolation without affecting the main codebase
- **Parallel Work** — multiple features can be developed simultaneously in separate branches
- **Easy Integration** — merge changes back to main branch when the feature is complete
- **Clean History** — keep the main branch stable and production-ready

---

## 15. End-to-End Project Upload Example

Uploading all files from a working directory to a remote repository (GitHub), based on a sample project (Customer Segmentation):

```bash
git init
git add .                              # staging area
git commit -m "descriptive message"    # local repository
git branch -m main
git remote add origin https://github.com/<username>/<repo-name>.git
git push -u origin main                # remote repository
git diff
git status
git log
```

**Example project reference:** *Retail Analytics via SQL* — uploaded to GitHub via the Git architecture flow above.

---

## 16. Quick Cheat Sheet

### Stage & Snapshot
```bash
git status                              # show modified files
git add [file]                          # stage a file
git reset [file]                        # unstage a file, keep changes
git diff                                # diff of unstaged changes
git diff --staged                       # diff of staged (not yet committed) changes
git commit -m "[message]"               # commit staged content as a snapshot
```

### Setup
```bash
git config --global user.name "[firstname lastname]"
git config --global user.email "[valid-email]"
git config --global color.ui auto
```

### Setup & Init
```bash
git init                                # initialize a directory as a Git repo
git clone [url]                         # retrieve a repo from a hosted location
```

### Branch & Merge
```bash
git branch                              # list branches (* = active)
git branch [branch-name]                # create a new branch
git checkout [branch]                   # switch branches
git merge [branch]                      # merge branch into current
git log                                 # show commit history
```

### Share & Update
```bash
git remote add [alias] [url]            # add a remote URL alias
git fetch [alias]                       # fetch all branches from remote
git merge [alias]/[branch]              # merge a remote branch in
git push [alias] [branch]               # push local commits to remote
git pull                                # fetch + merge tracked remote branch
```

### Tracking Path Changes
```bash
git rm [file]                           # delete file, stage removal
git mv [existing-path] [new-path]       # move/rename file, stage the move
git log --stat -M                       # show logs with moved-path info
```

### Temporary Commits (Stash)
```bash
git stash                               # save modified/staged changes
git stash list                          # list stashed changes
git stash pop                           # reapply top stash & remove it
git stash drop                          # discard top stash
```

### Rewrite History
```bash
git rebase [branch]                     # reapply commits ahead of specified branch
git reset --hard [commit]               # clear staging area, reset working tree
```

### Inspect & Compare
```bash
git log                                 # commit history for active branch
git log branchB..branchA                # commits in A not in B
git log --follow [file]                 # commits affecting a file across renames
git diff branchB...branchA              # diff of A not in B
git show [SHA]                          # show object in human-readable form
```

### Ignoring Patterns
```bash
git config --global core.excludesfile [file]   # global ignore pattern
```
`.gitignore` example:
```
logs/
*.notes
pattern*/
```

### Installation
- **Git for Windows:** https://windows.github.com
- **Git for Mac:** https://mac.github.com
- **Git for All Platforms:** https://git-scm.com
