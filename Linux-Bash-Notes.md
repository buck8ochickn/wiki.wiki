#code snipits 

###template 
~~~bash
fill me
~~~


###add the date in terminal to file names
~~~bash
$ touch "foo.backup.$(date +%F_%R)"
~~~

###copy over your ssh key
~~~bash
ssh-copy-id -i ~/.ssh/mykey user@host
# my key is most likely your id_rsa file
~~~
This logs into the server host, and copies keys to the server, and configures them to grant access by adding them to the authorized_keys file. The copying may ask for a password or other authentication for the server.

[https://www.ssh.com/ssh/copy-id](https://www.ssh.com/ssh/copy-id)

###ignore ssh key
~~~bash
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no example.com
~~~bash