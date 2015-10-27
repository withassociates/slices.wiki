Slices requires Ruby, MongoDB and ImageMagick. If you don't have them installed, follow this [guide](https://github.com/withassociates/slices/wiki/Installation) before beginning.

We'll need to create a Rails project:

    $ cd ~/Projects     # or wherever you store git repositories
    $ gem install rails -v '~> 3.2.0'
    $ rails _3.2.19_ new mywebsite -JOT
    $ cd mywebsite

Then, install the Slices gem. Add this line to your Gemfile:
```
gem 'slices'
```

And run `bundle install`.

Run this command to install Slices, and follow the instructions:
```
rails generate slices:install
```

At the end of this process we should have a new Slices project with a git repository created, gems installed, database seeded and ready to run:

    $ cd ~/Projects/mywebsite
    $ foreman start

Visit http://localhost:5000/admin to begin using Slices.

The next step is to create some [slices](https://github.com/withassociates/slices/wiki/Creating-Slices) - there are more guides in the [Wiki](https://github.com/withassociates/slices/wiki).