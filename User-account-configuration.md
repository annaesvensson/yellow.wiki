There are different ways to add a user account to Yellow:

## Add user online

You can create an user account online:

1. Go to https://demo.datenstrom.se/tests/new-user
2. Follow instructions to create user account.

## Add user via command line

You can add a user account from the [command line](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/cli.md):

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php user email@example.com horsebattery`  
4. Now you can login with `email@example.com` and password `horsebattery`.

## Editing configuration

You can add a default user by editing the configuration:

1. Go to your Yellow installation, where the yellow.php is.
2. Open file `system/config/user.ini` and add the following line to the end:
   `demo@demo.com,$2y$10$8Jow5LJHDPOy6bv5IsHSi.3aF.mZqlSVN6VOVXvl/EsPEba7XVsba,Demo,en,/`
3. Now you can login with `demo@demo.com` and password `demo`.

The configuration uses the format `Email, password hash, name, language, home`. 
Most entries should be self-explaining, the password itself is stored as bcrypt hash, home is the user's home page.

## User account features
* **Email and password**: You can create user accounts with email and password
* **Multiple languages**: You can set a language for each user
* **Home pages**: You can set an individual home page for each user
* **Login safety**: You can use http or https, use https if supported by your web hosting
* **Password safety**: Passwords are stored with bcrypt per default 
* **No database**: Everything is just files and folders.

## Advanced features
* [How to restrict which users can edit a page](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)