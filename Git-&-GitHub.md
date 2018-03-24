# Git
Git is an open source, distributed version control system founded in command line interaction. This guide provides the day-to-day setup and commands to use Git locally and connect repositories to GitHub for a complete collaboration workflow.

### References
* [Git / Github cheat-sheet](https://github.com/github/training-kit/blob/master/downloads/github-git-cheat-sheet.pdf)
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





## Configuring
The first thing to configure user information for all local repositories when using `Git`. This allows appropriate credit and tractability for project contributions.

Sets the name you want attached to your commit transactions
``` 
$ git config --global user.name "Mona Lisa Octocat"
```

Sets the email you want attached to your commit transactions
``` 
$ git config --global user.email "mona@github.com"
```
<br>
<br>





## Create repository
Start a new repository or obtain one from an existing URL.

Creates a new local repository with the specified name
```
$ git init [project-name]
```

Or downloads a project and its entire version history
```
$ git clone [url]
```
<br>
<br>





## Make changes
Review edits and craft a commit transaction.
<br>
<br>





## Integrating Changes
<br>
<br>





## Sharing & Retrieving
<br>
<br>





## Save fragments


