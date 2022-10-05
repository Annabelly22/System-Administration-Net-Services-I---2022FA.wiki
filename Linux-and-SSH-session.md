# This lab deals with the configuring of the CentOS Operating System.
 Running nmtui
Virtual Machine in your vsphere environment, & configure the network so that it is using your internal LAN segment.
We setup a hostname and IP address through the use of the nmtui application. This needs to be done as a system administrator. After navigating to the terminal, the following command installs the nmtui tool:

_# yum install NetworkManager-tui_

## Added a privileged user
Added a named user who is a member of the wheel group (Linux’s local admin group on Centos) with the use of useradd command

## Network Testing
We tested the network by pinging outside the WAN and the other systems on the LAN.

## Adding A and PTR to the domain
Added A and PTR records for dhcp01 to the DNS configuration on ad01 which is the domain server that hosts the DNS manager.

SSH Session
Connected remotely to linux systems via SSH (Secure Shell).  
command-_ssh annabel@dhcp01-annabel_

## Linux commands
Practiced various linux commands in the powershell
Used history to view command history


## Linux commands
pwd-The pwd command stands for “print working directory,” and it outputs the absolute path of the directory you’re in.
cd-The cd command is highly popular, along with ls. It refers to “change directory” and it switches you to the directory you’re trying to access.
cp- Copy files and folders directly in the Linux terminal 
ls -la command lists hidden files in a directory