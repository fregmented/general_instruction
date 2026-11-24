# Git workflow

## Starting a task

- Before starting a new task, check the current branch, worktree status, and any branch dependencies. If the task requires changes from another branch that have yet to land in `develop`, identify the dependency, request a merge into `develop`, and decline to start until the merge is complete.
- With a clean worktree, switch to `develop` if needed and create a fresh task branch from it.

## Commits

- Keep each commit to one logical change. Write a descriptive subject and a body explaining what changed and why. Include the name of the model that performed the work in a `Model:` trailer.

## Pull requests

- When work is complete, push the branch and open a PR against its integration branch. Target `develop` for features and regular fixes, and the production branch for releases and hotfixes. Merge releases and hotfixes back into `develop` through a PR.
