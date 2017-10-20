Make sure that R is installed

```
sudo apt-get update
sudo apt-get install r-base
```
 
The app runs on RStudio. To install the server you need to get gdebi:
```
sudo apt-get install gdebi-core
wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.5.872-amd64.deb
sudo gdebi shiny-server-1.5.5.872-amd64.deb
```

"This will install Shiny Server into /opt/shiny-server/, with the main executable in /opt/shiny-server/bin/shiny-server and also create a new shiny user." (from the Shiny-server administration guide: http://docs.rstudio.com/shiny-server/ )

From http://docs.rstudio.com/shiny-server/#quick-start :

The config file is here: **/etc/shiny-server/shiny-server.conf**

"We provide a convenient executable in /opt/shiny-server/bin/deploy-example that can copy the example configuration file associated with this Quick Start to that location, and install a directory of example applications. Be sure to back up your current configuration file first, then run the following command:"
`sudo /opt/shiny-server/bin/deploy-example default`
This configuration expects your Shiny applications to be hosted in **/srv/shiny-server/**

So either cd to /srv/shiny-server/ or edit the config. Go to the dir and get the (skillshare) project from GitHub:

`git clone https://github.com/aranas/skillshare.git .` [or any directory/name if not "current". The default folder name is "skillshare".]

A few additional R packages are needed for this R app to run. cd to the project folder (skillshare) and run:

`Rstudio install_packages.r`

By default, Shiny Server listens on port 3838, so the default application will be available at **http://<server-address>:3838/skillshare**   (of course, this can be changed in the config file)

And if you want to restart the shiny-server:

`sudo restart shiny-server`

In case shiny-server needs to run along with Apache, nginx is needed:

`sudo apt-get install nginx`

More information: https://support.rstudio.com/hc/en-us/articles/213733868-Running-Shiny-Server-with-a-Proxy

Note that in this case it's best to change the shiny-server conf to listen to localhost only (not 0.0.0.0):

`www-address=127.0.0.1`