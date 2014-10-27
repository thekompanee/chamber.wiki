If you're deploying to Heroku, they won't let you upload custom config files. If
you do not have your config files all stored in your repo, or some of your
settings are encrypted, it becomes more difficult to gain access to that
information on Heroku.

To solve this problem, Heroku allows you to set environment variables in your
application.  Unfortunately this has the [nasty side effect of being a pain to
deal with](#why-yaml).

Fortunately, Chamber allows you to organize your environment variables in
separate files and [access them easily using hash or object notation](wiki),
however at the same time, it provides a convenient way to push all of those
sensitive configuration settings up to Heroku as environment variables.

When Chamber accesses those same hash/object notated config values, it will
first look to see if an associated environment variable exists.  If it does, it
will use that in place of any values inside of the config files as [described
above](#using-existing-environment-variables).

To update Heroku with all the proper environment variables so that your app
works as expected, run the following from the root of your app:

```sh
chamber heroku push
```

And all of your settings will be converted to environment variable versions
and set on your Heroku app.

_**Note:** For the full set of options, see [The chamber Command Line
App](#the-chamber-command-line-app) below._