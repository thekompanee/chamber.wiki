Will remove any environment variables from Heroku that Chamber knows about. This
is useful for clearing out Chamber-related settings without touching Heroku
addon-specific items.

## Example

```sh
chamber heroku clear --namespaces="production" --app="my-heroku-app"
```
