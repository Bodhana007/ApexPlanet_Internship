1. OSI Model Layers & Functions

The OSI (Open Systems Interconnection) Model is a 7-layer framework that explains how data travels from one device to another.

Layer	Name	                     Function
7	   Application	      Provides network services to users (HTTP, FTP, SMTP).
6	   Presentation	      Translates, encrypts, and compresses data.
5	   Session	          Establishes, manages, and terminates communication sessions.
4	   Transport	      Ensures reliable data delivery using TCP or UDP.
3	   Network	          Routes data using IP addresses.
2	   Data Link	      Transfers data between devices on the same network using MAC addresses.
1	   Physical	          Sends data as electrical, optical, or wireless signals.

Easy Mnemonic
All People Seem To Need Data Processing
Application
Presentation
Session
Transport
Network
Data Link
Physical

2. TCP/IP Protocol Suite

The TCP/IP Model is the standard model used on the Internet. It has 4 layers.

Layer	            Function	                              Examples
Application	    Provides network services to applications	HTTP, HTTPS, FTP, DNS, SMTP
Transport	    Delivers data between devices	            TCP, UDP
Internet	    Handles addressing and routing	            IP, ICMP
Network Access	Transfers data over the physical network	Ethernet, Wi-Fi

->TCP (Transmission Control Protocol)
•Connection-oriented.
•Reliable and error-free communication.
•Used for web browsing, email, and file transfer.

->UDP (User Datagram Protocol)
•Connectionless.
•Faster but less reliable.
•Used for video streaming, online gaming, and VoIP.

3. DNS & HTTP/HTTPS
->DNS (Domain Name System)
•Converts domain names into IP addresses.
•Acts like the Internet's phonebook.

Example:
www.google.com → 142.250.xxx.xxx
Without DNS, users would have to remember IP addresses instead of website names.

->HTTP (HyperText Transfer Protocol)
•Used to transfer web pages between browsers and web servers.
•Data is not encrypted.
•Default port: 80

Example:
http://example.com

->HTTPS (HyperText Transfer Protocol Secure)
•Secure version of HTTP.
•Uses SSL/TLS encryption to protect data.
•Prevents hackers from reading or modifying information.
•Default port: 443

Example:
https://example.com

HTTP vs HTTPS
HTTP	                  HTTPS
Not encrypted	        Encrypted
Less secure	            More secure
Port 80	                Port 443
Vulnerable to attacks	Protects user data

4. IP Addressing, Subnetting & NAT
->IP Addressing
An IP (Internet Protocol) Address uniquely identifies a device on a network.

Example:
192.168.1.10

Types
•IPv4 – 32-bit address (e.g., 192.168.1.1)
•IPv6 – 128-bit address (e.g., 2001:db8::1)

->Subnetting
•Divides a large network into smaller networks called subnets.
•Improves network performance and security.
•Helps manage IP addresses efficiently.

Example:
Network:
192.168.1.0/24
Can be divided into:
192.168.1.0/25
192.168.1.128/25

->NAT (Network Address Translation)
•Converts private IP addresses into a public IP address.
•Allows multiple devices to share a single Internet connection.
•Adds an extra layer of security by hiding private IP addresses.

Example:
Laptop (192.168.1.2)
Phone (192.168.1.3)
Tablet (192.168.1.4)
↓ NAT
Public IP:
103.25.xx.xx