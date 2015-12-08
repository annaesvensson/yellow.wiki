Learn how to add a user account to Yellow.

## Adding user online

You can create a user account online:

1. Go to https://demo.datenstrom.se/tests/new-user
2. Follow instructions to create user account.

## Adding user via command line

You can add a user account from the [command line](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline):

1. Open a terminal window.
2. Go to your Yellow installation, where the `yellow.php` is.
3. Type the following line: `php yellow.php user email@example.com horsebattery`  
4. Now you can login with `email@example.com` and password `horsebattery`.

All users are stored in file `system/config/user.ini`. The configuration file uses the format `email: password hash, name, language, status, home`. Most entries should be self-explaining, the password is stored as bcrypt hash, at the end is the user's home page. A user is not able to change pages outside his/her home page.

Check out an [example configuration](https://github.com/datenstrom/yellow-demo/blob/master/system/config/user.ini) from the Yellow demo.

## User account features
* **Multiple users**: You can create user accounts with email and password
* **Multiple languages**: You can create user accounts in different languages
* **Home pages**: You can restrict what user accounts can edit
* **No database**: Everything is just files and folders.

[Next: Web server configuration →](Web-server-configuration)