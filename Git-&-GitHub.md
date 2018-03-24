# Git
Git is an open source, distributed version control system founded in command line interaction. This guide provides the day-to-day setup and commands to use Git locally and connect repositories to GitHub for a complete collaboration workflow.





## Terms
### Repository
A repository is the most basic element of Git and GitHub. Imagine it as a project's folder. A repository contains all of the project files (including documentation), and stores each file's revision history.

### Commit
An individual change to a file (or set of files). With Git, every time you save it creates a unique ID (a.k.a. the "SHA" or "hash") that allows you to keep record of what changes were made, when and by who. Commits usually contain a commit message which is a brief description the changes made.

### Branch
A parallel version of repository. It is contained within the repository, but does not affect the primary or master branch allowing you to work freely without disrupting the "live" version.

### Remote
The connection of a local repository with one on GitHub. It permits revision history to be synchronized by publishing local commits and downloading any new changes from GitHub.





## Configuring
The first thing to configure user information for all local repositories when using `Git`. This allows appropriate credit and tractability for project contributions.

``` 
$ git config --global user.name "Mona Lisa Octocat"
$ git config --global user.email "mona@github.com"
```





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





## Make changes
Review edits and craft a commit transaction.


