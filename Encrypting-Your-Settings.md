After running `chamber init` as described above, the hard work is done.  From
here on out, Chamber makes working with secure settings almost an afterthought.

When you create your configuration YAML file (or add a new setting to an
existing one), you can add a secure key by prefixing the key name with
`_secure_`, like so:

```yaml
# settings.yml

_secure_my_secure_key_name: 'my secure value'
```

To encrypt the secret with the key pair that you generated when you ran
`chamber init`, use the `chamber secure` command:

```sh
$ chamber secure
```

This will replace the plaintext secret with an encrypted version, looking
something like this:

```yaml
# settings.yml

_secure_my_secure_key_name: 8239f293r9283r9823r92hf9823hf9uehfksdhviwuehf923uhrehf9238
```

_Note: Chamber does its best to never reformat your YAML files, so you devs
with a bit of OCD can rest easy. :smile:_

Now, only users with the private key file can access the secret value.