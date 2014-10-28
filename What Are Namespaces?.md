If, when running your app, you would like to have certain settings loaded only
under specific circumstances, you can use Chamber's namespaces.

**Example:**

```ruby
Chamber.load( :basepath   => Rails.root.join('config'),
              :namespaces => {
                :environment => ::Rails.env } )
```

Namespaces also work from the command line:

**Example:**

```sh
chamber show --namespaces $RAILS_ENV
```

Settings for a namespace may be specified one of two ways: as a [separate file](File-Based-Namespaces)
or [inline](Inline-Namespaces).