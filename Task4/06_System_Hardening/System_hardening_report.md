# System Hardening – Firewall Configuration and Service Hardening

## 1. Objective
The objective of this task was to apply basic system-hardening techniques to a Kali Linux system by:
* Checking for available system updates
* Configuring a host-based firewall
* Applying restrictive firewall rules
* Blocking an insecure network service
* Reviewing running services
* Identifying and disabling an unnecessary service
The activities were performed in a controlled Kali Linux virtual machine environment.

## 2. Tools and Environment
 Component         Details                       
 Operating System  Kali Linux                   
 Kernel            6.18.12+kali-amd64           
 Virtualization    Virtual Machine              
 Firewall          UFW (Uncomplicated Firewall) 
 Service Manager   systemd                      

## 3. System Update Check
The system information was first checked using:
```bash
uname -a
```
The system was running:
```text
Linux kali 6.18.12+kali-amd64
```
The available package information was then refreshed:
```bash
sudo apt update
```
The update operation completed successfully and reported:
```text
2009 packages can be upgraded.
```
The full system upgrade was not performed as part of this practical task because the system contained a large number of available package updates.

## 4. Firewall Installation and Configuration
UFW was checked initially using:
```bash
sudo ufw status verbose
```
The system initially reported:
```text
Status: inactive
```
UFW was then installed and configured as the host-based firewall.
The default incoming policy was changed to deny:
```bash
sudo ufw default deny incoming
```
The default outgoing policy was configured to allow:
```bash
sudo ufw default allow outgoing
```
This provides a restrictive inbound security policy while allowing normal outbound network communication.

## 5. Blocking Telnet Traffic
Telnet uses TCP port 23 and is considered insecure because traditional Telnet communication does not provide encrypted communication.
A firewall rule was added to deny incoming TCP traffic on port 23:
```bash
sudo ufw deny 23/tcp
```
The rule was configured for both IPv4 and IPv6.
The firewall was then enabled:
```bash
sudo ufw enable
```
The final firewall configuration was verified using:
```bash
sudo ufw status numbered
```
The resulting configuration showed:
```text
Status: active
[ 1] 23/tcp                     DENY IN     Anywhere
[ 2] 23/tcp (v6)                DENY IN     Anywhere (v6)
```
The firewall was therefore actively configured to block incoming Telnet traffic.

## 6. Firewall Verification
The firewall configuration was further checked using:
```bash
sudo ufw status verbose
```
The result showed:
```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```
The Telnet blocking rule was also present:
```text
23/tcp                     DENY IN     Anywhere
23/tcp (v6)                DENY IN     Anywhere (v6)
```
The system was also checked to determine whether any process was currently listening on TCP port 23:
```bash
sudo ss -lntp | grep ':23'
```
No process was listening on port 23.
This confirmed that the Kali system was not running a Telnet service, while the firewall was nevertheless configured to prevent incoming Telnet connections.

## 7. Running Service Analysis
The currently running system services were examined using:
```bash
systemctl list-units --type=service --state=running
```
Services were reviewed before making any changes to avoid disabling important system or networking components.

## 8. Disabling an Unused Service
`ModemManager` was identified as a service that was not required for the VirtualBox Kali Linux lab environment.
Its status was first checked:
```bash
systemctl status ModemManager --no-pager
```
The service was found to be active.
Since the virtual machine did not require cellular/mobile broadband modem functionality, the service was stopped and disabled:
```bash
sudo systemctl stop ModemManager
```
```bash
sudo systemctl disable ModemManager
```
The service status was then verified:
```bash
systemctl status ModemManager --no-pager
```
The expected hardened state was:
```text
Loaded: ... disabled
Active: inactive (dead)
```
Disabling unnecessary services reduces the number of background components running on a system and can reduce the system's potential attack surface.

## 9. Security Benefits
### 9.1 Default Deny Incoming
Blocking incoming connections by default prevents unsolicited network connections unless an explicit firewall rule permits them.
### 9.2 Telnet Blocking
Blocking TCP port 23 reduces exposure to insecure Telnet communication.
### 9.3 Service Reduction
Disabling unnecessary services reduces the number of processes and network-related components that could potentially be exploited.
### 9.4 Firewall Logging
UFW logging provides visibility into firewall-related network activity and can assist with security monitoring.

## 10. Limitations
The following limitations should be noted:
* A full `apt upgrade` was not performed because a large number of packages were available for upgrade.
* No Telnet service was running on the Kali system, so a live Telnet connection-blocking test was not performed.
* The firewall demonstration was therefore based on the configured UFW deny rule and verification of the firewall state.
* The hardening was performed on a Kali Linux virtual machine used for a controlled cybersecurity laboratory.

## 11. Conclusion
Basic system-hardening measures were successfully implemented on the Kali Linux virtual machine.
UFW was configured with a **deny-by-default incoming policy**, while outgoing connections were allowed. TCP port 23 was explicitly blocked to prevent incoming Telnet traffic. The firewall was enabled and verified as active.
Running services were also reviewed, and the unnecessary `ModemManager` service was stopped and disabled because it was not required in the VirtualBox laboratory environment.
These changes demonstrate basic defensive security practices including **attack-surface reduction, firewall configuration, service hardening, and security monitoring**.

