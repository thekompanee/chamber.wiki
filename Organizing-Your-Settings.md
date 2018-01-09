We recommend starting with a single `settings.yml` file. Once this file begins
to become too unwieldy, you can begin to extract common options (let's say SMTP
settings) into another file (perhaps `settings/smtp.yml`).

### Full Example

Let's walk through how you might use Chamber to configure your SMTP settings:

```yaml
# config/settings.yml

redis:
  url: 'redis://cache.example.com'

database:
  url: 'https://db.example.com'
```

```yaml
# config/settings/smtp.yml

default: &shared
  smtp:
    headers:
      X-MYAPP-NAME: My Application Name
      X-MYAPP-STUFF: Other Stuff

development:
  <<: *shared
  smtp:
    username: my_dev_user
    password: my_dev_password

staging:
  <<: *shared
  smtp:
    username: my_staging_user
    password: my_staging_password

production:
  <<: *shared
  smtp:
    username: my_production_user
    password: my_production_password
```

Now you can access `username`, `password` and `headers` off of `smtp`. Assuming
you're running in `staging`, your results would look like so:

```ruby
Chamber.env.smtp.headers
# => { X-MYAPP-NAME: 'My Application Name', X-MYAPP-STUFF: 'Other Stuff' }

Chamber.env.smtp.username
# => my_staging_username

Chamber.env.smtp.password
# => my_staging_password
```
