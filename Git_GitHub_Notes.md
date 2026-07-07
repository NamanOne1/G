# Git & GitHub — Complete Notes

*Merged from the JS Mastery Git & GitHub Handbook and personal command notes.*

---

## 1. Why Use Git

Git is a distributed version control system that tracks changes in code and enables collaboration. Key benefits:

- Version Control — full history of changes
- Staging Area — review before committing
- Branching & Merging — safe experimentation
- Collaboration — multiple people, one codebase
- Undoing Mistakes — reset/revert to fix errors
- Distributed System — every clone is a full backup
- Integration with Other Tools — CI/CD, IDEs, etc.
- Industry Standard — used almost everywhere

---

## 2. Setup

```bash
git init                              # start a new repo
git clone <url>                       # copy a repo locally
git config --global user.name "Name"
git config --global user.email "email"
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

---

## 5. History & Undo

```bash
git log                               # full commit history
git log --oneline                     # condensed, one line per commit
git log --graph                       # visualize branch structure
git diff <file>                       # unstaged changes vs last commit/staging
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
