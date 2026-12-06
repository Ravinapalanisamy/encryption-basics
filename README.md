Understand Encryption Basics

Objective

To understand AES encryption, decryption and RSA digital signatures using OpenSSL in Kali Linux.

What I Did

1. Created a test text file.
2. Encrypted the file using AES-256-CBC.
3. Decrypted the encrypted file.
4. Compared the original and decrypted files.
5. Generated an RSA private and public key pair.
6. Signed the original file using SHA-256.
7. Verified the digital signature successfully.

Commands Used

- "mkdir encryption-task" – Creates a task folder.
- "cd encryption-task" – Opens the folder.
- "echo" – Creates a test file.
- "cat" – Displays file contents.
- "openssl enc" – Encrypts a file.
- "openssl enc -d" – Decrypts a file.
- "cmp" – Compares two files.
- "echo $?" – Displays the previous command's exit status.
- "openssl genpkey" – Generates an RSA private key.
- "openssl pkey -pubout" – Extracts the public key.
- "openssl dgst -sha256 -sign" – Signs a file.
- "openssl dgst -sha256 -verify" – Verifies a signature.
- "ls -l" – Lists files.

How to See the Results

- Open "secret.txt" to see the original text.
- Open "decrypted.txt" to see the decrypted text.
- Compare both files to confirm they match.
- Run the signature verification command to see "Verified OK".

What I Learned

I learned the basics of AES encryption and decryption, RSA key generation, digital signatures and signature verification using OpenSSL.

Environment

Oracle VirtualBox – Kali Linux.

Note: The private key is kept locally and is not uploaded.
