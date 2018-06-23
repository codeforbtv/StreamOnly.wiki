# Omeka Player StreamOnly Plugin
# User Documentation

* [Requirements](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Requirements)
* [Installation](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Installation)
* [Data entry](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---Data-entry)
* [TO DO for minimum viable product](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation---TODO)
## TO DO for minimum viable product:
1. A message translation file has not yet been created.
2. The StreamOnly Folder permissions might not need to be 777, could be more restrictive
3. The licensing feature is not yet implemented
4. The timeout feature is not yet fully implemented
5. The user is not currently prevented from deleting the StreamOnly Item Type.
6. The user is not currently prevented from deleting the Metadata items crucial to operation of the plugin.
7. Item-by-item overrides are not all currently implemented.

The StreamOnly Plugin allows the user to upload .mp3 files and make them available to the public while protecting them against the most common methods for downloading them. It does this by storing the files in a folder that is not under the root document folder for HTML requests. The files are instead accessed by executing a PHP script when the user clicks on the audio controls to play the audio files.

## Requirements
This plugin should work with any theme that uses the standard Omeka plugin methods to display files on the screen. To allow for custom styling, the HTML elements generated will have the class 'stream-only'. 
* `<audio class="stream-only">...</audio>` for audio controls
* `<span class="stream-only">Message</span>`

All messages will be translatable using the standard Omeka translation techniques. For your convenience, a message translation file is provided.

Any folders used to store protected .mp3 files must be created by a server administrator with super user privileges, and must have user permissions of 777. One directory must be specified prior to installation, and configured as the default during installation. The directory 'sofiles' in the root directory is recommended.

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

## Data entry
* Create an Item, and select the StreamOnly Item Type. Edit the Dublin and Metadata fields, and select the files you wish to upload. Click on the Save Item button. The information about the Item will be saved to the database, and the files will be uploaded to the Folder specified in the Metadata, or, if blank, in the default folder specified during installation.
* Edit an existing Item, and change the Item Type to StreamOnly. Click on the Save Item button. The information about the Item will be saved to the database. All .mp3 files will be moved to the Folder specified in the Metadata, or, if blank, to the default folder specified during installation.
* Edit an existing Item of Item Type StreamOnly, and specify additional files to be uploaded. All new .mp3 files will  be uploaded to the StreamOnly Folder, or, if blank, to the default folder specified during installation.
* Delete an existing Item of Item Type StreamOnly. All files will be deleted, including those .mp3 files that were stored in the StreamOnly Folder, and the information about the Item will be deleted from the database.

There are plans to allow bulk creation of Items of Item Type StreamOnly and uploads of .mp3 files to StreamOnly folders. The utility has not yet been coded.
