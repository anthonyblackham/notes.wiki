R has been referenced in a lot of articles and posts I've read so I figured this was a good excuse to learn how to use it. 

Installing R on Pop OS (ubuntu based):

```
sudo apt-get install r-base
```

install scripting tools

```
sudo apt-get install littler
```

Installing devtools:

```
sudo apt-get install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
sudo -i R
install.packages('devtools')
```

Install rayshader:

```
devtools::install_github("tylermorganwall/rayshader")
```

Leaflet tools:

```
devtools::install_github("rstudio/leaflet")
```

Html Widgets:

```
install.packages("htmlwidgets")
```

install rgdal

```
sudo apt-get install libgdal-dev libproj-dev
sudo -i R
install.packages('rgdal')
```

av package

```
install.packages('av')
```

imagemagick install:

```
sudo apt-get install libmagick++-dev
install.packages('magick')
```

Test Rayshader with this test.R

```
your code here
```

