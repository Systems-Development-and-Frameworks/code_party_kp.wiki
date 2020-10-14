Welcome to the code_party_kp wiki!

## Coding guidelines

- One feature branch per exercise (e.g `Exercise1`).
- Everyone creates their own branches branching from it and works in them. 
- After those branches are merged to `Exercise1` create a PR to merge `Exercise1` into `main` and add the teachers as reviewers.


## HowTo Synch with homework repository

1. (ONLY INITIALLY, NOT EVERY TIME) add Repository as upstream
```bash
git remote add upstream https://github.com/Systems-Development-and-Frameworks/homework.git
```

2. fetch changes from upstream
```bash
git fetch upstream
```

3. switch to main branch

```bash
git checkout main
```

4. merge from upstream (homework repository). 

Note that `--allow-unrelated-histories` is needed since we will also be updating main with our own code.
```
git merge upstream/main --allow-unrelated-histories
```
for more info see [this blog](https://digitaldrummerj.me/git-syncing-fork-with-original-repo/).