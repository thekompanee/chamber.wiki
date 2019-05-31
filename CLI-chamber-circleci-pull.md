Will display the list of environment variables that you have set on your
CircleCI instance.

You can specify the following option:

| Option   | Description                                             |
| ---      | ---                                                     |
| `--into` | The file which the pulled settings will be copied into. |

> **Note:** Eventually `--into` will be parsed into YAML that Chamber can load
> straight away, but for now, it's basically just redirecting the output.

## Example

```sh
chamber circleci pull --username='myghuser' --project='myreponame' --api-token="1234567890" --into="/path/to/my/app/circleci.config"
```
