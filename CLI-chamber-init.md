Init can be used to initialize a new application/project with everything that
Chamber needs in order to run properly.  This includes:

* Creating a [public/protected/private keypair](Keypair-Encryption)
* Setting the proper permissions on the the newly created keypair
* Adding the private key to the project's `.gitignore` file
* Creating a template `settings.yml` file

## Example

```sh
chamber init
```
