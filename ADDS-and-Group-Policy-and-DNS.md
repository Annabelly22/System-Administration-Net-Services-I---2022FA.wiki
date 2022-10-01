* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.

# ADDS Host and Network Configuration
ADDS system houses the Windows Server 2019 virtual machine that provides domain name and active directory services for your network. To start the server manager, find and invoke server manager from the start menu on your windows system. You can begin configuration from the local server manager. Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar which lets you change IPv4 properties. From here IP address, subnet and default gateway can be changed. After rebooting, changes should have taken effect.

## Installing the ADDS Role
* Open Server Manager.  From the Manage menu, Select Add Roles and Features
* Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services
* Choose the restart destination server option, and select yes on the confirmation dialog.  

The rest will be the default option.

## Configuring ADDS Server to be the Primary Domain Controller
After installation, the next step is to configure the server to be the primary domain controller for the domain (yourname.local).  Select the link that comes up to promote this server to a domain controller. This should be after the domain name has been set.

# DNS and the DNS Manager
After installation and reboot, on ad01 server's network configuration, DNS server now points to the local loopback adapter for ad01, i.e. it’s pointing back to itself, and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server. Next will be to add a DNS record.

## Adding a DNS Record
Creating a DNS record on our server so that  ad01 as the DNS server can resolve the domain name fw01.yourname.local to the IP of the firewall(fw01) including AD01.

### DNS Manager
**Forward Lookup Zone**

* Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu.
* Find and expand the forward lookup zone for your new domain to forward lookup zone - yourname.local.
* From the entry for ad01.yourname select New Host (A or AAAA name) to add new records for fw01.
* Add a reference to fw01, go ahead and check "Create associated (PTR) record"

**Reverse DNS** <br>
When your host is added, the capability to resolve a host by its hostname is enabled but we cannot get a hostname by IP address until we create a reverse lookup zone by adding a reverse primary lookup for all IP addresses in the Network:
 
* Selecting the New Zone options from the right-click context menu as shown below.
* Use the defaults, and add a Network ID
* Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu 
* Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties.

### Create Named Domain Users on ad01
How to create a named domain administrator account as well as a named non-privileged user account in AD01 is shown below:
 
![image](https://user-images.githubusercontent.com/89802550/193417876-d2c9bb8b-cabe-4db6-8c29-45bdba1a1c71.png)

* Find the Active Directory Users and Computers option.
* Under the Domain's user folder, add a new User.
* This user (first.lastname-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this.
* Uncheck user must change password at next login.

