### Web Application Penetration Testing on DVWA

## 1.Objective:
To perform a controlled penetration testing assessment of the Damn Vulnerable Web Application (DVWA) in a local lab environment. The project aims to identify, analyze, and demonstrate common web application vulnerabilities, document their security impact, and recommend appropriate mitigation strategies. The project also includes a controlled incident response simulation based on the activities observed during testing.

## 2.1 In Scope
DVWA web application hosted in a controlled Kali Linux environment
Web application reconnaissance
Service and port scanning
Vulnerability identification
Controlled exploitation of selected vulnerabilities
Collection of screenshots and tool outputs
Apache/web application log analysis
Incident detection and response simulation
Security recommendations and mitigation strategies
## 2.2 Out of Scope
Testing real-world websites
Testing systems without authorization
Denial-of-Service attacks
Destructive exploitation
Real credential theft
Attacking external systems

## 3. Lab Environment
Component	                   Details
Attacker/Testing Machine	Kali Linux
Target Application	        DVWA
Web Server	                Apache
Database	                MySQL
Browser	                    Firefox
Network	                    Virtual Lab
Testing Type	            Authorized security assessment

## 4. Tools
Initially, we'll use:
Kali Linux
Nmap — reconnaissance and service scanning
DVWA — intentionally vulnerable target
Apache — web server
Firefox/Chromium — application testing
Burp Suite — request inspection/testing
Browser Developer Tools
Linux command-line utilities
Apache logs — incident analysis

## 5. Vulnerabilities We'll Test
We'll start with these:
Primary vulnerabilities
SQL Injection
Reflected Cross-Site Scripting (XSS)
Cross-Site Request Forgery (CSRF)
Brute Force

