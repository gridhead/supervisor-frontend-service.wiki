## Note
Raspberry Pi SBC comes with a variety of instruction sets - some of which are **`armv6`** (Raspberry Pi and Raspberry Pi Zero W), **`armhf`** (Raspberry Pi 2, Raspberry Pi 3B etc.) and **`aarch64`** (Raspberry Pi 3B, Raspberry Pi 4B etc.). Packaging them for each and every architecture can be a pain and you can help me with that. I would be packaging them for the given instruction sets but it would be some time before that happens.

Till then, Raspberry Pi users can make use of the script provided here.

## Support
The following devices were tested for support.
1. Raspberry Pi Zero W
    1. **`[armv6]`** Arch Linux ARM
    2. **`[armv6]`** Raspberry Pi OS
    3. **`[armv6]`** Raspberry Pi OS Lite
    4. **`[armv6]`** DietPi
2. Raspberry Pi 3B and 3B+
    1.  **`[armhf]`** Arch Linux ARM
    2.  **`[armhf]`** Raspberry Pi OS
    3.  **`[armhf]`** Raspberry Pi OS Lite
    4.  **`[armhf]`** DietPi
    5.  **`[armhf]`** Ubuntu 18.04 LTS
    6.  **`[armhf]`** Ubuntu 20.04 LTS
    7.  **`[aarch64]`** Arch Linux ARM
    8.  **`[aarch64]`** Raspberry Pi OS Beta
    9.  **`[aarch64]`** Ubuntu 18.04 LTS
    10. **`[aarch64]`** Ubuntu 20.04 LTS
3. Raspberry Pi 4B
    1.  **`[armhf]`** Arch Linux ARM
    2.  **`[armhf]`** Raspberry Pi OS
    3.  **`[armhf]`** Raspberry Pi OS Lite
    4.  **`[armhf]`** DietPi
    5.  **`[armhf]`** Ubuntu 18.04 LTS
    6.  **`[armhf]`** Ubuntu 20.04 LTS
    7.  **`[aarch64]`** Arch Linux ARM
    8.  **`[aarch64]`** Raspberry Pi OS Beta
    9.  **`[aarch64]`** Ubuntu 18.04 LTS
    10. **`[aarch64]`** Ubuntu 20.04 LTS
    11. **`[aarch64]`** Manjaro ARM

I could not test on other single-board computers from Raspberry Pi Foundation and from other providers because I do not own them. Many distributions in the likes of Fedora ARM, were left untested but as long as you can get `go` on your installation - SuperVisor Frontend Service is most likely going to work.

## Consider installation using Docker Compose
Should you have devices with system architectures like `386`, `armv6`, `armhf`, `ppc64le`, `s390x`.

## Executing as an application
You may run SuperVisor Frontend Service as an application on Raspberry Pi with either of the following two ways.

### Using the release
**NOTE** - The releases dedicated for Raspberry Pi currently are compliant to only the `aarch64` architecture. This ensures support on Raspberry Pi 3B, Raspberry Pi 3B+ and Raspberry Pi 4B but not on single board computers having SoCs of other architectures.

- Download the latest archive from the [**releases**](https://github.com/t0xic0der/supervisor-frontend-service/releases) page.
- Extract the archive to a folder of your choice and navigate into the said location.
- Make the binary **executable** by running  
  ```
  sudo chmod +x svfrontend.aarch64
  ```
- **Learn** about the usage of the frontend server.
  ```shell script
  $ ./svfrontend.aarch64 -help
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
  $ ./svfrontend.aarch64 -mark
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] Maintainers
        t0xic0der    - Akashdeep Dhar
        shivangswain - Shivang Swain
  ```
- **Read** about the frontend server and its purpose.
  ```shell script
  $ ./svfrontend.aarch64 -show
  [ ✓ ] SuperVisor Frontend Service v1.0.1
        © 2019-2020 Akashdeep Dhar <t0xic0der@fedoraproject.org>
  
  [ i ] About
        An intuitive remotely-accessible system performance 
        monitoring and task management tool for servers and 
        headless Raspberry Pi setups
  ```
- **Start** the binary and set the port value.
  ```
  $ ./svfrontend.aarch64 -port 9696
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