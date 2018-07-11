# Omeka Player StreamOnly Plugin
# User Documentation

## Installing the plugin
The files and folders in StreamOnly.zip should be extracted into the plugins folder. The user should then navigate to the Plugins menu and use the Install button.

A new StreamOnly Item Type is created during installation. Only audio/mpeg files associated with Items of Item Type StreamOnly will be protected.

**Do not use the Item Type menu to delete the StreamOnly Item Type, as you will no longer be able to access previously uploaded files associated with StreamOnly Item Types. It should only be deleted by the plugin when it is uninstalled.**

During installation, the user is asked to configure three fields:
* Folder - the default folder where the protected audio/mpeg files will be stored. A path may be specified. This path is relative to the root directory of the file system. The directory must have been previously created by a server administrator (see [Requirements](https://github.com/codeforbtv/StreamOnly/wiki/User-documentation:-Requirements)).
* Licenses - the default number of site visitors that may simultaneously stream a file. If the file is being streamed by this many other visitors, the file will not be made available until one of those visitors' permission to access the file expires.
* Timeout - the default number of seconds during which the use of a file is available to the site visitor for streaming. After that time, the file will be released for use by other site visitors.

The defaults may be changed by navigating to the Plugins menu and clicking on the Configure button. All defaults can be overridden on an Item-by-Item basis.

The default Metadata Items provided for the StreamOnly Item Type are the same as the default Metadata Items provided by Omeka for the "Sound" Item Type. Metadata Items may be added to and deleted from the StreamOnly Item type, except that the following should not be deleted, as they are critical to the operation of the plugin:
* Folder
* License count
* Timeout

## Uninstalling the plugin

Navigate to the Plugin menu and click on the Uninstall button.

**If an error occurs during uninstall, every attempt will be made to leave the database and file system in a usable state. The following information is provided in case it is necessary to finish uninstalling the plugin manually.**

The plugin will:
* Remove the following default options stored in the database:
  * so_default_folder
  * so_default_license_count
  * so_timeout
* Delete all files in the files/mp3 directory and delete the directory
* For all Items of Item Type StreamOnly, it will:
  * Move the protected files to Omeka's default upload directory
  * Set the Item Type to "undefined" (NULL)
* Remove the StreamOnly Item Type and associated Item Type Elements
* Remove from the .htaccess file a Rewrite rule that allowed the plugin's PHP script(s) to execute:
  * RewriteRule ^plugins/StreamOnly/scripts/.*\.php$ - [L]\n
  * It should be the first rule to appear after the RewriteCond command