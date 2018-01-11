Will verify that any items which are marked as secure (eg `_secure_my_setting`)
have secure values.  If it appears that one does not, the user will be prompted
as to whether or not they would like to encrpyt it.

This command differs from other tasks in that it will process all files that
match Chamber's conventions and not just those which match the passed in
namespaces.

## Example

```sh
chamber secure
```
