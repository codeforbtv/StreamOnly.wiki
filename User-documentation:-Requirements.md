# Omeka Player StreamOnly Plugin
# User Documentation

## Requirements
This plugin should work with any theme that uses the standard Omeka plugin methods to display files on the screen. To allow for custom styling, the HTML elements generated will have the class 'stream-only'. 
* `<audio class="stream-only">...</audio>` for audio controls
* `<span class="stream-only">Message</span>` for messages

All messages will be translatable using the standard Omeka translation techniques. For your convenience, a message translation file is provided.

Any folders used to store protected .mp3 files must be created by a server administrator with super user privileges, and must have user permissions of 777. One directory must be specified prior to installation, and configured as the default during installation. The directory 'so_files' in the root directory is recommended.

The plugin has been tested with:
* Version 2.6.1 of Omeka Player
* PHP Release 7.0.30
* Apache/2.4.18 (Ubuntu)

The StreamOnly plugin has not been tested for compatibility with any other plugins.
