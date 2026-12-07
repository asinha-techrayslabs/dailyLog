 # Day 1: Started learning Git
 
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

  # Day 2: Covered Basics in Git
 - Learned restore, tags, rebase, rebase multiple branches, Modifiers 
 - Also learnt Reset, Staging area, Describe, Modifiers(^, ~)

    # Day 3: learning Advanced Git 
 - Going to learn patch ,hook and many more.
 downloaded Git. 
 - Used log, gc in terminal, pushed files in GitHub using terminal

   # Day 4: Learning Git from Youtube PlayList
- From basics. - Git is DVCS(Distributed Version Control System).
- Repository : refers to location where data is stored/managed.

# Day 5 Daily Log
# Let's get done with Git today, and move to next
 - Either use touch or echo to create and write header like echo HEADER FileNAme.extension, and also use >> to append in the written, if we use > it will overwrite.
 - then add file so it will be committed otherwise it will be UNTRACKED FILE ,then commit so file will be committed in local repository, and then push origin main. git add FileName; git commit -am Message; git push origin main
 - 
