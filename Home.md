# Welcome to the daycaremonitor wiki!

Web streaming demo setup, modified from https://github.com/drejkim/edi-cam

**1. git clone the edi-cam.tgz and ffmpeg-git-20150204-32bit-static from tools folder**

**2. save the ffmpeg to /media/sdcard to save some space for eMMC**

**3. untar the edi-cam.tgz under /home/root**

**4. start the server.js on background**

`root@daycare:~/edi-cam/web/server# node server.js &`

`WebSocket server listening on port 8084`
`HTTP server listening on port 8080`
`Listening for video stream on port 8082`

**5. start the UVC ffmpeg streaming**

`root@daycare:~/edi-cam/web/server# cd ..`
`root@daycare:~/edi-cam/web# cd ..`
`root@daycare:~/edi-cam# cd bin`
`root@daycare:~/edi-cam/bin# ./do_ffmpeg.sh`

ffmpeg version 2.5.3-   http://johnvansickle.com/ffmpeg/    Copyright (c) 2000-2015 the FFmpeg developers
  built on Jan 10 2015 08:54:22 with gcc 4.9.2 (Debian 4.9.2-10)
  configuration: --enable-gpl --enable-version3 --disable-shared --disable-debug --enable-runtime-cpudetect --enable-libmp3lame --enable-libx264 --enable-libx265 --enable-libwebp --enable-libspeex --enable-libvorbis --enable-libvpx --enable-libfreetype --enable-fontconfig --enable-libxvid --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libtheora --enable-libvo-aacenc --enable-libvo-amrwbenc --enable-gray --enable-libopenjpeg --enable-libopus --disable-ffserver --enable-libass --enable-gnutls --cc=gcc
  libavutil      54. 15.100 / 54. 15.100
  libavcodec     56. 13.100 / 56. 13.100
  libavformat    56. 15.102 / 56. 15.102
  libavdevice    56.  3.100 / 56.  3.100
  libavfilter     5.  2.103 /  5.  2.103
  libswscale      3.  1.101 /  3.  1.101
  libswresample   1.  1.100 /  1.  1.100
  libpostproc    53.  3.100 / 53.  3.100
Input #0, video4linux2,v4l2, from '/dev/video0':
  Duration: N/A, start: 9201.667863, bitrate: 36864 kb/s
    Stream #0:0: Video: rawvideo (YUY2 / 0x32595559), yuyv422, 320x240, 36864 kb/s, 30 fps, 30 tbr, 1000k tbn, 1000k tbc
Please use -b:a or -b:v, -b is ambiguous
Stream Connected: 127.0.0.1:45319 size: 320x240
Output #0, mpeg1video, to 'http://127.0.0.1:8082':
  Metadata:
    encoder         : Lavf56.15.102
    Stream #0:0: Video: mpeg1video, yuv420p, 320x240, q=2-31, 800 kb/s, 30 fps, 30 tbn, 30 tbc
    Metadata:
      encoder         : Lavc56.13.100 mpeg1video
Stream mapping:
  Stream #0:0 -> #0:0 (rawvideo (native) -> mpeg1video (native))
Press [q] to stop, [?] for help

**6. open a web browser 192.168.1.12:8080 and see the live video.**

If the edison ip address is different from 192.168.1.12 in web/client/index.html
`var wsUrl = 'ws://192.168.1.12:8084/'`

**Proximity sensor code**
under /tools/distance_sensor.js

npm intall mraa

npm install sleep

node distance_sensor.js

This will print out the distance (inches) of the object in front of the sensor, vcc -> 5V, trig -> GPIO7, echo -> GPIO6 of the edison adurino board.