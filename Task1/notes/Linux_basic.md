1. File System Navigation

Linux provides several commands to move around and manage files and directories.

->pwd (Print Working Directory)
Displays the current directory you are in.
Example:
pwd

->ls (List)
Lists files and folders in the current directory.
Example:
ls
Useful options:
ls -l    # Detailed list
ls -a    # Shows hidden files

->cd (Change Directory)
Changes the current directory.
Examples:
cd Documents      # Go to Documents folder
cd ..             # Move one directory back
cd /              # Go to root directory
cd ~              # Go to home directory

2. File & Directory Permissions

Linux controls who can read, write, and execute files.

->chmod (Change Mode)
Changes file or directory permissions.
Example:
chmod 755 file.txt
Permission numbers:
7 = Read + Write + Execute
6 = Read + Write
5 = Read + Execute
4 = Read Only

->chown (Change Owner)
Chan
Example:
sudo chown user file.txt
Change owner and group:
sudo chown user:group file.txt

3. Package Management

Package managers install, update, and remove software.

->apt
Used in Debian and Ubuntu-based systems.
Installs and manages software packages.
Examples:
sudo apt update
sudo apt upgrade
sudo apt install git
sudo apt remove git

->dpkg
Installs and manages .deb package files.
Examples:
sudo dpkg -i package.deb
Check installed packages:
dpkg -l
Remove a package:
sudo dpkg -r package_name

4. Networking Commands

These commands help check and troubleshoot network connections.

->ifconfig
Displays network interface information.
Shows IP address, subnet mask, and network details.
Example:
ifconfig
Note: On many modern Linux systems, ip addr is used instead of ifconfig.

->ping
Tests connectivity between your computer and another host.
Example:
ping google.com

->netstat
Displays network connections, listening ports, and routing information.
Example:
netstat -an
Note: Many Linux distributions now use ss instead of netstat.

->traceroute
Shows the path packets take to reach a destination.
Example:
traceroute google.com
If not installed:
sudo apt install traceroute