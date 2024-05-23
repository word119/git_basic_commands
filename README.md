# git clone, pull, push with ssh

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


