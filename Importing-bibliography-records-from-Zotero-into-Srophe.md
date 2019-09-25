# Overview
 - Bibliography is entered and edited in Zotero.
 - Bibliography entries have to be imported into Zotero by running the [zotero2bibl Biblia Arabica version](https://github.com/biblia-arabica/zotero2bibl) or [zotero2bibl Usaybia.net version](https://github.com/usaybia/zotero2bibl) app in eXist. 
 - Running zotero2bibl can crash the eXist server (at least prior to eXist 5.0). Therefore, run the app in a local installation and update the files on Github.

# Stuff to install if you're doing this the first time
You can [skip this step](#after-installing-the-above) if you've already installed the items below. 

## Install eXist locally
Download from http://exist-db.org/exist/apps/homepage/index.html. Or install using Docker.

## Clone the data repository in Github
Create a Github account and [download Github Desktop](https://desktop.github.com/) if you haven't already. Clone the data repository to your computer using Github Desktop. [Usaybia.net data](https://github.com/usaybia/usaybia-data) [Biblia Arabica data](https://github.com/biblia-arabica/biblia-arabica-data). Request edit access to the repository from one of the administrators if you don't already have it. 

# After installing the above

## Sync the data repository in Github
In your Github Desktop app, in the master branch of usaybia-data or biblia-arabica-data, press "Fetch origin" or "pull" to download the latest version of the data to your computer. 
 
## Install (or update) the zotero2bibl app in eXist
Even if you've already installed the zotero2bibl app, you'll need to make sure you have the latest version. 

Download the latest build of the zotero2bibl app from the [Biblia Arabica](https://github.com/biblia-arabica/zotero2bibl) or [Usaybia.net](https://github.com/usaybia/zotero2bibl) zotero2bibl repository. This will be a file ending in .xar. 

Run eXist, go to the dashboard (this is usually at http://localhost:8080/exist/apps/dashboard/index.html), and log in as "admin". Open the package manager and drag the .xar file you downloaded into the dropzone to install the zotero2bibl app.

## Convert Zotero Entries using zotero2bibl app
With eXist running on your computer, open the main page of the zotero2bibl app (http://localhost:8080/exist/apps/zotero2bibl/index.html). 

...
Back up before & after


