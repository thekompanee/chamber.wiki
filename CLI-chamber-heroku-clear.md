Will remove any environment variables from Heroku that Chamber knows about. This
is useful for clearing out Chamber-related settings without touching Heroku
addon-specific items.

> **Note:** This will also clear out any Chamber private keys in your
> environment.

## Example

```sh
chamber heroku clear --namespaces="production" --app="my-heroku-app"
```
