 # Day 1: Started learning Git

- Create repository in GitHub:
 gh repo create RepositoryName --public --source=. --remote=origin --push
- Create PR(Pull Request):
gh pr create --fill
 
 - Learned init, add, and commit
 
 >> appends text without erasing Day1 
 
 - init : is to initialise / to turn the folder into a git repository, and also   creates .git folder that tracks history 
 
 diff : to see/ check what changed since last commit 
 
 git restore <fileName> : to discard changes in working directory 
 
 Git commit : for making new 
 Git branch : for new branch
 Git switch : for switching inside the commits
 Git merge : for merging the branches
 Git rebase : for rebasing

 git switch -c BranchName : for switching and commiting at the same time
 git switch --detach BranchName : it should be pointing on the commit u want to detach.

 git switch --detach main^ : to go to the selected commits previous commit
 git switch --detach BranchName  OR  git switch --detach HEAD^ 
 git switch --detach BranchName~numberOfTimes

 git branch -f main HEAD~3

 git reset HEAD~1
 git revert HEAD^

 git cherry-pick ParentCommit RequestedCommit

 git rebase ~i HEAD~4
