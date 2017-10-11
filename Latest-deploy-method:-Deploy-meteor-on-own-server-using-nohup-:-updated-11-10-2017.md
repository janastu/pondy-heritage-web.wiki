## Step 1 — Setting Up an Nginx Web Server

We will install and set up Nginx because it allows us to encrypt web traffic with SSL.

In order to install Nginx we execute:
``` sudo apt-get install nginx ```
If going to your server's public IP displays nginx default page
Then,
### success
***********************

## Step Two — Setting Up a MongoDB Database

We will install MongoDB from the regular Ubuntu repository. The standard configuration should be fine. There is no authentication required to connect to the database, but connections are only possible from localhost. This means that no external connections are possible, and thus the database is safe, as long as we don't have untrusted users with SSH access to the system.
Install the MongoDB server package:

```apt-get install mongodb-server```
****************************************

This is everything we need to do to get MongoDB running. To be sure that access from external hosts is not possible, we execute the following to be sure that MongoDB is bound to 127.0.0.1. 
Check with this command:
``` netstat -ln | grep -E '27017|28017' ```


Expected output:
```tcp        0      0 127.0.0.1:27017         0.0.0.0:*               LISTEN
tcp        0      0 127.0.0.1:28017         0.0.0.0:*               LISTEN
unix  2      [ ACC ]     STREAM     LISTENING     6091441  /tmp/mongodb-27017.sock ```

### SUCCESS

************************************

## STEP 3(a) Setup project
create a deployment user without sudo access and no password
Example in our case, we create 'pondy' user and clone the code into /home/pondy folder
and cd into the app root.
```pondy@ubuntu:~$ cd pondy-heritage-web/```

## STEP 3(b) Git workflow
Default branch is V0.0.2 ( stable version)
in case if you want to deploy other branches, follow below step.
```pondy@ubuntu:~/pondy-heritage-web$ git branch local_branch_name remote_branch_path```
Expected Output
```Branch V0.0.2 set up to track remote branch V0.0.2 from origin```
SUCCESS

## Step 3(c)
'''pondy@ubuntu:~/pondy-heritage-web$git checkout V0.0.2 
Switched to a new branch 'V0.0.2'''

*************************
## STEP 4 install meteor

```curl https://install.meteor.com | /bin/sh```


## Step 5: Test application, if running fine

You can also specify further config options like mongodb url (for more refer to meteor documentation)
```
 pondy@ubuntu:~/pondy-heritage-web$ meteor --settings settings.json --port 8086 --production
```
## Step 6 - The final step
To deploy, meaning run the app using meteor-cli in the background, we use nohup
```$ nohup meteor --settings settings.json --port 8086 --production```

we can choose to deprecate this pondy.conf option due to our new method of deploying using meteor cli to run the app in the background>

```Pondy.conf

murali@ubuntu:/etc/init$ cat pondy.conf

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
    export PORT=8086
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
    exec node /home/pondy/pondy-heritage-web//deployzip/bundle/main.js >> /home/pondy/pondy.log
end script
```