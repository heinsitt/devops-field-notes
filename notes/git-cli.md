# Git: the workflows I actually use

Git is the tool every other note depends on, and the one people learn by copying
commands until something breaks. This is the working set: the daily loop, the safe way
back out of a mistake, and the three commands that find the commit that broke it.

## 1. The daily loop

```bash
git status -sb                  # branch, ahead/behind, changed files in one line
git switch -c fix/retry-timeout # branch off where you are, no checkout ceremony
git add -p                      # stage by hunk, not by file
git commit -m "fix: retry on 503 from the payment gateway"
git log --oneline --graph --decorate -20
```

`add -p` is the habit that separates a readable history from a messy one: it lets you
stage the fix without the debugging print statements you left two lines above it.
`switch -c` is the modern branch command; `checkout` still works and does five other
things, which is exactly why it is easy to do the wrong one.

```bash
git diff                 # unstaged changes
git diff --staged        # what the next commit will contain
git show HEAD:path/file  # the committed version, without touching the working tree
```

`git diff` with no argument never shows staged changes, and that gap is why people
commit files they did not read.

## 2. Backing out of a mistake

The order matters: try the least destructive tool first.

```bash
git restore --staged file.yml    # unstage, keep the edit
git restore file.yml             # discard the edit, keep the commit
git commit --amend --no-edit     # add to the last commit, message unchanged
git revert <sha>                 # a new commit that undoes an old one
git reset --soft HEAD~1          # uncommit, keep everything staged
```

`--amend` rewrites history: fine on a branch nobody else has, wrong on `main`.
`revert` is the safe undo for anything already pushed, because it adds history instead
of deleting it. `reset --hard` is the one that eats uncommitted work; if you are about to
type it, run `git status` first and read the list.

```bash
git reflog                       # every position HEAD has held
git reset --hard HEAD@{2}        # go back to before the bad rebase
```

`reflog` is the answer to "I destroyed my branch". Commits stay reachable for weeks by
default, so a reset, a bad rebase or a deleted branch is usually recoverable. It is not
recoverable for files that were never committed.

## 3. Branching and rebase

```bash
git switch main && git pull --ff-only
git switch -c feature/retry
git rebase -i HEAD~4
```

Interactive rebase opens an editor with one line per commit. The verbs worth knowing:
`pick` keeps it, `reword` edits the message, `squash` folds it into the previous commit
and keeps the message, `fixup` folds it silently, `drop` removes it.

```bash
git commit --fixup=<sha>          # mark a commit as a fix for an earlier one
git rebase -i --autosquash main   # and let rebase place it automatically
git rebase --onto main old-base feature   # move a branch that was cut from the wrong place
```

`--onto` is the one that fixes a branch started from the wrong base without replaying
every commit by hand. `git pull --ff-only` refuses to create a merge commit you did not
ask for, which keeps the graph honest.

## 4. Conflicts, and the ours/theirs trap

```bash
git status                 # lists the conflicted files
git diff --name-only --diff-filter=U   # just the unmerged ones
git merge --abort
git rebase --abort
```

During a **rebase**, `ours` is the branch you are rebasing onto and `theirs` is your
commit. During a **merge**, it is the other way around. That inversion is why
`--ours`/`--theirs` is the most misused pair of flags in Git; read `git status` instead of
guessing.

```bash
git config --global rerere.enabled true
```

`rerere` remembers how you resolved a conflict and replays it the next time the same one
appears. On a long rebase over a moving main branch it saves the same resolution a dozen
times.
