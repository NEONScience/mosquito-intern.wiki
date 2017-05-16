# Using Git
The official git tutorial page is [here](https://git-scm.com/docs/gittutorial). Below are some simple commands that will help you work in the repository.

# Git commands
## Moving between directories
This is important when you want to make a commit.
* follow cd with any directory name to move around (i.e. `cd \mosquito-intern`)
* follow cd with a tilde to go to the root directory (i.e. `cd ~`)

## Clone a repo
This is how you get the repository in the first place.
* `git clone https://github.com/NEONScience/mosquito-intern`

## Starting a session
You'll always want to start with a fresh working environment.
* You can see what files you have are different than what is in the cloud with `git status`
* You can pull in anything new from the cloud with `git pull`

## Updating the repo with your changes
Ultimately, you will make updates & changes to your repository. You'll want to push those into what is stored on the cloud. To avoid dreaded merge conflicts, simply check what's different in your environment, pull in any differences, stage your commit and push it to the cloud. `git add "*"` will add all your changes from all altered files. Specify the path of each file individually if you don't want to do it all at once. The message in your git commit should be informative. If you want to tag Cody or Katie so that we see your commit and check something out, just tag us in the message using **@cflagg** (for Cody) or **@klevan** (for Katie).

Order of your commands
1. `git status`
1. `git pull`
1. `git add "*"`
1. `git commit -m "your message here"`
1. `git push`