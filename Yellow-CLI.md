Yellow comes with a built-in command line interface (CLI). 

## Overview
~~~~
Syntax: yellow.php build DIRECTORY [LOCATION]
        yellow.php clean DIRECTORY [LOCATION]
        yellow.php stats [DAYS FILENAME]
        yellow.php user EMAIL PASSWORD [NAME LANGUAGE HOME]
        yellow.php version
~~~~

## Commands
**php yellow.php**  
Show available commands

**php yellow.php build DIRECTORY [LOCATION]**  
Build static pages

**php yellow.php clean DIRECTORY [LOCATION]**  
Clean static pages

**php yellow.php stats [DAYS FILENAME]**  
Create statistics (with the [Stats plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/stats))

**php yellow.php user EMAIL PASSWORD [NAME LANGUAGE HOME]**  
Create or update user account

**php yellow.php version**  
Show software version

## Example
`php yellow.php`  
`php yellow.php build latest`  
`php yellow.php clean latest`  
`php yellow.php stats`  
`php yellow.php user email@example.com horsebattery`  
`php yellow.php version`  