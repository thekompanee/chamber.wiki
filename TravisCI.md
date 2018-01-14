TravisCI makes it difficult (but not impossible) to manipulate the file system
on which your tests run.

Chamber provides two options.

## Option 1: Push Your Private Key

By far the easiest way to sync your settings to Travis is to encrypt your
private key files.  Each Travis account has its own shared symmetrical
encryption key.  This allows for your private key files to be encrypted _and
checked into version control._  Once it's in the repo, whenever the Travis build
is run, it will decrypt the files and everything will run exactly as it should.

This option is performed _once_ and then you never have to think about it again.

To make this happen, run the following command:

```sh
chamber travis secure --keys
```

> **Note:** This command requires you have the [Travis gem][travis_gem]
> installed and that it be already logged into your Travis account.

## Option 2: Secure Your Settings in `travis.yml`

Because Chamber [prefers environment variables](Environment-Variables) if they
exist for a particular setting, and because Chamber also [coerces those
variables](Environment-Variable-Coercions) into the correct type, if Travis has
access to the decrypted values as environment variables, everything will work as
if all the settings in your YAML files were decrypted.

To add environment variables to all Travis builds that are equivalent to the
decrypted values of your settings, run the following from the root of your app:

```sh
chamber travis secure
```

This will modify your `.travis.yml` file by adding `secure` entries.  Each of
which contains a single (encrypted with your Travis key) environment variable.

> **WARNING:** Each time you execute this command it will delete all secure
> entries under 'env.global' in your `.travis.yml` file.

> **Note:** For the full set of options, see
> [the Chamber CLI Reference](CLI-chamber-travis-secure).

[travis_gem]: https://rubygems.org/gems/travis
