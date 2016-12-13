
DESKTOP@Work MINGW32 /e/cloudbeesrepo (master)
$ ssh murali@196.12.53.138
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-85-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Mon Dec 12 19:34:35 IST 2016

  System load:  0.0                Processes:              92
  Usage of /:   25.6% of 92.06GB   Users logged in:        0
  Memory usage: 55%                IP address for eth0:    10.4.12.224
  Swap usage:   3%                 IP address for docker0: 172.17.42.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

151 packages can be updated.
102 updates are security updates.

Last login: Mon Dec 12 19:34:40 2016 from 122.166.208.140
murali@ubuntu:~$ vi /etc/init/pondy.conf
murali@ubuntu:~$ cd /etc/init
murali@ubuntu:/etc/init$ ls
acpid.conf                   mtab.sh.conf
apport.conf                  mysql.conf
atd.conf                     networking.conf
bangalorecycleday.conf       network-interface.conf
bangaloretreemap.conf        network-interface-container.conf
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
irqbalance.conf              systemd-logind.conf
kaveri.conf                  tomcat.conf
kmod.conf                    tomcat.conf.save
mongodb.conf                 tty1.conf
mongod.conf                  tty2.conf
mountall-bootclean.sh.conf   tty3.conf
mountall.conf                tty4.conf
mountall-net.conf            tty5.conf
mountall-reboot.conf         tty6.conf
mountall.sh.conf             udev.conf
mountall-shell.conf          udev-fallback-graphics.conf
mountdevsubfs.sh.conf        udev-finish.conf
mounted-debugfs.conf         udevmonitor.conf
mounted-dev.conf             udevtrigger.conf
mounted-proc.conf            ufw.conf
mounted-run.conf             upstart-file-bridge.conf
mounted-tmp.conf             upstart-socket-bridge.conf
mounted-var.conf             upstart-udev-bridge.conf
mountkernfs.sh.conf          ureadahead.conf
mountnfs-bootclean.sh.conf   ureadahead-other.conf
mountnfs.sh.conf             wait-for-state.conf
murali@ubuntu:/etc/init$ ls *tree*
bangaloretreemap.conf
murali@ubuntu:/etc/init$ vi bangaloretreemap.conf
murali@ubuntu:/etc/init$ cd /etc/nginx/
murali@ubuntu:/etc/nginx$ ls
conf.d          mime.types           nginx.conf       sites-enabled
fastcgi_params  naxsi_core.rules     proxy_params     uwsgi_params
koi-utf         naxsi.rules          scgi_params      win-utf
koi-win         naxsi-ui.conf.1.4.1  sites-available
murali@ubuntu:/etc/nginx$ cd sites-
-bash: cd: sites-: No such file or directory
murali@ubuntu:/etc/nginx$ cd sites-available/
murali@ubuntu:/etc/nginx/sites-available$ ls
bangalorecycleday  bangaloretreemap  default  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-available$ cd bangalorecycleday
-bash: cd: bangalorecycleday: Not a directory
murali@ubuntu:/etc/nginx/sites-available$ ls
bangalorecycleday  bangaloretreemap  default  kaveri  pondy
murali@ubuntu:/etc/nginx/sites-available$ cd pondy
-bash: cd: pondy: Not a directory
murali@ubuntu:/etc/nginx/sites-available$ ls -al
total 28
drwxr-xr-x 2 root root 4096 Sep 15 13:44 .
drwxr-xr-x 5 root root 4096 Apr  5  2016 ..
-rw-r--r-- 1 root root 3937 Sep  6 21:27 bangalorecycleday
-rw-r--r-- 1 root root 3936 Apr 28  2016 bangaloretreemap
-rw-r--r-- 1 root root 2593 Mar  5  2014 default
-rw-r--r-- 1 root root 3946 Apr 28  2016 kaveri
-rw-r--r-- 1 root root 3920 Apr 28  2016 pondy
murali@ubuntu:/etc/nginx/sites-available$ vi pondy
murali@ubuntu:/etc/nginx/sites-available$ vi pondy
murali@ubuntu:/etc/nginx/sites-available$ vi kaveri
murali@ubuntu:/etc/nginx/sites-available$ cp kaveri  livinglightly
cp: cannot create regular file ‘livinglightly’: Permission denied
murali@ubuntu:/etc/nginx/sites-available$ sudo cp kaveri  livinglightly
murali@ubuntu:/etc/nginx/sites-available$ vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ sudo vi livinglightly
murali@ubuntu:/etc/nginx/sites-available$ ls
]  bangalorecycleday  bangaloretreemap  default  kaveri  livinglightly  pondy
murali@ubuntu:/etc/nginx/sites-available$ cd /etc/init
murali@ubuntu:/etc/init$ ls
acpid.conf                   mtab.sh.conf
apport.conf                  mysql.conf
atd.conf                     networking.conf
bangalorecycleday.conf       network-interface.conf
bangaloretreemap.conf        network-interface-container.conf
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
irqbalance.conf              systemd-logind.conf
kaveri.conf                  tomcat.conf
kmod.conf                    tomcat.conf.save
mongodb.conf                 tty1.conf
mongod.conf                  tty2.conf
mountall-bootclean.sh.conf   tty3.conf
mountall.conf                tty4.conf
mountall-net.conf            tty5.conf
mountall-reboot.conf         tty6.conf
mountall.sh.conf             udev.conf
mountall-shell.conf          udev-fallback-graphics.conf
mountdevsubfs.sh.conf        udev-finish.conf
mounted-debugfs.conf         udevmonitor.conf
mounted-dev.conf             udevtrigger.conf
mounted-proc.conf            ufw.conf
mounted-run.conf             upstart-file-bridge.conf
mounted-tmp.conf             upstart-socket-bridge.conf
mounted-var.conf             upstart-udev-bridge.conf
mountkernfs.sh.conf          ureadahead.conf
mountnfs-bootclean.sh.conf   ureadahead-other.conf
mountnfs.sh.conf             wait-for-state.conf
murali@ubuntu:/etc/init$ ls *ka*
kaveri.conf
murali@ubuntu:/etc/init$ cp kaveri.conf livinglightly.conf
cp: cannot create regular file ‘livinglightly.conf’: Permission denied
murali@ubuntu:/etc/init$ sudo cp kaveri.conf livinglightly.conf
murali@ubuntu:/etc/init$ ls
acpid.conf                   mtab.sh.conf
apport.conf                  mysql.conf
atd.conf                     networking.conf
bangalorecycleday.conf       network-interface.conf
bangaloretreemap.conf        network-interface-container.conf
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
irqbalance.conf              systemd-logind.conf
kaveri.conf                  tomcat.conf
kmod.conf                    tomcat.conf.save
livinglightly.conf           tty1.conf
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
murali@ubuntu:/etc/init$ vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ cd /etc/nginx/
murali@ubuntu:/etc/nginx$ ls
conf.d          mime.types           nginx.conf       sites-enabled
fastcgi_params  naxsi_core.rules     proxy_params     uwsgi_params
koi-utf         naxsi.rules          scgi_params      win-utf
koi-win         naxsi-ui.conf.1.4.1  sites-available
murali@ubuntu:/etc/nginx$ sudo start livinglightly
livinglightly start/running, process 17380
murali@ubuntu:/etc/nginx$ sudo status livinglightly
livinglightly stop/waiting
murali@ubuntu:/etc/nginx$ sudo tail /var/log/upstart/livinglightly.log
    at Function.Module._resolveFilename (module.js:440:15)
    at Function.Module._load (module.js:388:25)
    at Module.require (module.js:468:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (/home/pondy/kaveri-heritage-web/.meteor/local/build/p                                                       rograms/server/boot.js:1:75)
    at Module._compile (module.js:541:32)
    at Object.Module._extensions..js (module.js:550:10)
    at Module.load (module.js:458:32)
    at tryModuleLoad (module.js:417:12)
    at Function.Module._load (module.js:409:3)
murali@ubuntu:/etc/nginx$ sudo vi livinglightly.conf
murali@ubuntu:/etc/nginx$ pwd
/etc/nginx
murali@ubuntu:/etc/nginx$ cd /etc/init
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ vi pondy.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo cp pondy.conf livinglightly.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo vi livinglightly.conf
murali@ubuntu:/etc/init$ sudo restart nginx
restart: Unknown job: nginx
murali@ubuntu:/etc/init$ sudo service nginx restart
 * Restarting nginx nginx                                                                                                       [ OK ]
murali@ubuntu:/etc/init$ sudo start livinglightly
livinglightly start/running, process 17555
murali@ubuntu:/etc/init$ sudo status livinglightly
livinglightly start/running, process 17555
murali@ubuntu:/etc/init$
