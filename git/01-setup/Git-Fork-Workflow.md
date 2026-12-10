# How to contribute through a fork

**Use this when:** you can read the project but cannot push a branch to it.

## 1. Create your fork

Open the [code repository](https://github.com/doublelayer/ElectrocatalysisNotebooks) on GitHub and choose **Fork**. Create a copy under your account.

## 2. Configure your local checkout

Choose one of the following options. Replace `YOUR-USERNAME` in the URL with your actual GitHub username.

### Option A: start with a new checkout

Run from the parent folder, using a destination that does not already exist:

```shell
git clone https://github.com/YOUR-USERNAME/ElectrocatalysisNotebooks.git
cd ElectrocatalysisNotebooks
git remote add upstream https://github.com/doublelayer/ElectrocatalysisNotebooks.git
```

Set your local commit identity as described in [clone and configure](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Clone-and-Configure).

### Option B: keep a checkout cloned from the project

First run `git remote -v`. If `origin` points to the original project and there is no remote named `upstream`, run:

```shell
git remote rename origin upstream
git remote add origin https://github.com/YOUR-USERNAME/ElectrocatalysisNotebooks.git
```

If `upstream` already exists, inspect its URL before changing anything. Renaming a remote keeps your local files and commits.

## 3. Verify and start work

```shell
git remote -v
git fetch upstream
```

Expect `origin` to be your fork and `upstream` to be `doublelayer/ElectrocatalysisNotebooks`.

Follow [create a branch](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Create-a-Branch), using its fork commands. Publish your feature branch to `origin`, then [open a pull request](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Pull-Requests) with the original project as the base repository.

When updating your work, fetch project changes from `upstream`. The default tracking setting of a branch can still refer to the original repository after a remote rename, so these guides use explicit remote names when syncing.
