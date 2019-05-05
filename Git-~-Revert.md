The _**git revert**_ command is a forward-moving undo operation that offers a safe method of undoing changes. Instead of deleting or orphaning commits in the commit history, a revert will create a new commit that inverses the changes specified. 

The _**git revert**_ takes a specified commit, however, it does not move _**ref**_ pointers to this commit. A revert operation will take the specified commit, inverse the changes from that commit, and create a new "revert commit". The _**ref**_ pointers are then updated to point at the new revert commit making it the tip of the branch.

It's important to understand that _**git revert**_ undoes a single commit. It does not _**"revert"**_ back to the previous state of a project by removing all subsequent commits. This is a safer alternative to _**git reset**_ in regards to losing work.

Reverting has two important advantages over resetting:
* It doesn’t change the project history, which makes it a _**“safe”**_ operation for commits that have already been published to a shared repository.
* A _**git revert**_ is able to target an individual commit at an arbitrary point in the history, whereas _**git reset**_ can only work backward from the current commit.

```Console
git log --oneline
86bb32e prepend content to demo file
3602d88 add new content to demo file
299b15f initial commit

git revert HEAD
[master b9cd081] Revert "prepend content to demo file"
1 file changed, 1 deletion(-)
```

_**Git revert**_ expects a commit ref was passed in and will not execute without one. Here we have passed in the _**HEAD**_ ref. This will revert the latest commit. This is the same behaviour as if we reverted to commit _3602d8815dbfa78cd37cd4d189552764b5e96c58_.

Similar to a merge, a revert will create a new commit.

```Console
git log --oneline
1061e79 Revert "prepend content to demo file"
86bb32e prepend content to demo file
3602d88 add new content to demo file
299b15f initial commit
```




