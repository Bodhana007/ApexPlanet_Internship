Linux Command Cheat Sheet 

File & Directory Commands
Command	Description
pwd	            Show current directory
ls	            List files and folders
ls -l	        Detailed file list
ls -a	        Show hidden files
cd folder	    Change to a directory
cd ..	        Move to parent directory
cd ~	        Go to home directory
mkdir folder	Create a new directory
rmdir folder	Remove an empty directory
rm file	        Delete a file
rm -r folder	Delete a directory and its contents
cp file1 file2	Copy a file
cp -r dir1 dir2	Copy a directory
mv old new	    Rename or move a file
clear	        Clear the terminal screen

File Viewing Commands
Command	Description
cat file.txt	  Display file contents
less file.txt	  View file page by page
more file.txt	  View file one page at a time
head file.txt	  Show first 10 lines
tail file.txt	  Show last 10 lines
tail -f logfile	  Monitor a file in real time

Search Commands
Command	Description
find . -name file.txt	  Find a file
locate file.txt	Quickly   locate a file
grep "text" file.txt	  Search text in a file
grep -r "text" folder	  Search text recursively

File Permissions
Command	Description
chmod 755 file	    Change file permissions
chmod +x file	    Make a file executable
chown user file	    Change file owner
chgrp group file	Change file group
Permission Numbers
Number	Permission
7	    Read + Write + Execute
6	    Read + Write
5	    Read + Execute
4	    Read Only

User Management
Command	Description
whoami	        Show current user
id	            Display user and group IDs
passwd	        Change password
sudo command	Run a command as administrator

Package Management (Ubuntu/Debian)
Command	Description
sudo apt update	            Update package list
sudo apt upgrade	        Upgrade installed packages
sudo apt install package	Install a package
sudo apt remove package	    Remove a package
sudo apt autoremove	        Remove unused packages
dpkg -l	                    List installed packages
sudo dpkg -i file.deb	    Install a .deb package

Networking Commands
Command	Description
ifconfig	            Show network configuration (older command)
ip addr	                Display IP address (recommended)
ping google.com	        Check internet connectivity
netstat -an	            Show network connections (older command)
ss -tuln	            Show listening ports (recommended)
traceroute google.com	Show packet route
nslookup google.com	    Find DNS information
hostname	            Show system hostname

Disk Usage
Command	Description
df -h	        Show disk space
du -sh folder	Show folder size
free -h	        Show RAM usage
lsblk	        List storage devices

Process Management
Command	Description
ps	         Show running processes
ps aux	     Display all processes
top	         Live process monitor
htop	     Advanced process monitor (if installed)
kill PID	 Stop a process
kill -9 PID	 Force stop a process

Download Files
Command	Description
wget URL	Download a file
curl URL	Fetch data from a URL

Archive & Compression
Command	Description
tar -cvf archive.tar folder	 Create a tar archive
tar -xvf archive.tar	     Extract a tar archive
zip file.zip file.txt	     Create a ZIP file
unzip file.zip	             Extract a ZIP file
gzip file	                 Compress a file
gunzip file.gz	             Decompress a file

OpenSSL Commands
Command	Description
openssl version	                                                Check OpenSSL version
openssl rand -hex 16	                                        Generate a random key
openssl dgst -sha256 file.txt	                                Generate SHA-256 hash
openssl enc -aes-256-cbc -in input.txt -out encrypted.enc	    Encrypt a file
openssl enc -aes-256-cbc -d -in encrypted.enc -out output.txt	Decrypt a file

System Information
Command	Description
uname -a	     Show system information
hostnamectl	     Display hostname and OS details
date	         Show current date and time
cal	             Display a calendar
uptime	         Show system uptime

File Editing
Command	Description
nano file.txt	Open file in Nano editor
vim file.txt	Open file in Vim editor
touch file.txt	Create an empty file