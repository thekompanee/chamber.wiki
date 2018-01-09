If you have a bit of structure that you _absolutely must_ keep from prying eyes,
simply add the `_secure_` onto the top level hash key and Chamber will work just
as you'd expect.

```yaml
# settings.yml

_secure_smtp:
  username: 'my_username'
  password: 'my_password'
```

Running `chamber secure` would turn this into something like:

```yaml
# settings.yml

_secure_smtp: 8239f293r9283r9823r92hf9823hf9uehfksdhviwuehf923uhrehf9238
```

However you could still access it as:

```ruby
Chamber.env.smtp.username
# => 'my_username'
```
