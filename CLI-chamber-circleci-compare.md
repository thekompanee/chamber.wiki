Will use git's diff function to display the difference between what Chamber
knows about locally and what CircleCI currently has set.  This is very handy for
knowing what changes may be made if
[`chamber circleci push`](CLI-chamber-circleci-push) is executed.

## Example

```sh
chamber circleci compare --username='myghuser' --project='myreponame' --api-token="1234567890" --namespaces="production"
```
