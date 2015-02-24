Build Instructions
==================
All of the following instructions assume you're on a Linux system. If you're on any other system, good luck!  

Development
-----------
#### Short Story
If you've installed and configured everything, generally all you'll need is 
these two commands:
```sh
./install-deps.sh  ## Grab any missing dependencies
./serve.sh         ## Start the dev server at http://localhost:3030
```
#### Long Story
For those that have cloned the repo for the first time.

1. Install Node.js and npm. This will be dependant upon your system. Note that for
  those new to node on Debian systems, the nodejs-legacy package
  will probably be required. It's also probably worthwhile to update npm to
  the most latest version with:
  ```
  sudo npm install npm -g
  ```
  and then reload your shell.

2. Install gulp.
  ```
  sudo npm install gulp -g
  ```

3. Install ruby. Most people use [RVM](rvm.io) to do that.
  It's also important in ruby to install the bundler package with
  ```
  gem install bundler
  ```

4. Grab the dependencies. This may occasionally have to be rerun as we update
  the site and add additional dependencies. Currently the system package 
  ```libvips-dev``` needs to also be installed. This is because of 
  [gulp-sharp](https://www.npmjs.com/package/gulp-sharp).
  ```
  ./install-deps.sh
  ```

5. Configure the API server. Start with the file at 
[```node_modules/hackathon-api-server/conf/sample-api-server-config.json```](https://github.com/WSU-ACM/hackathon-api-server/blob/master/conf/sample-api-server-config.json)
  and copy it to ```api-server-config.json```.
  Fill in the Eventbrite eventId and
  oathToken params with suitable values. After setting up the config,
  you'll need to grab some images to put in your hosted-images directory.
  This can be done simply enough by running
  ```
  node_modules/hackathon-api-server/bin/seed-hosted-images.sh
  ```

6. At this point, building and serving is as easy as calling
  ```
  ./serve.sh
  ```
  This script will build and copy the assets into a
  directory called ```build```. From there they will be served at the address
  [http://localhost:3030](http://localhost:3030). The build will automatically 
  be rerun as you make
  file changes and all you'll have to do is refresh your web page =)
  To only do a build with no file
  watching or serving, run ```jekyll build```.

***Bonus:***  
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


Deployment
-----------
So you've made your changes and think you're ready to deploy? If you have a user
account on the server, this is as easy as running ```./deploy.sh```. Just enter
your user name and it will do the rest. To make your life easier, it's
recommended to have public key ssh authentication set up.  
For any changes to the api server, ssh into the server and go to its directory at ```/opt/hackathon-api-server```. There the git repo sits and you'll have to do a pull. Restarting the server hasn't been fully set up yet as we need to install systemd on the server so that writing the service isn't so damn complicated. So you'll have to do a manual restart by finding the process, killing it, and running ```sudo node /opt/hackathon-api-server/bin/production-server.js```. Remember to kill the root process (a hint: it's the only process running as root!) as killing the subprocesses will simply cause the root process to respawn them.