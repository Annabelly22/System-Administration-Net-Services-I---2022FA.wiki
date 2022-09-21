# Building an Enterprise Network
Goals:
* Become familiar with your lab environment
* Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
* Configure a single Windows 10 Workstation to communicate with the Internet

## Creating/Configuring the Firewall
The [Pfsense](https://www.pfsense.org) will provide a firewall routing services between a Local Area Network and Wide Area Network in the network environment.

In a vmware environment, the Network Adaptor should be set to the WAN while Network adaptor 2 is set to LAN. This essentially sets up the firewall network adaptors and lets the firewall connect to the other systems that will later be added. At times in a virtual environment needes to be powered on manually from settings.

### Assigning Firewall Interface
When the system have been powered on, its shows a menu on what looks like a shell. This is where IPs can be assigned as well as passwords. The firewall might be missing IPs or have defaults. The IPs added need to be in the same format as there have been configured in the VM. To properly do this, it would be helpful to know the MACs of the different network interfaces.

* The WAN interface name should be changed to em0
* The LAN interface name should be changed to em1

### Setting up IP Addresses
After em0 has been assigned to a WAN address, it represents the outside of the network being created. The subnet mask in use would typically be 24 bit mask. Gateway IP can be 10.0.17.2 and can be the IPv4 name server as well.

After this, Selecting 2 again on the menu allows the LAN interface to be configured next with the same subnet mask. The LAN interface does not have a LAN gateway because I am the gateway for the LAN.
* DHCP was not utilized
* Pressing ENTER bypasses configuration option.
* LAN DHCP Server should not be used.
* No reverting to HTTP.

## Configuring Windows 10 - wks01 on your Network

### Adjusting wks01's(Windows) VMWare Network Configuration
 * Your hostname/computer name should be set to wks01-yourfirstname.

1. * Open File Explorer
1. * Right-click on “This PC”
1. * Click “Properties”
1. * Click on “Change Settings”
1. * Click “Change” next to “To rename this computer…”
1. * Then type: wks01-yourfirstname
1. * Check “firstname” to your real first name.

Initially, the default password will be set on the system, this will be changed and a new local administrative user will be set from account system settings: lusrmgr.msc which can be found from search on the windows task bar.
* From 'Users' change the account type.
* Set password tonever expire.
* Add your user to the local administrator's group.
* Logout and Login again

### Changing IP 
IP, subnet mask ans the default gateway on your windows system can be changed from IPv4 Properties tab which can be found by clicking on network and system settings on the bottom right corner of the screen.

### Connecting your windows system to the internet
Adjusting the firewall settings will correct this. This can be done by navigating to fw01's IP LAN IP address on a browser in the windows system. This will bring up the firewall provider and a log in page. The same password used when logging into the PfSense console can be used to login here or the default. Once logged in it will let you change the default password:
1. * System Wizard: General Information
* Hostname: fw1-yourfirstname
* Domain: yourfirstname.local
* Primary DNS: 8.8.8.8
2. * System Wizard:  Configure WAN Interface
* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"


## Network architecture structure
![](![image](https://user-images.githubusercontent.com/89802550/191610068-bd26f9ce-3a8e-4686-84f0-e28e2d2de62f.png))

