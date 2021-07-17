**How to extract images from a video file**

I prefer to split this task in two steps:

* Cut the video to get a smaller video file which contains only the desired animation. Exact cutting is not necessary, this is done later using Ganimed.
  There are a lot of great free tools for that job. Suggestions: XMedia Recode, VirtualDUB, VirtualDUB MPEG2

* Extract the images from the movie-sequence to an empty folder.
  <br>Example: `ffmpeg.exe -y -i TheVideoFile.avi -f image2 -c:v png "image%03d.png"`
  <br>Result:
  <br>image001.png
  <br>image002.png
  <br>image003.png
  <br>...

