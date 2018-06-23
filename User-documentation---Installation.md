# Omeka Player StreamOnly Plugin
# User Documentation

## Installation
The StreamOnly.zip file should be unzipped into the plugins/ folder. The user should then navigate to the Plugins menu and use the Install button.

A new StreamOnly Item Type is created during installation. Only .mp3 files associated with Items of Item Type StreamOnly will be protected.

**Do not use the Item Type menu to delete the StreamOnly Item Type, as you will no longer be able to access previously uploaded files associated with StreamOnly Item Types. It should only be deleted when the plugin is uninstalled.**

During installation, the user is asked to configure three fields:
* Folder - the default folder where the protected .mp3 files will be stored. A path may be specified. This path is relative to the root directory of the file system. The directory must have been previously created by a server administrator (see Requirements).
* Licenses - the default number of site visitors that may simultaneously stream a file. If the file is being streamed by this many other visitors, the file will not be made available until one of those visitors' permission to access the file expires.
* Timeout - the default number of seconds during which the use of a file is available to the site visitor for streaming. After that time, the file will be released for use by other site visitors.

All defaults may be overridden on an item-by-item basis.

The default Metadata Items provided for the StreamOnly Item Type are the same as the default Metadata Items provided by Omeka for the "Sound" Item Type. Metadata Items may be added to and deleted from the StreamOnly Item type, except that the following should not be deleted, as they are critical to the operation of the plugin:
* Folder
* License count
* Timeout

***
* [Requirements](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Requirements)
* Installation
* [Data entry](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Data-entry)
* [TO DO for minimum viable product](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---TODO)