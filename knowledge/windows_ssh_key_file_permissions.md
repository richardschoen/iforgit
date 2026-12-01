# Set Local Windows SSH Public Key File Permissions
This link is a good read for setting Windows SSH key permissions:   
https://superuser.com/questions/1296024/windows-ssh-permissions-for-private-key-are-too-open

Key points summarized here.

## Setting Windows Permissions on User Local Key File
You locate the file in Windows Explorer, right-click on it then select "Properties". Navigate to the "Security" tab and click "Advanced".

Change the owner to you, disable inheritance and delete all permissions. Then grant yourself "Full control" and save the permissions. Now SSH won't complain about file permission too open anymore.

It should end up looking like this Example Screen Shot for Setting Windows Permissions on SSH Public Key File
<img width="1162" height="668" alt="image" src="https://github.com/user-attachments/assets/dac7ce00-9348-4ef2-8f93-f009d149705f" />

Additional info if needed:  
Keys must only be accessible to the user they're intended for and no other account, service, or group.  
```
GUI:  
[File] Properties → Security → Advanced
Owner: Change → Select a principal → Enter key's user → OK
Permission Entries: Remove all except for the key's user
Set key's user to Full Control if not already set
Select user → Modify → Full Control → OK
OR
Add → Select a principal → Enter key's user → OK
OK → OK
```
