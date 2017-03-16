
murali@ubuntu:~$ sudo service mongodb status
mongodb stop/waiting
murali@ubuntu:~$ sudo service mongodb start

murali@ubuntu:~$ sudo service nginx status
 * nginx is running
murali@ubuntu:~$ sudo netstat -plutn
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      1105/nginx
tcp        0      0 127.0.0.1:28017         0.0.0.0:*               LISTEN      3051/mongod
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      947/sshd
tcp        0      0 127.0.0.1:27017         0.0.0.0:*               LISTEN      3051/mongod
tcp        0      0 127.0.0.1:3306          0.0.0.0:*               LISTEN      1054/mysqld
tcp6       0      0 :::80                   :::*                    LISTEN      1105/nginx
tcp6       0      0 :::22                   :::*                    LISTEN      947/sshd
murali@ubuntu:~$

