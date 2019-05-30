Will remove any environment variables from CircleCI that Chamber knows about. This
is useful for clearing out Chamber-related settings without touching CircleCI
addon-specific items.

## Example

```sh
chamber circleci clear --namespaces="production" --username='myghuser' --project='reponame' --api-token='123456'
```
