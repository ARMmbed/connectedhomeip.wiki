# Brief

This page describes the setup network testing environment on Raspberry Pi.
We want to use Raspberry Pi 4 as a testing platform for testing. 

One of the cases can perform manual or automated tests for WiFi connection and TCP/UDP communication.
To do this, you must properly configure it by:
1. setting Wifi AP on Raspberry Pi
2. create UDP/TCP echo server
3. install network packet analyzer, which lets you see the conversation packets

# Steps
Before you start:
* Ensure you have administrative access to your Raspberry Pi. The network setup will be modified as part of the installation: local access, with screen and keyboard connected to your Raspberry Pi, is recommended.
* Connect your Raspberry Pi to the Ethernet network and boot the Raspberry Pi OS.
* Ensure the Raspberry Pi OS on your Raspberry Pi is up-to-date and reboot if packages were installed in the process.

## Setting up a Raspberry Pi as a routed wireless access point
### Install the access point and network management software

In order to work as an access point, the Raspberry Pi needs to have the `hostapd` access point software package installed:

`sudo apt install hostapd`

Enable the wireless access point service and set it to start when your Raspberry Pi boots:

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

In order to provide network management services (DNS, DHCP) to wireless clients, the Raspberry Pi needs to have the `dnsmasq` software package installed:

`sudo apt install dnsmasq`

Finally, install` netfilter-persistent` and its plugin` iptables-persistent`. This utilty helps by saving firewall rules and restoring them when the Raspberry Pi boots:

`sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent`

### Set up the network router
The Raspberry Pi runs a DHCP server for the wireless network; this requires static IP configuration for the wireless interface (wlan0) in the Raspberry Pi. The Raspberry Pi also acts as the router on the wireless network, and as is customary, we will give it the first IP address in the network: 192.168.4.1.

To configure the static IP address, edit the configuration file for `dhcpcd` with:

`sudo nano /etc/dhcpcd.conf`

Go to the end of the file and add the following:

> interface wlan0static ip_address=192.168.4.1/24
    nohook wpa_supplicant`

Enable routing and IP masquerading

This section configures the Raspberry Pi to let wireless clients access computers on the main (Ethernet) network, and from there the internet. NOTE: If you wish to block wireless clients from accessing the Ethernet network and the internet, skip this section.

To enable routing, i.e. to allow traffic to flow from one network to the other in the Raspberry Pi, create a file using the following command, with the contents below:

sudo nano /etc/sysctl.d/routed-ap.conf
File contents:

# https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md
# Enable IPv4 routing
net.ipv4.ip_forward=1
Enabling routing will allow hosts from network 192.168.4.0/24 to reach the LAN and the main router towards the internet. In order to allow traffic between clients on this foreign wireless network and the internet without changing the configuration of the main router, the Raspberry Pi can substitute the IP address of wireless clients with its own IP address on the LAN using a "masquerade" firewall rule.

The main router will see all outgoing traffic from wireless clients as coming from the Raspberry Pi, allowing communication with the internet.
The Raspberry Pi will receive all incoming traffic, substitute the IP addresses back, and forward traffic to the original wireless client.
This process is configured by adding a single firewall rule in the Raspberry Pi:

sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
Now save the current firewall rules for IPv4 (including the rule above) and IPv6 to be loaded at boot by the netfilter-persistent service:

sudo netfilter-persistent save
Filtering rules are saved to the directory /etc/iptables/. If in the future you change the configuration of your firewall, make sure to save the configuration before rebooting.

# Reference

https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md

https://bigdanzblog.wordpress.com/2015/03/20/using-the-echo-service-on-raspberry-pi-for-network-testing/

https://geektechstuff.com/2020/02/15/tcpdump-raspberry-pi/