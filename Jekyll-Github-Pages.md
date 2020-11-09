### Installing Jekyll:

This is assuming an ubuntu based linux distro

Dependencies

```
sudo apt-get install ruby-full build-essential zlib1g-dev
```

Jekyll

```
sudo gem install jekyll bundler
sudo gem install jekyll-sitemap
sudo gem install jekyll-paginate
sudo gem install jemoji

```

### Using Jekyll

Lets just use this default theme as an example:

you can fork and download the content like so:

```
git clone https://github.com/artemsheludko/flexible-jekyll.git
```

go into working directory:

```
cd flexible-jekyll
```

Compile Pages:

```
jekyll serve
```

Your pages can now be viewed at 

http://127.0.0.1:4000/flexible-jekyll/

Then when you've made all your modifications and posts, you can compile the page and upload the compiled version to your gh-pages site
