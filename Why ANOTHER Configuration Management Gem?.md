We reviewed [some other gems](/thekompanee/chamber#alternatives), and while each fit a specific need
and each did some things well, none of them met all of the criteria that we felt
we (and assumed others) needed.

**Our Ten Commandments of Configuration Management**

<img src="https://akiajm7spx4gtbhaxe3qcomhaystacksoftwarearp.s3.amazonaws.com/photos/readmes/ten-commandments.png" align="right" />

1. Thou shalt be configurable, but [use conventions so that configuration isn't
   necessary](Basic-Usage#convention-over-configuration)
1. Thou shalt [seamlessly work with Heroku](Heroku) or other deployment platforms, where custom
   settings must be stored in [environment variables](Environment-Variable-Compatibility)
1. Thou shalt seamlessly work with [Travis CI](TravisCI) and other cloud CI platforms
1. Thou shalt not force users to use arcane
   [long_variables_to_keep_their_settings_organized](Accessing-Settings)
1. Thou shalt not require users keep a separate repo or cloud share sync [just to
   keep their secure settings updated](Encrypting-Your-Settings)
1. Thou shalt not be bound to a single framework like Rails (it should be usable [in
   plain Ruby projects](Basic-Usage#in-a-plain-old-ruby-project))
1. Thou shalt have an [easy-to-use CLI](Command-Line-Reference) for scripting
1. Thou shalt easily integrate with Capistrano for deployments
1. Thou shalt be [well documented](/thekompanee/chamber/wiki) with full test coverage
1. Thou shalt not have to worry about [accidentally committing secure settings](Git-Commit-Hook)