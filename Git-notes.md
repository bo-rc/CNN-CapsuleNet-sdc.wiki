## remove file from git history
```bash
git filter-branch --tree-filter 'rm -f <path-to-file>' HEAD
```

## push local branch to remote
```bash
git push -u origin <branch>
```

## updating workflow
MAVkit uses custom PX4 and Ardupilot as the low-level autopilot. To keep updated with the upstream repo on github:

```bash
git remote add upstream-official <PX4 upstream> or <Ardupilot upstream>

git fetch upstream-official

git checkout mavkit

git rebase upstream-official/master

git push -f origin mavkit
```