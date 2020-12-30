One of the great things about Chamber is that it gives you both security and
readability in your settings files, but there are certainly cases where you may
_want_ to obfuscate the structure of some of your settings.

If this is your use case, Chamber can handle it. Simply add the `_secure_` onto
the top level hash key and Chamber will work just as you'd expect.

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
Chamber.dig!('smtp', 'username')
# => 'my_username'
```
