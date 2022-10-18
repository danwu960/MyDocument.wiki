Linux server:

https://www.ssh.com/academy/ssh/keygen

https://www.ssh.com/academy/ssh/public-key-authentication

Change the configuration of ssh on the server:
go to **/etc/ssh/sshd_config**

On the srver side: restart the ssh server
**sudo systemctl restart ssh**

Access right to .ssh and keys
* .ssh directory: 700 (drwx------)
* public key (.pub file): 644 (-rw-r--r--) /600 (-rw-------)
* private key (id_rsa): 600 (-rw-------)

#Generate self-signed certificate
 - https://stackoverflow.com/questions/10175812/how-to-generate-a-self-signed-ssl-certificate-using-openssl


#use ssh map to the browser of the remote server
- ssh -L 8080:localhost:[port] [user]\@[server]