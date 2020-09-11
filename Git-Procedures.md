## Branches
Our repo uses the following branches:
* **master**: The master branch will represent the current stable release of our game. All assets in the master branch should be ready to build and ship.
* **develop**: The develop branch will be used internally to merge features into and test the game. Releases built from this branch will most likely be used only for testing. When the develop branch has been tested and cleaned up, it will be merged into master as a proper release.
* **features**: Feature branches will be used to implement a particular feature of the game and are named as feature-_my-new-feature_. Once a feature has been implemented in its branch, the feature branch will be merged into develop. Most of our work will take place in feature branches.

## Workflow example
If I want to work on a menus, I would `git checkout develop` and create a branch from it, `git checkout -b feature-menus`. Once I'm done editing, adding, and committing files, I would `git push -u origin feature-menus` to push it to GitHub with tracking so it can be pulled later. Once I'm done working on menus I would `git checkout develop` again and `git merge feature-menus` into it to be integrated into the rest of the game. The branch could then be deleted but it may be a good idea to leave it just in case we want to go back and change something later. Once everyone agrees that the develop branch is ready to ship, we would `git checkout master` and `git merge develop` into it.

## Common Branch Commands
Show branches: `git branch -a`

Change branch: `git checkout branch-name`

Create branch (from current branch): `git checkout -b branch-name`

Push branch with upstream tracking: `git push -u origin branch-name`

Merge branch into current branch: `git merge branch-name`

Delete local branch: `git branch -d branch-name`

Delete remote branch: `git push origin --delete branch-name`

**Be careful when deleting branches**