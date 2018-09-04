# Omeka Player StreamOnly Plugin
# Developer Documentation
## Invoking the script

Omeka allows plugins to specify callback routines to output the HTML needed to display the file on a page on the front end. The StreamOnly plugin does so by calling the global theming function [add_file_display_callback()](http://omeka.readthedocs.io/en/latest/Reference/libraries/globals/add_file_display_callback.html) in __construct(), when the StreamOnlyPlugin object is created (once each time a front-end page is displayed, and once each time a back-end form is processed). add_file_display_callback() calls [Omeka_View_Helper_FileMarkup::addMimeTypes](http://omeka.readthedocs.io/en/latest/Reference/views/helpers/FileMarkup.html#Omeka_View_Helper_FileMarkup::addMimeTypes), which registers the function for the mimetype audio/mpeg. The StreamOnly plugin's callback is soDisplayFile().

NOTE: Omeka determines which callback to invoke based on the mimetype and the file extension. Because it checks for the mimetype first, a callback which is registered for a specific file extension will not be invoked unless the mimetype is unknown. This is why StreamOnly currently protects all audio/mpeg files associated with Items of ItemType StreamOnly. It is possible to change this behavior to limit it to .mp3 files only, as was specified in the original design, but the plugin appears to be more useful with this broader application. (In fact, it may be useful to greatly expand the types of files that can be protected from being downloaded by the visitor.)

The Omeka global theming function which provides the HTML for displaying files is [file_markup()](http://omeka.readthedocs.io/en/latest/Reference/libraries/globals/file_markup.html). The $props parameter specifies the attributes of the HTML element to be created. This function calls the [fileMarkup()](http://omeka.readthedocs.io/en/latest/Reference/views/helpers/FileMarkup.html#Omeka_View_Helper_FileMarkup::fileMarkup) function, passing along $props. fileMarkup() calls the [Omeka_View_Helper_FileMarkup::fileMarkup](http://omeka.readthedocs.io/en/latest/Reference/views/helpers/FileMarkup.html#Omeka_View_Helper_FileMarkup::fileMarkup) method, which invokes the appropriate callback routine, again passing along $props. In the case of mpeg/audio files, it invokes soDisplayFile().

NOTE: As long as the theme calls file_markup() to get the HTML for accessing audio/mpeg files, the audio files will play properly. If it circumvents that process and attempts to display the `<audio>` tag directly, visitors will not be able to play protected files.

NOTE: The fileMarkup() function will, if requested by the caller of the file_markup() function, embed the HTML returned by soDisplayFile() in `<div>` tags.

soDisplayFile():
1. checks to see if the audio/mpeg file is associated with an Item with ItemType StreamOnly.
2. if not, it returns the HTML supplied by the default callback routine for audio/mpeg files.
3. checks to see if the file is in use.
4. A file which has as many current users as the license allows causes it to return the HTML for an "in use" message. 
5. A file which is available causes it to set up the environment for the file to be downloaded to the browser.

The "in use" message:
1. is translated.
2. is encapsulated in a `<span class='so-msg'></span>` to permit formatting with CSS.
3. contains text with the number of seconds until the file becomes available. That text is encapsulated in a `<span class='so-seconds'></span>` to allow JavaScript routines to update it.
4. is encapsulated in a `<span data-sofile='id' data-soexpires='t'></span>` where 'id' is the id for the file's record in the Files table, and 't' is the time at which the use of the file by another user will end. This information allows JavaScript routines to know what value to display for the number of seconds remaining, and allows for a future enhancement in which the server is signaled to reserve the file for this user.

To prepare for an audio file to be downloaded, soDisplayFile():
1. creates a random ID
2. appends the extension .m3u to the ID to create a file in the files/m3u/ directory
3. writes into the file the location of the audio file to be played (fully-specified path, filename, and extension), and the id of the file's record in the Files table
4. creates the URL to store in the audio tag as the src property by appending the filename of the playlist to the absolute URL of the script
5. returns the HTML to be used by the theme to display the controls for the audio file:

`<audio class="so-audio" data-sofile='id' data-soexpires='t' controlsList="nodownload" $props-generated-html>`

  `<source src='http://example.com/plugins/StreamOnly/scripts/play.php/random ID.m3u/'>`

  `<span class='so-noaudio'>Your browser does not support the audio element</span>`

`</audio>`

NOTE: The so-noaudio message is translated. The class 'so-noaudio' can be used to style the message.

NOTE: In the `data-expires='t'` attribute, t is the time when the user's access to the file will expire. This value allows JavaScript routines to know when to remove the audio controls from the page, so that other users may have access to the file. It will also allow a future enhancement where the server is signaled that the user is releasing the file so others can stream it. 

NOTE: In the `data-sofile='id'` attribute, 'id' is the id for the file's record in the Files table. This will allow a future enhancement where the server is signaled that the user is releasing the file so others can stream it.

NOTE: The attribute `controlsList="nodownload"` directs the browser to prevent the user from downloading the file. [controlsList](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/controlsList) is not implemented in all browsers, and is still considered experimental.

NOTE: Since the URL of the page in which the script is to be invoked can vary, the `src` attribute will contain an absolute URL. Thus, the user will know the URL of the script and name of the token for downloading a file. The StreamOnly/scripts/ directory has an .htaccess file which protects its contents from indexing or downloading by a user. The token is single-use; it is deleted by the script when it delivers the protected audio file to the browser.

NOTE: The files/m3u/ directory has an .htaccess file which protects its contents from indexing or downloading by a user.
