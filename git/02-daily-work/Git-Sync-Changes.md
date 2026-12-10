# How to get the latest project changes

**Before starting:** save and close edited notebooks, then commit your work or [stash it](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Undo-Mistakes). Start with a clean `git status`.

## Update main

If `origin` is the original project:

```shell
git fetch origin
git switch main
git merge --ff-only origin/main
```

If using a fork:

```shell
git fetch upstream
git switch main
git merge --ff-only upstream/main
```

For a fork, you can optionally update its remote `main` afterward with `git push origin main`. If that is rejected, inspect the fork's history before proceeding; updating the fork's `main` is unnecessary for pushing your feature branch.

## Bring project updates into your task branch

After updating local `main`, switch back to your actual task branch:

```shell
git switch docs/clarify-setup
git merge main
git status
```

This preserves existing commits and may create a merge commit. If conflicts appear, follow [resolve merge conflicts](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Resolve-Conflicts). Reopen notebooks after syncing so the editor reads the updated files, and verify affected behavior before pushing.

## Receive changes made to your published task branch

If a collaborator pushed commits to the same branch on `origin`, run this while on that branch with a clean working tree:

```shell
git fetch origin
git merge origin/docs/clarify-setup
```

Replace the example branch name. Resolve conflicts if needed, verify the result, then `git push origin docs/clarify-setup`. This also handles a push rejected because the remote branch has commits you do not have.
