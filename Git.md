## clone
Clone in specific folder
`git clone git@github.com:whatever folder-name`

## cleanup

Remove remote branches
`git fetch -p`

Remove local branches not on remote
`git remote prune origin`


## gitignore

### take effect
If changed .gitignore after files has been warned about (ie, during checkout), tThis won't delete files locally.

So execute this to remove them form untracked changes.

`git rm -r --cached .`

`git add .`

`git commit -m "fixed untracked files"`

### overwrite
To have a local ignore-list (not shared with project)

`.git/info/exclude`