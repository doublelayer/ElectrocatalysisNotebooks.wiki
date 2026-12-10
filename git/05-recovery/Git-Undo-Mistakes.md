# How to undo common Git mistakes

First run `git status` and identify whether the change is unstaged, staged, committed, or already published. Use the matching recipe below. Replace filenames and example commit IDs before running commands.

## Unstage a file while keeping edits

```shell
git restore --staged README.md
```

The file stays edited on disk. You can revise it and stage it again later.

## Put unfinished work aside

Save your editor files first, then:

```shell
git stash push -u -m "WIP before switching tasks"
git stash list
git status
```

`-u` includes untracked files, but ignores ignored files. Inspect untracked files first so large downloaded results are not accidentally stashed. A stash is local; it is not uploaded by a normal push.

Return to the original branch, check `git stash list`, and apply the intended stash. Quote the reference so it also works in PowerShell:

```shell
git stash apply 'stash@{0}'
git status
```

`apply` keeps the stash as a backup. Resolve any conflicts before continuing. Once you have verified that the work is restored, use `git stash drop 'stash@{0}'` only if that is still the stash you intend to remove. See the [Git stash reference](https://git-scm.com/docs/git-stash).

## Discard edits in one file

This replaces the working file with its staged version and loses unstaged edits. Save a separate copy first if you may need them.

```shell
git diff -- README.md
git restore -- README.md
```

If you also want to discard staged changes, first unstage the file, inspect it again, and only then restore it. See [Git restore](https://git-scm.com/docs/git-restore/).

## Undo a committed change without rewriting history

Start on your task branch with a clean working tree. Inspect the history and copy the ID of the ordinary commit you want to reverse:

```shell
git log --oneline -10
git show abc1234
git revert abc1234
```

`abc1234` is an example, not a real project commit. Revert creates a new commit reversing the selected change. If it conflicts, resolve and stage the affected files, then use `git revert --continue`; cancel with `git revert --abort`. Review and verify before pushing. If the original change was already merged to `main`, create a fresh task branch from updated `main`, revert there, and submit a pull request. Merge commits require extra choices; see the [Git revert reference](https://git-scm.com/docs/git-revert).

## Recover a missing commit

```shell
git reflog
```

Find and inspect the relevant commit with `git show`, then create a new branch at its actual ID:

```shell
git switch -c rescue/my-work abc1234
```

Start with a clean working tree. Reflog can recover commits recorded locally; it does not recover arbitrary unsaved editor contents or edits discarded before committing or stashing.
