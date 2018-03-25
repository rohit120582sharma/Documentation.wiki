# Undoing Commits & Changes
Git has its own nomenclature for 'undo' operations which includes terms like reset, revert, checkout, clean, and more. Commits are snapshots of a point in time along the timeline of a project's history. When 'undoing' in Git, you are usually moving back in time.
<br>
<br>





## git checkout
The `git checkout` is an easy way to “load” any of these saved snapshots onto your development machine. Use `git checkout` to move around and review the commit history.

During the normal course of development, the `HEAD` usually points to master or some other local branch, but when you check out a previous commit, `HEAD` no longer points to a branch—it points directly to a commit. This is called a `detached HEAD` state.

In a detached state, any new commits you make will be orphaned when you change branches back to an established branch. Orphaned commits are up for deletion by Git's garbage collector.

```Console
# git checkout <commit-id>
git checkout c8f864d28ff85213a295a5e66af7dcc63e703dbe
```

To continue developing, you need to get back to the “current” state of your project.

```Console
# git checkout <branch-name>
git checkout master
```
<br>





## git clean
The `git clean` is a convenience method for deleting untracked files in a repo's working directory. Untracked files are those that are in the repo's directory but have not yet been added to the repo's index with `git add`.

The `-n` option will perform a “dry run” of git clean. This will show you which files are going to be removed without actually removing them. It is a best practice to always first perform a dry run of git clean.

Force is required unless the `clean.requireForce` configuration option is set to false.

```Console
git clean -n
git clean -f
```
<br>





## git revert
Reverting should be used when you want to apply the inverse of a commit from your project history. Instead of removing the commit from the project history; a revert operation will take the specified commit, inverse the changes introduced by that commit, and create a new "revert commit". The ref pointers are then updated to point at the new revert commit making it the tip of the branch.

Git revert expects a commit ref passed in and will not execute without one. The `git revert` undoes a single commit—it does not "revert" back to the previous state of a project by removing all subsequent commits.

```Console
git revert HEAD
or
git revert <commit>
```

Reverting has two important advantages over resetting
* It doesn’t change the project history, which makes it a “safe” operation for commits that have already been published to a shared repository.
* A `git revert` is able to target an individual commit at an arbitrary point in the history, whereas git reset can only work backward from the current commit.
<br>





## git reset
At a surface level, `git reset` is similar in behavior to `git checkout`. Where `git checkout` solely operates on the `HEAD` ref pointer. Comparatively, `git reset`, moves both the `HEAD` and branch refs to the specified commit.

The `git reset` effects on the three state management mechanisms of a Git repository: the Commit History (HEAD), the Staging Index, and the Working Directory. There are three command line options that correspond to the three state.
* `--soft` - The staged snapshot and working directory are not altered in any way.
* `-mixed` - The staged snapshot is updated to match the specified commit, but the working directory is not affected. This is the default option.
* `--hard` - The staged snapshot and the working directory are both updated to match the specified commit.

When passed --hard The Commit History ref pointers are updated to the specified commit. Then, the Staging Index and Working Directory are reset to match that of the specified commit. This means any pending work that was hanging out in the Staging Index and Working Directory will be lost.

Git reset will never delete a commit, however, commits can become 'orphaned' which means there is no direct path from a ref to access them.

You should never use `git reset <commit>` when any snapshots after <commit> have been pushed to a public repository. After publishing a commit, you have to assume that other developers are reliant upon it.


### Unstaging file(s)
> #### git reset
> Reset the staging area to match the most recent commit, but leave the working directory unchanged. This unstages all files without overwriting any changes, giving you the opportunity to re-build the staged snapshot from scratch.

> #### git reset [file]
> Remove the specified file from the staging area, but leave the working directory unchanged. This unstages a file without overwriting any changes.

```Console
# Edit both hello.py and main.py
# Stage everything in the current directory
git add .
# Realize that the changes in hello.py and main.py
# should be committed in different snapshots
# Unstage main.py
git reset main.py
# Commit only hello.py
git commit -m "Make some changes to hello.py"
# Commit main.py in a separate snapshot
git add main.py
git commit -m "Edit main.py"
```


### Removing Local Commits
> #### git reset --hard
> Reset the staging area and the working directory to match the most recent commit. In addition to unstaging changes, the --hard flag tells Git to overwrite all changes in the working directory, too.

> #### git reset [commit]
> Move the current branch tip backward to commit, reset the staging area to match, but leave the working directory alone. All changes made since [commit] will reside in the working directory, which lets you re-commit the project history using cleaner, more atomic snapshots.

> #### git reset --hard [commit]
> Move the current branch tip backward to [commit] and reset both the staging area and the working directory to match. This obliterates not only the uncommitted changes, but all commits after, as well.

```Console
# Create a new file called `foo.py` and add some code to it
# Commit it to the project history
git add foo.py
git commit -m "Start developing a crazy feature"
# Edit `foo.py` again and change some other tracked files, too
# Commit another snapshot
git commit -a -m "Continue my crazy feature"
# Decide to scrap the feature and remove the associated commits
git reset --hard HEAD~2
```


