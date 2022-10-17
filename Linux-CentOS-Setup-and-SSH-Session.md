# Configuring of dhcp01 on the CentOS Operating System
Running nmtui Virtual Machine in your vsphere environment, & configure the network so that it is using your internal LAN segment. We setup a hostname and IP address through the use of the nmtui application. This needs to be done as a system administrator. After navigating to the terminal, the following command installs the nmtui tool:

_yum install NetworkManager-tui_

# Setting a static IP address
First setup the external settings for the system and make sure it is connected to only the LAN through its network adaptor. Using the nmtui application to set up dhcp01 network settings: <br>
I opened a tab to input the IP, DNS and subnet mask address.<br>
The application was opened by typing nmtui into the terminal.
I switched to Manual in order to input information.<br>
Information inputted need to be saved.

## Adding a Priviledged user
You should be logged in as a root user/sudo user.<br>
To add a new user, type in the command:<br>
_adduser Username_
<br>
To create a new passwword for the user, type in the command:<br>
_passwd Username_

### Adding users to local Linux Admin Group/Wheel Group
By default Linux has a user group called the “wheel” group while automatically grants sudo privileges. Adding a user to this group grants sudo privileges to a user. This can be done with the command:<br>
_usermod –aG wheel UserName_


## Adding A and PTR to the domain
Added A and PTR records for dhcp01 to the DNS configuration on ad01 which is the domain server that hosts the DNS manager.

**SSH Session** Connected remotely to linux systems via SSH (Secure Shell).
command-ssh annabel@dhcp01-annabel

### Network Testing by SSH
We tested the network by pinging outside the WAN and the other systems on the LAN. We can also at this point remotely access our system from the Systems Administrators with the use of SSH sessions or Putty. This can be done with the following command:<br>
_ssh annabel@dhcp01-annabel_

## Linux commands
Various linux commands in the linux powershell commonly used:

* pwd-The pwd command stands for “print working directory,” and it outputs the absolute path of the directory you’re in.
* cd-The cd command is highly popular, along with ls. It refers to “change directory” and it switches you to the directory you’re trying to access.
* cp- Copy files and folders directly in the Linux terminal
* ls -la command lists hidden files in a directory