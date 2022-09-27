# File Permssions in Linux Command Line

Note:
* chmod +rwx filename to add permissions.
* chmod -rwx directoryname to remove permissions.
* chmod +x filename to allow executable permissions.
* chmod -wx filename to take out write and executable permissions.

Note that “r” is for read, “w” is for write, and “x” is for execute. These change the permissions for the owner of the file.
## File Permissions
File permissions can be sontrolled by creating those files under users or directories. To create a user with the useradd command:
useradd [options] username

The user will be able to change their password with the passwd command. They will have to enter their current password and then their new password to create a new one.

### Creating Groups
To create a new group, use the groupadd command.
Type the following command:
groupadd 'group name'

You can use the usermod command to add a user to a group of your choice.

### Adding Groups

### Adding Directories
