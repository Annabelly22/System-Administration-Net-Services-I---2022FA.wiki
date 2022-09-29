Goals:
* Install and configure the DHCP Server on dhcp01 on your local domain
* Re-configure wks01 to be a DHCP client
* Observe the DHCP messages on the dhcp01 system(linux)
* Use Wireshark to capture DHCP messages

# DHCP
DHCP short for Dynamic Host Configuration Protocol, allows hosts sutomatically obtain required TCP/IP as well as other configuration information from a DHCP server. It is a networking server role that you can deploy on your network to lease IP addresses and other information to DHCP clients on the network.

### Advantages
* DHCP helps to associate two or more dynamic IP address pools on different IP networks.
* Configures each client automatically with IP addresses.
* DHCP helps the administrator to set lease times for the allocated IP addresses whether these were allocated manually or not.
* DHCP alse helps with IP address management which prevents problems that are related to duplicate IP addresses.

## Installing and Configuring DHCP for a LAN
Installation of DHCP can be done through an SSH powershell from a computer on the same network. In this case it is AD01 powershell SSH. 
* Log into your DHCP system as root.
* Run the DHCP installation command as an elevated user, using sudo.
Use the command:
_sudo yum install dhcp_

### Putty
Another way of setting up DHCP is downloading Putty from your browser. Afterwards, IE Enhanced Security Configuration from the server manager needs to be disabled, then putty installed. After getting putty up and running:
Add your dhcp server to putty and set port.
* Log into your DHCP system as root.
* Once logged in, run the DHCP installation command as an elevated user, using sudo. <br>
Use the command:
sudo yum install dhcp

Configuring Installed DHCP
After gaining root access, you can use a text editor to access the dhcp configuration file and putting in the configuration info and new hostname. Afterwards, save the file and restart dhcp as root: <br>
_systemctl start dhcpd_


![image](https://user-images.githubusercontent.com/89802550/193107590-2f838183-3481-40c9-aed3-fd2d36a802b6.png)

It is import to enable the service to start on reboot so that changes are not lost. Use the command: <br>
_systemctl enable dhcp_

## Configuring the Firewall
CentOS is to autromatically enables the firewall allow both ICMP and SSH requests in but will have to be editted to enable DHCP requests as well. The firewalld and the firewall-cmd utility can be used to allow DHCP requests through. The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client. We can add this service and save it parmanently and restart the firewall using the following commands: <br>
_* firewall-cmd --add-service=dhcp --parmanent_ <br>
_* firewall-cmd --reload_


 Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.


![image](https://user-images.githubusercontent.com/89802550/193093956-f0201d98-b03a-42cb-8492-5e0415ec00ba.png)

