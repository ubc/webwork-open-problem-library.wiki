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

## Notes to UBC Contributors
* When creating PR, based of master branch, not UBC branch.
* When adding new problems, add them to Contrib/UBC directory instead of OpenProblemLibrary/UBC as those problems are managed by upstream (https://github.com/ubc/webwork-open-problem-library/blob/master/Contrib/README). If you want those problems to be used in the UBC repo right away, please mention it in PR and ping @xcompass. I'll add those problems to ubc branch, which is used in production at UBC.