# Omeka Player StreamOnly Plugin
# Developer Documentation
## Executing the script

When a site visitor displays a page displaying an Item of Item Type StreamOnly, the link to the script is contained within an `<audio>` HTML5 tag. In this context, the browser should treat the data delivered by the script as an audio file.

When a site visitor attempts to download the protected file, either by right-clicking and invoking the browser's "View Page Info" context menu, or by installing and using one of the many common plugins that facilitate downloads of files, because the browser has been instructed not to cache the file, the client will attempt to download the protected file a second time. However, the token/playlist that contains information about the file will have been deleted. When the script is invoked with a non-existent token/playlist, it assumes that a user is attempting an unauthorized download, and instead of delivering audio content, it will deliver the content of files/m3u/custom_msg.txt.

The message stored in custom_msg.txt is translatable. When the plugin is installed, a default message is stored in the file. The site administrator can customize the message stored in the file when configuring the plugin.

The script does not have access to the Omeka environment. It knows its own position in the file system, and accesses the files it needs by knowing their positions in the file system relative to itself. It needs only the token/playlist and custom_msg.txt in the files/m3u/ directory. From the token/playlist, it can find the protected audio file, and deliver its content to the client.