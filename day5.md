# Day 5 Daily Log
# Let's get done with Git today, and move to next
 - Either use touch or echo to create and write header like echo HEADER FileNAme.extension, and also use >> to append in the written, if we use > it will overwrite.
 - then add file so it will be committed otherwise it will be UNTRACKED FILE ,then commit so file will be committed in local repository, and then push origin main. git add FileName; git commit -am Message; git push origin main 
 - Learned about "Git Reset"
 - To unstage the changes:
   git add FileName
   git reset 

 - To undo last commit but keeps changes in staging area(--soft)
   git commit -m "Incorect Message" 
   git reset --soft HEAD~1

 - To undo last commit but unstage changes in working Directory(--mixed)
   git commit -m " Unwanted Message"
   git reset --mixed HEAD~1

 - Discard changes, reset to last commit (--hard), same as (reset)
   git add fileName.extension
   git reset --hard

 - Git Revert --> Create new commit , undoing changes

 - Git Alias --> Alias will be made in .gitconfig 

 - Git Rebase --> History changes, can cause issues.
   Switch to branch in which want to merge/ rebase.

 - Version Control --> Remote hosting

 - Git Clone --> Create copy of remote repositoryon local machine.

 - Git fetch & Git Pull --> 
  fetch : to sync /will get information
  Pull : Sync current branch & merge 
  
