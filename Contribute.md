# Using `commit-msg` hook

For the conformity and readablity of commit messages, a simple python script, which checks the format of your current commit message with regexp, is introduced as a `commit-msg` git hook. Copy the following codes and save them in your `.git/hooks/commit-msg` file before **any** of your commits.

```python
#!/usr/bin/env python

import re
import sys

with open(sys.argv[1], 'rt') as fin:
    commit_msg = fin.readline()
match1 = re.match(r"[a-zA-Z]+(\([a-zA-Z]+\))?: .+", commit_msg)
match2 = re.match(r"Merge branch '\S+' into \S+", commit_msg)
if match1 is None and match2 is None:
    print("\033[31m{}\033[0m".format("WARNING: invalid commit message"))
    exit(1)
```

The hook requires your commit message to be formatted like *type(scope): description*, of which *scope* field is **optional**. You're encouraged to start *description* field with a **verb**. Although the hook does not restrict your choice of commit *type*, we sincerely recommend you to use one of the following words (as a convention) as your *type*:
- feat (introduce or working on a new feature / functionality)
- fix (fix a bug / potential vulnerability)
- style (format codes, correc misspellings, etc)
- refactor (refactor codes, rename variables, etc)
- chore (other miscellaneous tasks)
- docs (ducument)

**Examples**: 

`fix: stop syncing when network unavailable`

`feat(ui): add pagination for index`

`chore(deps): update node dependencies completely`

# Git Flow Workflow

(*for collaborators with push access*)
Our team's collaboration workflow is basically derived from the **Git Flow Workflow**. For those who don't quite understand the workflow, please read this [original post](https://nvie.com/posts/a-successful-git-branching-model/) by [@nvie](https://github.com/nvie).  

## Contributing code

All development work should be done on `dev` branch, which will eventually be merged into `master` branch when it's considered ready and stable. When you try to introduce any change, create a `feature` branch locally:
```bash
git checkout -b <local-branch-name> dev
```
**This branch should always stay local**. After some commits on your local feature branch, you may want to share your progress with the develop team. To do so, merge your branch back into `dev`:
```bash
# switch back to dev branch
git checkout dev
# pull from remote repo
git pull origin dev
# merge local branch &
# handle potential merge conflicts
git merge --no-ff <local-branch-name>
# push to remote repo
git push origin dev
# delete local branch
git branch -d myfeature
```

## Publishing release

After some substantial progress on the `dev` branch, the team may publish a release. To do so, first create a local `release` branch:
```bash
git checkout -b release/<version> dev
```
Then tests & code reviews should be taken on this `release` branch. After all pre-release tasks are done, merge the `release` branch back into `master` and `dev` branch:
```bash
# merge release branch into master
git checkout master
git merge --no-ff release/<version>
git tag -a <version>
# merge release branch into dev
git checkout dev
git merge --no-ff release/<version>
# delete local branch
git branch -d release/<version>
```
