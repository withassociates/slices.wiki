This guide is for creating a staging site that will become a live site. For this example we're going to use Cafe Boheme.

# Step 0. Build a VM

Speak to Erin about this (for now).

# Step 1. Add app to VM via Puppet

Now that we have a virtual machine we need to create a Puppet manifest.  Checkout the puppet repo `git@github.com:withassociates/bitfield_puppet.git`

Create a new file at `modules/apps/manifests/cafe_boheme_2013.pp` Note the 2013 on the end, this allows us to use 2014 or 2015 when the site is redesigned. If a site's likly to have a major change more then once a year then use the season `summer_2013`.

Then paste in the following:

```puppet
# Cafe Boheme 2013 Rails app
class apps::cafe_boheme_2013 {
  rails::app { 'cafe_boheme_2013':
    primary_domain             => 'www.cafeboheme.co.uk',
    other_domains              => 'cafeboheme.co.uk cafe-boheme.staging.withassociates.com',
    redirect_to_primary_domain => false,
    match_text                 => 'Cafe',
    username                   => 'cafe-boheme',
    password                   => 'cafe-boheme',
  }
}
```

* `rails::app { 'cafe_boheme_2013` This is used for the location of the app on the filesystem e.g. `/var/www/cafe_boheme_2013`
* `primary_domain` The main domain for the site, when `redirect_to_primary_domain` is `true` the `other_domains` will redirect here.
* `other_domains` Domains for which the server will respond with this app
* `redirect_to_primary_domain` if the server should redirect users to the `primary_domain`
* `match_text` A snippet of text that will be automatically checked for and if it doesn't appear the monitoring systems will show the app as being down
* `username` (optional) If the site is in development it's good practice to add a username and password otherwise Google will find and spider it! The convention is to use the first segment of the staging domain.
* `password` (optional) 

Now we need to add the app definition to a vm, this is done in the `manifests/nodes.pp`

```puppet
node 'public-01.soho.withassociates.uk0.bigv.io' inherits server {
  include apps::cafe_boheme_2013
}
```

After committing the changes we need to apply them to the vm. This is done with the `Rake` tasks:

```bash
rake apply CLIENT=public-01.soho.withassociates.uk0.bigv.io
```

* `CLIENT` the full hostname of the vm

Currently there's a bug in the apply script in that it doesn't reload the webserver's config. So for now you'll need to ssh onto the vm and run the following

```bash
ssh public-01.soho.withassociates.uk0.bigv.io
sudo killall nginx; sleep 1; sudo service nginx start
```

Now the app is configured on the rm.

# Step 2: DNS

If the site needs a staging domain we need to add this to the With Associates domain. The DNS server is [TinyDNS](http://tinydns.org), and here's a [record builder](http://anders.com/projects/sysadmin/djbdnsRecordBuilder/)

Checkout the `Bytemark_DNS` repo at `ssh://lorne.config/git/Bytemark_DNS.git`. Next we need to add the following to `data/staging.withassociates`

```tinydns
Ccafe-boheme.staging.withassociates.com:public-01.soho.withassociates.uk0.bigv.io:300
```

* `C` means CNAME, the vm hostname is easier to remember then the ip address
* `cafe-boheme.staging.withassociates.com` is the staging domain
* `public-01.soho.withassociates.uk0.bigv.io` the vm hostname
* `300` TTL in seconds, having a low TTL makes it easier to move the staging site

# Step 3: Capistrano

Now back in the app's repo, we need co configure Capistrano.

Create a file in the root of the repo called `Capfile` and add the following:
```ruby
load 'deploy'
load 'config/deploy'
```

Next create a file `config/deploy.rb` and add the following:

```ruby
require 'bundler/capistrano'
load 'deploy/assets'

set :application, "cafe_boheme_2013"
set :repository,  "ssh://lorne.config/git/a1533_Cafe_Boheme.git"
set :vm,          "public-01.soho.withassociates.uk0.bigv.io"
set :deploy_to,   "/var/www/#{application}"
set :scm,         :git
set :user,        "deploy"
set :branch,      "master"
set :deploy_via,  :remote_cache

role :web, vm
role :app, vm
role :db,  vm, :primary => true

namespace :wa do

  desc "Finalizes update by copying configuration files"
  task :finalize_update, :roles => [ :app, :web, :db ] do
    cmd = %w(mongoid).collect do |name|
      "cp #{shared_path}/config/#{name}.yml #{current_release}/config"
    end
    run cmd.join(' && ')
  end
  after "deploy:finalize_update", "wa:finalize_update"

end

namespace :deploy do
  task :start do ; end
  task :stop do ; end
  task :restart, :roles => :app, :except => { :no_release => true } do
    run "touch #{File.join(current_path,'tmp','restart.txt')}"
  end
end

```

* `:application` The name of the application, this is the same as used in the Puppet manifest
* `:repository` The url of the Git repository
* `:vm` the hostname of the vm

Once this is added run the following:

```bash
cap deploy:setup deploy
```

* `deploy:setup` this runs the Capistrano setup tasks, 
* `deploy` this deploys the app, any misconfiguration errors will show here

If the deploy tasks runs successfully then commit the changes.

The final step is the seed the database on the vm,

```bash
cap ssh:deploy
bundle exec rake slices:seed RAILS_ENV=production
```

Now the app is readyThis guide is for creating a staging site that will become a live site. For this example we're going to use Cafe Boheme.

# Step 0. Build a VM

Speak to Erin about this (for now).

# Step 1. Add app to VM via Puppet

Now that we have a virtual machine we need to create a Puppet manifest.  Checkout the puppet repo `git@github.com:withassociates/bitfield_puppet.git`

Create a new file at `modules/apps/manifests/cafe_boheme_2013.pp` Note the 2013 on the end, this allows us to use 2014 or 2015 when the site is redesigned. If a site's likly to have a major change more then once a year then use the season `summer_2013`.

Then paste in the following:

```puppet
# Cafe Boheme 2013 Rails app
class apps::cafe_boheme_2013 {
  rails::app { 'cafe_boheme_2013':
    primary_domain             => 'www.cafeboheme.co.uk',
    other_domains              => 'cafeboheme.co.uk cafe-boheme.staging.withassociates.com',
    redirect_to_primary_domain => false,
    match_text                 => 'Cafe',
    username                   => 'cafe-boheme',
    password                   => 'cafe-boheme',
  }
}
```

* `rails::app { 'cafe_boheme_2013` This is used for the location of the app on the filesystem e.g. `/var/www/cafe_boheme_2013`
* `primary_domain` The main domain for the site, when `redirect_to_primary_domain` is `true` the `other_domains` will redirect here.
* `other_domains` Domains for which the server will respond with this app
* `redirect_to_primary_domain` if the server should redirect users to the `primary_domain`
* `match_text` A snippet of text that will be automatically checked for and if it doesn't appear the monitoring systems will show the app as being down
* `username` (optional) If the site is in development it's good practice to add a username and password otherwise Google will find and spider it! The convention is to use the first segment of the staging domain.
* `password` (optional) 

Now we need to add the app definition to a vm, this is done in the `manifests/nodes.pp`

```puppet
node 'public-01.soho.withassociates.uk0.bigv.io' inherits server {
  include apps::cafe_boheme_2013
}
```

After committing the changes we need to apply them to the vm. This is done with the `Rake` tasks:

```bash
rake apply CLIENT=public-01.soho.withassociates.uk0.bigv.io
```

* `CLIENT` the full hostname of the vm

Currently there's a bug in the apply script in that it doesn't reload the webserver's config. So for now you'll need to ssh onto the vm and run the following

```bash
ssh public-01.soho.withassociates.uk0.bigv.io
sudo killall nginx; sleep 1; sudo service nginx start
```

Now the app is configured on the rm.

# Step 2: DNS

If the site needs a staging domain we need to add this to the With Associates domain. The DNS server is [TinyDNS](http://tinydns.org), and here's a [record builder](http://anders.com/projects/sysadmin/djbdnsRecordBuilder/)

Checkout the `Bytemark_DNS` repo at `ssh://lorne.config/git/Bytemark_DNS.git`. Next we need to add the following to `data/staging.withassociates`

```tinydns
Ccafe-boheme.staging.withassociates.com:public-01.soho.withassociates.uk0.bigv.io:300
```

* `C` means CNAME, the vm hostname is easier to remember then the ip address
* `cafe-boheme.staging.withassociates.com` is the staging domain
* `public-01.soho.withassociates.uk0.bigv.io` the vm hostname
* `300` TTL in seconds, having a low TTL makes it easier to move the staging site

# Step 3: Capistrano

Now back in the app's repo, we need co configure Capistrano.

Create a file in the root of the repo called `Capfile` and add the following:
```ruby
load 'deploy'
load 'config/deploy'
```

Next create a file `config/deploy.rb` and add the following:

```ruby
require 'bundler/capistrano'
load 'deploy/assets'

set :application, "cafe_boheme_2013"
set :repository,  "ssh://lorne.config/git/a1533_Cafe_Boheme.git"
set :vm,          "public-01.soho.withassociates.uk0.bigv.io"
set :deploy_to,   "/var/www/#{application}"
set :scm,         :git
set :user,        "deploy"
set :branch,      "master"
set :deploy_via,  :remote_cache

role :web, vm
role :app, vm
role :db,  vm, :primary => true

namespace :wa do

  desc "Finalizes update by copying configuration files"
  task :finalize_update, :roles => [ :app, :web, :db ] do
    cmd = %w(mongoid).collect do |name|
      "cp #{shared_path}/config/#{name}.yml #{current_release}/config"
    end
    run cmd.join(' && ')
  end
  after "deploy:finalize_update", "wa:finalize_update"

end

namespace :deploy do
  task :start do ; end
  task :stop do ; end
  task :restart, :roles => :app, :except => { :no_release => true } do
    run "touch #{File.join(current_path,'tmp','restart.txt')}"
  end
end

```

* `:application` The name of the application, this is the same as used in the Puppet manifest
* `:repository` The url of the Git repository
* `:vm` the hostname of the vm

Once this is added run the following:

```bash
cap deploy:setup deploy
```

* `deploy:setup` this runs the Capistrano setup tasks, 
* `deploy` this deploys the app, any misconfiguration errors will show here

If the deploy tasks runs successfully then commit the changes.

The final step is the seed the database on the vm,

```bash
cap ssh:deploy
bundle exec rake slices:seed RAILS_ENV=production
```

Now the app is ready 🎡.

# Step 4: ☕

What better way to wait for client feedback that sharing a round of hot drinks with your fellow sys admins.

