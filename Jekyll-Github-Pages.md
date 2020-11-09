# Making a Blog

I work on a variety of projects and write copious notes and documentation along the way but never quite make it to the final step of documenting the final products. I've attempted to create blogs on many different platforms with varying levels of cost and complexity, but I've always come back to using static site generators.

## Types of Blogs:

I won't go into great detail here but it's worth mentioning the benefits and drawbacks of static site generators (SSG) like Jekyll over full Content Management Systems (CMS) like Wordpress. For simplicity you can view a static site generator as a happy medium between the basic html pages you created as your web site in your high school tech class and a full managed website with databases, servers and the sorts. 

This is a general pros and cons list of using Jekyll + Github Pages over something like Wordpress with a web host:

### Static Site Generator Pros

- Free
- Simple / Lightweight
- Integrates with Github

### Static Site Generator Cons

- Simple/Limited options for plugins
- Potential SEO limitations
- Lacks an admin page - requires more manual management

### Content Management System Pros

- Lots of Support/Plugins
- Easy / WYSIWYG
- SEO
- Administration panels

### Content Management System Cons

- Cost Money
- Subject to 3rd parties
- Can be bloated

Both options are good, it's really just a matter of what platform will fit the best for what you are trying to accomplish. I personally see static site generators used more in the technical world with portfolios and tech blogs. I use Github regularly for projects so it makes sense for me to use Jekyll with Github Pages. 

## Creating this Blog

One of the simplest ways to create a blog is to use a Jekyll theme that someone already created and then modify and add your own content to make it your own. You can create and manage everything directly through the Github web interface but I find it easier to test and troubleshoot locally on my computer before pushing to my Github repository. 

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

I am using the flexible-jekyll theme by Artem Sheludko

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
