# Update Get Server SSH Host Key 
Customer started getting SSH errors connecting to Git when exporting source using the iForGit commands. 

**Specific error message was:**
```WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED.```

This started happening after they updated their IBM i PTF levels to the latest TR level. 

This usually means that something has changed in how the IBM i git client command is receiving the 
SSH host server key from the remote Git server. It could have been an openssh update or the remote git server is sending a new key.
Since this happened after a TR update it's probably caused by an updated version of openssh, but hard to say.

A list of known hosts is stored by user in the following file per user: 
```/home/USERID/.ssh/known_hosts```

The ```known_hosts``` file is simply a text file with a list of SSH servers and server keys.

You can manually edit and remote old entries or follow the instructions below.






