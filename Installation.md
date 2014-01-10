### Installation

You need to install the [MongoDB](http://www.mongodb.org) database, [ImageMagick](http://www.imagemagick.org), and [Ruby](https://www.ruby-lang.org) 1.9.3.

To install mongodb and ImageMagick with [Homebrew](http://brew.sh):

    $ brew install mongodb ImageMagick  # this can take a while

We use rvm to manage different versions of ruby, so we'll install rvm and
then rvm will install ruby 1.9.3

    $ curl -L https://get.rvm.io | bash
    $ rvm install 1.9.3
    $ rvm use 1.9.3
    $ rvm gemset create slices
    $ rvm use 1.9.3@slices
