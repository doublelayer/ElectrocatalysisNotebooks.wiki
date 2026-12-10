# Git workflow for ElectrocatalysisNotebooks

Use these guides to contribute notebook, environment, and README changes to [doublelayer/ElectrocatalysisNotebooks](https://github.com/doublelayer/ElectrocatalysisNotebooks).

## Before you start

- Install Git and have a GitHub account ready for publishing changes.
- Run the commands in a terminal inside the code checkout, unless a guide says otherwise. They work in PowerShell, Bash, and Git Bash.
- Run each command separately and check its result before continuing. Replace example names and quoted identity values with your own.
- Keep `main` for receiving project updates. Make each contribution on its own branch and submit a pull request. This is the workflow recommended by these guides, rather than a claim about enforced branch rules.

## Learn the workflow

1. [Clone and configure](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Clone-and-Configure), or [use a fork](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Fork-Workflow) if you cannot push to the project.
2. [Create a branch](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Create-a-Branch).
3. [Edit notebooks carefully](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Notebook-Workflow), then [review and commit](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Review-and-Commit).
4. [Sync with the project](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Sync-Changes) and [resolve conflicts](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Resolve-Conflicts) if needed.
5. [Open a pull request](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Pull-Requests) and respond to review.

## Terms used in the guides

| Term | Meaning |
| --- | --- |
| Working tree | Files you are editing on disk. Save notebook changes before using Git. |
| Staging area | Changes selected with `git add` for the next commit. |
| Commit | A saved snapshot in your local repository. |
| Branch | A named line of commits, such as `main` or `docs/clarify-setup`. |
| Remote | A named GitHub repository, usually `origin`; fork users also have `upstream`. |
| Pull request | A GitHub proposal to merge your branch into the project's `main`. |

## Quick reference

| Task | Command |
| --- | --- |
| Check repository and branch | `git status` |
| List remote URLs | `git remote -v` |
| Inspect unstaged text changes | `git diff` |
| Inspect staged changes | `git diff --staged` |
| Stage one file | `git add README.md` |
| Save staged changes | `git commit -m "docs: clarify local setup"` |
| Publish the example branch | `git push -u origin docs/clarify-setup` |
| View recent history | `git log --oneline -10` |

`commit` saves locally; `push` uploads commits. `fetch` downloads remote history; merging integrates it into your branch. Follow the [sync guide](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Sync-Changes) when updating your work.

Need to recover? See [undo mistakes](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Undo-Mistakes) and [troubleshooting](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Troubleshooting).
