There are different ways to add a user account to Yellow:

## Online

You can create an user account online:

1. Go to https://demo.datenstrom.se/tests/new-user
2. Follow instructions to create user account.

## Command line

You can add a user account from the [command line](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/cli.md):

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php user email@example.com horsebatterystaple`  
4. Now you can login with `email@example.com` and password `horsebatterystaple`.

## Editing configuration

You can add a default user by editing the configuration:

1. Go to your Yellow installation, where the yellow.php is.
2. Open file `system/config/user.ini` and add the following line to the end:
   `demo@demo.com,$2y$10$8Jow5LJHDPOy6bv5IsHSi.3aF.mZqlSVN6VOVXvl/EsPEba7XVsba,Demo,en,/`
3. Now you can login with `demo@demo.com` and password `demo`.

Note: Passwords are stored as bcrypt hash.