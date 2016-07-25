Welcome to the pondy-heritage-web wiki!

How to build and deploy on the web?


First we need to edit the pondy.conf located in /etc/init/pondy.conf
###############################
 sudo vi /etc/init/pondy.conf
 
description "Meteor.js (NodeJS) application"
author "Daniel Speichert <daniel@speichert.pro>"

# When to start the service
start on started mongodb and runlevel [2345]

# When to stop the service
stop on shutdown

# Automatically restart process if crashed
respawn
respawn limit 10 5

# we don't use buil-in log because we use a script below
# console log

# drop root proviliges and switch to mymetorapp user
setuid pondy
setgid pondy

script
    export PATH=/opt/local/bin:/opt/local/sbin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    export NODE_PATH=/usr/lib/nodejs:/usr/lib/node_modules:/usr/share/javascript
    # set to home directory of the user Meteor will be running as
    export PWD=/home/pondy
    export HOME=/home/pondy
    # leave as 127.0.0.1 for security
    export BIND_IP=127.0.0.1
    # the port nginx is proxying requests to
    export PORT=8085
    # this allows Meteor to figure out correct IP address of visitors
    export HTTP_FORWARDED_COUNT=1
    # MongoDB connection string using todos as database name
    export MONGO_URL=mongodb://localhost:27017/pondy
    # The domain name as configured previously as server_name in nginx
    export ROOT_URL=http://pondymap.org/
    # optional JSON config - the contents of file specified by passing "--settings" parameter to meteor command in development mode
    #export METEOR_SETTINGS='{ "settings": "settings.json" }'
    export METEOR_SETTINGS="\
{\
\
    \"contactForm\": {\
        \"emailTo\": \"bhanu@servelots.com\"\
        },\
    \"kadira\": {\
        \"appId\": \"rCPwr3YYdfqiNu427\",\
        \"appSecret\": \"d83f81f7-1d7a-49c1-8075-0f25bfc2be1b\"\
    },\
    \"public\": {\
        \"analyticsSettings\": {\
            \"Mixpanel\": {\
                \"token\":\"d9435c9b09ba82ba272d1847f9242228\",\
                \"people\": true\
            }\
        },\
\
        \"apis\": {\
            \"getApps\": \"http://196.12.53.138:8080/heritageweb/api/heritageAppsMob\",\
            \"login\": \"http://196.12.53.138:8080/heritageweb/api/authenticate\",\
            \"register\": \"http://196.12.53.138:8080/heritageweb/api/registerForMobile\",\
            \"getUser\": \"http://196.12.53.138:8080/heritageweb/api/users/\",\
            \"getGroupForUser\": \"http://196.12.53.138:8080/heritageweb/api/getUserGroups/user/\",\
            \"getFeatures\": \"http://196.12.53.138:8080/heritageweb/api/mapp\",\
            \"postFeature\": \"http://196.12.53.138:8080/heritageweb/api/createNewMediaHeritageForm2/\"\
        },\
        \"appConfig\": {\
            \"appId\": \"PondyMap\",\
            \"mapBoxToken\": \"pk.eyJ1IjoicGF1bG9ib3JnZXMiLCJhIjoicFQ1Sll5ZyJ9.alPGD574u3NOBi2iiIh--g\",\
            \"tileLayer\": \"mapbox.pirates\",\
            \"mapInitialView\": [11.972157926492702, 79.81773376464844]\
\
        }\
    }\
}\
"
    # this is optional: http://docs.meteor.com/#email
    # commented out will default to no email being sent
    # you must register with MailGun to have a username and password there
    # export MAIL_URL=smtp://postmaster@mymetorapp.net:password123@smtp.mailgun.org
    # alternatively install "apt-get install default-mta" and uncomment:
    # export MAIL_URL=smtp://localhost
    exec node /home/pondy/pondy-heritage-web/.meteor/local/build/main.js >> /home/pondy/pondy.log
end script

###############################
 sudo status pondy

 sudo vi /var/log/upstart/pondy.log

sudo tail /var/log/upstart/pondy.log
sudo rm /var/log/upstart/.pondy.log.swp


