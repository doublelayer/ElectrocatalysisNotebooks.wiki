# How to review and commit changes

**Before starting:** work on your task branch and save files in your editor or Jupyter.

## 1. Inspect what changed

```shell
git branch --show-current
git status --short
git diff --stat
git diff
```

In short status, `??` means untracked, the first column describes staged changes, and the second describes unstaged changes. Press `q` to exit Git's pager if it opens.

Check for unrelated notebook execution counts, outputs, local paths, and downloaded files. Use the [notebook guide](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Notebook-Workflow) to review `.ipynb` changes.

## 2. Stage only the intended files

For a README change:

```shell
git add README.md
```

For a notebook change, stage its actual filename, for example:

```shell
git add 2.1_Adsorption_energy.ipynb
```

Run only the staging commands relevant to your task. Explicit filenames make it easier to avoid adding generated data accidentally.

## 3. Review the exact commit contents

```shell
git diff --staged --stat
git diff --staged
git diff --staged --check
```

The staged diff is what will be committed. Fix any unintended changes, then stage the corrected files again. To unstage a file while keeping edits:

```shell
git restore --staged README.md
```

## 4. Verify the change and commit

For prose, check links and examples. For notebook code, run the affected cells with their prerequisites in the supported environment. If practical, restart the kernel and run the notebook from top to bottom. Record what you ran and any expensive or unavailable calculations you skipped.

```shell
git commit -m "docs: clarify local notebook setup"
git status
git log -1 --oneline
```

Use a message matching your change. A commit saves your selected changes locally. Next, [publish a branch and open a pull request](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Pull-Requests).
