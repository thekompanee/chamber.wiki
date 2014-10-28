Will display the list of environment variables that you have set on your
Heroku instance.

This is similar to just executing `heroku config --shell` except that you can
specify the following option:

* `--into`: The file which the pulled settings will be copied into.  This file
  *will* be overridden.

  _**Note:** Eventually this will be parsed into YAML that Chamber can load
  straight away, but for now, it's basically just redirecting the output._

  **Example:** `--into=/path/to/my/app/settings/heroku.config`

**Example:** `chamber heroku pull --app=my-heroku-app --into=/path/to/my/app/heroku.config`