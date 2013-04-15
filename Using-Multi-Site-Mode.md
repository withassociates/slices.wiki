## Testing a Site Locally

In the rails console:

```ruby
s = Site.where(domains: 'shoreditchhouse.com').first
s.redirects = false
s.domains << 'localhost'
s.save
```