## Multiple playgrounds with branches
You can use Git for managing multiple simultaneous playgrounds using branching.

Instead of making changes to the `master` branch, create a new branch from `master` for each playground you want to create:
```sh
# Create a new branch from master
git checkout -b fibonacci
```

If you're already making changes in another branch:
```sh
# Commit any unsaved changes
git commit -a -m "Unsaved changes"

# Checkout the master branch
git checkout master

# Create new branch
git checkout -b fibonacci
```

### Other useful operations
```sh
# To see all playgrounds (branches)
git branch

# To delete a branch
git branch -d <branch name>
```

## Pushing changes to remote repository
If you fork the repository into your own account, you can also push branches to GitHub. This allows you to:
1. Share playground code with others using GitHub links
2. Collaborate with others on the code changes
3. Work on the playground code from multiple computers