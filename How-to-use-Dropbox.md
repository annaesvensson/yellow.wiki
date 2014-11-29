Learn how to sync your website with Dropbox and update it from anywhere.

## Install Dropbox

Download and install the [Dropbox Linux version](https://www.dropbox.com/install?os=lnx).

This does not work on a shared webhosting. You need an web server with SSH access and install permissions.

If you're running Dropbox for the first time on your server, you will be asked to copy and paste a link in a web browser. This will connect your server to an Dropbox account. It's best to create a new Dropbox account for your server, do not use your main Dropbox account or all files will be synced. Once you're connected your new account it will be synced with the `~/Dropbox` folder on the server.

Install the command line client:
~~~~
wget -O ~/.dropbox/dropbox.py "https://www.dropbox.com/download?dl=packages/dropbox.py"
chmod +x ~/.dropbox/dropbox.py
~~~~

Now you can check your Dropbox status in case of problems:
~~~~
~/.dropbox/dropbox.py status
~/.dropbox/dropbox.py filestatus
~~~~

Install Dropbox as a daemon to start automatically, see how this works on [Ubuntu Linux](http://ubuntuserverguide.com/2012/06/how-to-install-and-configure-dropbox-on-ubuntu-server-12-04.html).

## Syncing files
TODO