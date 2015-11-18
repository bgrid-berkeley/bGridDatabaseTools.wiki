Make sure that you have an account set up on the server- to do so, contact one of the bGrid administrators.  They will ask for your SSH key, which you can learn more about [on Github's ssh key tutorial.](https://help.github.com/articles/generating-ssh-keys/). If you do more work connecting to web servers, you'll see SSH keys again.

Make sure that your ssh keys are named id_rsa and id_rsa.pub (otherwise you'll need to alter the ssh configuration to make sure it recognizes the key). 

If you're using Windows, you will need to run a bash prompt through an application like Cygwin or Git Bash. It is important that the keys be located in the directory where your Bash application expects to find them- e.g. /Username/Cygwin/home/.ssh/ or similar for Cygwin. 

To log in, type the following into your terminal (Mac or Linux): 

`ssh -p 5022 username@bgrid.lbl.gov`

where 'username' is replaced by the actual Unix username that the server administrator gives you. To end the connection, type `~.` in your current terminal prompt. 

The `-p 5022` after the ssh command tells the ssh program to connect to port 5022 on the bgrid server.  You'll see some other useful ssh commands, which are similarly appended onto the ssh command with a hyphen and letter. You can check out the [full documentation for ssh](http://linuxcommand.org/man_pages/ssh1.html), or see these explanations:

- L : This binds, or 'tunnels', from a port on your local computer to a port on the host.  This allows programs (such as PostgreSQL or your web browser) to access the server as if it were running locally. For instance, after running `-L 8789:localhost:8787` your local port 8789 will redirect to the server's rstudio-server port (8787), allowing you to load RStudio by directing your browser to http://localhost:8789

- N : Non-verbose mode; this limits the status reports from the ssh application (but does not affect output of the programs you're running)

- f : Run in background.  This will return you to your normal terminal prompt, but keep running in the background.  This conveniently allows you to work out of a single Terminal window, but makes it difficult to know what you currently have running.