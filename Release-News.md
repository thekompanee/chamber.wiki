Starting with `2.11.0` I'll be adding human-readable release notes in addition
to the `CHANGELOG`.

## 2.12.1 - January 15th, 2018

* Relax Thor's dependency requirement - @jrmhaig - [#55](https://github.com/thekompanee/chamber/pull/55)

## 2.12.0 - January 15th, 2018

* Added official [Sinatra and Padrino](Installation#in-a-sinatra-project)
  integrations.
* Added [`chamber sign`](CLI-chamber-sign) to allow users to sign their
  application settings with a special key and allow any developer to verify
  those settings without the special key.  Full documentation is
  [here](Verifying-Settings).
* Added ability to parse ISO8601 formatted environment variables and have
  them be converted into Ruby `Time` objects. See [Coercions](Coercions).

## 2.11.0 - January 12th, 2018

* [Namespaced Key Pairs](Namespaced-Key-Pairs) were added which allow users to
  specify more than one level of access to their settings.
* [`chamber init`](CLI-chamber-init) learned how to create keys for multiple
  namespaces.
* Environment variables can now be [coerced](Environment-Variable-Coercion) from
  multiple different types based on the type that was declared in the YAML file.
