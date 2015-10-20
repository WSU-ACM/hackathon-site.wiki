Build Instructions
==================
All of the following instructions assume you're on a Linux system and have been tested under Ubuntu. If you're on OSX or Windows, good luck!  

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

3. Install ruby. Most people use [RVM](https://rvm.io) to do that.
  It's also important in ruby to install the bundler package with
  ```
  gem install bundler
  ```

4. Grab the dependencies. This may occasionally have to be rerun as we update
  the site and add additional dependencies. Currently the system package 
  ```libvips-dev``` needs to also be installed. This is because of 
  [gulp-sharp](https://www.npmjs.com/package/gulp-sharp). I apologize if it
  asks to install Firefox along with it.  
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
account on the server, this is as easy as running ```./deploy.sh```. Just enter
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