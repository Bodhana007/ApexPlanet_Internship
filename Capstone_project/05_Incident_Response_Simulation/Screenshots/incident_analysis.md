# Incident Response Analysis

## 1. Introduction
This document describes the incident response simulation performed during the Web Application Penetration Testing project.
The testing was performed on **DVWA (Damn Vulnerable Web Application)** running locally on Kali Linux. The purpose was to identify suspicious web requests in Apache access logs and demonstrate how a security analyst can detect, analyze, contain, and mitigate web application attacks.
All activities were performed in a controlled lab environment.

## 2. Lab Environment
 Component         Details                       
 Operating System  Kali Linux                    
 Web Application   DVWA                          
 Web Server        Apache                        
 Target IP         192.168.1.5                   
 Local Testing IP  127.0.0.1                     
 Log File          `/var/log/apache2/access.log` 
 Browser           Firefox                       
 Testing Type      Controlled security testing   

## 3. Detection
Apache access logs were reviewed to identify requests related to the security tests performed against DVWA.
The following command was used to view recent log entries:
```bash
sudo tail -n 30 /var/log/apache2/access.log
```
The relevant log entries were then saved for evidence:
```bash
sudo tail -n 50 /var/log/apache2/access.log > dvwa_incident_logs.txt
```
The suspicious requests were filtered using:
```bash
grep -E 'sqli|xss_r|csrf|brute' dvwa_incident_logs.txt
```
The filtered results were saved using:
```bash
grep -E 'sqli|xss_r|csrf|brute' dvwa_incident_logs.txt > suspicious_requests.txt
```
These files were used as evidence for the incident response simulation.

## 4. Log Analysis
The Apache logs contained requests corresponding to the controlled security tests.
### 4.1 SQL Injection
A normal SQL Injection request was observed:
```text
GET /dvwa/vulnerabilities/sqli/?id=1&Submit=Submit
```
A test request containing an SQL Injection payload was also recorded:
```text
GET /dvwa/vulnerabilities/sqli/?id=1%27+OR+%271%27%3D%271&Submit=Submit
```
The encoded characters represent the SQL Injection test payload used during the controlled exploitation stage.
This request was identified as suspicious because the URL contained SQL syntax that is not normally expected in a regular user request.
### 4.2 Reflected Cross-Site Scripting
A normal request to the Reflected XSS page was recorded:
```text
GET /dvwa/vulnerabilities/xss_r/?name=Ria
```
The XSS test request was:
```text
GET /dvwa/vulnerabilities/xss_r/?name=%3Cscript%3Ealert%28%27XSS%27%29%3C%2Fscript%3E
```
The encoded request contains a JavaScript `<script>` payload.
This was treated as a suspicious request because executable JavaScript was supplied as a parameter value.
### 4.3 Cross-Site Request Forgery
The Apache logs also contained requests to the CSRF functionality.
Example:
```text
GET /dvwa/vulnerabilities/csrf/?password_new=bodhs&password_conf=bodhs&Change=Change
```
Another test request was:
```text
GET /dvwa/vulnerabilities/csrf/?password_new=password&password_conf=password&Change=Change
```
These requests were identified during analysis because they attempted to perform a password-changing action through a web request.
### 4.4 Brute Force Testing
A request to the DVWA Brute Force page was recorded:
```text
GET /dvwa/vulnerabilities/brute/?username=admin&password=bodhs&Login=Login
```
This shows an authentication test request containing a username and password parameter.
The log evidence confirms an authentication attack **test request**, but a single request alone does not prove a successful brute-force attack. Therefore, this report does not claim that a successful brute-force compromise occurred.

## 5. Source of the Requests
Most of the DVWA security testing requests were generated from:
```text
127.0.0.1
```
This is the localhost address of the Kali Linux machine.
Therefore, the requests were generated during controlled local testing and should not be interpreted as attacks from an external attacker.
Other requests from `192.168.1.5` were related to network scanning activity performed during the reconnaissance stage.

## 6. Analysis
The log analysis demonstrated that web application testing activities can leave identifiable traces in server logs.
Important indicators included:
* SQL keywords and special characters in parameters
* Script tags and JavaScript payloads
* Password-changing requests
* Authentication requests containing login parameters
* Repeated or unusual requests to vulnerable application endpoints
These indicators can help a security analyst identify potentially malicious activity.

## 8. Containment
Since this was a controlled lab environment, no real production system was affected.
The following containment actions were considered:
1. Stop the testing activity.
2. Preserve the Apache logs for investigation.
3. Identify the affected DVWA endpoints.
4. Prevent further exploitation of the vulnerable functionality.
5. Keep the original log evidence unchanged.
6. Restrict access to the vulnerable application when required.
The original log file was preserved, and a separate file was created for suspicious requests.

## 9. Mitigation
The following security measures can be applied to prevent similar attacks.
### SQL Injection
* Use prepared statements and parameterized queries.
* Validate user input.
* Avoid directly building SQL queries from user input.
* Use least-privilege database accounts.
### Reflected XSS
* Apply proper output encoding.
* Validate and sanitize user input.
* Implement an appropriate Content Security Policy.
* Avoid inserting untrusted input directly into HTML or JavaScript.
### CSRF
* Use anti-CSRF tokens.
* Validate the token on state-changing requests.
* Use appropriate SameSite cookie settings.
* Avoid using GET requests for sensitive state-changing operations.
### Brute Force
* Implement login rate limiting.
* Temporarily lock or delay repeated failed attempts.
* Use strong passwords.
* Monitor authentication logs for repeated failures.
* Consider multi-factor authentication where appropriate.

## 10. Recovery
After identifying the vulnerable functionality, the application should be returned to a secure state.
Recovery activities include:
1. Apply the appropriate security fixes.
2. Test the affected functionality again.
3. Verify that the vulnerabilities can no longer be exploited.
4. Review server logs for additional suspicious activity.
5. Confirm that the application is operating normally.
Because this was a DVWA laboratory environment, recovery was limited to the controlled test application.

## 11. Lessons Learned
The incident response simulation demonstrated the importance of server-side logging during web application security testing.
The main lessons learned were:
* Web attacks can leave useful evidence in Apache access logs.
* URL parameters can provide important indicators of suspicious activity.
* SQL Injection and XSS payloads can be identified through unusual request parameters.
* Sensitive operations such as password changes require strong request protection.
* Authentication endpoints should be monitored for suspicious login activity.
* Logs should be preserved before performing further investigation.
* Detection, analysis, containment, mitigation, and recovery are important parts of incident response.

## 12. Conclusion
The incident response simulation successfully demonstrated a basic web application incident investigation process using Apache logs.
The controlled DVWA tests generated identifiable requests in the server logs. These requests were collected, filtered, analyzed, and classified as part of the investigation.
The exercise showed how penetration-testing activity can be connected with incident detection and response using server-side log evidence.
All testing was performed in an authorized local laboratory environment.
