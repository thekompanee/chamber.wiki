When deploying to Travis CI, it has similar environment variable requirements as
Heroku, however Travis allows the encryption of environment variables before
they are stored in the .travis.yml file.  This allows for that file to be
checked into git without worrying about prying eyes figuring out your secret
information.

To execute this, simply run:

```sh
chamber travis secure
```

This will add `secure` entries into your `.travis.yml` file.  Each one will
contain one environment variable.

_**Warning:** Each time you execute this command it will delete all secure
entries under 'env.global' in your `.travis.yml` file._

_**Note:** For the full set of options, see [The chamber Command Line
App](#the-chamber-command-line-app) below._