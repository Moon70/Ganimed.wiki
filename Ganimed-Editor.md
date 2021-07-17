Editor
--

![](Screenshot_Ganimed_Editor.jpg)



**Cut left/right**

These sliders are used to skip some of the first (left) or last (right) images. This might be helpful when creating a 'perfect looping' animation.



**Crop top/bottom/left/right**-

Crop the according part of the image.

I.e., use 'Crop top' and 'Crop bottom' to get rid of the 'black cinemascope bars' of a movie.



**Resize**

It simply does what it says :-)



**Anim FPS**

The Frames Per Second of the animation file (GIF or PNG).

For a source animation of 25 FPS, and an animation framerate of 12 FPS, each second image gets skipped.

Play around with this value to get both a good animation and a short filesize.

Changing this value recalculates 'Anim delay'.

For a series of stop-motion-images, set this value to maximum, which is 'Images FPS', to avoid skipping of images. Adjust the animation speed by changing 'Images FPS' and 'Anim delay'.



**Anim delay**

The animation delay, the time in milliseconds between two images. This value gets calculated when changing 'Anim FPS'.



**End delay**

To add some extra delay to the last image, before repeating the animation.



__Additional notes:__

- WYSIWYG or not WYSIWYG, that´s the question.
  Concerning size and playback speed, yes, at least if your CPU isn´t overloaded with other duties.

  Concerning image quality (GIF), no. While the original images (probably truecolor) are shown in Ganimed, they have to be converted to 256-color-palette-images (after cropping) at the end, when creating the GIF file.

- Color reduction (GIF)
  While testing, i noticed that Java´s color quantizer often delivered...let´s say unexpected (not to say ugly) results.

  Thats why Ganimed uses it´s own algorithm, [GPAC](https://github.com/Moon70/GPAC), based on 'Median Cut'.