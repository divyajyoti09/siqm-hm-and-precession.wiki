# Rebase fork to another remote branch
1. `git remote add lscsoft https://git.ligo.org/lscsoft/bilby`
2. `git remote -v`
3. `git fetch lscsoft`
4. `git checkout dev1` # The branch which you wish to rebase from your fork.
5. `git branch dev2` # Optional: Creates a duplicate branch of dev1 which can be the new rebased branch. If you wish to rebase dev1 itself, there's no need to create dev2.
6. `git checkout dev2`
7. `git fetch --all --tags` # fetches all the tags for all the remote repositories
8. `git rebase master dev2` # rebases dev2 to master
9.  Resolve the conflicts:
```
<<<<<<< HEAD
changes from dev2
=======
changes from master
>>>>>>> commit_ID
```
10. `git push -u origin dev2` # push the newly created branch
11. To perform the CI/CD pipeline checks for successful merge, run `pre-commit run --all-files` from termimal. This package can be installed using pip.