Screen capturing
--

![](Screenshot_Ganimed_Select_images.jpg)



**Images FPS**: Enter the desired capturing framerate. To capture a sequence of a movie running at 25 FPS in your video player, enter 25 here even if you want a lower framerate for the GIF/PNG. The desired lower framerate is to be set on the **Editor** pane.



**Select screen region**: Use LeftMouseButton to select the desired screen region. The current selector supports a multi-monitor-system but not a border-crossing screen region. So, please capture from one monitor only  :-)

There is no need for pixel-exact selection thanks to the cropping feature.



**Capture**: Starts the screen capturing. A progress bar shows the memory utilization. Please note: The bar shows increasing memory consumption, but also might 'jump back' a bit from time to time. This is not a bug but shows that Java´s garbage collector has freed some memory.

This button is disabled if there is no screen region selected or if there is already an animation loaded (use **File > Close Images** in that case). 



**Stop**: Stops screen capturing. The capturing also stops if you run out of memory.





#### After capturing:

Optional, use **File > Save Raw Images** to save the captured images to a folder.

Choosing the filename **foo.png** creates a series of files like
<br>
<br>foo_0001.png
<br>foo_0002.png
<br>foo_0003.png
<br>...
<br>
**Please note:**

Capturing not a movie but an application (i.e. to improve your documentation) might result in a lot of identical images. Ganimed is aware of that, but when 'saving raw images' the original captured image sequence is written with it´s original index numbers. This is done on purpose.

