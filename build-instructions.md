Build Instructions
==================
All of the following instructions assume you're on a Linux system and have been tested under Ubuntu. OS X and Windows should work if Docker behaves.  

Development
-----------
#### Install
If you don't already have Docker. Go [install Docker](https://docs.docker.com/installation/).

Now run `./docker-build` and wait patiently. Congrats! You're all set!
Now, all you'll ever need is the following commands:
```sh
./docker-build                    ## Run anytime changes are made to the Dockerfile
./docker-run make -C tools clean  ## Do this when the build is misbehaving
./docker-run tools/serve.sh       ## Start the dev server at http://localhost:4000
./docker-run tools/deploy.sh      ## Deploy the code into production
./docker-run                      ## Run bash and figure out what the fuck is going on
```
#### Not recommended Docker-less install
Can't run Docker for some reason? You can do a Docker-less install. It does require
a lot more work. To do it, run step by step through the commands listed in the
[Dockerfile](https://github.com/WSU-ACM/hackathon-site/blob/master/tools/Dockerfile).
It may not work for all distros. Then you can run everything natively and not
bother having to prefix commands with `./docker-run`.


Deployment
-----------
So you've made your changes and think you're ready to deploy? If you have a user
account on the server, this is as easy as running `./docker-run tools/deploy.sh`. Just enter
your user name and it will do the rest. To make your life easier, it's
recommended to have public key ssh authentication set up.