Welcome to the Ganimed wiki!

Ganimed is a tool to create either an **animated GIF** or an **animated PNG** from a series of single image files.



![](UnexpectedSolution.gif)



How to create an animated GIF or PNG from a movie sequence:
--

__Ganimed takes a folder and combines it´s image files to an animation.__ So if your starting point is a movie, i.e. a DVD, you must somehow extract the image files of the desired movie sequence to that folder. This can be done with two steps. First, cut out the sequence from the move using a video cutter. Suggestions: XMedia Recode, VirtualDUB, VirtualDUB MPEG2

Next, __extract single image files from the movie sequence__ to an empty folder.

  Example: `ffmpeg.exe -y -i TheVideoFile.avi -f image2 -c:v png "image%03d.png"`



__Start Ganimed and select the image folder.__ 

![](Ganimed_screenshot.jpg)



  

In menu, select __Options > Image Type >__ and choose either GIF or PNG.

This can be changed any time. The preselection is only required so that Ganimed knows how to estimate the filesize. In a future version of Ganimed, both GIF and PNG probably get specific options to play the 'image quality vs file size' game.



__Now let´s take a closer look at the GUI, it´s quite self-explaining.__

Image folder
---

The image folder, must not contain any other files.

Image format: Everything that Java can read.

Still, those images must all have the same size.



Image FPS
--

If your 'source' is a video file, enter the original playback speed in Frames Per Second.

After selecting the first image folder, Ganimed sets this value to 25,- thats just a guess and ok for PAL videos. If your video player says '50 FPS', he´s probably talking about interlace frames, so again, 25 is correct.

For a series of stop-motion-photos, 3 is probably a good value to start and play around.

This value is only used to calculate the correct animation delay (the time between two images) after loading the images.



Cut left/right
--

These sliders are used to skip some of the first (left) or last (right) images. This might be helpful when creating a 'perfect looping' animation.



Crop top/bottom/left/right
--

Crop the according part of the image.

I.e., use 'Crop top' and 'Crop bottom' to get rid of the 'black cinemascope bars' of a movie.



Resize
--

It simply does what it says :-)



Anim FPS
--

The Frames Per Second of the animation file (GIF or PNG).

For a source animation of 25 FPS, and an animation framerate of 12 FPS, each second image gets skipped.

Play around with this value to get both a good animation and a short filesize.

Changing this value recalculates 'Anim delay'.

For a series of stop-motion-images, set this value to maximum, which is 'Images FPS', to avoid skipping of images. Adjust the animation speed by changing 'Images FPS' and 'Anim delay'.



Anim delay
--

The animation delay, the time in milliseconds between two images. This value gets calculated when changing 'Anim FPS'.



End delay
--

To add some extra delay to the last image, before repeating the animation.



__Additional notes:__

- WYSIWYG or not WYSIWYG, that´s the question.
  Concerning size and playback speed, yes, at least if your CPU isn´t overloaded with other duties.

  Concerning image quality (GIF), no. While the original images (probably truecolor) are shown in Ganimed, they have to be converted to 256-color-palette-images (after cropping) at the end, when creating the GIF file.

- Color reduction (GIF)
  While testing, i noticed that Java´s color quantizer often delivered...let´s say unexpected (not to say ugly) results.

  Thats why Ganimed uses it´s own algorithm, [GPAC](https://github.com/Moon70/GPAC), based on 'Median Cut'.






Hope Ganimed is useful to you :-)

![](ThankYouVeryMuch.gif)
