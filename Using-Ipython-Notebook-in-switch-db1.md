The bGrid server is running [Jupyterhub](https://github.com/jupyter/jupyterhub), the multi-user version of the interactive [iPython notebook](http://www.ipython.org) environment. If you don't have iPython installed on your local machine, it's a great tool for rapidly prototyping Python code, giving the ability to immediately run code blocks and see results.

### Connecting to Jupyterhub

Make sure that you have an account on Jupyterhub (in addition to your bGrid server account). If not, contact one of the bGrid administrators for an account and password.

Like the RStudio server, the iPython notebook runs in your browser, so we need to tunnel a local port to connect to the corresponding port on your bGrid server connection.  To do so, run the following in your unix terminal:

`ssh -N -p 5022 -L localhost:8000:localhost:8000 username@bgrid.lbl.gov`

And then point your browser to `http://localhost:8000/` where you'll see the jupyterhub login.  Enter your username and password for Jupyterhub (not necessarily the same username/password as RStudio or PostgreSQL), and start coding! 
