# Password Attacks

## 1. Objective
The objective of this task was to understand password-attack techniques in a controlled penetration-testing laboratory environment.
The activities included:
* Testing password-based authentication in a controlled environment.
* Using John the Ripper for password-hash cracking.
* Understanding the security risks associated with weak passwords and exposed password hashes.
* Identifying appropriate security mitigations.
All testing was performed against the intentionally vulnerable Metasploitable2 laboratory environment.

## 2. Lab Environment
Component         Details               
Attacker Machine  Kali Linux            
Target Machine    Metasploitable2       
Kali IP           `192.168.1.5`         
Target IP         `192.168.1.4`         
Tools             Nmap, John the Ripper 

---

## 3. SSH Service Verification

The SSH service on the Metasploitable2 target was verified before performing authentication testing.
```bash
nmap -p 22 192.168.1.4
```
The scan confirmed that TCP port 22 was open and running the SSH service.

## 4. Controlled Password Wordlist
A small password wordlist was created for the laboratory demonstration.
Example entries included commonly used test passwords such as:
```text
password
123456
msfadmin
admin
root
```
The wordlist was used only within the controlled laboratory environment.

## 5. SSH Access Verification
SSH access to the Metasploitable2 laboratory system was verified using the test account.
After authentication, the system identity was verified using:
```bash
whoami
hostname
```
The results confirmed the authenticated user and target system.

## 6. John the Ripper
John the Ripper was used to demonstrate offline password-hash cracking.
The installed version and build information were verified using:
```bash
john --list=build-info
```
The installed version was:
```text
John the Ripper 1.9.0-jumbo-1
```

## 7. Controlled Hash-Cracking Demonstration
A controlled MD5 password hash was used to demonstrate the password-cracking process.
A small wordlist containing test password candidates was created for the demonstration.
The cracking process was performed using:
```bash
john --format=raw-md5 --wordlist=john_wordlist.txt john_test.txt
```
John successfully recovered the test password from the supplied hash.
The process completed successfully with the following result:
```text
1g ... DONE
```

## 8. Verification of Cracked Password
The recovered password was verified using John's `--show` option:
```bash
john --show --format=raw-md5 john_test.txt
```
This confirmed that the password hash had been successfully cracked.

## 9. Security Observations
The exercise demonstrated that weak passwords can be vulnerable to password-guessing and offline password-cracking techniques.
If an attacker obtains password hashes, they may attempt to recover the original passwords using wordlists, dictionaries, and other cracking techniques.
The use of predictable passwords increases the likelihood of successful password recovery.

## 10. Mitigations
The following measures can reduce password-related security risks:
1. Use strong and unique passwords.
2. Avoid common and predictable passwords.
3. Use secure password-hashing algorithms designed for password storage.
4. Implement account lockout or rate limiting.
5. Monitor authentication attempts and security logs.
6. Protect password-hash storage from unauthorized access.
7. Keep operating systems and authentication services updated.
8. Prefer secure authentication mechanisms such as SSH key-based authentication where appropriate.

## 11. Conclusion
The password-attack exercise provided practical experience with authentication testing and offline password-hash cracking.
John the Ripper was successfully used in a controlled laboratory demonstration to recover a test password from an MD5 hash using a small wordlist.
The exercise demonstrated the importance of strong passwords, secure password storage, proper authentication controls, and regular system updates in protecting systems from password-based attacks.
