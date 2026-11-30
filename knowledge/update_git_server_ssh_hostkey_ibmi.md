# Update Git Server SSH Server Host Key 
Customer started getting SSH errors connecting to Git when exporting source using the iForGit commands. 

This usually means a SSH server host key change was sensed when attempting to run a git commands, 
but needs to be rectified an updated SSH server host key is needed. 

❗This article uses GitHub for its git site examples, but the instructions should be pretty much the same for GitLab or other SSH enabled Git remote servers.

**Specific error message was:**.  
```WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED.```

**When did it start:**.  
This started happening after they updated their IBM i PTF levels to the latest TR level. 

This usually means that something has changed in how the IBM i git client command is receiving the 
SSH host server key from the remote Git server. It could have been an openssh update on IBM I or 
the remote git server is sending a new key. 

Since this happened after a TR update it's probably caused by an updated version of openssh, but hard to say.

A list of known hosts is stored by user in the following file per user: 
```/home/USERID/.ssh/known_hosts```

The ```known_hosts``` file is simply a text file with a list of SSH servers and server keys stored for each SSH user in their /home/USERID/.ssh directory.  

You can manually edit and remove old entries from the known_hosts list if you like.

If you do this you must also do a manual SSH connection to git to re-save the entry on first connect to your known_hosts file.

Follow the instructions below to fix the issue and you should be all set.

## Resetting the known_hosts file identification key for selected SSH server
It looks like the SSH client was probably updated on IBM i or it could be your Git server reporting the key differently.

Know hosts file:
```/home/userid/.ssh/known_hosts```

- One way to fix is you can manually remove the older host entry from the ```known_hosts``` file for your user and confirm the new key next time you connect manually via SSH.
- Manually accept. If you manually re-accept a new SSH server identification it has to be by connecting to the git SSH site from an SSH terminal or putty session. Once connected you will be prompted to confirm the new SSH server identification key for the selected git server site and you will select: ```yes```
- Automatically accept new SSH identification. You can also remove the old server identification entry from ```known_hosts``` and automatically re-accept the new key. 

### This example shows how to remove and automatically re-accept the new key for github.com when logged into an SSH session

This command removes any known_hosts entries for github.com    
```ssh-keygen -R github.com -f "$HOME/.ssh/known_hosts”```.  

This command should connect to your Git site and auto-accept the new server host key assuming github.com   
```ssh -o StrictHostKeyChecking=accept-new git@github.com```

You will probably see a message like this if the new key is accepted automatically    
```
Warning: Permanently added 'github.com' (ECDSA) to the list of known hosts.
PTY allocation request failed on channel 0
Hi user1! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
```   
Now you should be able to run any git commands for your git server.

### This example shows how to remove and manually re-accept the new key for github.com when logged into an SSH session

This command removes any known_hosts entries for gitHub.com     
```
ssh-keygen -R github.com -f "$HOME/.ssh/known_hosts”
```  

This command should interactively connect to your Git site and prompt to accept the new server host key assuming github.com   
```
ssh git@github.com
```

It will one-time prompt you for a Yes/No selection And you have to accept: yes   
```
The authenticity of host 'github.com (140.82.114.3)' can't be established.
ECDSA key fingerprint is SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type ```yes``` and press Enter to accept. And now the new SSH server host key will be saved to:   
```/home/userid/.ssh/known_hosts```

You should then see a message something like this:   
```
Warning: Permanently added 'github.com' (ECDSA) to the list of known hosts.
PTY allocation request failed on channel 0
Hi user1! You've successfully authenticated, but GitHub does not provide shell access.
```

Now After accepting the new host key things should work normally again.  

You should be able to run any git commands for your git server.

## Testing your current Git SSH server connection via ssh command with no repository specified

Run the following command to see if you already have an accepted SSH host server key.
```
ssh -T git@github.com
```
If you see a prompt similar to this it will one-time prompt you for a Yes/No selection And you have to accept: yes   
```
The authenticity of host 'github.com (140.82.114.3)' can't be established.
ECDSA key fingerprint is SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type ```yes``` and press Enter to accept. And now the new SSH server host key will be saved to:   
```/home/userid/.ssh/known_hosts```

You should then see a message something like this:   
```
Warning: Permanently added 'github.com' (ECDSA) to the list of known hosts.
PTY allocation request failed on channel 0
Hi user1! You've successfully authenticated, but GitHub does not provide shell access.
```

Now After accepting the new host key things should work normally again.  

## Testing Your Git SSH server host key using iForGit CL command
You can check the SSH server identification status using the following CL command example. This one uses library: YOURLIB1

❗Each user that interacts with a git server will need to run this CL command check when logged on as a 5250 user.  

Here’s how you can use CL to test to see if your Git SSH connection is working again for iForGit. Use your selected library iForGit enabled repository.   
```IFORGIT/GITCMD LIBRARY(YOURLIB1) CMDOPTS('ls-remote') DSPSTDOUT(*YES)```   

If you see this in the results displayed you still have an SSH issue:   
```
Host key verification failed.                       
fatal: Could not read from remote repository.       
                                                    
Please make sure you have the correct access rights 
and the repository exists.                          
```

If you see something like this then all SSH connectivity should be good and you can test your iForGit commands:   
```
From ssh://git@github.com:/yourname/YOURLIB1              
455fbb01814f665625627a2baaf55953e069f296 HEAD                  
455fbb01814f665625627a2baaf55953e069f296 refs/heads/master     
```
**If this doesn't help resolve the issue, please reach out for help.**

## AI Commentary
Since IBM i is the SSH client, the warning means the external Git server presented a host key that didn’t match the key saved in IBM i’s known_hosts. The TR/PTF maintenance could have changed which SSH executable Git uses or how it selects a server key. For example, IBM i 7.5 PTF SJ07372 upgrades the native OpenSSH client from 8.6 to 9.6p1. The timing alone doesn’t establish the cause. The Git provider could also have rotated its key, or the connection could be reaching a different endpoint. ibm.com

Check from the same IBM i profile and PASE environment that runs Git. From the repository directory, run:

command -v ssh
ssh -V
GIT_TRACE=1 git ls-remote origin HEAD
The trace shows the SSH command Git actually invokes. In the warning, look for the hostname, key type, SHA256:fingerprint, and Offending ... file path. Compare the fingerprint with the Git provider’s official list or, for a private Git server, get it from the server administrator. GitHub fingerprints · GitLab.com fingerprints · Bitbucket Cloud fingerprints

If the fingerprint matches exactly, remove the stale entry from the file named in the warning, then reconnect and confirm that same fingerprint. For example, if the host is github.com on port 22 and the warning points to your profile’s default known_hosts file:

ssh-keygen -R github.com -f "$HOME/.ssh/known_hosts"
ssh -o StrictHostKeyChecking=ask -T git@github.com
For a custom port, use [hostname]:port with ssh-keygen -R. If the fingerprint differs from the official one, leave known_hosts in place and check the destination hostname, port, and any SSH proxy shown in the trace. man.openbsd.org
