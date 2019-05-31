As we described [previously](Heroku), working with Heroku environment variables
is tedious at best.  Chamber gives you a few ways to help with that.

> **Note:** Don't forget that you can run `chamber heroku --help` for contextual information.

## Subcommands

| Command                                 | Description                                                                                                                                                  |
| ---                                     | ---                                                                                                                                                          |
| [`clear`](CLI-chamber-heroku-clear)     | Remove all environment variables from a Heroku app that Chamber knows about (including those holding Chamber keys)                                           |
| [`push`](CLI-chamber-heroku-push)       | Send (or overwrite) environment variables on a Heroku app based on Chamber's settings or push your private keys to an app                                    |
| [`pull`](CLI-chamber-heroku-pull)       | Retrieve all environment variables for a Heroku app and store them in a file. This helps you bootstrap moving to Chamber from an environment variable setup. |
| [`compare`](CLI-chamber-heroku-compare) | Compare your Heroku app's environment variables with those in your Chamber settings.  It can help with deciding whether or not to do a `push`.               |

## Heroku Common Options

| Option  | Alt       | Description                                                                                                                            |
| ---     | ---       | ---                                                                                                                                    |
| `--app` | (or `-a`) | Heroku application name for which you would like to affect its environment variables.<br/><br/>**Example:** `--app=my-heroku-app-name` |
