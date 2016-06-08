# Branching and Merging Workflow

## Branches
* `master`: tracking upstream master and accept PRs 
* `ubc`: version that currently UBC is using in production. It contains problems that contributed by UBC but not merged into upstream repo yet in the OPL directory. Never branch from this branch to send PR to upstream and never merge this branch to master.
* `pr-*`: branches that used to send PRs to upstream.

## Workflow

### Update Master Branch
```bash
git checkout master
git pull upstream/master
```

### Create PR to Upstream
```bash
git checkout master
git pull
git checkout -b pr-math101
git push
```

### Update UBC Branch
```bash
git checkout master
git pull
git checkout ubc
git merge master
```