## gitignore

### ### take effect
If changed .gitignore after files has been warned about (ie, during checkout)
This won't delete files locally.

`git rm -r --cached .`

`git add .`

`git commit -m "fixed untracked files"`

### overwrite
To have a local ignore-list (not shared with project)
`.git/info/exclude`