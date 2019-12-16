# Description
This wiki page describes the steps I have done in this project.

# 2019-09-30
## Install Raspbian and WPAN Tools 
I followed the instructions [here](https://github.com/RIOT-Makers/wpan-raspbian/wiki/Create-a-generic-Raspbian-image-with-6LoWPAN-support) to install *Raspbian* and the *WPAN Tools* on the Raspberry Pi.

## Install Systemd lowpan
I followed the instructions [here](https://github.com/RIOT-Makers/wpan-raspbian/wiki/Spice-up-Raspbian-for-the-IoT#systemd-lowpan) to install *Systemd lowpan*. 

# 2019-10-07
## Ping Openlabs (AT86RF233) from Raspberry Pi
To test whether the 6LoWPAN interface is set up correctly I tried to ping the Openlabs (AT86RF233) micro controller from the Raspberry Pi.

1.  I executed one of the examples of RIOT on the micro controller, that loads the *ping* and *ifconfig* modules.
2.  I got the IP address by executing `ifconfig` on the micro controller.
3.  I tried to ping the micro controller from the Raspberry Pi by using the IP address -> Ping failed
    -> Turned out to be an issue in the Linux kernel on Raspbian since at least version **4.14.y**.
4. Downgraded to kernel version **4.9.y** (see https://github.com/RIOT-Makers/wpan-raspbian/wiki/Create-a-generic-Raspbian-image-with-6LoWPAN-support#latest-notes-and-known-issues)
   -> Ping worked without any further adjustments.

# 2019-10-13
## Setup WIFI Hotspot on Raspberry Pi
The Wifi hotspot is needed to connect devices via Wifi to the Raspberry Pi and route packages to the specific micro controller via 6LoWPAN.

Instructions how to set up a Wifi hotspot on Raspberry Pi can be found [here](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md).

1.  I followed the first part (*Setting up a Raspberry Pi as an access point in a standalone network (NAT)*) of the instructions
    -> All the instructions with the `iptables` command did not work properly
    -> Replace the command `iptables` with `iptables-legacy`
2.  Wifi hotspot is activated

# 2019-10-14
## Install Radvd
The Radvd is responsible for assigning a global IPv6 address to all the micro controllers in the 6LoWPAN network.

Instructions how to setup radvd can be found [here](https://github.com/RIOT-Makers/wpan-raspbian/wiki/Setup-native-6LoWPAN-router-using-Raspbian-and-RADVD)

**NOTE**: You can check if a global IPv6 address was assigned by flashing the micro controller with an example that builds the `ifconfig` module (e.g. RIOT/examples/gnrc_networking/), and executing `ifconfig`. There you should see a gobal IPv6 address that is within the network you set in the `radvd.conf`.
If you cannot ping this address from the Raspberry Pi and the global IPv6 address output of the micro controller shows a `TNT` flag, you should add `CFLAGS += -DGNRC_IPV6_NIB_CONF_SLAAC=1` to the Makefile of your program.

To send and receive packages from a wifi-device over the Raspberry Pi Router to the micro controller, the wifi-device needs to obtain a ip address by the Raspberry Pi when connecting to the wifi. This is done by adding
```
interface wlan0
{
    AdvSendAdvert on;    
    AdvSourceLLAddress on;

    prefix fd51:42f8:caae:d922::/64
    {
        AdvOnLink on;
        AdvAutonomous on;
        AdvRouterAddr on;
    };
};
```
to `/etc/radvd.conf` (If you use this, the ip addresses might need to be adjusted)

**Note**: Execute `sudo ip addr add fd51:42f8:caae:d922::1/64 dev wlan0` (IPv6 must have the same prefix as in `wlan0` section of radvd.conf), so that the Raspberry Pi will have a global IPv6 address on wlan0 interface. 

# 2019-10-16
## Enable Radvd on startup
To enable Radvd on startup I enabled the Radvd service with `sudo systemctl enable radvd.service`.

# 2019-11-11
```
// TODO
```

## Install Aiocoap
1.  Install python pip3 via `sudo apt-get install python3-pip`
2.  Clone aiocoap via `git clone https://github.com/chrysn/aiocoap`
3.  Install aiocoap via `cd aiocoap && pip3 install --upgrade ".[all]"`

## Install Node-RED
1.  Install Nodejs via `sudo apt-get install nodejs`
2.  Install npm via `sudo apt-get install npm`
3.  Install Node-RED via `sudo npm install -g --unsafe-perm node-red`
4.  Install coap support package via `npm install node-red-contrib-coap` (**Note**: Change into the Node-RED home directory first e.g. `~/.node-red`)

## Setup Node-RED
1.  Execute `node-red-pi` to start the node-RED server
2.  Access the server in your browser via `http://<hostname>:1880` (you can get your hostname via `hostname -I`)