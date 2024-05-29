# rename a branch locally and remotely
`git branch -m new_branch_name`  (change to the current branch first)
`git push origin :old_branch_name new_branch_name` (this command delete old branch in remote repo and push the new branch)  
`git push --set-upstream origin new_branch_name`

# rename remote repo
`git remote -v`   
`git remote set-url origin new_url` (careful: https or ssh)
