# Saving changes
Developing a project revolves around the basic edit/stage/commit pattern. First, you edit your files in the working directory. When you’re ready to save a copy of the current state of the project, you stage changes with `git add`. After you’re happy with the staged snapshot, you commit it to the project history with `git commit`. The `git reset` command is used to undo a commit or staged snapshot.
<br>
<br>





## git add
The `git add` command adds a change in the working directory to the staging area.

```Console
git add <file-name>
```
<br>





## git commit
The `git commit` is used to create a snapshot of the staged changes along a timeline of a Git projects history.
```Console
git commit -m "<message>"
```

The `git commit --amend` command helps to edit/update the previous commit message.
```Console
git commit --amend
```
<br>





## git push
In addition to `git add` and `git commit`, a third command `git push` is utilized to send the committed changes to remote repositories for collaboration. This enables other team members to access a set of saved changes.
<br>
<br>
<br>





## git stash
Git has an additional saving mechanism called 'the stash'. The stash is local to your Git repository; stashes are not transferred to the server when you push.

The `git stash` command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy. At this point you're free to make changes, create new commits, switch branches, and perform any other Git operations; then come back and re-apply your stash when you're ready.

```Console
git stash -u -a
```

You can reapply previously stashed changes to your working copy with `git stash pop` or `git stash apply`. Popping your stash removes the changes from your stash and reapplies them to your working copy where Applying doesn't remove from stash.
<br>
<br>
<br>





## git ignore
A Git repository can be configured to ignore specific files or directories. Ignored files are tracked in a special file named `.gitignore` that is checked in at the root of your repository.
