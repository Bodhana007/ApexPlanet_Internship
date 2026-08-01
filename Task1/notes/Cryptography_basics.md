1. Symmetric vs Asymmetric Encryption

Encryption is the process of converting readable data (plaintext) into an unreadable format (ciphertext) to protect information.

->Symmetric Encryption
•Uses one key for both encryption and decryption.
•Faster than asymmetric encryption.
•Suitable for encrypting large amounts of data.

Examples:
AES (Advanced Encryption Standard)
DES
3DES

Advantages
•Fast
•Efficient
•Less computational power

Disadvantages
•Securely sharing the key is difficult.

->Asymmetric Encryption
Uses two keys:
•Public Key – Used for encryption.
•Private Key – Used for decryption.
•More secure but slower than symmetric encryption.

Examples:
RSA
ECC

Advantages
•No need to share the private key.
•Provides authentication and digital signatures.

Disadvantages
•Slower than symmetric encryption.

Symmetric        vs           Asymmetric
Symmetric	                  Asymmetric
One key	                      Two keys (Public & Private)
Faster	                      Slower
Less secure for key sharing	  More secure
Used for large data	          Used for key exchange & digital signatures
2. Hashing (MD5 & SHA-256)

•Hashing converts data into a fixed-length value called a hash.
•Hashing is one-way (cannot be reversed).
•Used to verify data integrity and store passwords securely.

->MD5 (Message Digest 5)
•Produces a 128-bit hash.
•Very fast.
•No longer considered secure because collisions can occur.

Example Hash
hello
→ 5d41402abc4b2a76b9719d911017c592

->SHA-256 (Secure Hash Algorithm 256)
•Produces a 256-bit hash.
•Much more secure than MD5.
•Widely used in cybersecurity and blockchain.

Example Hash
hello
→ 2cf24dba5fb0a30e26e83b2ac5...

3. Digital Certificates & SSL/TLS
->Digital Certificate
An electronic document used to verify the identity of a website or organization.
Issued by a Certificate Authority (CA).
Contains:
•Website/Organization name
•Public key
•Expiry date
•Digital signature
Example: HTTPS websites use digital certificates.

->SSL (Secure Sockets Layer)
•Older protocol used to secure communication.
•Now considered outdated.

->TLS (Transport Layer Security)
•Modern replacement for SSL.
•Encrypts communication between a client and server.
•Protects against eavesdropping and data tampering.
Example:
When you visit:
https://www.google.com
your browser uses TLS to establish a secure connection.

->SSL/TLS Benefits
•Encrypts transmitted data.
•Authenticates websites.
•Protects passwords and payment information.
•Prevents man-in-the-middle attacks.