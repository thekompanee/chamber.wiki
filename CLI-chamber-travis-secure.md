Travis CI allows you to use the public key on your Travis repo to encrypt items
as environment variables which you would like for Travis to be able to have
access to, but which you wouldn't necessarily want to be in plain text inside of
your repo.

This command takes the settings that Chamber knows about, encrypts them, and
puts them inside of your `.travis.yml` at which point they can be safely
committed.

> **WARNING:** This will delete *all* of your previous `secure` entries under
> 'env.global' in your `.travis.yml` file.

## Example

```sh
chamber travis secure --namespaces="continuous_integration"
```
