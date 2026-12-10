# How to resolve merge conflicts

**Use this when:** a merge reports conflicting files. Start merges with a clean working tree so you can abort without risking unrelated edits.

## 1. Identify the conflict

```shell
git status
git diff --name-only --diff-filter=U
```

Git pauses the merge until you resolve the listed files or abort it. Do not start another pull or merge while this one is unfinished.

## 2. Resolve a text file

Open a conflicted text file such as `README.md`. A conflict can look like:

```text
<<<<<<< HEAD
Your branch's wording.
=======
Incoming wording.
>>>>>>> main
```

Edit the region into the intended final text and remove the marker lines. For the merge workflow in these guides, `HEAD` is your current branch and the incoming side is the branch being merged. Combine both changes where appropriate.

Stage each resolved file explicitly:

```shell
git add README.md
```

## 3. Handle notebook conflicts

An `.ipynb` file is JSON. Conflict markers make it invalid, and blindly choosing one side can lose cells. Save copies of both versions outside the repository before editing. A notebook-aware merge tool such as nbdime can help; follow its [official documentation](https://nbdime.readthedocs.io/en/latest/).

For a small change, an alternative is to abort the merge, preserve your notebook edits separately, retry the merge, deliberately choose one complete notebook version, then reapply the missing changes in Jupyter. Only choose a full version when you understand what the other side contains. In an ordinary merge, these are alternative commands for the example file:

```shell
git restore --ours -- 2.1_Adsorption_energy.ipynb
```

Or, to use the incoming version:

```shell
git restore --theirs -- 2.1_Adsorption_energy.ipynb
```

Each command replaces the working copy of that notebook. Reapply the missing edits, open and save it in Jupyter, verify the relevant cells, and stage the resolved file with `git add 2.1_Adsorption_energy.ipynb`. These side labels differ during a rebase; this guide covers merges.

## 4. Finish or cancel

After all files are resolved and staged:

```shell
git diff --staged --check
git status
git merge --continue
```

If an editor opens, save the merge message and close it. Verify the result before pushing your task branch.

To cancel the merge instead:

```shell
git merge --abort
```

This abandons the merge and its resolutions. See [Git's merge reference](https://git-scm.com/docs/git-merge) for details.
