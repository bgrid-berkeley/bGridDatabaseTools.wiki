## RSA Key Creation
Ask user to generate RSA Key ans set up a github account.  Instructions are here. 
https://help.github.com/articles/generating-ssh-keys/

User must send administrator 
* contents of the id_rsa.pub file in their .ssh directory, and
* desired username

## Set up a user account on the server
### Create username
Server will prompt you to add the actual name of the user and for other information. Include the user's email address under "other" 
```bash
adduser [username]
```

### Add RSA key
``su`` into the new users home directory, add a directory called ``.ssh``, add a file called ``authorized_keys``, and add the contents of the id_rsa.pub file to the new file. I use nano to edit the authorized keys file. Simply add each key on a new line of the file. Use ``ctrl+o`` to write the file out and ``ctrl+x`` to exit.  This must be edited from the new user's account for the permissions to be correct (hence the ``su`` step).  
```bash
sudo su [username]
cd ~
mkdir .ssh
nano .ssh/authorized_keys
``` 