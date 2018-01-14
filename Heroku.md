Because Heroku doesn't give you the ability to manually send files to a deploy,
if you've secured any settings with Chamber, those settings will not be able to
be decrypted... in theory.

Fortunately Chamber gives you two options when working with Heroku deployments.

## Option 1: Push Your Private Key

By far the easiest way to sync your settings to Heroku is to use
[private keys in environment variables](Loading-Keys-From-Environment-Variables).

This option is performed once and then you never have to think about it again.

To make this happen, run the following command:

```sh
chamber heroku push --keys --app="yourappname"
```

Chamber will create environment variables on that app that correspond to
Chamber's conventions.  From that point forward, when you load your app, Chamber
will find those environment variables, read the key data from them, and use that
to decrypt your settings directly from the YAML.

## Option 2: Push Settings to Heroku Via Environment Variables

Because Chamber [prefers environment variables](Environment-Variables) if they
exist for a particular setting, and because Chamber also [coerces those
variables](Environment-Variable-Coercions) into the correct type, if you push
the decrypted versions of your settings to Heroku as environment variables,
everything will work as if all the settings in your YAML files were decrypted.

To update Heroku with all the proper environment variables so that your app
works as expected, run the following from the root of your app:

```sh
chamber heroku push --app="yourappname"
```

And all of your settings will be converted to environment variable versions
and set on your Heroku app.

> **Note:** There are more commands available to help you work with Heroku than
> just `push`. For the full set, see
> [the Chamber CLI Reference for Heroku](CLI-chamber-heroku).
