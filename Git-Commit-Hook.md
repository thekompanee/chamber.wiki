Chamber integration is officially built into
[overcommit](https://github.com/brigade/overcommit).  You can enable it by
creating an `.overcommit.yml` file and adding:

```yaml
ChamberSecurity:
  enabled: true
```

Whenever you commit any of your settings files, the hook will confirm that any
`_secure_` settings have been encrypted.