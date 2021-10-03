# How to use Git:

## 1.) Switch to a branch:
`git checkout <branch>` - make sure you commit in current branch before switching!!!

## 2.) Pull in remote changes:
`git checkout <branch>` - switch to the branch you want to update

`git pull`

## 3.) Pull changes from one branch to another (combination of 1 & 2 with rebase):
`git checkout <branch1>` - switch to the branch with changes

`git pull`

`git checkout <branch2>` - switch back to personal branch

`git rebase <branch1>`  - now branch2 has all the changes from branch1

**Example**:
Ben just merged a pull request into development. Nick wants to get those changes in his branch, named 'nick'. This is what Nick will do starting in his branch with all changes committed:

`git checkout development`

`git pull`

`git checkout nick`

`git rebase development`

`git push`

Point 3 also applies when you made the pull request and want to update your branch. **Example extended**:
Ben now wants to get his merged changes into his 'ben' branch. He still needs to rebase his branch on development so they are even. Follow the exact steps above, now for Ben starting in his branch:

`git checkout development`

`git pull`

`git checkout ben`

`git rebase development`

`git push`

## 4.) Committing and pushing are exactly the same as how we have done in class:
`git add .`

`git commit (or just git commit -a right away to include all untracked files)`

`git push`

Now your remote branch will have your new commits, and you can make a pull request whenever you want to get them into development. 
