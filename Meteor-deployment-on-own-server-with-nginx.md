detailed instructions can be found here - https://www.digitalocean.com/community/tutorials/how-to-deploy-a-meteor-js-application-on-ubuntu-14-04-with-nginx

notes for our pondymap.org server:
replace newproject with the name of your actual project

clone your repository to 
/home/pondy/newproject

copy /etc/init/pondy.conf to /etc/init/newproject.conf

edit /etc/init/newproject.conf and specify a port for your application to run on. also change the path below to point to /home/pondy/newproject (replacing /home/pondy/pondy-heritage-web/). make changes to your METEOR_SETTINGS as required.

copy /etc/nginx/sites-available/pondy to /etc/nginx/sites-available/newproject

edit /etc/nginx/sites-available/newproject to put the correct server_name (line: 17) and the correct port in the proxy_pass line (line: 20). the port is the same one specified in /etc/init/newproject.conf 

now run
$ sudo ln -s /etc/nginx/sites-enabled/newproject /etc/nginx/sites-available/newproject 
$ sudo start newproject
$ sudo service nginx reload

your new meteor site should be visible at the server_name specified in the /etc/nginx/sites-available/newproject (line: 17)