As long as the private key is in your application's root directory,
you can access your secure settings just as you would any other
setting.

The only difference is that you omit the `_secure_` part of the name.

So if, in your YAML, you had:

```yaml
# settings.yml

_secure_my_secure_key_name: 8239f293r9283r9823r92hf9823hf9uehfksdhviwuehf923uhrehf9238
```

Then you would access it like so:

```ruby
Chamber.env.my_secure_key_name
# => 'my secure value'
```