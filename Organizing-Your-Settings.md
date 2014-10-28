We recommend starting with a single `settings.yml` file. Once this file begins
to become too unwieldy, you can begin to extract common options (let's say SMTP
settings) into another file (perhaps `settings/smtp.yml`).

### Full Example

Let's walk through how you might use Chamber to configure your SMTP settings:

```yaml
# config/settings.yml

stuff:
  not: "Not Related to SMTP"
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
    _secure_username: my_staging_user
    _secure_password: my_staging_password

production:
  <<: *shared
  smtp:
    _secure_username: my_production_user
    _secure_password: my_production_password
```

Now you can access both `username` and `headers` off of `smtp`. Assuming you're running in `staging`, your results would look like so:

```ruby
Chamber[:smtp][:headers]
# => { X-MYAPP-NAME: 'My Application Name', X-MYAPP-STUFF: 'Other Stuff' }

Chamber[:smtp][:username]
# => my_staging_username

Chamber[:smtp][:password]
# => my_staging_password
```