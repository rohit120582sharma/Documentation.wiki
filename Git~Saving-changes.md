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
<br>





## git commit
The `git commit` is used to create a snapshot of the staged changes along a timeline of a Git projects history.

```Console
git commit -m "<message>"
```

