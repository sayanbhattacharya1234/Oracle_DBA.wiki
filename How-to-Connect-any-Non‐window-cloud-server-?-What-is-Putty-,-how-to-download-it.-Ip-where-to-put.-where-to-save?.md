#To connect to a non-Windows cloud server (typically running a Linux/Unix variant), the primary method is using Secure Shell (SSH)
# 1. Before attempting to connect, ensure you have:
## The server's public IP address or hostname.
## A valid username (e.g., root, ubuntu, ec2-user, etc.).
## Authentication credentials: either a password or an SSH key pair (key-based authentication is more secure and recommended).
## Ensured that port 22 (the default SSH port) is open in the server's firewall/security group settings. 
# 2.Connection Methods
## For Windows (using an SSH client like PuTTY):
## 1.Download and open the PuTTY client.
## 2.In the Session category, enter the server's Public IP address in the Host Name (or IP address) field. The Port should be 22 (or your custom port) and the Connection type should be SSH.
## 3.(Optional but recommended for key authentication): In the left-hand menu, navigate to Connection > SSH > Auth > Credentials. Click Browse and select your private key file (often a .ppk file converted from a .pem file using PuTTYgen).
## 4.Click Open to start the connection. You will be prompted for your username and password/passphrase. 

# PUTTY
## putty is nothing but a light weight software which will helps us to connect any non-window server or computer to our computer.
# Download process of putty
## 1. open drowser and type "Download putty for windows" and click on 1st link
<img width="1134" height="346" alt="image" src="https://github.com/user-attachments/assets/cb5b76f3-185b-4249-b814-ca6a6137f575" />

## 2. then download it
## 3. Putty software interface
<img width="587" height="529" alt="image" src="https://github.com/user-attachments/assets/daa1a357-03df-45de-8094-c108cd42156d" />

## 4. Put the public IP in "Host Name ( Ip Adress)" section and named it, save it then Open it
<img width="591" height="500" alt="image" src="https://github.com/user-attachments/assets/296e682b-5dcd-4b1c-8941-7b22fcb51c4d" />

## 5. after that a security Alert pop will be there accept it.
<img width="402" height="300" alt="image" src="https://github.com/user-attachments/assets/22541b66-45e3-4d50-8799-ca78253cdeef" />

## 5. Putty Window page is like this
<img width="1919" height="787" alt="image" src="https://github.com/user-attachments/assets/375720bf-c801-448b-8e68-36e373047137" />

 
