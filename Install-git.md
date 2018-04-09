# Reference
https://www.pluralsight.com/guides/software-engineering-best-practices/using-git-and-github-on-windows

# Linux

# Windows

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