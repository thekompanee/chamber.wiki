This command will take your current settings and push them to CircleCI as
environment variables that Chamber will be able to understand.

For more information on pushing to CircleCI, see the [CircleCI Integration](CircleCI) page.

> **Note:** To see exactly how Chamber sees your settings as environment
> variables, see the [`chamber show`](CLI-chamber-show) command.

## Example

```sh
chamber circleci push --keys --username='myghuser' --project='myreponame' --api-token="1234567890"
```
