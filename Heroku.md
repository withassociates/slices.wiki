## Heroku

To run the app on Heroku we need to create an AWS bucket, Mongo database and a
Heroku app

## AWS

We'll need a single bucket to store the assets for the application. To create a
buck visit the [S3 Console](https://console.aws.amazon.com/s3/home?region=us-east-1)
click "Actions > Create Buck..."

Next edit the CORS Configuration. Select the bucket then click "Properties > Permissions > Add CORS Configuration"
Past the following XML into the text area
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <CORSRule>
            <AllowedOrigin>*</AllowedOrigin>
            <AllowedMethod>POST</AllowedMethod>
            <AllowedMethod>PUT</AllowedMethod>
            <AllowedMethod>GET</AllowedMethod>
            <AllowedHeader>*</AllowedHeader>
        </CORSRule>
    </CORSConfiguration>
    ```

Next we'll need to create a user, visit the [IAM Management Console](https://console.aws.amazon.com/iam/home?#s=Users)
Make a note of the Access Key Id and Secret Access Key.

Now we'll grant the user permissions to upload assets to the buck. Click the `with-project-docs` user in the table,
then click the "Permissions" tab, then "Attach User Polity > Custom Policy > Select" and then paste the following
into the textarea, and apply the policy.
    ```json
    {
      "Statement": [
        {
          "Sid": "Stmt1359384560245",
          "Action": [
            "s3:*"
          ],
          "Effect": "Allow",
          "Resource": [
            "arn:aws:s3:::with-project-docs",
            "arn:aws:s3:::with-project-docs/*"
          ]
        }
      ]
    }
    ```

## Setup Heroku

Install and configure the [Heroku Toolbelt](https://toolbelt.heroku.com)

Create the app on Heroku
    ```bash
    $ heroku create
    ```

Rename the app
    ```bash
    $ heroku apps:rename project-docs
    ```

## Mongo

Add a mongo database, in this example we're going to use MongoHQ
    ```bash
    $ heroku addons:add mongohq:sandbox
    ```
We need to add this to the `mongoid.yml` configutation file
    ```yml
    production:
      uri: <%= ENV['MONGOHQ_URL'] %>
    ```

## Paperclip

To configure Paperclip to use S3 we need to update the production configutaiton and
add the fog gem.  Add the following to the `Gemfile`
    ```ruby
    gem 'fog'
    ```

Next we need to update the production config to use set Paperclip to use Fog and
Rails to serve assets from the AWS bucket.

add the following to `config/environments/production.rb`
    ```ruby
    # Serve assets from S3 bucket
    config.action_controller.asset_host = "//#{ENV['AWS_BUCKET']}.s3.amazonaws.com"

    # Amazon S3 settings for Paperclip uploads
    config.paperclip_defaults = {
      :storage => :fog,
      :fog_directory => ENV['AWS_BUCKET'],
      :fog_public => true,
      :fog_credentials => {
        :provider => 'AWS',
        :aws_access_key_id => ENV['AWS_ACCESS_KEY_ID'],
        :aws_secret_access_key => ENV['AWS_SECRET_ACCESS_KEY'],
      }
    }
    ```

Now we need to add the AWS configuration to Heroku
    ```bash
    heroku config:add AWS_ACCESS_KEY_ID='your_key'
    heroku config:add AWS_SECRET_ACCESS_KEY='your_secret'
    heroku config:add AWS_BUCKET='with-project-docs'
    ```

## Asset Sync

We're going to use [Asset Sync](https://github.com/rumblelabs/asset_sync) to the output
of the Rails Asset Pipeline to AWS. So add the `asset_sync` gem to the `:assets` group
    ```ruby
    group :assets do
      gem 'asset_sync'
      ...
    ```

Next configure asset sync with environmental variables
    ```bash
    $ heroku config:add FOG_DIRECTORY=with-project-docs
    $ heroku config:add FOG_PROVIDER=AWS
    ```

Enable config vars to be available during compliation [user-env-compile](https://devcenter.heroku.com/articles/labs-user-env-compile)
    ```bash
    $ heroku labs:enable user-env-compile -a project-docs
    ```

## Application server

We need to specify an application server for Heroku to run the app. Here we're
going to use [Puma](http://puma.io) with upto 4 threads

Create a `Profile` with the following
    ```yaml
    web: bundle exec puma -t 1:4 -b tcp://0.0.0.0:$PORT
    ```

Add the following to `Gemfile`
    ```ruby
    gem 'puma'
    ```

then run
    ```bash
    $ bundle install
    ```

## Slices

While Slices resides in a private repo on GitHub, access is provided via an OAuth token. One per app, please.

Follow [this guide](https://gist.github.com/masonforest/4048732) to generate your token and add it to the Gemfile.

## Deploy

Deploy the app:

```bash
$ git push heroku master
```

Seed the starting data:

```bash
$ heroku run rake slices:seed
```