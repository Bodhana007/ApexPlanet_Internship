# Cross-Site Request Forgery (CSRF) Vulnerability Assessment

## 1. Introduction
Cross-Site Request Forgery (CSRF) is a web application vulnerability that allows an attacker to trick an authenticated user into performing an unwanted action on a website.
The attack takes advantage of the fact that browsers automatically include authentication cookies with requests. If a website does not properly verify whether a request was intentionally made by the user, an attacker may be able to perform actions such as changing passwords or modifying account settings.
This assessment was performed using Damn Vulnerable Web Application (DVWA), an intentionally vulnerable web application designed for security testing and learning purposes.
The assessment demonstrates a CSRF attack against the password-change functionality and evaluates token-based protection against such attacks.

## 2. Objective
The objectives of this assessment are:
1. To understand the concept of Cross-Site Request Forgery (CSRF).
2. To identify a vulnerable password-change functionality in DVWA.
3. To create and demonstrate a CSRF attack.
4. To demonstrate how CSRF tokens protect sensitive requests.
5. To compare the application behavior before and after enabling CSRF protection.

## 3. Environment and Tools Used
Component                     Details 
Operating System              Kali Linux 
Vulnerable Application        Damn Vulnerable Web Application (DVWA) 
Web Server                    Apache 
Database                      MySQL 
Browser                       Mozilla Firefox
Testing Tool                  Browser Developer Tools 
Programming Language          HTML 
Local Web Server              Python HTTP Server 
The testing was performed in a controlled local lab environment using DVWA.

## 4. What is Cross-Site Request Forgery?
Cross-Site Request Forgery is an attack where a malicious website or webpage causes a user's browser to send an unwanted request to another website where the user is already authenticated.
For example, if a user is logged into a banking or web application, an attacker may create a malicious webpage that sends a request to change account information.
The browser automatically includes the user's authentication cookies with the request. If the server does not verify whether the request is legitimate, the action may be successfully performed.

## 5. Vulnerable Application Testing

# 5.1 DVWA Security Level
The initial testing was performed with the DVWA security level set to Low.
At this security level, the CSRF password-change functionality does not require a CSRF token for validation.
# 5.2 Accessing the CSRF Module
The CSRF module was accessed through:
DVWA → CSRF
The page contains a password-change form with the following fields:
New Password
Confirm Password
Change button
The form allows an authenticated user to change their password.
# 5.3 Inspecting the Legitimate Request
A legitimate password-change request was submitted while monitoring the browser's Network tab in Developer Tools.
The captured request was similar to:
GET /dvwa/vulnerabilities/csrf/?password_new=bodhs&password_conf=bodhs&Change=Change
The request contains the following parameters:
Parameter	        Description
password_new	The new password entered by the user
password_conf	Confirmation of the new password
Change	Indicates the password-change action
No CSRF token was present in the request at the Low security level.

## 6. CSRF Attack Demonstration
# 6.1 Creating a Malicious Webpage
To demonstrate the CSRF vulnerability, a simple HTML webpage was created to simulate an attacker-controlled website.
The webpage contains a hidden form that sends a password-change request to DVWA.
The password fields are hidden from the user. When the button is clicked, the browser submits the request to DVWA.
The malicious webpage was hosted locally using Python's HTTP server:
python3 -m http.server 8000
The webpage was accessed at:
http://localhost:8000/csrf_attack.html
# 6.2 Executing the Attack
The attacker webpage was opened in the same browser session where the user was already logged into DVWA.
When the "Click Here" button was pressed, the webpage sent a forged password-change request to DVWA.
The request attempted to change the password to:
CSRFTest123
Since the DVWA application was running at Low security level and did not require a CSRF token, the request was accepted.
Attack Request
GET /dvwa/vulnerabilities/csrf/?password_new=CSRFTest123&password_conf=CSRFTest123&Change=Change
# 6.3 Result of the CSRF Attack
The password-change request was successfully processed by the application.
This demonstrated that an attacker-controlled webpage could trigger a sensitive action without requiring the user to intentionally submit the password-change form.

## 7. Impact of CSRF Vulnerability
A successful CSRF attack can have serious consequences depending on the functionality of the affected application.
Potential impacts include:
Unauthorized password changes.
Modification of user account information.
Unauthorized transactions.
Changes to application settings.
Actions performed without the user's knowledge or consent.
In this assessment, the password-change functionality was affected.

## 8. Token-Based CSRF Protection
# 8.1 What is a CSRF Token?
A CSRF token is a unique, unpredictable value generated by the server and included in legitimate forms or requests.
The server validates the token before processing sensitive actions.
For example:
password_new=NewPassword
password_conf=NewPassword
user_token=random_token_value
The server accepts the request only when the token is valid.
# 8.2 Enabling High Security Level
To demonstrate token-based protection, the DVWA security level was changed from Low to High.
The following steps were performed:
Navigate to DVWA Security.
Change the security level to High.
Click Submit.
Navigate back to the CSRF module.
At the High security level, the application includes CSRF token validation.
# 8.3 Inspecting the CSRF Token
The password-change form was inspected using browser Developer Tools.
A hidden CSRF token field was identified in the form.
An example of the token field is shown below:
<input type="hidden" name="user_token" value="RANDOM_TOKEN_VALUE">
The actual token is generated by the application and may change between sessions.

# 8.4 Legitimate Request with CSRF Token
After enabling High security, a legitimate password-change request was submitted.
The request contained the CSRF token along with the password parameters.
Example:
GET /dvwa/vulnerabilities/csrf/
Parameters:
password_new=ProtectedTest123
password_conf=ProtectedTest123
Change=Change
user_token=RANDOM_TOKEN_VALUE
The server validated the token and processed the legitimate request successfully.

## 9. Testing the Attack After Protection
The same malicious webpage used during the vulnerable test was executed again.
However, the malicious request did not include a valid CSRF token.
The request contained only:
password_new=CSRFTest123
password_conf=CSRFTest123
Change=Change
The user_token parameter was missing.
# 9.1 Result After Token Protection
Since the application was configured to require a valid CSRF token, the forged request was rejected.
The password was not changed by the malicious request.
This demonstrated that token-based CSRF protection prevented the unauthorized password-change attempt.

## 10. Verification of Protection
To verify that the protection was successful, the following test was performed:
A legitimate password was set using the DVWA password-change form.
The malicious webpage attempted to change the password without a valid token.
The attack request was rejected.
The password remained unchanged.
This confirmed that token validation prevented the forged request from modifying the user's password.

## 11. Mitigation Recommendations
The following security measures are recommended to prevent CSRF attacks:
1. Implement CSRF Tokens
Generate a unique and unpredictable token for each user session or request.
2. Validate Tokens on the Server
Every sensitive request should be checked for a valid CSRF token before processing.
3. Use SameSite Cookies
Configure authentication cookies with appropriate SameSite attributes to reduce cross-site request risks.
Example:
Set-Cookie: sessionid=abc123; SameSite=Lax; Secure; HttpOnly
4. Use Secure HTTP Methods
Sensitive state-changing actions should preferably use POST, PUT, or DELETE methods instead of GET requests.
5. Verify Request Origin
Applications can additionally validate the Origin or Referer headers where appropriate.
6. Protect All Sensitive Operations
CSRF protection should be implemented for actions such as:
Password changes
Email changes
Profile updates
Financial transactions
Account deletion
Administrative actions

## 12. Conclusion
The CSRF vulnerability assessment was successfully performed using DVWA in a controlled local environment.
Initially, the application at Low security level accepted a forged password-change request without requiring a CSRF token. This demonstrated how an attacker-controlled webpage could exploit an authenticated user's session.
Token-based protection was then demonstrated by increasing the DVWA security level and inspecting the CSRF token included in legitimate requests. When the same malicious request was attempted without a valid token, the application rejected the request.
This assessment demonstrates the importance of implementing CSRF tokens and server-side validation for protecting sensitive web application operations.