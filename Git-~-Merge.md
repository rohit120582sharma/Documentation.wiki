Merging is Git's way of putting a forked history back together again. The _**git merge**_ command lets you take the independent lines of development created by _**git branch**_ and integrate them into a single branch.

There are two main ways Git will merge: [Fast Forward](https://github.com/rohit120582sharma/Documentation/wiki/Git-~-Merge#fast-forward-merge) and [3-way](https://github.com/rohit120582sharma/Documentation/wiki/Git-~-Merge#3-way-merge).

<br />
<br />





## Preparing to merge
Make sure the receiving branch and the merging branch are up-to-date with the latest remote changes. Execute _**git fetch**_ to pull the latest remote commits. Once the fetch is completed ensure the receiving branch and the merging branch has the latest updates by executing _**git pull**_.

Ensure that HEAD is pointing to the correct merge-receiving branch. If needed, switch to the receiving branch. In our case we will execute _**git checkout master**_.

Initiate merge by executing _**`git merge <branch name>`**_ where _**`<branch name>`**_ is the name of the branch that will be merged into the receiving branch.

```Console
# Fetch all remote updates and pull all remote commits in specific branches
git fetch
git pull origin <receiving branch>
git pull origin <merging branch>

# Check-out <receiving branch> (master) branch
git status
git checkout <receiving branch>

# Merge in the <branch name> (new-feature) branch
git merge <branch name>
```

<br />
<br />





## Fast Forward Merge
In certain situations, Git does a fast forward when you merge a branch that is ahead of your checked-out (**master**) branch at the point of the merge.  The _**master**_ had no commits; It never diverged from the branch.

So, the _**fast-forward**_ happens when there are no commits on the base branch that occurred after the feature branch was created.

After the merge, users can delete the feature branch as it no longer needed – the base branch points to the same place. This is perfectly acceptable if the branch was never pushed to the remote cloud repository.

```Console
# Merge in the new-feature branch
git checkout master
git merge new-feature
git branch -d new-feature
```

Another variant of the fast forward merge is to use `--no-ff` option (it stands for _**no fast-forward**_).

To retain the history of a merge commit, even if there are no changes to the base branch. In this case, the history looks slightly different, there is an additional commit emphasising the merge. This commit even has the right message informing us about the merged branch.

```Console
# Merge in the new-feature branch with a merge commit for record purpose
git checkout master
git merge --no-ff new-feature
```

<br />
<br />





## 3-way merge
Merging requires a 3-way merge because master branch progresses while the feature branch is in-progress.

However, a fast-forward merge is not possible if the branches have diverged. When there is not a linear path to the target branch, Git has no choice but to combine them via a _**3-way**_ merge. _**3-way**_ merges use a dedicated commit to tie together the two histories. 

```Console
# Merge in the new-feature branch
git checkout master
git merge new-feature
git branch -d new-feature
```

<br />
<br />





## Resolving conflict
If the two branches you're trying to merge both changed the same part of the same file, Git won't be able to figure out which version to use. When such a situation occurs, it stops right before the merge commit so that you can resolve the conflicts manually.

The great part of Git's merging process is that it uses the familiar _**edit/stage/commit**_ workflow to resolve merge conflicts. 

<br />
<br />