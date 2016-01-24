The repository includes `scripts/merge-py.py`, which will cherry-pick and squash the commits in a pull request.  The commit history of the development branch is left untouched.

Run the script with

```bash
python2 script/merge-pr.py
```

and provide the pull request number you are merging.