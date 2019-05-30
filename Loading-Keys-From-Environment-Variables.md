Chamber provides many ways to make it easy for you to sync your settings to
something like [Heroku](Heroku), [Travis](TravisCI), or [CircleCI](CircleCI),
but all of that syncing and verification of settings is an added step to the
workflow that generally doesn't provide many benefits.

For almost every deploy you simply want to say:

> Whatever my YAML file contains is what I want to run when I deploy.  There may
> be a couple exceptions where I would like values in environment variables to
> take precedence over those YAML settings.

And for this use case, syncing everything is overkill.  Instead, Chamber allows
you to send _only_ your private key.  This will be stored server side with
whatever service you send it to.  Then, when your application runs, Chamber will
first look to see if the environment variable containing the private key exists,
if it does, it will use its contents to decrypt your settings.

## Getting Started

> **Note:** Full information on the CLI commands listed here are available in
> the [CLI reference](CLI-Overview) and in the integration sections
> listed above.

In all of our other examples in this guide, we've assumed that we're running
Chamber on a server where we have direct access to the filesystem.  On systems
like CI and Heroku, this is much less the case and, if we want to provide our
keypairs, we need a different way.

### Keys as Environment Variables

When Chamber encrypts or decrypts values, it doesn't _just_ look for key files,
it also (and in fact _first_) looks for special environment variables.

In the case of the default key, it looks for:

* `CHAMBER_KEY`
* `CHAMBER_PUBLIC_KEY`

In the case of namespaced keys, it looks for:

* `CHAMBER_NAMESPACE_KEY`
* `CHAMBER_NAMESPACE_PUBLIC_KEY`

where `NAMESPACE` would be replaced by the actual namespace (eg `PRODUCTION`)
(if you haven't read up on namespaced keys, you can do so
[here](Namespaced-Key-Pairs)).

These environment variables should contain the _verbatim_ data stored in the
corresponding key file.

If you're deploying, you _only_ need to set the private key.  This means that if
you're only using the default Chamber key, the only environment variable you
need to set is `CHAMBER_KEY`.

## Sending Your Private Keys

So now that we know we _can_ set our private keys as environment variables, how
do we do it?

Well, unfortunately, for many services, environment variables can't be
multi-line strings and therefore the way that we overcome that limitation on
each one is slightly different.

If you want to skip to the easy way, scroll [here](#with-chambers-cli).

### Heroku

```sh
heroku config:set --app="yourapp" CHAMBER_KEY="$(cat .chamber.pem)"
```

and you would repeat that command for all the keys you'd like to upload.

### Travis

For Travis you actually encrypt the key file with your Travis key, then add
a bit of script to your `.travis.yml` to make it decrypt during the build.

```sh
gem install travis

travis encrypt-file --add before_install .chamber.pem .chamber.pem.travis
```

The new file and changes to your `.travis.yml` file are then committed to the
repository.

### CircleCI

For CircleCI you have to know that it doesn't support multi-line environment
variables, and because the keys are multi-line, you need to know what to do to
deal with that.

```sh
username="jeff"
project="myproject"
circle_api_token="1234567890"

curl --request "POST" "https://circleci.com/api/v1.1/project/github/${username}/${project}/envvar?circle-token=${circle_api_token}" \
     --header  "Content-Type: application/json" \
     --verbose \
     --data    @- << EOF
       {
         "name":  "CHAMBER_KEY",
         "value": "$(cat .chamber.pem | perl -p -e 's/\n/\\n/g')"
       }
EOF
```

And then you have to remember to add a code snippet to your CircleCI
configuration to make it convert the environment variable on launch.

### With Chamber's CLI

Fortunately Chamber makes this easier.  You don't have to remember the nuances,
all you have to do is call the service with a `--keys` flag.

```sh
# Heroku

chamber heroku push --only-keys

# Travis

chamber travis secure --only-keys

# CircleCI

chamber circleci push --only-keys
```
