# Git
Git is an open source, distributed version control system founded in command line interaction. This guide provides the day-to-day setup and commands to use Git locally and connect repositories to GitHub for a complete collaboration workflow.

### Flags
* -a / --all
* -d
* -e / --edit
* -f / --force
* -i
* -n / --no-commit
* -u / --include-untracked
* -x

### References
* [git-cheatsheet.pdf](https://github.com/rohit120582sharma/Documentation/raw/master/pdf/git-cheatsheet.pdf)
<br>
<br>





## Terms
### Repository
A repository is the most basic element of Git and GitHub. Imagine it as a project's folder. A repository contains all of the project files (including documentation), and stores each file's revision history.

### Commit
An individual change to a file (or set of files). With Git, every time you save it creates a unique ID (a.k.a. the "SHA" or "hash") that allows you to keep record of what changes were made, when and by who. Commits usually contain a commit message which is a brief description the changes made.

### Branch
A parallel version of repository. It is contained within the repository, but does not affect the primary or master branch allowing you to work freely without disrupting the "live" version.

### Remote
The connection of a local repository with one on GitHub. It permits revision history to be synchronized by publishing local commits and downloading any new changes from GitHub.
<br>
<br>
<br>





## Git's internal state management system
### Working directory
It is in sync with the local filesystem and is representative of the immediate changes made to content in files and directories.

### Staging index
It as a buffer between the working directory and the project history. It tracks "Working Directory" changes, that have been promoted with `git add`, to be stored in the next commit. It is a complex internal caching mechanism.

### Local repository
Instead of making a change and committing it directly to the central repo, Git developers have the opportunity to accumulate commits in their local repo. The `git commit` command adds changes to a permanent snapshot that lives in the Commit History. Git Snapshots are always committed to the local repository.
