On a embedded linux platform, the resources available are limited. A screen capturing tool shouldn't affect the main process too much with it's cpu load, disk R/W etc...


Before diving into the main part, let's go through some pre-requisites which we'll be using.    
**Run a process/program in the background**   
At times we may want to run a program but we don't want it to use the terminal as it's stdout to display it's output. Which blocks that terminal instance from further use. We have to open a new terminal in case we want to run a different program to concurrently.
###### For example:   
On a embedded system, you may disable the display manager to reduce CPU load and so you may just be running a X server. In this case you'll be left with only one xterm (terminal/console) and if you open a new `xterm` it may be overlaid on top of the existing terminal and you wont have a way to switch (alt+tab) or move the window because there's no display manager running. And now you may want to start the screen capturing program and run your main program from the single available console.   
   
**To start a program/process in the background**   
just append `&` at the end of the usual command.   
For example: `gedit &` will start gedit and run it in background.   
But still it uses the terminal as the stdout and display messages. You could press `Ctrl + z` and enter `bg` to suppress it. If you want to get it back, just enter `fg`.   
**To start a program/process and direct it's output elsewhere**   
`program_name -parameter1 --parameter2 </dev/null &>/dev/null &`   
for example:   
`gedit </dev/null &>/dev/null &`   
will open gedit but it wont block the terminal and will run in the background. Now you can start a new program/process from the same console. At anytime you can switch by typing fg.   
Let's use ffmpeg (or libav) for capturing the screen of our desktop.
Make sure you have installed ffmpeg. `sudo apt-get install ffmpeg`   

**Screen capture using ffmpeg**   
`ffmpeg -v 1 -r 30 -f x11grab -s 640x480 -i :0.0 -vcodec libx264 -preset ultrafast -crf 0 -threads 0 screencast.mkv   </dev/null &> /dev/null &`   
OR   
`ffmpeg -f x11grab -r 25 -s 800x600 -i :0.0 /tmp/outputFile.mpg </dev/null &> /dev/null &`   
You could change the parameters the way you want.   
This will run ffmpeg and it'll start recording the desktop screen at 640x480 resolution from the XPOS=0,YPOS=0 to the whole screen and write it into screencast.mkv (which you can compress later).   

Now that a screen capturing program is running, you can start your program/work which you want to be recorded.    
When you want to turn off the capture, go to the console and enter `fg` to bring back the ffmpeg's process and enter `Ctrl +c` it'll save the file.   
