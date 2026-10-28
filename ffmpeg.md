Run in terminal:
```
sudo apt install ffmpeg -y
```
And check in terminal rkmpp support:
```
ffmpeg -hwaccels
```
Result:
```
ffmpeg version 8.1.3-rkmpp+b187bf5 Copyright (c) 2000-2026 the FFmpeg developers
  built with gcc 13 (Ubuntu 13.3.0-6ubuntu2~24.04.1)
  configuration: --prefix=/usr --enable-gpl --enable-version3 --enable-libdrm --enable-rkmpp --enable-rkrga --enable-shared --disable-static --enable-gnutls --enable-libass --enable-libfreetype --enable-libmp3lame --enable-libopus --enable-libdav1d --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libx265 --enable-chromaprint --enable-frei0r --enable-gcrypt --enable-gmp --enable-ladspa --enable-lcms2 --enable-libaom --enable-libaribb24 --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libdc1394 --enable-libdvdnav --enable-libdvdread --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libglslang --enable-libgme --enable-libgsm --enable-libiec61883 --enable-libjack --enable-libmodplug --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenjpeg --enable-libopenmpt --disable-libplacebo --enable-libpulse --enable-libqrencode --enable-librist --enable-librsvg --enable-librubberband --enable-librtmp --enable-libshine --enable-libsmbclient --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libsrt --enable-libtesseract --enable-libtheora --enable-libtwolame --enable-libv4l2 --enable-libwebp --enable-libxcb --enable-libxcb-shm --enable-libxcb-xfixes --enable-libxcb-shape --enable-libxvid --enable-libxml2 --enable-libzimg --enable-libzvbi --enable-lv2 --enable-libmysofa --enable-openal --enable-opencl --enable-opengl --enable-pocketsphinx --extra-cflags=-Wno-incompatible-pointer-types --extra-version=rkmpp+b187bf5 --enable-cross-compile --arch=aarch64 --target-os=linux --cross-prefix=aarch64-linux-gnu- --host-cc=gcc --disable-vulkan
  libavutil      60. 26.103 / 60. 26.103
  libavcodec     62. 28.103 / 62. 28.103
  libavformat    62. 12.103 / 62. 12.103
  libavdevice    62.  3.103 / 62.  3.103
  libavfilter    11. 14.103 / 11. 14.103
  libswscale      9.  5.103 /  9.  5.103
  libswresample   6.  3.103 /  6.  3.103
Hardware acceleration methods:
vdpau
vaapi
drm
opencl
rkmpp
```