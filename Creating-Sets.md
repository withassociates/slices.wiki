Start by creating a set slice using the generator:

```shell
$ rails generate slice post_set
```

Then create your set page:

```ruby
$ rails console
> SetPage.create(:name => 'Blog', :path => '/blog', :layout => 'default', :parent => Page.home)
```

If the page you’d like to make the home of your set already exists, you can convert it into a set page"

```ruby
$ rails console
> Page.find_by_path('/blog').update_attributes(:_type => 'SetPage')
```

Now’s a good time to restart the app server.

Restarted? Good, so check the sitemap and you’ll see your page, but you won’t yet see the "Index Template" and "Entry Template" virtual pages. To create these, click on your page and add your new "Post Set" slice to the page. Save and go back to the sitemap.

Now you have "Index Template" and "Entry Template", click on "Entry Template" and add to it the "Placeholder" slice. This determines where the content appears when you view individual posts (or, more generally, entries within a set).
