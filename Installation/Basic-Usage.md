## Zero Configuration

By default Chamber only needs a base path to look for settings files.  From
that path it will search for:

* The file `<basepath>/settings.yml`
* The file `<basepath>/settings.yml.erb`
* Any files ending in `.yml` or `.yml.erb` in the `<basepath>/settings`
  directory

## In a Ruby Project or Ruby Gem

```ruby
Chamber.load basepath: '/path/to/my/application'
```

That's all you have to do.  In this case (as defined
[above](#zero-configuration)) will load `/path/to/my/application/settings.yml`,
etc.

## In a Rails Project

You do not have to do anything.  Chamber's Rails plugin will:

* auto-configure itself to point to the `config` directory (therefore it
  would load `<app_base_dir>/config/settings.yml`, etc).
* use the value of `RAILS_ENV` and/or `Rails.env` to 
  [load settings scoped for that environment](What-Are-Namespaces%3F)
* determine the hostname of the system it's running on and
  [load settings scoped to that hostname](What-Are-Namespaces%3F)

## In a Rails Engine

Add Chamber to the dummy application just as you would as if it was a
regular Rails app and it will just work.  You can put your config settings
in `test/dummy/config/settings.yml` (or `spec/dummy/config/settings.yml`)
and Chamber will do the right thing.

## In a Sinatra Project

\# TODO

## In a Padrino Project

\# TODO

## In a Hamani Project

\# TODO
