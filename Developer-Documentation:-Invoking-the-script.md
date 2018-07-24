# Omeka Player StreamOnly Plugin
# Developer Documentation
## Invoking the script

Omeka allows plugins to specify callback routines to output the HTML needed to display the file on a page on the front end. The StreamOnly plugin can do so by calling the global theming function add_file_display_callback() when the StreamOnlyPlugin object is created (once each time a page is displayed). It registers the function soDisplayFile() for the mimetype audio/mpeg.

Omeka determines which callback to invoke based on the mimetype and the file extension. Because it checks for the mimetype first, a callback which is registered for a specific file extension will not be invoked unless the mimetype is unknown. This is why StreamOnly currently assumes all audio/mpeg files associated with Items of ItemType StreamOnly are protected. It is possible to change this behavior to limit it to .mp3 files only, as was specified in the original design, but the plugin appears to be more useful with this broader application. (In fact, it may be useful to greatly expand the types of files that can be protected from being downloaded by the user.)

Omeka provides global theming functions. The function which themes call to get the HTML for displaying files is file_markup(). The $props parameter specifies the attributes of the HTML element to be created. This function calls the fileMarkup() function, passing along $props. fileMarkup() calls the ??::?? method, which invokes the appropriate callback routine, again passing along $props. In the case of mpeg/audio files, it invokes soDisplayFile().

If soDisplayFile() is invoked:
1. It checks to see if the audio/mpeg file is associated with an Item with ItemType StreamOnly.
2. If not, it returns the HTML supplied by the default callback routine for audio/mpeg files.
3. It then checks to see if the file is in use.
4. A file which has as many current users as the license allows causes it to return the HTML for an "in use" message. 
5. A file which is available causes it to set up the environment for the file to be downloaded to the browser.

NOTE: The "in use" message is translated and embedded in a `<span></span>` which contains properties that allow JavaScript routines to update the message.

To prepare for an audio file to be downloaded, soDisplayFile():
1. creates a random ID
2. appends the extension .m3u to create a file in the files/m3u/ directory
3. writes into the file the location of the audio file to be played (fully-specified path, filename, and extension), and the id of the File record it is associated with
4. creates the URL to store in the audio tag as the src property by appending the name of the playlist to the absolute URL of the script
5. returns the HTML to be used by the theme to display the controls for the audio file.

NOTE: The audio tag includes properties which can be accessed by JavaScript routines that later update the display.

NOTE: The script is invoked using an absolute URL, because it is not possible to predict the URL of the page which invokes the script.

NOTE: The fileMarkup() function will, if requested by the caller of the file_markup() function, embed the audio tag in `<div>` tags.