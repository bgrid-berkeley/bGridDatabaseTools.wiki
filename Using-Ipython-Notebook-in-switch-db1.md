In order to run the Ipython kernel on switch-db1:

1) ssh into the switch-db1 server:
`ssh user@switch-db1.erg.berkeley.edu`
2) Run ipython kernel with --no-browser and --port options on switch-db1
`ipython notebook --no-browser --port=SWITCH_PORT_NUMBER`
3) Tunnel the port at SWITCH_PORT_NUMBER to your local machine through ssh tunnel
``