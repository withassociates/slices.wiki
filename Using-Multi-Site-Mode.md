## Testing a Site Locally

In the rails console:

```ruby
s = Site.where(domains: 'shoreditchhouse.com').first
s.redirects = false
s.domains << 'localhost'
s.save
```

## Working Within a Site's Scope

In the rails console:

```ruby
Site.within_domain 'shoreditchhouse.com' do
  Snippet.create(key: 'en.my.cool.key', value: 'cool')
end
# or...
s = Site.find_by_domain('shoreditchhouse.com')
s.within_context do
  Snippet.create!(key: 'en.my.cool.key', value: 'cool')
end
```