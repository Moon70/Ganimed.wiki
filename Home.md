Welcome to the Ganimed wiki!

_**Please note i start this wiki for Ganimed version 1.1 which is not finished yet.**_

Ganimed is a tool to create either an animated GIF or an animated PNG from a series of single image files.
Still, those images must all have the same size.

<u>How to create one of those funny animations from a movie sequence:</u>

* Cut your movie (.mp4, .avi), use your tool of choice.

* Extract single image files from the movie sequence to an empty folder.

Example: `ffmpeg.exe -y -i TheVideoFile.avi -f image2 -c:v png "image%03d.png"`

* Start Ganimed and select this folder

* In menu, select **Options > Image Type > _choose either GIF or PNG here_**

This can be changed any time. The preselection is only required so that Ganimed knows how to estimate the filesize.

* Use the sliders for editing, they´re quite self-explaining.


