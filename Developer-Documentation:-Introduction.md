# Omeka Player StreamOnly Plugin
# Developer Documentation

The StreamOnly Plugin allows the user to upload audio/mpeg files and make them available to the public while protecting them against the most common methods for downloading them. It does this by storing the files in a folder that is not under the root document folder for HTML requests. The files are instead accessed by executing a PHP script when the user clicks on the audio controls to play the audio files.