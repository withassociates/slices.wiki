## Testing a Site Locally

In the rails console:

```ruby
s = Site.where(domains: 'shoreditchhouse.com')
s.redirects = false
s.domains << 'localhost'
s.save
```