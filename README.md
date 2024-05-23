# git_tutorial

## install version control software "Git" in Ubuntu
```
`sudo apt update`
`sudo apt upgrade`
`sudo apt install git`
```

## useful commands

### `git clone git@172.20.0.126:essential/compile_process_linker.git`
via ssh, download a repository with all its branches from remote repository.  
To spare the typing of username and password by uploading, but have to create key-pair at first

### `git clone https://172.20.0.126/essential/compile_process_linker.git`
via https, download remote repo

### `git checkout branch_name`
switch to desired branch bewteen branches. Of course, it has more options, like -b, to create a new branch.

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


# use SSH keys to communicate

[In one sentence](https://docs.gitlab.com/ee/user/ssh.html), it generates and uses a key-pair(private key and public key) in linux for the communication between local and remote repos.

## create a directory to store the key-pair

`cd .ssh`  
`mkdir my_gitlab`

## generate key-pair and save them in customized directory
`ssh-keygen -t ed25519 -f /home/your_account/.ssh/my_gitlab/id_ed25519`

## start ssh-agent and add private key to the agent
`eval $(ssh-agent -s)`  
`ssh-add /home/your_account/.ssh/my_gitlab/id_ed25519`

## save the private key in the ~/.ssh/config file for communication
```
#Hostname for GitLab  
Host 172.20.0.126  
  PreferredAuthentications publickey  
  IdentityFile ~/.ssh/my_gitlab/id_ed25519  
```
## add public key in gitlab server
-> account -> Preferences -> SSH keys -> add new key  
copy the content of public key(id_ed25519.pub) into the required feld

### now the security configuration is finished, it could be started to push/pull/synchronize, do not need the username and password


