Use _**git reset**_ to return the entire working tree to the last committed state. This will discard commits in a private branch or throw away uncommitted changes!

At a surface level, _**git reset**_ is similar in behaviour to _**git checkout**_. Where _**git checkout**_ solely operates on the _**HEAD ref**_ pointer, _**git reset**_ will move the _**HEAD ref**_ pointer and the current _**branch ref**_ pointer.

This operates on _"The Three Trees of Git"_. These trees are the Commit History (_**HEAD**_), the _**Staging Index**_, and the _**Working Directory**_. The options _**--soft**_, _**--mixed**_ , and _**--hard**_ can be passed to _**git reset .**_

_**Git reset**_ will never delete a commit, however, commits can become _**'orphaned'**_ which means there is no direct path from a ref to access them.

You should never use _**git reset <commit>**_ when any snapshots after have been pushed to a public repository. After publishing a commit, you have to assume that other developers are reliant upon it.

<br />



### reset — soft
This first mode of reset command will only do one thing:
* move the `HEAD` pointer

```Console
git reset --soft HEAD~1
```

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/git_reset_soft.png" />
</div>
<br />

So, running this command has basically undone our last commit, but the changes contained in that commit are not lost — they are in our Staging Area and Working Directory.

And when we run `git status` we see a familiar message:

```Console
Changes to be committed:
	(use "git reset HEAD <file>..." to unstage)
modified:   index.php
```

<br />



### reset — mix
The second mode of reset command will do two things:
* move the `HEAD` pointer
* update the Staging Area (with the content that the `HEAD` is pointing to)

```Console
git reset --mixed HEAD~1
```

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/git_reset_mix.png" />
</div>
<br />

So, running this command has undone our last commit, but this time the changes from that commit are (only) in our Working Directory.

And running `git status` now again gives us a familiar message:
```Console
Changes not staged for commit:
	(use "git add <file>..." to update what will be committed)
	(use "git checkout -- <file>..." to discard changes in working directory)
modified:   index.php
```

<br />



### reset — hard
The third mode of reset command will do two things:
* move the `HEAD` pointer
* update the Staging Area (with the content that the `HEAD` is pointing to)
* update the Working Directory to match the Staging Area

```Console
git reset --hard HEAD~1
```

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/git_reset_hard.png" />
</div>
<br />

So, running this command has undone our last commit and the changes contained in that commit are neither in our Working Directory or the Staging Area. But they are not completely lost. Git doesn’t delete commits from Repository (actually, it does sometimes, but very rarely), so this means our commit with the second version is still in the Repository, it is just a bit hard to find (you can track it by looking at something called _**reflog_**).

And running `git status` now again gives us a familiar message:

```Console
nothing to commit, working tree clean
```




