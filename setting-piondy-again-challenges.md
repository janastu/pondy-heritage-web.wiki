# FIRST STEP INSTALL NGINX - is easy 

apt-get install nginx

create this file :
/etc/nginx/sites-available/pondy


http://196.12.53.138/
` this is a success ;`
`Welcome to nginx!`

`If you see this page, the nginx web server is successfully installed and working. Further configuration is required.`

`For online documentation and support please refer to nginx.org.`
`Commercial support is available at nginx.com.`

`**Thank you for using nginx**`

# install mongodb

Step Two — Setting Up a MongoDB Database
`We will install MongoDB from the regular Ubuntu repository. The standard configuration should be fine. There is no authentication required to connect to the database, but connections are only possible from localhost. This means that no external connections are possible, and thus the database is safe, as long as we don't have untrusted users with SSH access to the system.`

`Install the MongoDB server package:`

`apt-get install mongodb-server`
`This is everything we need to do to get MongoDB running. To be sure that access from external hosts is not possible, we execute the following to be sure that MongoDB is bound to 127.0.0.1. Check with this command:`

`netstat -ln | grep -E '27017|28017'`


# CREATE NEW USER BY CALLING ADD USER
urali@ubuntu:/etc/nginx/sites-enabled$ sudo adduser pondy
Adding user `pondy' ...
Adding new group `pondy' (1002) ...
Adding new user `pondy' (1002) with group `pondy' ...
Creating home directory `/home/pondy' ...
Copying files from `/etc/skel' ...
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
Changing the user information for pondy
Enter the new value, or press ENTER for the default
        Full Name []: pondy
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n] Y
murali@ubuntu:/etc/nginx/sites-enabled$ cd /home/pondy
murali@ubuntu:/home/pondy$ ls
murali@ubuntu:/home/pondy$ sudo su ponduy
No passwd entry for user 'ponduy'
murali@ubuntu:/home/pondy$ sudo su pondy
pondy@ubuntu:~$ ls
pondy@ubuntu:~$ pwd
/home/pondy
pondy@ubuntu:~$

# PULL METEOR CODE TO /home/pondy and build meteor

