# How-to directory

These guides describe a recommended contribution workflow for the [code project](https://github.com/doublelayer/ElectrocatalysisNotebooks). The code repository uses `main` as its default branch. The wiki is a separate repository: run the code examples inside your **ElectrocatalysisNotebooks** checkout.

## Git guides

| Folder | How-to documents |
| --- | --- |
| `git/01-setup/` | [Clone and configure](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Clone-and-Configure) · [Contribute through a fork](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Fork-Workflow) |
| `git/02-daily-work/` | [Create a branch](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Create-a-Branch) · [Review and commit changes](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Review-and-Commit) · [Get the latest changes](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Sync-Changes) |
| `git/03-collaboration/` | [Open and update a pull request](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Pull-Requests) · [Resolve merge conflicts](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Resolve-Conflicts) |
| `git/04-notebooks/` | [Version notebooks and generated files](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Notebook-Workflow) |
| `git/05-recovery/` | [Undo mistakes](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Undo-Mistakes) · [Troubleshoot common problems](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Troubleshooting) |

See the [Git overview](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Overview) for a quick command reference and the suggested reading order.

## Maintaining this structure

The folders organize the Markdown source locally; the sidebar groups the published pages. Give every page a unique filename, keep the `Git-` prefix for Git guides, and update this directory and `_Sidebar.md` when adding a guide. Links use published wiki page names rather than `.md` source paths.

GitHub uses `_Sidebar.md` for custom wiki navigation. See [GitHub's sidebar documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki) and [local wiki editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
