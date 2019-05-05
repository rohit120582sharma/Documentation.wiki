The _**git clean**_ is a convenience method for deleting untracked files in a repo's working directory. Untracked files are those that are in the repo's directory but have not yet been added to the repo's index with _**git add**_.

The _**git clean**_ will clear your working area by deleting untracked files. This operation can not be undone.

Use the _**--dry-run**_ flag to see what files would be deleted. The _**-d**_ flag to see what directories would be deleted. The _**-f**_ flag to do the deletion.

```Console
git clean --dry-run
# would remove a-note.txt

git clean -d --dry-run
# would remove a-note.txt
# would remove scratch/

git clean -d -f
# removing a-note.txt
# removing scratch/
```