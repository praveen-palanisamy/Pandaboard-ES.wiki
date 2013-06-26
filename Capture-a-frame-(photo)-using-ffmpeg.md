Capture photo from Webcam using FFMpeg & v4l2.

ffmpeg -f video4linux2 -s [resolution] -i [device] [output_file]

Example:
ffmpeg -f video4linux2 -s 640×480 -i /dev/video1 image.jpg
