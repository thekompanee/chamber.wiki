## Why Do We Need to Encrypt Our Settings?

Certain settings you will want to keep from prying eyes.  Unlike other
configuration management libraries, Chamber doesn't require you to keep those
files separate.  You can check *everything* into your repo.

Why is keeping your secure files separate a pain?  Because you must keep those
files in sync between all of your team members who are deploying the app.
Either you have to use a separate private repo, or you have to use something
like a Dropbox share.  In either case, you'd then symlink the files from their
locations into your application.  What. A. Pain.

Chamber uses public/private encryption keys to seamlessly store any of your
configuration values as encrypted text.  The only file that needs to be synced
*once* between developers is the private key.  And even that file would only be
needed by the users deploying the application.  If you're deploying via CI,
Github, etc, then technically no developer needs it.