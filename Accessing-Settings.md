Once Chamber loads your settings from your YAML files, you will
have access to those settings through the `Chamber` class.

**Example:**

Given a `settings.yml` file containing:

```yaml
smtp:
  server:   "example.com"
  username: "my_user"
  password: "my_pass"
```

can be accessed as follows:

```ruby
Chamber[:smtp][:server]
# => example.com
```

or via object notation syntax:

```ruby
Chamber.env.smtp.server
# => example.com
```

> __Note:__ The entirety of the Wiki will use object notation for consistency.
