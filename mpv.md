Run in terminal:
```
sudo apt install mpv -y
```
And start in terminal:
```
mpv -hwdec=rkmpp-copy filename.mp4
```
To avoid having to constantly add option hwdec, you need to add option
```
hwdec=rkmpp-copy 
```
to the file located at the /home/$USER/.config/mpv/mpv.conf (~/.config/mpv/mpv.conf).