### Using the script
- Install or upgrade `python3` and `virtualenv` with your GNU/Linux distribution-specific package manager.
- Clone the repository on your local drive and navigate into the said location.
- Create a new virtual environment in this directory by executing the following command.
  ```shell script
  $ virtualenv venv
  ```
  This would create a virtual environment with the name `venv` in this directory.
- Activate the virtual environment by executing the following command.
  ```shell script
  $ source venv/bin/activate
  ```
- With the virtual environment activated, install the dependencies by executing the following command.
  ```shell script
  (venv) $ pip3 install -r requirements.txt
  ```
- Now that the project dependencies are fetched and installed, **Learn** about the usage of the frontend server.
  ```shell script
  (venv) $ python3 main.py --help 
  Usage: main.py [OPTIONS]
  
  Options:
    -p, --portdata TEXT  Set the port value [0-65536]
    -6, --ipprotv6       Start the server on an IPv6 address
    -4, --ipprotv4       Start the server on an IPv4 address
    --version            Show the version and exit.
    --help               Show this message and exit.
  ```
- **Start** the server by setting the port value and selecting the IP version.
  ```
  (venv) $ python3 main.py -p 9696 -6 
   * SuperVisor Frontend Service v1.1.0-beta
   * Port number    : 9696
   * IP version     : 4
   * Logs state     : Errors only
   * Serving Flask app "main" (lazy loading)
   * Environment: production
     WARNING: This is a development server. Do not use it in a production deployment.
     Use a production WSGI server instead.
   * Debug mode: off
  ```
  This serves the frontend at port 9696 and makes it accessible via IPv4 and IPv6 addresses.
- Open up a browser in a device reachable to your frontend server and visit `http://<IP-ADDRESS>:9696/` to get started.
- Enter the synchronization URI, termsocket URI and passcode you would receive, once you are done setting up the [SuperVisor Driver Service](https://github.com/t0xic0der/supervisor-driver-service/wiki).
- When done tinkering, **stop** the SuperVisor Frontend Service by pressing **`[Ctrl+C]`**.
- Deactivate the virtual environment by executing the following command.
  ```shell script
  (venv) $ deactivate
  ```