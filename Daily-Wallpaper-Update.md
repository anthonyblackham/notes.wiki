script:

wallpaper.sh

```
#!/bin/sh

wget https://sdo.gsfc.nasa.gov/assets/img/latest/latest_4096_0171.jpg -O /home/user/Pictures/wallpaper/latest_4096_0171.jpg

gsettings set org.gnome.desktop.background picture-uri file:////home/user/Pictures/wallpaper/latest_4096_0171.jpg
```