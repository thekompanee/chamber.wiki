If deploying to a system which requires you to pull configuration values from
environment variables (eg Heroku), you won't be able to (or desire to) use all
of the values stored in the YAML files.  Instead, you're going to want to pull
certain values from environment variables.

Chamber allows you to do this easily.  It uses a simple formula for determining
what your setting's full name is and then looks for an environment variable
with that same name.  If it finds one, it will use that value rather than
consulting the YAML files.

**Example:**

Given a `settings.yml` file containing:

```yaml
smtp:
  server:   "example.com"
  username: "my_user"
  password: "my_pass"
```

If an environment variable is already set like so:

```sh
export SMTP_SERVER="myotherserverisapentium.com"
```

Then, when you ask Chamber to give you the SMTP server:

```ruby
Chamber[:smtp][:server]
# => "myotherserverisapentium.com"
```

It will return not what is in the YAML file, but what is in the environment
variable.

This flexibility allows you to specify the majority of your settings in
a [more convenient format like YAML](Why-YAML), while still providing
the ability to specify sensitive settings through environment variables.