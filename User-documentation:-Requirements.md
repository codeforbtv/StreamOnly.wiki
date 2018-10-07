# Omeka Player StreamOnly Plugin
# User Documentation

## Requirements
This plugin should work with any theme that uses the standard Omeka Global Theming Functions [`file_markup()`](https://omeka.readthedocs.io/en/latest/Reference/libraries/globals/file_markup.html) or [`files_for_item()`](https://omeka.readthedocs.io/en/latest/Reference/libraries/globals/files_for_item.html) to display audio files on the screen. See also [Representative Files for Records](https://omeka.readthedocs.io/en/latest/Tutorials/representativeFiles.html).

The browser must support `<audio>` tags.

The plugin has been tested with:
* Version 2.6.1 of Omeka Player
* PHP Releases 5.6.37 and 7.0.30
* Apache

The StreamOnly plugin has been tested for compatibility with the following plugins:
* COinS
* Exhibit Builder
* Simple Pages

NOTE: The StreamOnly plugin uses PHP file functions to deliver the contents of protected audio files to the browser. The Firefox browser does not close the connection to the server after delivery of each file, if the file is preloaded. If an Item has more than 6 protected files, it will hang when the browser requests the 7th file.

A workaround has been created in Version 1.0.1 to allow themes to specify `preload="none"`.

Version 1.1 will allow the site administrator to specify preload options in the configuration menu, at which point the plugin will take responsibility for setting the preload attribute for files of mimetype audio/mpeg.

Version 1.1 will also allow the site administrator to specify the use of mod_xsendfile (if it is installed on the server) to deliver the contents of protected files, which should speed up file delivery considerably.