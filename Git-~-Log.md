The purpose of any version control system is to record changes to your code. This gives you the power to go back into your project history to see who contributed what, figure out where bugs were introduced, and revert problematic changes. But, having all of this history available is useless if you don’t know how to navigate it. That’s where the _**git log**_ command comes in.

The advanced features of _**git log**_ can be split into two categories: formatting how each commit is displayed, and filtering which commits are included in the output. Together, these two skills give you the power to go back into your project and find any information that you could possibly need.

<br />





## Formatting
#### Oneline
The _**--oneline**_ flag condenses each commit to a single line. By default, it displays only the commit ID and the first line of the commit message.

```bash
$ git log --oneline
```

#### Decorate
Many times it’s useful to know which branch or tag each commit is associated with. The _**--decorate**_ flag makes git log display all of the references (e.g., branches, tags, etc) that point to each commit.

```bash
$ git log --decorate
```

#### Shortlog
The _**git shortlog**_ command groups each commit by author and displays the first line of each commit message. This is an easy way to see who’s been working on what.

```bash
$ git shortlog
```

#### Graphs
The _**--graph**_ option draws an ASCII graph representing the branch structure of the commit history. This is commonly used in conjunction with the _**--oneline**_ and _**--decorate**_ commands to make it easier to see which commit belongs to which branch:

```bash
$ git log --graph --oneline --decorate
```

<br />





## Filtering
#### By Author
When you’re only looking for commits created by a particular user, use the _**--author**_ flag.

```bash
$ git log --author="John"
```

#### By Message
To filter commits by their commit message, use the _**--grep**_ flag. It searches for commit messages that match a regular expression. You can also pass in the _**-i**_ parameter to _**git log**_ to make it ignore case differences while pattern matching.

```bash
$ git log --grep="JRA-224:" -i
```

#### Merge Commits
You can prevent _**git log**_ from displaying these merge commits by passing the _**--no-merges**_ flag:

```bash
$ git log --no-merges
```

On the other hand, if you’re only interested in the merge commits, you can use the _**--merges**_ flag:

```bash
$ git log --merges
```

<br />


