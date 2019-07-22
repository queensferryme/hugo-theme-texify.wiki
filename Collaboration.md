# Using `commit-msg` hook

For the conformity and readablity of commit messages, a simple python script, which checks the format of your current commit message with regexp, is introduced as a `commit-msg` git hook. Copy the following codes and save them in your `.git/hooks/commit-msg` file before **any** of your commits.

```python
#!/usr/bin/env python

import re
import sys

with open(sys.argv[1], 'rt') as fin:
    commit_msg = fin.readline()
match = re.match("[a-zA-Z]+(\([a-zA-Z]+\))?: .+", commit_msg)
if match is None or match.span()[0]:
    print("\033[31m{}\033[0m".format("WARNING: invalid commit message"))
    exit(1)
```

The hook requires your commit message to be formatted like *type(scope): description*, of which *scope* field is **optional**. Although the hook does not restrict your choice of commit *type*, we sincerely recommend you to use one of the following words (as a convention) as your *type*:
- feat (introduce a new feature / functionality)
- fix (fix a bug / potential vulnerability)
- style (format codes, correc misspellings, etc)
- refactor (refactor codes, rename variables, etc)
- chore (other miscellaneous tasks)
