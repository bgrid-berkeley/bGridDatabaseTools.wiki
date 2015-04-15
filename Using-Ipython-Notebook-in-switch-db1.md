In order to run the Ipython kernel on switch-db1:

* ssh into the switch-db1 server:
```bash
ssh user@switch-db1.erg.berkeley.edu
```
* Run ipython kernel with --no-browser and --port options on switch-db1
```bash
ipython notebook --no-browser --port=SWITCH_PORT_NUMBER
```
* Tunnel the port at SWITCH_PORT_NUMBER to your local machine through ssh tunnel
```bash
ssh -N -L localhost:LOCAL_PORT_NUMBER:localhost:SWITCH_PORT_NUMBER user@switch-db1.erg.berkeley.edu
```
* Go to your browser of choice and visit `localhost:LOCAL_PORT_NUMBER`