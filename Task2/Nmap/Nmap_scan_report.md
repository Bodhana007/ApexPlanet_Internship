Nmap scan report
1. Objective
Explain that the scan was performed to identify:
Open TCP/UDP ports
Exposed network services
Selected service versions
Operating system information
Potential areas requiring further vulnerability assessment

2. Lab Environment
Component	    Details
Attacker	    Kali Linux
Target	        Metasploitable
Target IP	    192.168.1.4
Scanner	        Nmap 7.98
Network	        Isolated virtual lab
Virtualization	VirtualBox

3. TCP SYN Scan
Command:
sudo nmap -sS -oN step2_tcp_syn_scan.txt 192.168.1.4

Results:
Host: 192.168.1.4 — Up
Open TCP ports: 23
Closed TCP ports: 977
Scan time: ~1.01 seconds

PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
512/tcp  open  exec
513/tcp  open  login
514/tcp  open  shell
1099/tcp open  rmiregistry
1524/tcp open  ingreslock
2049/tcp open  nfs
2121/tcp open  ccproxy-ftp
3306/tcp open  mysql
5432/tcp open  postgresql
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc
8009/tcp open  ajp13
8180/tcp open  unknown

4. UDP Scan
The UDP scan identified:
Port	State	       Service
53/udp	Open	        DNS
68/udp	Open|filtered	DHCP client
69/udp	Open|filtered	TFTP
137/udp	Open	        NetBIOS Name Service
138/udp	Open|filtered	NetBIOS Datagram

Important wording:
open|filtered means Nmap could not conclusively distinguish between an open port and one filtered by a firewall. Therefore, these ports are not treated as confirmed open services in the security assessment.

5. UDP Service & Version Detection
The actual evidence gives:
53/udp → ISC BIND 9.4.2
137/udp → Microsoft NetBIOS Name Service, WORKGROUP
68/udp → open|filtered DHCP client
69/udp → open|filtered TFTP
138/udp → open|filtered NetBIOS Datagram

6. OS Detection
This is very clear from the actual output:
Running: Linux 2.6.X
OS details: Linux 2.6.9 – 2.6.33
CPE: cpe:/o:linux:linux_kernel:2.6
Device type: General purpose
Network distance: 1 hop

7. Security Observations
This is where we need to be careful.
We can say:
23 TCP ports are exposed, resulting in a relatively large attack surface.
Telnet (23/tcp) is an insecure remote-access protocol because it does not provide encrypted communication.
FTP (21/tcp) is exposed and should be investigated for insecure authentication/configuration.
SMB-related ports (139, 445) are exposed and require further assessment.
RPC/NFS-related services (111, 2049) are exposed and should be reviewed.
Database services (3306 MySQL and 5432 PostgreSQL) are directly exposed.
VNC (5900) and X11 (6000) are exposed remote graphical services.
53/udp is running the old ISC BIND 9.4.2 version and should be investigated during vulnerability scanning.
TFTP (69/udp) is not confirmed open because Nmap reported open|filtered.

8. Important: Don't call these vulnerabilities yet
The Nmap scan identified potentially risky or unnecessary services. These findings represent the exposed attack surface and require further vulnerability assessment. The presence of an open port alone does not establish that the service is vulnerable."

9. OS Detection Discrepancy
UDP service detection returned Service Info: OS: Windows, primarily based on the NetBIOS response. However, the dedicated Nmap OS detection (-O) identified the target as Linux 2.6.x. Since the -O scan specifically performs OS fingerprinting, its result is used as the primary OS-detection finding, while the Windows identification is recorded as a service-detection inference.

10. Conclusion
Finish by stating that Nmap identified a highly exposed target with 23 open TCP ports and several UDP services, providing the baseline for the next stage: vulnerability scanning with OpenVAS.