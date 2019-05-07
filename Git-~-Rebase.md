The first thing to understand about _**git rebase**_ is that it solves the same problem as _**git merge**_. Both of these commands are designed to integrate changes from one branch into another branch—they just do it in very different ways.

From a content perspective, rebasing is changing the base of your branch from one commit to another making it appear as if you'd created your branch from a different commit.

As an alternative to merging, you can rebase the _**feature**_ branch onto _**master**_ branch using the following commands:

```Console
git checkout feature
git rebase master
```

This moves the entire _**feature**_ branch to begin on the tip of the _**master**_ branch, effectively incorporating all of the new commits in _**master**_. But, instead of using a merge commit, rebasing re-writes the project history by creating brand new commits for each commit in the original branch.

<br />




## The Golden Rule of Rebasing
### Don't rebase public history
The golden rule of _**git rebase**_ is to never use it on public branches.

For example, think about what would happen if you rebased _**master**_ onto your _**feature**_ branch:

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/git_rebase.svg" width="80%">
</div>
<br />

The rebase moves all of the commits in _**master**_ onto the tip of _**feature**_. The problem is that this only happened in your repository. All of the other developers are still working with the original _**master**_. Since rebasing results in brand new commits, Git will think that your _**master**_ branch’s history has diverged from everybody else’s.

So, before you run _**git rebase**_, always ask yourself, “Is anyone else looking at this branch?” If the answer is yes, start thinking about a non-destructive way to make your changes.

<br />


### Force-Pushing
If you try to push the _**rebased master**_ branch back to a remote repository, Git will prevent you from doing so because it conflicts with the _**remote master**_ branch. But, you can force the push to go through by passing the _**--force**_ flag, like so:

```Console
# Be very careful with this command!
git push --force
```

This overwrites the remote master branch to match the rebased one from your repository and makes things very confusing for the rest of your team. So, be very careful to use this command only when you know exactly what you’re doing.


