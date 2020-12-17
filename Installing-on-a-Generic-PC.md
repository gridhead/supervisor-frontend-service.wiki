## Note
The x86_64 instruction set is considered when talking about Generic PC. Both the script and executable binary are supported in all kinds of GNU/Linux distributions, though running SuperVisor Frontend Service as a system service is supported only on GNU/Linux distributions having `systemd` as their init process.

## Consider installation using Docker Compose
Should you have devices with system architectures like `386`, `armv6`, `armhf`, `ppc64le`, `s390x`.

## Executing as an application
You may run SuperVisor Frontend Service as an application on Generic PC with either of the following two ways.

### Using the release
- Download the latest archive from the [**releases**](https://github.com/t0xic0der/supervisor-frontend-service/releases) page.
- Extract the archive to a folder of your choice and navigate into the said location.
- Make the binary **executable** by running  
  ```
  sudo chmod +x svfrontend.x86_64
  ```
- **Learn** about the usage of the frontend server.
  ```shell script
  $ ./svfrontend.x86_64 -help
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Usage
        -help        - Learn about the usage of the frontend server
        -mark        - Know about the creators of the frontend server
        -port        - Set the port value [0-65536]
        -show        - Read about the frontend server and its purpose
  ```
- **Know** about the creators of the frontend server.
  ```shell script
  $ ./svfrontend.x86_64 -mark
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Maintainers
        t0xic0der    - Akashdeep Dhar
        shivangswain - Shivang Swain
  ```
- **Read** about the frontend server and its purpose.
  ```shell script
  $ ./svfrontend.x86_64 -show
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] About  $ ./svfrontend.x86_64 -help
        An intuitive remotely-accessible system performance 
        monitoring and task management tool for servers and 
        headless Raspberry Pi setups
  ```
- **Start** the binary and set the port value.
  ```
  $ ./svfrontend.x86_64 -port 9696
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Attempting frontend serve at port number 9696
        Press Ctrl+C to exit
  ```
  This serves the frontend at port 9696 and makes it accessible via IPv4 and IPv6 addresses.
- Open up a browser in a device reachable to your frontend server and visit `http://<IP-ADDRESS>:9696/` to get started.
- When done tinkering, **stop** the SuperVisor Frontend Service by pressing **`[Ctrl+C]`**.

### Using the script
- Install or upgrade `go` with your GNU/Linux distribution-specific package manager.
- Clone the repository on your local drive and navigate into the said location.
- **Learn** about the usage of the frontend server.
  ```shell script
  $ go run main.go -help
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Usage
        -help        - Learn about the usage of the frontend server
        -mark        - Know about the creators of the frontend server
        -port        - Set the port value [0-65536]
        -show        - Read about the frontend server and its purpose
  ```
- **Know** about the creators of the frontend server.
  ```shell script
  $ go run main.go -mark
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Maintainers
        t0xic0der    - Akashdeep Dhar
        shivangswain - Shivang Swain
  ```
- **Read** about the frontend server and its purpose.
  ```shell script
  $ go run main.go -show
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] About
        An intuitive remotely-accessible system performance 
        monitoring and task management tool for servers and 
        headless Raspberry Pi setups
  ```
- **Start** the binary and set the port value.
  ```
  $ go run main.go -port 9696
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Attempting frontend serve at port number 9696
        Press Ctrl+C to exit
  ```
  This serves the frontend at port 9696 and makes it accessible via IPv4 and IPv6 addresses.
- Open up a browser in a device reachable to your frontend server and visit `http://<IP-ADDRESS>:9696/` to get started.
- When done tinkering, **stop** the SuperVisor Frontend Service by pressing **`[Ctrl+C]`**.

## Executing as a service
With minor customizations to the instructions provided [here](https://linuxconfig.org/how-to-automatically-execute-shell-script-at-startup-boot-on-systemd-linux), the frontend service can be installed as a system service.
