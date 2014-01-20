Running a Slices app on Heroku requires a few things: an Amazon CloudFront account, a Mongo database, a Github repository and a Heroku app. This involves configuring a few things in different places - but it's a one-time process, and everything will run smoothly once it's done.

## Heroku

Create a free [Heroku](http://www.heroku.com) account and install the [Heroku Toolbelt](https://toolbelt.heroku.com/).

If you haven't already, create a [Github](http://www.github.com) account. Once you have an account, you can [create a repository](https://github.com/new) for your project by following the instructions.

Once you've committed your Slices site to Github, we'll need to create a Heroku app for the site to reside in:
    ```bash
    $ heroku create mywebsite
    ```

## CloudFront

CloudFront allows us to manage and serve assets like images, stylesheets and Javascript files through an optimised server. This will speed up your site and cut down on configuration.

Create an [Amazon Web Services](http://aws.amazon.com/) account and visit the CloudFront [control panel](https://console.aws.amazon.com/cloudfront/home).

Once you're logged in, click 'Create distribution', and select 'Web' as the delivery method.

In the 'Origin Domain Name' field, enter the Heroku address you create in the previous step; in the example above, that would be http://mywebsite.herokuapp.com. Substitute 'mywebsite' for your Heroku app's name and click 'Create Distribution'.

The Distribution will take about 10-15 minutes for Amazon to set up, but once it has, you can configure your Rails app to use it. In `config/environments/production.rb`, there is a commented-out line beginning 'config.action_controller.asset_host'. Copy the 'Domain Name' field of your distribution, un-comment the asset_host line and set it to your CloudFront Domain Name.
    ```ruby
    config.action_controller.asset_host = '<DOMAIN NAME>.cloudfront.net'
    ```

That's all it takes to get CloudFront up and running!

## Mongo

By default, Heroku apps use Postgres databases, while Slices uses a Mongo database. To get our app up and running, we need to configure Heroku slightly to reflect this. Run this command:
    ```bash
    $ heroku addons:add mongohq:sandbox
    ```

And add this code to `config/mongoid.yml`:
    ```yml
    production:
      uri: <%= ENV['MONGOHQ_URL'] %>
    ```

## Deploying

After all that, we're almost there! All that remains is to deploy the app:
    ```bash
    $ git push heroku master
    ```

Finally, seed Slices' starting data:
    ```bash
    $ heroku run rake slices:seed
    ```

Awesome! Run `heroku open` to see your website in all its glory, and visit '/admin' to start adding content.

## Creating slices/styling your app

Slices are created locally, committed to Github then deployed to Heroku before they can be used on your live site. The same goes for CSS changes. For more information about creating slices, have a look at the [Slices wiki](https://github.com/withassociates/slices/wiki).
