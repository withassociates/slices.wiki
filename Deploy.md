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

Step 2: DNS

If the site needs a staging domain we need to add this to the With Associates domain. The DNS server is [TinyDNS](http://tinydns.org), and here's a [record builder](http://anders.com/projects/sysadmin/djbdnsRecordBuilder/)

Checkout the `Bytemark_DNS` repo at `ssh://lorne.config/git/Bytemark_DNS.git`. Next we need to add the following to `data/staging.withassociates`

```tinydns
Ccafe-boheme.staging.withassociates.com:public-01.soho.withassociates.uk0.bigv.io:300
```

* `C` means CNAME, the vm hostname is easier to remember then the ip address
* `cafe-boheme.staging.withassociates.com* the domain
* `public-01.soho.withassociates.uk0.bigv.io` the vm hostname
* `300` TTL in seconds, having a low TTL makes it easier to move the staging site

Step 3: Capistrano