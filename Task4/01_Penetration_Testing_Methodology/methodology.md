# Penetration Testing Methodology

## 1. Introduction
Penetration testing is a controlled security testing process used to identify and evaluate vulnerabilities in computer systems, networks, and applications. It helps organizations understand potential security risks and improve their defensive mechanisms.
This activity was performed as part of the ApexPlanet Software Pvt. Ltd. Cybersecurity Internship in an authorized laboratory environment.

## 2. Objective
The objective of this activity is to understand the standard penetration testing workflow and document the different phases involved in identifying, exploiting, and reporting security vulnerabilities responsibly.

## 3. Lab Environment
The practical activities were conducted using an isolated virtual laboratory environment.

Component         Details              
Attacker Machine  Kali Linux          
Target Machine    Metasploitable2     
Kali Linux IP     192.168.1.5         
Target IP         192.168.1.4         
Network Type      Virtual Lab Network 

Network connectivity between both machines was verified successfully using the ICMP ping command.

## 4. Penetration Testing Phases
### Phase 1: Reconnaissance
Reconnaissance is the information-gathering phase of penetration testing. The tester collects information about the target system, network, services, and possible attack surfaces.
Activities may include:
* Identifying the target IP address.
* Understanding the network environment.
* Collecting publicly available information where authorized.
### Phase 2: Scanning
Scanning is performed to identify open ports, running services, operating systems, and potential vulnerabilities.
Common tools include:
* Nmap
* Nessus
* OpenVAS
The results of scanning help determine which services require further security assessment.
### Phase 3: Exploitation
In this phase, identified vulnerabilities are tested in a controlled and authorized environment to determine whether unauthorized access is possible.
For this internship task, Metasploitable2 is used as the vulnerable target system for exploitation demonstrations.
### Phase 4: Post-Exploitation
Post-exploitation involves assessing the impact of successful access within the authorized laboratory environment.
Activities may include:
* Verifying system information.
* Identifying accessible resources.
* Understanding potential security impact.
All post-exploitation activities must remain within the approved testing scope.
### Phase 5: Reporting
The final phase involves documenting the testing process, identified vulnerabilities, evidence, impact, and recommended mitigation measures.
A proper penetration testing report should include:
* Vulnerability details.
* Testing methodology.
* Screenshots and evidence.
* Risk assessment.
* Recommended security controls.
## 5. Ethical Considerations
Penetration testing must only be performed with proper authorization and within a defined scope. Unauthorized scanning, exploitation, or access to systems is illegal and unethical.
All activities documented in this repository were performed in an authorized educational laboratory environment.
## 6. Conclusion
The penetration testing methodology provides a structured approach for identifying and evaluating security vulnerabilities. Following the phases of reconnaissance, scanning, exploitation, post-exploitation, and reporting helps security professionals conduct assessments systematically and responsibly.
