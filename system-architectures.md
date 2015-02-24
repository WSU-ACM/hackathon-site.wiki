System Architectures
====================
There are 3 elements that make up the hackathon website architecture:
* Content root at ```/```
* Image hosting at ```/hosted_images```
* API server at ```/api```

In development and production, the api server is running on port 3000 and in
both a proxy has been setup that forwards requests from ```/api``` to that 
server.

Development
-----------
A little tricky, but development consists of 4 web servers. 3 are in Node.js 
and the other is run by Jekyll. The primary server is simply a proxy and runs
at port 3030. It proxies requests to all the other servers and serves nothing
itself. Requests work as follows:
* ```/``` is forwarded to the Jekyll development server at port 4000 which does fancy stuff like auto-rebuilding on code changes
* ```/hosted_images``` is forwarded to a Node.js server at port 3031 that serves 
  the images in the ```hosted-images``` directory of your repo
* ```/api``` is forwarded to the API server at port 3000

Production
----------
### Nginx
Nginx, choosen for its high performance and reliability, is what powers
hackathon.eecs.wsu.edu:80. Nginx directly serves the files
in ```/var/www/hackathon-site``` at ```/``` and 
```/var/www/hosted-images``` at ```/hosted_images```.
For requests to the ```/api``` path, a proxy is configured within Nginx that 
forwards the requests to the API server. All configurations are set in
```/etc/nginx/sites-available/hackathon``` and mirrored in the hackathon-site
repo at [```nginx-config/hackathon```](https://github.com/WSU-ACM/hackathon-site/blob/master/nginx-config/hackathon).

### API Server
The API server is implemented in Node.js. On the server, the daemon runs under the user _hackathon-api-server_. [An init script](https://github.com/WSU-ACM/hackathon-api-server/blob/master/conf/init.d/hackathon-api-server) has been created so that the daemon can run as a system service and will do smart things like automatically start on system boot. This init daemon launches the process at ```/usr/local/bin/hackathon-api-server``` which is a symlink to [```bin/production-server.js```](https://github.com/WSU-ACM/hackathon-api-server/blob/master/bin/production-server.js). This can be manipulated through the command ```sudo service hackathon-api-server <help-for-commands>```. The api-server will by default launch two times the number of processes as there are cpu cores available on the server and relaunch those processes if any of them crash.