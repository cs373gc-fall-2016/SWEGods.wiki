The code to serve the pages is written in flask. In this phase one prototype, it serves static pages, however is designed in order to easily handle modification to dynamically creating pages using information from a database.

Currently the code has the following routes:

* /

    Serves the splash page
* /about/

    Serves the about page
* /gods/

    Serves the models page for gods
* /creatures/

    Serves the models page for creatures
* /myths/

    Serves the models page for myths
* /gods/<string:god>

     Takes an argument "god" and serves the html file with that name from the gods folder as specified in app.config['STATIC_GODS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "god" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "god" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /heros/<string:hero>

     Takes an argument "hero" and serves the html file with that name from the heros folder as specified in app.config['STATIC_HEROS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "hero" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "hero" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /creatures/<string:creature>

     Takes an argument "creature" and serves the html file with that name from the creatures folder as specified in app.config['STATIC_CREATURES_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "creature" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "creature" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /myths/<string:myth>

    Takes an argument "myth" and serves the html file with that name from the myths folder as specified in app.config['STATIC_MYTHS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "god" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "myth" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /static/<path:folder>/<string:file>

     This serves all the static files within the static folder from a set number of directories. This time the folder is taken in as a path as there are some subfolders that may be accessed such as "/static/img/about/". In order to prevent extra directories from being exposed, there are a set of folders that are allowed to be accessed, these are
+ +     js

   contains the various javascript files that are public such as the bootstrap javascript and jquery
+ +     css

   contains the various cascading style sheets that are public such as the bootstrap css
+ +     fonts

   contains the various fonts that are public such as the bootstrap fonts
+ +     images

   contains all images from the site
+ +     images/about

   a subdirectory of images, contains the headshots for the about page
accessing any other folder within static or if a file does not exist it will return a 404 error.

The paths in app.config are created using os.path utils as within this group, there are a few of us who use windows computers and by using os.path we guarantee that paths will work betweens users.