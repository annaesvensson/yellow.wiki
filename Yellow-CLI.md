Yellow has a command line interface. 

## Commands
```
Syntax: yellow.php build [DIRECTORY LOCATION]
        yellow.php clean [DIRECTORY LOCATION]
        yellow.php stats [DAYS FILENAME]
        yellow.php user EMAIL PASSWORD [NAME LANGUAGE HOME]
        yellow.php version
```

**php yellow.php**  
Show available commands

**php yellow.php build [DIRECTORY LOCATION]**  
Build [static pages](Static-configuration)

**php yellow.php clean [DIRECTORY LOCATION]**  
Clean [static pages](Static-configuration)

**php yellow.php stats [DAYS FILENAME]**  
Create statistics with the [stats plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/stats)

**php yellow.php user EMAIL PASSWORD [NAME LANGUAGE HOME]**  
Create or update [user account](How-to-add-a-user-account)

**php yellow.php version**  
Show software version

The following arguments are available, all arguments in brackets are optional:

`DIRECTORY` = directory name  
`LOCATION` = location of page  
`DAYS ` = number of days  
`FILENAME` = logfile name  
`EMAIL` = user email  
`PASSWORD` = user password  
`NAME` = user name  
`LANGUAGE` = user's language  
`HOME` = user's home page  

## Example

Using the command line interface:

`php yellow.php`  
`php yellow.php build`  
`php yellow.php clean`  
`php yellow.php stats`  
`php yellow.php user email@example.com horsebattery`  
`php yellow.php version`  

[Next: Yellow documentation →](Home)