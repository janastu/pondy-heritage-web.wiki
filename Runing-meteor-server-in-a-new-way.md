**FIRST TRY THIS - if everything is fine ;**
1. _pondy@ubuntu:~/pondy-heritage-back$ meteor --settings settings.json --port 8085_
^C
pondy@ubuntu:~/pondy-heritage-back$ meteor --settings settings.json --port 8085 --production


=> Started proxy.
=> Started MongoDB.
=> Meteor 1.4.3.1 is available. Update this project with 'meteor update'.
=> Started your app.

=> App running at: http://localhost:8085/

**USE NOHUP**
2. pondy@ubuntu:~/pondy-heritage-back$ nohup meteor --settings settings.json --port 8085 --production &
[1] 4598


some times meteor crashes

 sudo service nginx restart

