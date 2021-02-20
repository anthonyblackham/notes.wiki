Installing QGIS on POP OS 20.10

```
sudo add-apt-repository "deb https://qgis.org/debian groovy main"
```


```
wget -qO - https://qgis.org/downloads/qgis-2020.gpg.key | sudo gpg --no-default-keyring --keyring gnupg-ring:/etc/apt/trusted.gpg.d/qgis-archive.gpg --import
sudo chmod a+r /etc/apt/trusted.gpg.d/qgis-archive.gpg
```

```
sudo apt-get update && sudo apt-get install qgis python-qgis  
```