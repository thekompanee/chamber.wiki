As we described [previously](CircleCI), working with CircleCI environment variables
is tedious at best.  Chamber gives you a few ways to help with that.

> **Note:** Don't forget that you can run `chamber circleci --help` for contextual information.

## Subcommands

| Command                                   | Description                                                                                                                                                    |
| ---                                       | ---                                                                                                                                                            |
| [`clear`](CLI-chamber-circleci-clear)     | Remove all environment variables from a CircleCI app that Chamber knows about (including those holding Chamber keys)                                           |
| [`push`](CLI-chamber-circleci-push)       | Send (or overwrite) environment variables on a CircleCI app based on Chamber's settings or push your private keys to an app                                    |
| [`pull`](CLI-chamber-circleci-pull)       | Retrieve all environment variables for a CircleCI app and store them in a file. This helps you bootstrap moving to Chamber from an environment variable setup. |
| [`compare`](CLI-chamber-circleci-compare) | Compare your CircleCI app's environment variables with those in your Chamber settings.  It can help with deciding whether or not to do a `push`.               |

## CircleCI Common Options

| Option        | Alt       | Description                                                                                         |
| ---           | ---       | ---                                                                                                 |
| `--api-token` | (or `-t`) | The API token to access your CircleCI project.<br/><br/>**Example:** `--api-token=123456`           |
| `--project`   | (or `-p`) | The project name in your VCS (eg Github).<br/><br/>**Example:** `--project=myghreponame`            |
| `--username`  | (or `-u`) | The user/organization name in your VCS (eg Github).<br/><br/>**Example:** `--username=myghusername` |
| `--vcs-type`  | (or `-v`) | The type of VCS your project is using.<br/><br/>**Example:** `--vcs-type=github`                    |
