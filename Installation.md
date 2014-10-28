Add this line to your application's Gemfile:

```ruby
gem 'chamber'
```

And then execute:

```sh
$ bundle
```

Or install it yourself as:

```sh
$ gem install chamber
```

Once the gem is installed, you'll want to add it to your project.  To do this,
type:

```sh
chamber init
```

This does a few things:

* creates a public key called `.chamber.pem.pub`
* creates a [protected key](Protected-Keys) called `.chamber.pem.enc`
* creates a private key called `.chamber.pem`
* adds the protected and private keys to your `.gitignore` file so they
  aren't accidentally checked in
* creates a `settings.yml` file to get you started

_Note: *Keep the private key safe* since anyone who has it will be able to
decrypt any settings that Chamber encrypts for you._