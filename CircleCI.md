CircleCI makes it difficult (but not impossible) to manipulate the file system
on which your tests run.

Chamber provides two options.

> **Note:** The commands below require you have created a CircleCI API token for
> your user.  You can create one [here][circleci_api_token_screen].

## Option 1: Push Your Private Key

CircleCI is probably the most difficult of our integrations to set up.  This is
partially because CircleCI doesn't allow multi-line environment variable values.
Because of this, there is a manual step that everyone has to do which involves
modifying their CircleCI configuration file to convert the environment variable
value to have newlines in it.

As with all our integrations, this option is performed _once_ and then you never
have to think about it again.

To make this happen, run the following command:

```sh
chamber circleci push --keys --username='myghuser' --project='myreponame' --api-token="1234567890"
```

Once that's complete, you'll need to add a `run` task to your CircleCI
configuration that looks something like this:

```yaml
run:
  name:              'Setup Chamber Key'
  working_directory: '~'
  command: |
    IFS="|"
    echo "export CHAMBER_KEY='$(echo -e $CHAMBER_KEY)'" >> $BASH_ENV
```

You'll need to add an `echo` line for every key that was pushed (if you're using
[namespaced keys](Namespaced-Key-Pairs)).

## Option 2: Push Settings to CircleCI Via Environment Variables

Because Chamber [prefers environment variables](Environment-Variables) if they
exist for a particular setting, and because Chamber also [coerces those
variables](Environment-Variable-Coercions) into the correct type, if you push
the decrypted versions of your settings to CircleCI as environment variables,
everything will work as if all the settings in your YAML files were decrypted.

To update CircleCI with all the proper environment variables so that your app
works as expected, run the following from the root of your app:

```sh
chamber circleci push --username='myghuser' --project='myreponame' --api-token="1234567890"
```

And all of your settings will be converted to environment variable versions
and set on your CircleCI app.

> **Note:** There are more commands available to help you work with CircleCI than
> just `push`. For the full set, see [the Chamber CLI
> Reference](CLI-chamber-circleci-push).

[circleci_api_token_screen]: https://circleci.com/account/api
