If you would like to have items shared among namespaces, you can easily use
YAML's built-in merge functionality to do that for you:

```yaml
# settings.yml

default: &default
  smtp:
    headers:
      X-MYAPP-NAME: My Application Name
      X-MYAPP-STUFF: Other Stuff

development:
  <<: *default
  smtp:
    username: my_development_username
    password: my_development_password`

test:
  <<: *default
  smtp:
    username: my_test_username
    password: my_test_password`

staging:
  <<: *default
  smtp:
    username: my_staging_username
    password: my_staging_password`
```