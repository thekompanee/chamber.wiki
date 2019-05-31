This command will take your current settings and push them to Heroku as
environment variables that Chamber will be able to understand.

For more information on pushing to Heroku, see the [Heroku Integration](Heroku) page.

> **Note:** To see exactly how Chamber sees your settings as environment
> variables, see the [`chamber show`](#CLI-chamber-show) command.

## Example

```sh
chamber heroku push --namespaces="production" --app="my-heroku-app"
```
