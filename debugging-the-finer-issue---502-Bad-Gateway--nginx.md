502 Bad Gateway

nginx

How do you get this issue and check this ?
 sudo vi /var/log/upstart/bangaloretreemap.log
You get this erro in the log file 


Error: Cannot find module 'fibers'
    at Function.Module._resolveFilename (module.js:440:15)
    at Function.Module._load (module.js:388:25)
    at Module.require (module.js:468:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (/home/pondy/bangaloretreemap-heritage-web/.meteor/local/build/programs/server/boot.js:1:75)
    at Module._compile (module.js:541:32)
    at Object.Module._extensions..js (module.js:550:10)
    at Module.load (module.js:458:32)
    at tryModuleLoad (module.js:417:12)
    at Function.Module._load (module.js:409:3)
module.js:442
    throw err;

*******************************
steps to resolve the above issue 

step 1> go to 
/home/pondy/bangaloretreemap-heritage-web/.meteor/local/build/programs/server/
check node_module directory 

check if fibers are installed .
in this case it was not installed;

tried various things 
finally shorty cut was discovered ; copy fibers from pondy-heritage-web/
 cp -r pondy-heritage-web/.meteor/local/build/programs/server/node_modules/fibers/ bangaloretreemap-heritage-web/.meteor/local/build/programs/server/node_modules



