# Install Windows
https://www.pluralsight.com/guides/software-engineering-best-practices/using-git-and-github-on-windows

## Install
GitBash

## Set up 
### User profile
git config --global user.name "Firstname Lastname" 
git config --global user.email "your_email@example.com"

### Generate RSA and add to GitHub
ssh-keygen -t rsa -C "your_email@example.com"
Got: " The key fingerprint is: SHA256:(..) your_email@example.com"

vi ~/.ssh/id_rsa.pub
Got: "ssh-rsa (..) your_email@example.com"

GitHub: User - Settings / SSH and GPG Keys - New SSH key.
Title : Desktop/Laptop + Work/Home
Key : Enter "ssh-rsa (..) your_email@example.com"
Click  Enter a title to identify this computer and in the field Key paste all the contents of the file id_rsa.pub.

### Set proxy
Get proxy using in Chrome "chrome://net-internals/#proxy"
git config --global http.proxy http://<PROXY>:<PROXY-PORT>

### Clone
git clone https://github.com/GradedJestRisk/java-training.git

# Common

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