The repository includes `scripts/merge-py.py`, which will cherry-pick and squash the commits in a pull request.  The commit history of the development branch is left untouched.

Run the script with

```bash
python scripts/merge-py.py
```

and provide the pull request number you are merging.

If there are conflicts that are easier for the maintainer to fix (say a conflict in the whatsnew file),
the script will pause execution and allow you to fixup the conflicts.

```bash
Error merging: Command '['git', 'merge', 'PR_TOOL_MERGE_PR_14871', '--squash']' returned non-zero exit status 1.
Would you like to manually fix-up this merge? (y/n): y

Okay, please fix any conflicts and 'git add' conflicting files... Finished? (y/n):
```

Once you've fixed all the issues and added all the files, continue with `y`.
The merge will then proceed as usual, and you'll be prompted to push.