# Omeka Player StreamOnly Plugin
# User Documentation

## Requirements
This plugin should work with any theme that uses the standard Omeka plugin methods to display files on the screen. To allow for custom styling, the HTML elements generated will have the class 'stream-only'. 
* `<audio class="stream-only">...</audio>` for audio controls
* `<span class="stream-only">Message</span>` for messages

All messages will be translatable using the standard Omeka translation techniques. For your convenience, a message translation file is provided.

Any folders used to store protected .mp3 files must be created by a server administrator with super user privileges, and must have user permissions of 777. One directory must be specified prior to installation, and configured as the default during installation. The directory 'so_files' in the root directory is recommended.

***
* Requirements
* [Installation](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Installation)
* [Data entry](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Data-entry)
* [TO DO for minimum viable product](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---TODO)
