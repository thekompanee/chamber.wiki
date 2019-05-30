As we described [previously](CircleCI), working with CircleCI environment variables
is tedious at best.  Chamber gives you a few ways to help with that.

## Subcommands

| Command                                   | Description                                                                                                                                                    |
| ---                                       | ---                                                                                                                                                            |
| [`clear`](CLI-chamber-circleci-clear)     | Remove all environment variables from a CircleCI app that Chamber knows about (including those holding Chamber keys)                                           |
| [`push`](CLI-chamber-circleci-push)       | Send (or overwrite) environment variables on a CircleCI app based on Chamber's settings or push your private keys to an app                                    |
| [`pull`](CLI-chamber-circleci-pull)       | Retrieve all environment variables for a CircleCI app and store them in a file. This helps you bootstrap moving to Chamber from an environment variable setup. |
| [`compare`](CLI-chamber-circleci-compare) | Compare your CircleCI app's environment variables with those in your Chamber settings.  It can help with deciding whether or not to do a `push`.               |

## CircleCI Common Options

| Option  | Alt       | Description                                                                                                                                |
| ---     | ---       | ---                                                                                                                                        |
| `--app` | (or `-a`) | CircleCI application name for which you would like to affect its environment variables.<br/><br/>**Example:** `--app=my-circleci-app-name` |
