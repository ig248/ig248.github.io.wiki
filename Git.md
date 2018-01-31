# Remove files from history
Use the [BFG](https://rtyley.github.io/bfg-repo-cleaner/)

Optional: apply to bare repo:

```
$ git clone --mirror https://..../repo.git
```

Clean up:
```
$ bfg --delete-files stupid_big_file_{1,2,3}.ext
$ git reflog expire --expire=now --all && git gc --prune=now --aggressive
$ git push
```

May need to force push