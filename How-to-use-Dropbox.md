Learn how to sync your website with [Dropbox](http://dropbox.com) and update it from anywhere.

## Install Dropbox
Download and install the [Dropbox Linux version](https://www.dropbox.com/install?os=lnx).

**Important:** You need a web server with SSH access and install permissions. This does not work on a shared web hosting. If unsure, check with your web hosting provider.

If you're running Dropbox for the first time on your server, you will be asked to copy and paste a link in a web browser. This will connect your server to a Dropbox account. It's best to create a new Dropbox account for your server. Do not use your main Dropbox account or all files will be synced. Once you connected your account it will be synced with the `~/Dropbox` folder on the server.

Install the command line client:
```
wget -O ~/.dropbox/dropbox.py "https://www.dropbox.com/download?dl=packages/dropbox.py"
chmod +x ~/.dropbox/dropbox.py
```

Check your Dropbox status:
```
~/.dropbox/dropbox.py status
~/.dropbox/dropbox.py filestatus
```

Create a Dropbox website folder:
```
mkdir ~/Dropbox/www
```

Set up Dropbox to start automatically, see how this works on [Ubuntu Linux](http://ubuntuserverguide.com/2012/06/how-to-install-and-configure-dropbox-on-ubuntu-server-12-04.html).

## Syncing files

The next step is to sync your files between the web server and your computer. Let's have a look where your website is stored in the file system. Let's assume it's stored in folder `/var/www/website`, then here's how to link it to Dropbox:

```
ln -s /var/www/website ~/Dropbox/www/website
```

Open Dropbox website. Select the `www` folder, click on the 'Share' button and enter the email address of your main Dropbox account. Accept the request. Make a few changes and see how your website will be updated within seconds.

### Dropbox features
* **Syncing files**: You can edit your website from any computer
* **Working offline**: You can update files anywhere and sync them later
* **Version control**: You can see when something has changed
* **Backup**: You can restore files that were accidentally changed or deleted
* **No FTP**: Files are automatically uploaded to your website

[Next: Configurations →](Home)