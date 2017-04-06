Build Instructions
==================
All of the following instructions assume you're on a Linux system and have been tested under Ubuntu.

Development
-----------
1. Install the Node package manager (npm): ```sudo apt install npm```
2. Install the Grunt build manager: ```sudo npm install -g grunt```

Deployment
-----------
So you've made your changes and think you're ready to deploy? If you have a user
account on the server, this is as easy as running `./docker-run tools/deploy.sh`. Just enter
your user name and it will do the rest. To make your life easier, it's
recommended to have public key ssh authentication set up.