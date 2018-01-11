## Chamber Security Pre-Commit Hook

When working with settings security, if a secure setting is ever accidentally
committed to the repository, it's no longer secure.  And when making commits,
it's a definite possibility that a developer may forget that they should have
secured a setting, only to type `git push` before they do.

In order to keep this from happening, we've built official Chamber support into
the _excellent_ [overcommit][overcommit_github] gem.

You can enable it by creating an `.overcommit.yml` file and adding:

```yaml
ChamberSecurity:
  enabled: true
```

Whenever you commit any of your settings files, the hook will confirm that all
`_secure_` settings have been encrypted.  If they have not, the commit will
abort.

## Chamber Verification Pre-Commit Hook

When working with [settings verification](Verifying-Settings), it's important to
remember to let the Approver know that settings have changed and that the
current file signature will no longer match.

In order to help remind the developer of this, we've added an official Chamber
verification pre-commit hook to [overcommit][overcommit_github].

You can enable it by creating an `.overcommit.yml` file and adding:

```yaml
ChamberVerification:
  enabled: true
```

Whenever you commit any of your settings files, the hook will warn the user that
the signature no longer matches and that the Approver needs to be notified.

If you'd like to specify the name and email address of the Approver, you can add
that to the configuration:

```yaml
ChamberVerification:
  enabled:        true
  approver_name:  "Jeff Felchner"
  approver_email: "jeff@example.com"
```

[overcommit_github]: https://github.com/brigade/overcommit
