* **Setting enable password**
The code for setting a password for privelidged mode is as follows:
Enable Password _password_
This password on its own however can be seen in the show running config which is a no no. To fix this we want to encrypt it:
enable secret _password_
This is not enough encryption. Now we want to encrypt all of the passwords with a hard to bvreak format:
service password-encryption
* **Setting a username for remote logins:**
Username _username_ priviledge 15 password 0 _password_
* **Enabling SSH access on a switch:**
1. crypto key generate rsa
2. ip authentication-retries 3
3. ssh time-out 120
* **Configuring LINE and CONSOLE access**
* **How to show MAC table**