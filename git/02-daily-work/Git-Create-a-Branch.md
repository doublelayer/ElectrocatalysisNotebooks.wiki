# How to create a branch for a change

**Result:** an isolated branch based on the latest project `main`.

## 1. Check for unfinished work

```shell
git status
```

Start from a clean working tree. Commit unfinished changes on their existing branch or [stash them](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Undo-Mistakes) before switching tasks.

## 2. Update local main

For a checkout with the original project as `origin`:

```shell
git fetch origin
git switch main
git merge --ff-only origin/main
```

For a fork checkout, use these commands instead:

```shell
git fetch upstream
git switch main
git merge --ff-only upstream/main
```

`--ff-only` advances `main` only when no merge commit is needed. If Git refuses, stop and inspect the history using the [troubleshooting guide](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Troubleshooting).

## 3. Create a named branch

```shell
git switch -c docs/clarify-setup
git branch --show-current
```

Choose a name describing the actual task, for example `fix/adsorption-energy-label` or `notebook/update-volcano-example`. Use one branch per focused change.

## 4. Edit and save

Make your changes, then follow [review and commit](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Review-and-Commit). For notebooks, first read [notebooks and generated files](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Notebook-Workflow).
