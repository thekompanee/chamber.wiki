`chamber init` can be used to initialize a new application/project with
everything that Chamber needs in order to run properly.  This includes:

* Creating a [public/protected/private keypair](Keypair-Encryption)
* Setting the proper permissions on the the newly created keypair
* Adding the private key to the project's `.gitignore` file
* Creating a template `settings.yml` file

## Example: Simple

This generates a single default keypair.  It's what most people will want to
start off with.

```sh
chamber init
```

## Example: Multiple Keys for Multiple Namespaces

This generates a default key, a key for `production` as well as a key for my
local machine whose hostname is `quakeroats`.

```sh
chamber init --namespaces="production quakeroats"
```
