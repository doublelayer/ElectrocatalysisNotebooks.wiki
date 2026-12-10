# How to open and update a pull request

**Before starting:** commit your work on a task branch and review its contents.

## 1. Publish your branch

For both direct-access and fork checkouts, push your branch to `origin`:

```shell
git push -u origin docs/clarify-setup
```

Replace the example branch name. The `-u` option records the remote tracking branch. If you get a permission error, check `git remote -v` and use the [fork workflow](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Fork-Workflow) if necessary.

## 2. Open the request on GitHub

1. Open [the project's pull requests](https://github.com/doublelayer/ElectrocatalysisNotebooks/pulls) and select **New pull request**.
2. Set the base repository to `doublelayer/ElectrocatalysisNotebooks` and base branch to `main`.
3. Select your task branch as the compare branch. For forks, use **compare across forks** and select your fork as the head repository.
4. Review the commits and changed files. Confirm the request contains only the intended work.
5. Describe the problem, the resulting behavior, and how you checked it. Create a draft if the work still needs development.

Example description:

```text
Clarifies which Conda environment to activate before starting JupyterLab.

Validation: checked the commands against environment.yml and reviewed the
rendered README. No notebook execution was needed for this prose change.
```

## 3. Respond to feedback

Make and verify changes on the same local task branch, stage the intended files, and create another commit. Then push:

```shell
git push origin docs/clarify-setup
```

The existing pull request updates automatically. If project updates are needed, follow [sync changes](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Sync-Changes).

## 4. After the pull request is merged

Confirm GitHub shows the request as merged. With a clean working tree, switch to `main` and update it using the sync guide. Start the next task from this updated `main`.

You can optionally delete the old local branch with `git branch -d docs/clarify-setup`. Git may refuse after a squash merge because the original commits are not ancestors of `main`; keeping the branch is fine. Verify the merged content before considering any forced deletion.
