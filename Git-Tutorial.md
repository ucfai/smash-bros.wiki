https://education.github.com/git-cheat-sheet-education.pdf

## Cloning or Downloading

```bash
git clone <repo-url>

git clone https://github.com/ucfai/smash-bros
```

# Branch

```bash
# create a new branch and switch to it
git branch <branch-name>

git checkout <branch-name>

# or in one line
git checkout -b <branch-name>

```

# Making Changes

```bash
# add files you are working on
git add <file>

# commit the changes
git commit -m "<message>"
```

# Pushing branch to Github

```bash
git push orgin <branch-name>
```

if orgin is undefined, set it with this command, then push

```bash
git remote add orgin <url>
```

# Pulling down changes
```bash
git pull
```