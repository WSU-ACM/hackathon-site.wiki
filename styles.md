Styles and Conventions
=======================

Adding Logos
-------------
When adding logos and other graphics it's best to minify/compress them first
before adding them to the repo. To do this, use imagemin.
It's available through npm and can be installed by running
```
sudo npm install -g imagemin
```
Then compress the image by running the command
```
imagemin my-bloated-image.img-ext web/assets/images/wherever-its-going
```
Once you do that, verify that it looks fine and then commit it to the repo.

_**Alternatively:**_  
Use ImageMagick's convert function. http://stackoverflow.com/questions/7261855/recommendation-for-compressing-jpg-files-with-imagemagick
