Will use git's diff function to display the difference between what Chamber
knows about locally and what Heroku currently has set.  This is very handy for
knowing what changes may be made if
[`chamber heroku push`](CLI-chamber-heroku-push) is executed.

## Example

```sh
chamber heroku compare --namespaces="production" --app="my-heroku-app"
```
