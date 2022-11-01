**Goals:**
* Setup web01
* Install httpd
* Configure httpd
* Join web01 to AD domain

## Apache web setup
After initial setup and a restart of the network service, apache was installed using yum install  (httpd package) onto the new machine. Http was also installed to allow it through the firewall. Then, the default web page with the wks01 system to render the web pages. Two files were edited  to alter the message on the php displayed on the web pages and the httpd system was restarted after:

_/var/www/html/index.html_ <br>
_/var/www/html/index.php_

## Installing Apache
To install Apache, follow the following steps:
*  Install the Apache software by running the following command, and confirm installation:<br>
_yum install httpd_

 * Start the httpd service, and set it to run at boot:  <br>
 _systemctl start httpd && systemctl enable httpd_

* Allow the http and https services through the firewall: <br>
 _firewall-cmd --add-service=http --add-service=https --permanent && firewall-cmd --reload_

## Linux Domain Join
Install realmd to easily join a Linux system to a Windows Active Directory Domain and ensure centralized account management and security. Here we used realmd to join web01 server to yourname.local domain using the following command:<br>

_sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd_

Join the domain successfully by ensuring all systems are on the same timezone with this command:
_realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local_
_realm list_

Check changes with the command:<br>
_realm list_

# Current state of Network

![image](https://user-images.githubusercontent.com/89802550/199078666-6c260bc2-d920-4a0e-b690-ae6aca644d0b.png)
