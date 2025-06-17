# git_tutorial
[A visual and interactive way to learn Git tutorial](https://learngitbranching.js.org/)


## install version control software "Git" in Ubuntu
`sudo apt update`  
`sudo apt upgrade`  
`sudo apt install git`


## useful commands

### `git init --initial-branch=your_branch_name`
create a git repo locally with the first branch of "your branch name"       
if only `git init`, it also works, the default name is "master"

### `git clone git@172.20.0.126:essential/compile_process_linker.git`
via ssh, download a repository with all its branches from remote repository.  
To spare the typing of username and password by uploading, but have to create key-pair at first

### `git clone https://172.20.0.126/essential/compile_process_linker.git`
via https, download remote repo

### `git checkout branch_name`
switch to desired branch bewteen branches. Of course, it has more options, like -b, to create a new branch.

### `git checkout -b branch_name`
create a new branch locally.

### `git add file_name`
save the changes into staging area, which would be tracked, indicating that you want to include them into next commit.  
In other words, the command "git add" moves changes from local working directory to the local staging area.  
It is a local operation.

### `git commit file_name`
immutably save files in staging area into local repositoy. This is a significant and foundamental command, please check more information in internet.  
It is a local operation.  

### `git push`
upload the changes of local repositoy into remote repositoy. Of course, it has more options, like --set-upstream.  
It is a remote operation, to synchronize the local repo with remote repo.

### `git status`
provides information about modified files, staged changes, branch status, and untracked files.

### `git remote set-url origin git@172.20.0.126:essential/xxx.git`
setup the url for remote repo

### `git push --set-upstream origin your_branch_name`
Push the branch to the remote repository and set the upstream branch