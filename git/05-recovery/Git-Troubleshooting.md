# How to troubleshoot common Git problems

Start by collecting the current state:

```shell
git status
git branch --show-current
git remote -v
```

## Permission denied or authentication failed

Confirm `origin` is the repository you intend to push to. Read access does not imply write access. Use a [fork](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Fork-Workflow) if you cannot push to the original project. For HTTPS, check the account used by your credential manager and follow [GitHub's authentication guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github). Do not put tokens in notebook cells, remote URLs, or commits.

## Push rejected: non-fast-forward

Someone updated the remote branch since your last fetch. With a clean working tree, follow [receive changes to your published branch](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Sync-Changes), resolve conflicts, and push again. Confirm you are pushing your task branch to the intended remote. A force push is unnecessary for the merge workflow in these guides.

## Local changes would be overwritten

Save editor contents, then commit the relevant work on its current branch or [stash it](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Undo-Mistakes). Retry the switch or merge only after `git status` is clean. Reopen notebooks afterward so a stale editor buffer does not overwrite the updated files.

## Fast-forward update of main refused

Fetch from the relevant project remote and inspect the history. For a direct checkout:

```shell
git fetch origin
git log --oneline --graph --left-right main...origin/main
```

For a fork, use `upstream` and compare `main...upstream/main` instead. `<` marks commits only on local `main`; `>` marks commits only on the remote side.

If you accidentally committed work on local `main`, first preserve it as a branch:

```shell
git branch rescue/local-main main
```

Do not delete or reset it just to make the error disappear. One recovery path is to create a new task branch directly from the fetched project branch (`git switch -c fix/recovered-work origin/main`, or `upstream/main` for a fork), then `git cherry-pick` the specific work commits in oldest-first order. Inspect each commit before selecting it. You can submit that new branch while leaving local `main` preserved for later cleanup.

## Not a Git repository, or expected files are missing

Check the terminal's current folder and use `git rev-parse --show-toplevel` inside a checkout. The code repository is `ElectrocatalysisNotebooks`; the separate `ElectrocatalysisNotebooks.wiki` repository contains these documents. A notebook tutorial belongs in the code checkout.

## Notebook appears as a very large change

Review outputs, execution counts, metadata, and unrelated cell edits using the [notebook workflow](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Notebook-Workflow). Preserve useful results and revert only changes you have identified as accidental.

## Git opened an editor or pager

For a pager displaying a diff or log, press `q` to return to the prompt. For a commit-message editor, save the message and close the editor to continue. If Vim opened, press `Esc`, type `:wq`, and press Enter to save and exit. To cancel a normal commit from Vim, use `Esc`, `:cq`, Enter.

## Merge still in progress

Read `git status`. Follow [resolve conflicts](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Resolve-Conflicts) to finish, or use `git merge --abort` to abandon the current merge. For other operations, use the operation-specific continue or abort command shown by Git.
