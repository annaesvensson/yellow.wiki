Learn how to sync your website with Dropbox and update it from anywhere.

## Install Dropbox

Download and install the [Dropbox Linux version](https://www.dropbox.com/install?os=lnx).

This does not work on a shared webhosting. You need an web server with SSH access and install permissions.

If you're running Dropbox for the first time on your server, you will be asked to copy and paste a link in a web browser. This will connect your server to a Dropbox account. It's best to create a new Dropbox account for your server, do not use your main Dropbox account or all files will be synced. Once you're connected your new account it will be synced with the `~/Dropbox` folder on the server.

Install the command line client:
~~~~
wget -O ~/.dropbox/dropbox.py "https://www.dropbox.com/download?dl=packages/dropbox.py"
chmod +x ~/.dropbox/dropbox.py
~~~~

Now you can check your Dropbox status:
~~~~
~/.dropbox/dropbox.py status
~/.dropbox/dropbox.py filestatus
~~~~

Install Dropbox as a daemon to start automatically, see how this works on [Ubuntu Linux](http://ubuntuserverguide.com/2012/06/how-to-install-and-configure-dropbox-on-ubuntu-server-12-04.html).

## Syncing files

The next step is to sync your files between the web server and your computer. Let's have a look where your website is stored in the file system. Let's assume it's stored in folder `/var/www/website`, then here's how to link it to Dropbox:

~~~~
ln -s /var/www/website ~/Dropbox/www/website
~~~~

Open Dropbox website and select the www folder. Click on the share folder button and enter the email address of your main Dropbox account. Accept the request. Make a few changes in your website and see how your website will be updated. It takes about 3-4 seconds until changes are synced.

### Dropbox features
* **syncing files**: You can edit your website on your computer 
* **version control**: You can see when something was changed
* **backup**: You can restore files that were accidentally deleted
* **work offline**: Update files anywhere and sync later
