# Developer guidelines
Developer can test the production version by running meteor with --production flag
`meteor --production`
the output should run the production instance at port 3000, if successful the code can be moved to server for deployment

# Server Admin guidelines
Clone the meteor code from github
`meteor build /path/to/output`
the above code will create a tar.gz which should be unzipped
The node dependencies need to be installed at path <unzipped>/bundle/program/server
`npm install`

now the project is like any usual node application for deployment,
nginx conf file should be created with path to <unzipped>/bundle/program/server/main.js 
meteor should run with --settings flag using settings.json

reference: [Meteor docs for Custom Deployment](https://guide.meteor.com/deployment.html#custom-deployment)