# How to version notebooks and generated files

**Goal:** make notebook changes easy to review and reproduce.

## 1. Keep each change focused

Work on one tutorial or related change per branch. Save the notebook before running Git. Avoid editing the same notebook in multiple Jupyter sessions, and close it before operations that replace files on disk.

For example, a correction to `2.1_Adsorption_energy.ipynb` should not silently include execution-only changes to unrelated tutorials.

## 2. Review notebook contents

```shell
git diff --stat
git diff -- 2.1_Adsorption_energy.ipynb
```

Inspect changed code and Markdown cells, cell ordering, outputs, execution counts, and metadata. Git's diff shows JSON; also inspect the notebook visually in Jupyter and the rendered pull-request diff where available. For larger changes, consider a notebook-aware diff tool such as [nbdime](https://nbdime.readthedocs.io/en/latest/).

Keep output changes when they explain or verify your change. Avoid clearing all outputs or rerunning all unrelated notebooks just to make a small edit; either can obscure the useful diff. Review outputs for credentials and private paths before committing.

## 3. Keep downloads and scratch results out of commits

The project's README describes `input/` for downloads and `output/` for generated results. At the time these guides were written, `.gitignore` only excluded `.ipynb_checkpoints/`; it did **not** exclude those data folders.

Check your checkout rather than assuming generated files are ignored:

```shell
git status --short
git status --short --untracked-files=all
git ls-files input output
```

For personal exclusions, open `.git/info/exclude` in a text editor and append only patterns appropriate for your local workflow, for example:

```gitignore
/input/
/output/
/.venv/
```

This file is local and is not committed. If the team should share exclusions, propose a focused `.gitignore` change through a pull request instead. Ignore rules do not stop tracking files already committed. Keep intentionally tracked inputs, including the root `NEB_band.traj`, unless your change specifically requires replacing them.

To inspect why an untracked result is ignored, run:

```shell
git check-ignore -v output/example.traj
```

Replace the path with an actual generated file. No output usually means no matching ignore rule; a nonzero exit code is expected in that case.

## 4. Verify and commit

Run the affected notebook with the prerequisites and runtime described in the project's [README](https://github.com/doublelayer/ElectrocatalysisNotebooks#readme). Some tutorials require model downloads, Colab, or GPAW/SJM; describe any validation limits in your pull request.

Then stage explicitly and review:

```shell
git add 2.1_Adsorption_energy.ipynb
git diff --staged --stat
git diff --staged
```

Continue with [review and commit](https://github.com/doublelayer/ElectrocatalysisNotebooks/wiki/Git-Review-and-Commit).
