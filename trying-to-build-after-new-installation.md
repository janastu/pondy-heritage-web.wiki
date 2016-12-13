             platforms            versions
pondy@ubuntu:~/livinglightly/pondy-heritage-web/.meteor$ ls packages
cordova-plugins      .gitignore           packages             release
.finished-upgraders  .id                  platforms            versions
pondy@ubuntu:~/livinglightly/pondy-heritage-web/.meteor$ cd ..
pondy@ubuntu:~/livinglightly/pondy-heritage-web$ meteor npm install
npm ERR! install Couldn't read dependencies
npm ERR! Linux 3.13.0-85-generic
npm ERR! argv "node" "/home/pondy/.meteor/packages/meteor-tool/1.3.2_4/mt-os.linux.x86_64/dev_bundle/bin/npm" "install"
npm ERR! node v0.10.43
npm ERR! npm  v2.14.22
npm ERR! path /home/pondy/livinglightly/pondy-heritage-web/package.json
npm ERR! code ENOPACKAGEJSON
npm ERR! errno 34

npm ERR! package.json ENOENT, open '/home/pondy/livinglightly/pondy-heritage-web/package.json'
npm ERR! package.json This is most likely not a problem with npm itself.
npm ERR! package.json npm can't find a package.json file in your current directory.

npm ERR! Please include the following file with any support request:
npm ERR!     /home/pondy/livinglightly/pondy-heritage-web/npm-debug.log
pondy@ubuntu:~/livinglightly/pondy-heritage-web$ ls
client  lib  npm-debug.log  packages  public  README.md  server  settings.json
pondy@ubuntu:~/livinglightly/pondy-heritage-web$ meteor build ../deployzip/
   Selecting package versions                -
