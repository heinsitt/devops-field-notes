# Git: the workflows I actually use

Git is the tool every other note depends on, and the one people learn by copying
commands until something breaks. This is the working set: the daily loop, the safe way
back out of a mistake, and the three commands that find the commit that broke it.

## Contents

1. The daily loop
2. Backing out of a mistake
3. Branching and rebase
4. Conflicts, and the ours/theirs trap
5. Finding the commit that broke it
6. Stash and worktrees
7. Remotes, tags and pull request hygiene
8. Configuration worth setting once
9. Safety rules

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

## 5. Finding the commit that broke it

```bash
git log -S "retry_timeout" --oneline       # commits that added or removed a string
git log -G "def .*retry" -p -- src/        # commits whose diff matches a regex
git blame -w -C -C src/retry.py            # who changed each line, ignoring whitespace
```

`-S` (the pickaxe) answers "when did this string appear or disappear", which is usually
the real question. `blame` with `-w -C -C` skips whitespace-only changes and follows code
that moved between files, so it points at the person who wrote the logic instead of the
one who reformatted it.

```bash
git bisect start
git bisect bad                 # this commit is broken
git bisect good v1.3.0         # this one was fine
git bisect run ./scripts/test.sh
```

`bisect run` does the search for you: it checks out commits between the two points and
runs your script, expecting a non-zero exit for bad. Twenty commits become five test runs.
Finish with `git bisect reset`.

## 6. Stash and worktrees

```bash
git stash push -u -m "wip: retry backoff"
git stash list
git stash pop                  # apply and drop
git stash apply stash@{1}      # apply and keep
```

`-u` includes untracked files; without it a new file stays in the working tree and the
stash is not the clean state you expected. `pop` deletes the entry after applying, so a
conflict leaves you with nothing to retry: `apply` first when the stash matters.

```bash
git worktree add ../hotfix -b hotfix/prod-fix main
git worktree list
git worktree remove ../hotfix
```

A worktree is a second checkout of the same repository, so a production hotfix does not
need a stash, a commit or a second clone. It is the cleanest way to work on two branches
at once.

## 7. Remotes, tags and pull request hygiene

```bash
git fetch --prune                  # update and delete branches that are gone upstream
git push -u origin feature/retry   # set the upstream once
git push --force-with-lease        # force, but only if nobody else pushed
git cherry-pick -x <sha>           # copy one commit onto the current branch
git tag -a v1.4.0 -m "retry backoff" && git push origin v1.4.0
```

`--force-with-lease` is the only acceptable force push: it refuses when the remote moved
since your last fetch, which is the case where a plain `--force` would delete a
colleague's work. `cherry-pick -x` records the original commit id in the message, so the
copy can be traced back.

```bash
git clean -nd            # what would be deleted (dry run)
git clean -fd            # delete untracked files
```

Always run the `-n` version first. `clean -fd` has no undo, and it does not care that the
file was three hours of work you forgot to `git add`.

## 8. Configuration worth setting once

```bash
git config --global pull.ff only          # no surprise merge commits on pull
git config --global rerere.enabled true   # remember conflict resolutions
git config --global push.autoSetupRemote true
git config --global init.defaultBranch main
git config --global core.pager "less -FRX"
```

```bash
git config --global alias.lg "log --oneline --graph --decorate -20"
git config --global alias.undo "reset --soft HEAD~1"
```

Aliases are cheap and personal. The two that earn their keep are a readable `lg` and an
`undo` that uncommits without deleting work.

`.gitignore` is for files every clone should ignore. `.git/info/exclude` is for your own
local noise, like the scratch directory you use for debugging. Putting editor folders in
`.gitignore` because you cannot configure your editor is how a repository ends up with a
hundred lines of other people's preferences.

## 9. Safety rules

- **Never force push a shared branch.** `--force-with-lease`, and only on your own branch.
- **Branch before you rebase.** `git switch -c backup/pre-rebase` costs a second and makes
  a bad interactive rebase a non-event.
- **Commit before you experiment.** The reflog saves commits, not uncommitted files.
- **Read `git status` before `reset --hard`, `clean -fd` or `checkout .`.** All three
  destroy work, and none of them ask twice.
- **If a secret reaches a commit, rotate it first.** Removing it from history with
  `git filter-repo --path .env --invert-paths` is necessary but not sufficient: assume
  the credential is already compromised, then rewrite history and force push with the
  team's agreement.

Related: [Linux CLI](linux-cli.md).
