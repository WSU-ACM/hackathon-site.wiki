Build Instructions
==================
All of the following instructions assume you're on a Linux system and have been tested under Ubuntu. OS X and Windows should work if Docker behaves.  

Development
-----------
#### Install
If you don't already have Docker. Go [install Docker](https://docs.docker.com/installation/).
Next [install docker-compose](https://docs.docker.com/compose/install/). You can do everything without docker-compose, but docker-compose makes managing your docker containers and 
the below commands super simple.

Congrats! You're all set!
Now, all you'll ever need is the following two commands:
```sh
./docker-run make -C tools clean  ## Do this when the build is misbehaving
./docker-run tools/serve.sh       ## Start the dev server at http://localhost:3030
./docker-run tools/deploy.sh      ## Deploy the code into production
```
#### Not recommended Docker-less install
Can't run Docker for some reason? You can do a Docker-less install. It does require
a lot more work. To do it, run step by step through the commands listed in the
[Dockerfile](https://github.com/WSU-ACM/hackathon-site/blob/master/tools/Dockerfile).
It may not work for all distros. Then you can run everything natively and not
bother having to prefix commands with `./docker-run`.

***Bonus:***  
Only works on Docker-less installs! We still need to port the api server into Docker.
If you've downloaded the source for the
[api server](https://github.com/WSU-ACM/hackathon-api-server) you can have npm
directly link into it so you don't continually have to be pushing code around.
To do this, run the following in the directory of the hackathon-api-server source
```
sudo npm link
```
Then, in the site repo run
```
npm link hackathon-api-server
```

### API Server
Note that just running the api server isn't very typical currently. Typically you'll want to do the full setup as explained above, but for those that wish to play around with only the api server, this is how you do it. First off, if you haven't set up Node.js already follow steps 1 and 2 above. The api-server is implemented entirely in Node.js so when that's complete run: 
```
npm install
``` 

Next you'll want to download some sample images so you'll want to run:
```
bin/seed-hosted-images.sh
``` 

Then setup the config file:
```
cp conf/sample-api-server-config.json conf/config.json
``` 

And modify the config to include the eventbrite keys.  
Lastly, to run it execute:
```
bin/production-server.js
``` 

Because you're not running it as root it will know to not fork off a child and sit nicely in your terminal.

Deployment
-----------
So you've made your changes and think you're ready to deploy? If you have a user
account on the server, this is as easy as running ```./docker-run tools/deploy.sh```. Just enter
your user name and it will do the rest. To make your life easier, it's
recommended to have public key ssh authentication set up.  

### API Server
For any changes to the api server, ssh into the server and go to its directory at ```/opt/hackathon-api-server```. There the git repo sits and you'll have to do a pull. Because Linux sticky bits suck you may have to run:
```
sudo chown -R :web ./
sudo chmod -R g+w ./
```
to get a pull to actually work. An init daemon has been installed so now all you'll have to do is run
```
sudo service hackathon-api-server reload
```
and the server sub-processes will be killed and relaunched with nearly 0 downtime. Yay!