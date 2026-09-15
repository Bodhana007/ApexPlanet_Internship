# Social Engineering – Phishing Simulation

## 1. Objective
The objective of this task was to understand how phishing attacks can be simulated using the Social-Engineer Toolkit (SEToolkit) in a controlled laboratory environment.
The simulation demonstrates how an attacker may create a deceptive login page and attempt to convince a user to enter sensitive information. The activity was performed only for educational and security-awareness purposes.
No real credentials were used or collected.

## 2. Tools and Environment
* **Operating System:** Kali Linux
* **Tool:** Social-Engineer Toolkit (SEToolkit)
* **Attack Technique:** Credential Harvester / Phishing Simulation
* **Lab IP Address:** 192.168.1.5
* **Environment:** Controlled local laboratory
* **Target:** Simulated web page

## 3. Social Engineering Overview
Social engineering is a technique in which attackers manipulate users into performing actions that may compromise security.
Phishing is one of the most common forms of social engineering. In a phishing attack, an attacker may create a fake or modified website that resembles a legitimate service and attempt to convince the victim to provide information such as usernames or passwords.
The main weakness targeted by phishing is usually **human trust and awareness**, rather than a technical vulnerability in the operating system.

## 4. SEToolkit Setup
SEToolkit was started on Kali Linux using:
```bash
sudo setoolkit
```
The local Kali IP address was configured as:
```text
192.168.1.5
```

## 5. Web Template Selection
SEToolkit provides predefined templates that can be used to demonstrate how phishing pages may imitate familiar web services.
For this controlled demonstration, the **Google web template** was selected.
The template was hosted by SEToolkit on the Kali system.
The activity was restricted to the local laboratory environment.

## 6. Phishing Simulation
The simulated page was accessed through the Kali laboratory IP address:
```text
http://192.168.1.5
```
The purpose of displaying the page was to demonstrate how a deceptive login page can appear convincing to an unsuspecting user.
No real username or password was entered during the demonstration.

## 7. Phishing Indicators
The simulation demonstrates several indicators that users should check before entering sensitive information.
### 7.1 Suspicious URL
Users should carefully inspect the domain name and URL before entering credentials.
### 7.2 Unexpected Login Request
An unexpected request to log in should be treated with caution.
### 7.3 Requests for Sensitive Information
Users should not provide passwords or other sensitive information unless the website and request have been verified.
### 7.4 Lack of Trusted Domain Verification
A page that visually resembles a legitimate service does not necessarily belong to that service.
### 7.5 Social Engineering Techniques
Attackers may use urgency, familiarity, fear, or authority to convince users to act without verification.

## 8. Security Awareness and Prevention
Users can reduce the risk of phishing attacks by following these practices:
* Verify the website URL before entering credentials.
* Avoid clicking suspicious links in emails or messages.
* Do not provide passwords in response to unexpected requests.
* Check the sender of suspicious messages.
* Use multi-factor authentication (MFA).
* Report suspected phishing attempts.
* Verify unusual requests through an independent communication channel.
* Keep browsers and security software updated.

## 9. Ethical Considerations
This activity was conducted strictly as a controlled cybersecurity simulation.
The following precautions were followed:
* The simulation was performed inside a controlled laboratory environment.
* The local Kali IP address was used.
* No phishing message was sent to real users.
* No real credentials were used.
* No real accounts were targeted.
* The activity was performed for educational and security-awareness purposes only.

## 10. Conclusion
The social engineering exercise demonstrated how phishing pages can be used to deceive users and why security awareness is an important part of cybersecurity.
The exercise also showed that users should not rely only on the visual appearance of a website. Checking the URL, verifying the source of the request, avoiding suspicious links, and using multi-factor authentication can significantly reduce the risk of phishing-related compromise.
This simulation provided practical exposure to social engineering concepts while maintaining a controlled and ethical testing environment.
