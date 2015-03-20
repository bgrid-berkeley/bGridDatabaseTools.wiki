## Checklist for security
1. Make sure that files/directories ON YOUR MACHINE are readable and writable only by you
      - ~/.ssh
      - ~/.ssh/id_rsa   
      - ~/.bachrc (if it exists)
2. Make sure that files in your directory on the remote machine are read and write only by you 
      - ~/.ssh
      - ~/.ssh/authorized_keys
      - ~/.bashrc

## How to check and change the read/write privileges of a file 
- `ls -l path/to/file` lists all privileges of a file 
- `chmod 600 path/to/file` changes privileges of a file or directory to be readable/writable only by you 
- `chmod 700 path/to/file` makes a file or directory read/write/executable only by you. "Executable" for a directory mean has access to see its contents. 

Example output of 'ls -l' 
```bash
michaelangelo@EMAC3U:~$ ls -l ~/.ssh/authorized_keys 
-rw-r--r-- 1 root root 856 Feb 16 12:15 /home/michaelangelo/.ssh/authorized_keys
```

A handy tutorial for more information. 