To set up a tunnel so that PGAdminIII can connect to the bgrid server:
`ssh -p 5022 username@bgrid.lbl.gov -L 5433:localhost:5432`

If you'd prefer this to quietly run in the background, so that you can still use terminal, you can add the -f (background) and -N (non-verbose) commands:
`ssh -p 5022 -f username@bgrid.lbl.gov -L 5433:localhost:5432 -N`

Now, add a new connection in PgAdminIII and configure it to point to your localhost: 
- Name: Bgrid (Note: this can be whatever you want)
- Host: localhost
- Port: 5433
- Username: Your username
- Password: Your postgresql password

When you want to connect to the database through PgAdmin, you'll need to first run the tunnel, then fire up PgAdmin and connect to this database connection.