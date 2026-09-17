# Reconnaissance Report

## 1. Introduction
Reconnaissance is the first phase of a web application penetration testing process. The main purpose of reconnaissance is to collect basic information about the target system before performing vulnerability assessment and controlled exploitation.
This reconnaissance activity was performed in a controlled local lab environment using Kali Linux and DVWA (Damn Vulnerable Web Application).

## 2. Objective
The objectives of this reconnaissance activity were:
* Identify whether the target host is reachable.
* Identify open TCP ports.
* Identify services running on open ports.
* Collect basic information that can be used for further security testing.

## 3. Lab Environment
 Component                   Details              
 Attacker / Testing Machine  Kali Linux           
 Target Application          DVWA                 
 Target IP Address           `192.168.1.5`        
 Target Web Service          HTTP                 
 Open Port                   `80/tcp`             
 Tool Used                   Nmap                 
 Environment                 Local controlled lab 

## 5. Nmap Scan
The following Nmap command was used:
```bash
sudo nmap 192.168.1.5 -oN basic_scan.txt
```
The `-oN` option was used to save the scan output in normal text format.
### Scan Output
```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-09-16 09:23 -0400
Nmap scan report for 192.168.1.5
Host is up (0.00032s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT   STATE SERVICE
80/tcp open  http
Nmap done: 1 IP address (1 host up) scanned in 9.01 seconds
```

## 6. Findings
The scan confirmed that the target host was reachable.
The following TCP service was identified:

 Port                         State     Service  Observation               
 80/tcp                       Open      HTTP     Web service is accessible 
 Other 999 scanned TCP ports  Filtered  —        No response received      
The open HTTP service indicates that a web application can be accessed through the target machine.

## 7. Web Application Target
Since port `80/tcp` is open and the DVWA application is hosted on the Kali machine, the web application can be accessed through:
```text
http://192.168.1.5/dvwa/
```
This web application will be used as the target for the subsequent vulnerability assessment.

## 8. Security Observations
The reconnaissance scan identified an accessible HTTP service on port 80.
At this stage, the scan only provides basic network and service information. It does not by itself confirm that the web application contains vulnerabilities.
Further testing is required to identify vulnerabilities such as:
* SQL Injection
* Reflected Cross-Site Scripting (XSS)
* Cross-Site Request Forgery (CSRF)
* Brute-force authentication weaknesses
* Command Injection or File Inclusion
All further testing will be performed only against the controlled DVWA laboratory environment.

## 9. Conclusion
The reconnaissance phase successfully confirmed that the target host `192.168.1.5` was active and that an HTTP service was available on port `80/tcp`.
The information collected during reconnaissance provides the initial basis for the next phase of the project: **Vulnerability Assessment** of the DVWA web application.
The testing will continue in the controlled local laboratory environment.
