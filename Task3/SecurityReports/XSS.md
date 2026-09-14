# Cross-Site Scripting (XSS) Security Testing Report

## 1. Introduction
Cross-Site Scripting (XSS) is a common web application vulnerability that
occurs when untrusted user input is processed and displayed by an application
without proper validation or output encoding.
This report documents the XSS security testing performed as part of the
ApexPlanet Software Pvt. Ltd. internship program.
The testing was conducted using Damn Vulnerable Web Application (DVWA) in a
controlled Kali Linux laboratory environment.
The exercise focused on two common types of XSS vulnerabilities: Stored XSS
and Reflected XSS.

## 2. Objective
The objectives of this security testing exercise were:
- To understand the concept of Cross-Site Scripting vulnerabilities.
- To study the difference between Stored XSS and Reflected XSS.
- To identify how improper input handling can lead to script execution.
- To analyze the potential impact of XSS vulnerabilities.
- To understand appropriate mitigation techniques.
- To document the testing process using screenshots.

## 3. Testing Environment

Component                 Details 
Operating System        Kali Linux 
Vulnerable Application  DVWA 
Web Server              Apache 
Database                MySQL 
Browser                 Firefox 
Testing Environment     Localhost
DVWA Security Level     Low 
All testing activities were performed in an isolated and controlled laboratory
environment for educational purposes. No unauthorized systems or external
websites were targeted.

## 4. Vulnerability Overview
Cross-Site Scripting is a client-side security vulnerability in which an
application improperly handles untrusted input, allowing scripts to execute in
a user's browser.
XSS vulnerabilities are generally categorized into:
1. Stored XSS
2. Reflected XSS
3. DOM-Based XSS
This report focuses on Stored XSS and Reflected XSS.

# 5. Stored Cross-Site Scripting (Stored XSS)
## 5.1 Overview
Stored XSS occurs when malicious or untrusted input is permanently stored by a
web application and later displayed to users without proper sanitization or
output encoding.
Because the input is stored, it may affect multiple users who access the
affected page.
## 5.2 Testing Objective
The objective was to understand how improperly validated stored user input can
lead to script execution in a web application.
## 5.3 Testing Environment
- Application: DVWA
- Module: XSS (Stored)
- Security Level: Low
## 5.4 Testing Procedure
The following steps were performed:
1. Logged into the DVWA application.
2. Navigated to the XSS (Stored) module.
3. Entered a controlled test input into the message field.
4. Submitted the input.
5. Observed how the application stored and displayed the input.
6. Reloaded the page to verify whether the input persisted.
7. Captured screenshots as evidence.
## 5.5 Observations
During testing, the application was analyzed to determine whether user-provided
input was stored and subsequently rendered without appropriate output encoding.
The observed behavior was documented based on the testing results.

Test                 Observation 
Normal Input     Application processed normal user input. 
Controlled XSS   Input  To be filled based on actual testing result. 
Page Reload      To be filled based on whether input persisted. 
## 5.6 Impact
Stored XSS vulnerabilities may result in:
- Unauthorized script execution in users' browsers.
- Session hijacking.
- Exposure of sensitive client-side information.
- Unauthorized actions performed through a victim's browser.
- Website content manipulation.
The impact depends on the application's functionality and the privileges of
affected users.
## 5.7 Mitigation Techniques
The following measures can help prevent Stored XSS vulnerabilities:
### Input Validation
Applications should validate user input according to the expected format and
content.
### Output Encoding
User-controlled data should be properly encoded before being displayed in HTML
responses.
### Content Security Policy
Content Security Policy (CSP) can restrict the execution of unauthorized
scripts.
### Secure Cookie Configuration
Cookies should use appropriate security attributes such as HttpOnly and
SameSite where applicable.
### Avoid Unsafe HTML Rendering
Applications should avoid directly inserting untrusted content into HTML
elements.

# 6. Reflected Cross-Site Scripting (Reflected XSS)
## 6.1 Overview
Reflected XSS occurs when user input is immediately returned by a web
application in its response without proper validation or output encoding.
Unlike Stored XSS, the malicious input is not permanently stored in the
application.
## 6.2 Testing Objective
The objective was to understand how reflected user input can result in
unauthorized script execution in a vulnerable web application.
## 6.3 Testing Environment
- Application: DVWA
- Module: XSS (Reflected)
- Security Level: Low
## 6.4 Testing Procedure
The following steps were performed:
1. Logged into the DVWA application.
2. Navigated to the XSS (Reflected) module.
3. Entered a controlled test input into the input field.
4. Submitted the request.
5. Observed how the application processed and reflected the input.
6. Analyzed the resulting response.
7. Captured screenshots for documentation.
## 6.5 Observations
The application response was analyzed to determine whether user-controlled input
was reflected into the webpage without appropriate output encoding.

Test                 Observation 
Normal Input      Application displayed the expected response. 
Controlled XSS    Input  To be filled based on actual testing result. 
Browser Response  To be filled based on actual testing result. 
## 6.6 Impact
Reflected XSS vulnerabilities may allow attackers to execute unauthorized
scripts when a victim interacts with a specially crafted request.
Potential impacts include:
- Unauthorized client-side script execution.
- Theft of sensitive browser information.
- Session-related attacks.
- Manipulation of webpage content.
- Phishing through modified webpage content.
## 6.7 Mitigation Techniques
Reflected XSS can be prevented through:
- Proper input validation.
- Context-aware output encoding.
- Content Security Policy implementation.
- Avoiding direct insertion of untrusted data into the DOM.
- Secure development practices and regular security testing.

# 7. Conclusion
This security testing exercise provided practical understanding of Cross-Site
Scripting vulnerabilities in web applications.
Stored XSS and Reflected XSS were studied using DVWA in a controlled Kali Linux
environment. The testing demonstrated the importance of proper input validation,
output encoding, and browser security controls.
The exercise also highlighted the differences between persistent and
non-persistent XSS vulnerabilities and emphasized the importance of secure
development practices in protecting web applications.

