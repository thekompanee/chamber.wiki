Will display the list of environment variables that you have set on your
Heroku instance.

This is similar to just executing `heroku config --shell` except that you can
specify the following option:

| Option             | Description                                                                                                                                                                                                                                                                |
| ---                | ---                                                                                                                                                                                                                                                                        |
| `--into` | The file which the pulled settings will be copied into.  This file *will* be overridden. |

> **Note:** Eventually `--into` will be parsed into YAML that Chamber can load
> straight away, but for now, it's basically just redirecting the output.

## Example

```sh
chamber heroku pull --app="my-heroku-app" --into="/path/to/my/app/heroku.config"
```
