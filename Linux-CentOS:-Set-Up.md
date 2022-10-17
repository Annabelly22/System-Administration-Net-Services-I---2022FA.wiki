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