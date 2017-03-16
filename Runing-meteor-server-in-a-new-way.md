
DESKTOP@Work MINGW32 /e/cloudbeesrepo (master)
$ ssh murali@196.12.53.138
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-85-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Thu Mar 16 18:03:22 IST 2017

  System load:  0.01               Processes:              91
  Usage of /:   30.3% of 92.06GB   Users logged in:        1
  Memory usage: 16%                IP address for eth0:    10.4.12.224
  Swap usage:   0%                 IP address for docker0: 172.17.42.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

190 packages can be updated.
118 updates are security updates.

New release '16.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Last login: Thu Mar 16 18:03:22 2017 from 122.166.208.140
murali@ubuntu:~$ cd /etc/init
murali@ubuntu:/etc/init$ ls
acpid.conf                   mtab.sh.conf
apport.conf                  mysql.conf
asha3190.conf                networking.conf
atd.conf                     network-interface.conf
bangalorecycleday.conf       network-interface-container.conf
bootmisc.sh.conf             network-interface-security.conf
cgroup-lite.conf             passwd.conf
checkfs.sh.conf              plymouth.conf
checkroot-bootclean.sh.conf  plymouth-log.conf
checkroot.sh.conf            plymouth-ready.conf
console.conf                 plymouth-shutdown.conf
console-font.conf            plymouth-splash.conf
console-setup.conf           plymouth-stop.conf
container-detect.conf        plymouth-upstart-bridge.conf
control-alt-delete.conf      pondy.conf
cron.conf                    procps.conf
dbus.conf                    rc.conf
dmesg.conf                   rcS.conf
docker.conf                  rc-sysinit.conf
failsafe.conf                resolvconf.conf
flush-early-job-log.conf     rsyslog.conf
friendly-recovery.conf       setvtrgb.conf
hostname.conf                shutdown.conf
hwclock.conf                 ssh.conf
hwclock-save.conf            startpar-bridge.conf
iitdbicycle.conf             systemd-logind.conf
irqbalance.conf              tomcat.conf
kaveri.conf                  tomcat.conf.save
kmod.conf                    tty1.conf
mongodb.conf                 tty2.conf
mongod.conf                  tty3.conf
mountall-bootclean.sh.conf   tty4.conf
mountall.conf                tty5.conf
mountall-net.conf            tty6.conf
mountall-reboot.conf         udev.conf
mountall.sh.conf             udev-fallback-graphics.conf
mountall-shell.conf          udev-finish.conf
mountdevsubfs.sh.conf        udevmonitor.conf
mounted-debugfs.conf         udevtrigger.conf
mounted-dev.conf             ufw.conf
mounted-proc.conf            upstart-file-bridge.conf
mounted-run.conf             upstart-socket-bridge.conf
mounted-tmp.conf             upstart-udev-bridge.conf
mounted-var.conf             ureadahead.conf
mountkernfs.sh.conf          ureadahead-other.conf
mountnfs-bootclean.sh.conf   wait-for-state.conf
mountnfs.sh.conf
murali@ubuntu:/etc/init$ cd /etc/nginx/
murali@ubuntu:/etc/nginx$ ls
conf.d          mime.types           nginx.conf       sites-enabled
fastcgi_params  naxsi_core.rules     proxy_params     uwsgi_params
koi-utf         naxsi.rules          scgi_params      win-utf
koi-win         naxsi-ui.conf.1.4.1  sites-available
murali@ubuntu:/etc/nginx$ cd sites-available/
murali@ubuntu:/etc/nginx/sites-available$ ls
]  asha3190  default  iitdbicycle  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-available$ vi default
murali@ubuntu:/etc/nginx/sites-available$ ls
]  asha3190  default  iitdbicycle  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-available$ ls -al
total 32
drwxr-xr-x 2 root root 4096 Jan 10 18:33 .
drwxr-xr-x 5 root root 4096 Dec 13 21:28 ..
-rw-r--r-- 1 root root 3960 Dec 13 21:22 ]
-rw-r--r-- 1 root root 3950 Dec 31 15:21 asha3190
-rw-r--r-- 1 root root 2593 Mar  5  2014 default
-rw-r--r-- 1 root root 3956 Jan 10 18:33 iitdbicycle
-rw-r--r-- 1 root root 3946 Apr 28  2016 kaveri
-rw-r--r-- 1 root root 3920 Apr 28  2016 pondy
murali@ubuntu:/etc/nginx/sites-available$ vi ]
murali@ubuntu:/etc/nginx/sites-available$ mv ] livinglightly
mv: cannot move ‘]’ to ‘livinglightly’: Permission denied
murali@ubuntu:/etc/nginx/sites-available$ sudo mv ] livinglightly
murali@ubuntu:/etc/nginx/sites-available$ ls
asha3190  default  iitdbicycle  kaveri  livinglightly  pondy
murali@ubuntu:/etc/nginx/sites-available$ vi default
murali@ubuntu:/etc/nginx/sites-available$ vi default
murali@ubuntu:/etc/nginx/sites-available$ cd /usr/share/nginx/
murali@ubuntu:/usr/share/nginx$ ls
html
murali@ubuntu:/usr/share/nginx$ cd html/
murali@ubuntu:/usr/share/nginx/html$ ls
50x.html  index.html
murali@ubuntu:/usr/share/nginx/html$ vi 50x.html
murali@ubuntu:/usr/share/nginx/html$ vi index.html
murali@ubuntu:/usr/share/nginx/html$ cd /etc/nginx/sites-enabled/
murali@ubuntu:/etc/nginx/sites-enabled$ ls
asha3190  iitdbicycle  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-enabled$ cd ..
murali@ubuntu:/etc/nginx$ cd sites-available/
murali@ubuntu:/etc/nginx/sites-available$ ls
asha3190  default  iitdbicycle  kaveri  livinglightly  pondy
murali@ubuntu:/etc/nginx/sites-available$ ls -l
total 24
-rw-r--r-- 1 root root 3950 Dec 31 15:21 asha3190
-rw-r--r-- 1 root root 2593 Mar  5  2014 default
-rw-r--r-- 1 root root 3956 Jan 10 18:33 iitdbicycle
-rw-r--r-- 1 root root 3946 Apr 28  2016 kaveri
-rw-r--r-- 1 root root 3960 Dec 13 21:22 livinglightly
-rw-r--r-- 1 root root 3920 Apr 28  2016 pondy
murali@ubuntu:/etc/nginx/sites-available$ cd -
/etc/nginx
murali@ubuntu:/etc/nginx$ ls -l
total 64
drwxr-xr-x 2 root root 4096 Feb  3  2016 conf.d
-rw-r--r-- 1 root root  911 Mar  5  2014 fastcgi_params
-rw-r--r-- 1 root root 2258 Mar  5  2014 koi-utf
-rw-r--r-- 1 root root 1805 Mar  5  2014 koi-win
-rw-r--r-- 1 root root 2085 Mar  5  2014 mime.types
-rw-r--r-- 1 root root 5287 Mar  5  2014 naxsi_core.rules
-rw-r--r-- 1 root root  287 Mar  5  2014 naxsi.rules
-rw-r--r-- 1 root root  222 Mar  5  2014 naxsi-ui.conf.1.4.1
-rw-r--r-- 1 root root 1601 Mar  5  2014 nginx.conf
-rw-r--r-- 1 root root  180 Mar  5  2014 proxy_params
-rw-r--r-- 1 root root  465 Mar  5  2014 scgi_params
drwxr-xr-x 2 root root 4096 Mar 16 18:22 sites-available
drwxr-xr-x 2 root root 4096 Jan 10 18:34 sites-enabled
-rw-r--r-- 1 root root  532 Mar  5  2014 uwsgi_params
-rw-r--r-- 1 root root 3071 Mar  5  2014 win-utf
murali@ubuntu:/etc/nginx$ cd sites-enabled/
murali@ubuntu:/etc/nginx/sites-enabled$ ls
asha3190  iitdbicycle  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-enabled$ ls -l
total 8
-rw-r--r-- 1 root root 3928 Dec 31 15:20 asha3190
-rw-r--r-- 1 root root 3931 Jan 10 18:34 iitdbicycle
lrwxrwxrwx 1 root root   33 Apr 28  2016 kaveri -> /etc/nginx/sites-available/ka                                                       veri
lrwxrwxrwx 1 root root   32 Apr 11  2016 pondy -> /etc/nginx/sites-available/pon                                                       dy
murali@ubuntu:/etc/nginx/sites-enabled$ diff asha3190 ../sites-available/asha319                                                       0
1c1
< #server_tokens off; # for security-by-obscurity: stop displaying nginx version
---
> server_tokens off; # for security-by-obscurity: stop displaying nginx version
11,12c11,12
<     listen 80; # if this is not a default server, remove "default_server"
<     #listen [::]:80 ipv6only=on;
---
>     listen 80 ; # if this is not a default server, remove "default_server"
>     listen [::]:80  ipv6only=on;
17c17
<     server_name asha3190.openrun.net; # the domain on which we want to host th                                                       e application. Since we set "default_server" previously, nginx will answer all h                                                       osts anyway.
---
>     server_name asha3190.openrun.net asha3190.pondymap.org; # the domain on wh                                                       ich we want to host the application. Since we set "default_server" previously, n                                                       ginx will answer all hosts anyway.
murali@ubuntu:/etc/nginx/sites-enabled$ diff iitdbicycle ../sites-available/iitdbicycle
1c1
< #server_tokens off; # for security-by-obscurity: stop displaying nginx version
---
> server_tokens off; # for security-by-obscurity: stop displaying nginx version
11,12c11,12
<     listen 80; # if this is not a default server, remove "default_server"
<     #listen [::]:80 ipv6only=on;
---
>     listen 80 ; # if this is not a default server, remove "default_server"
>     listen [::]:80  ipv6only=on;
17c17
<     server_name iitdbicycle.openrun.net; # the domain on which we want to host the application. Since we set "default_server" previously, nginx will answer all hosts anyway.
---
>     server_name iitdbicycle.openrun.net iitdbicycle.pondymap.org; # the domain on which we want to host the application. Since we set "default_server" previously, nginx will answer all hosts anyway.
murali@ubuntu:/etc/nginx/sites-enabled$ cp iitdbicycle ../sites-available/iitdbicycle
cp: cannot create regular file ‘../sites-available/iitdbicycle’: Permission denied
murali@ubuntu:/etc/nginx/sites-enabled$ sudo cp iitdbicycle ../sites-available/iitdbicycle
murali@ubuntu:/etc/nginx/sites-enabled$ sudo cp asha3190 ../sites-available/asha3190
murali@ubuntu:/etc/nginx/sites-enabled$ rm *
rm: remove write-protected regular file ‘asha3190’? ^C
murali@ubuntu:/etc/nginx/sites-enabled$ pwd
/etc/nginx/sites-enabled
murali@ubuntu:/etc/nginx/sites-enabled$ rm *
rm: remove write-protected regular file ‘asha3190’? y
rm: cannot remove ‘asha3190’: Permission denied
rm: remove write-protected regular file ‘iitdbicycle’? y
rm: cannot remove ‘iitdbicycle’: Permission denied
rm: cannot remove ‘kaveri’: Permission denied
rm: cannot remove ‘pondy’: Permission denied
murali@ubuntu:/etc/nginx/sites-enabled$ sudo rm *
murali@ubuntu:/etc/nginx/sites-enabled$ sudo service nginx restart
 * Restarting nginx nginx                                                                                                       [ OK ]
murali@ubuntu:/etc/nginx/sites-enabled$ sudo ln -s ../sites-available/default .
murali@ubuntu:/etc/nginx/sites-enabled$ sudo service nginx restart
 * Restarting nginx nginx                                                                                                       [ OK ]
murali@ubuntu:/etc/nginx/sites-enabled$ sudo ln -s ../sites-available/pondy .
murali@ubuntu:/etc/nginx/sites-enabled$ sudo service nginx restart
 * Restarting nginx nginx                                                                                                       [ OK ]
murali@ubuntu:/etc/nginx/sites-enabled$ ls
default  pondy
murali@ubuntu:/etc/nginx/sites-enabled$ cp pondy pondy1
cp: cannot create regular file ‘pondy1’: Permission denied
murali@ubuntu:/etc/nginx/sites-enabled$ sudo cp pondy pondy1
murali@ubuntu:/etc/nginx/sites-enabled$ sudo rm pondy
murali@ubuntu:/etc/nginx/sites-enabled$ ls
default  pondy1
murali@ubuntu:/etc/nginx/sites-enabled$ sudo vi pondy1
murali@ubuntu:/etc/nginx/sites-enabled$ cd  /home/pondy/pondy-deploy-zip/bundle/
murali@ubuntu:/home/pondy/pondy-deploy-zip/bundle$ ls
main.js  programs  README  server  star.json
murali@ubuntu:/home/pondy/pondy-deploy-zip/bundle$ vi main.js
murali@ubuntu:/home/pondy/pondy-deploy-zip/bundle$ node main.js
/home/pondy/pondy-deploy-zip/bundle/programs/server/node_modules/fibers/future.js:280
                                                throw(ex);
                                                ^

Error: MONGO_URL must be set in environment
    at Object.<anonymous> (packages/mongo/remote_collection_driver.js:36:11)
    at Object.defaultRemoteCollectionDriver (packages/underscore/underscore.js:750:1)
    at new Mongo.Collection (packages/mongo/collection.js:102:40)
    at app/lib/common.js:1:-11
    at app/lib/common.js:20:4
    at /home/pondy/pondy-deploy-zip/bundle/programs/server/boot.js:283:10
    at Array.forEach (native)
    at Function._.each._.forEach (/home/pondy/pondy-deploy-zip/bundle/programs/server/node_modules/underscore/underscore.js:79:11)
    at /home/pondy/pondy-deploy-zip/bundle/programs/server/boot.js:133:5
murali@ubuntu:/home/pondy/pondy-deploy-zip/bundle$ sudo netstat -nlp|grep 8080
tcp6       0      0 :::8080                 :::*                    LISTEN      3437/java
murali@ubuntu:/home/pondy/pondy-deploy-zip/bundle$ sudo su pondy
**FIRST TRY THIS - if everything is fine ;**
1. _pondy@ubuntu:~/pondy-heritage-back$ meteor --settings settings.json --port 8085_
^C
pondy@ubuntu:~/pondy-heritage-back$ meteor --settings settings.json --port 8085 --production
[[[[[ ~/pondy-heritage-back ]]]]]

=> Started proxy.
=> Started MongoDB.
=> Meteor 1.4.3.1 is available. Update this project with 'meteor update'.
=> Started your app.

=> App running at: http://localhost:8085/

**USE NOHUP**
2. pondy@ubuntu:~/pondy-heritage-back$ nohup meteor --settings settings.json --port 8085 --production &
[1] 4598

