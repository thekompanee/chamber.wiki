Let's say you load your settings like so:

```ruby
Chamber.load( :basepath   => Rails.root.join('config'),
              :namespaces => {
                :environment => ::Rails.env } )
```

During the load process, Chamber will not only try and load the file `config/settings.yml`,
it will _also_ try and load the file `config/settings-<environment>.yml`
where `<environment>` is whatever Rails environment you happen to be running.

If a file existed at `config/settings/amazon-s3.yml`, then Chamber would also try to load
`config/settings/amazon-s3-<environment>.yml`.