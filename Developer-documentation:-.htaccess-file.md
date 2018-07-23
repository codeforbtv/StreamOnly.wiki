# Omeka Player StreamOnly Plugin
# Developer Documentation
## .htaccess file

The Omeka-supplied .htaccess file does 5 things:
1. Allows the developer to turn error reporting on and off
2. Activates mod_rewrite and directs all URLs to selected safe entry points in the code
  * install/install.php
  * admin/index.php
  * index.php
3. Blocks access to all .ini files
4. Allows the developer to turn mod_expires on and off (caching)
5. For PHP5 and above, turns off the global variables register_globals and magic_quotes

In order for the StreamOnly plugin to work, 2 changes are needed:
1. Allow the script plugins/StreamOnly/scripts/play.php to execute.
2. Prevent the user from accessing files in the files/m3u/ directory

The play.php script will be specified in the HTML as an absolute URL, with the the name of the playlist file appended: "http(s)://$_SERVER['HTTP_HOST']plugins/StreamOnly/scripts/play.php/ddddddddd.m3u/" (the number of digits may vary).

The Install hook modifies the root .htaccess file when the user installs the plugin.

