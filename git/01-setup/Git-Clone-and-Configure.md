# How to clone the code project and configure Git

**Result:** a local code checkout with your commit identity configured.

## 1. Check Git

```shell
git --version
```

If the command is missing, install Git from the [official download page](https://git-scm.com/downloads), then reopen your terminal.

## 2. Clone the code repository

Run this from the parent folder where you want to keep the project:

```shell
git clone https://github.com/doublelayer/ElectrocatalysisNotebooks.git
cd ElectrocatalysisNotebooks
```

If you already have this checkout, enter it instead of cloning again. The repository ending in `.wiki.git` contains documentation; it does not contain the executable notebooks.

## 3. Set your commit identity

Replace both example values. These settings apply to this checkout only:

```shell
git config user.name "Your Name"
git config user.email "your-verified-email@example.com"
git config --get user.name
git config --get user.email
```

Use an email associated with your GitHub account, or copy your GitHub-provided private commit email from your account settings.

## 4. Check the checkout

```shell
git remote -v
git branch --show-current
git status
```

Expect `origin` to point to `doublelayer/ElectrocatalysisNotebooks`, the branch to be `main`, and the working tree to be clean. The root contains `README.md`, `environment.yml`, and the numbered `.ipynb` tutorials.

## 5. Prepare to publish

Cloning a public repository does not grant push access. If you have write access, continue with [creating a branch](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Create-a-Branch). Otherwise follow the [fork workflow](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Fork-Workflow).

For HTTPS authentication, use the sign-in flow offered by your Git credential manager or a suitable GitHub token. GitHub account passwords do not authenticate Git operations; see [GitHub's authentication guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).

For the Python environment and notebook runtimes, follow the code project's [README](https://github.com/doublelayer/ElectrocatalysisNotebooks#readme). Git setup and notebook environment setup are separate steps.
