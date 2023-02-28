All listed commands are a subcommand to `swdev`, so they are called like `swdev create --name 6.5-test --branch 6.5.0.0`.

| Command | Description | Arguments | |
| ------- | --------- | ----------- |-- |
| create | foo bar | --name | Name of the project directory. The name will be used for most further commands.  |
||| --branch | Clone a specific Shopware branch. |
| create-config | Create a new devenv.local.nix config file.<br>This is useful, if you manually cloned Shopware or want to reset the config.<br>This command will assign new ports for to setup. | --name | |
| delete | Completely remove the project directory and all local git branches. | --name | |
| help | List all available commands. |-||
| list | List all local instances. |-||
| self-update | Run `git fetch && git pull` in the swdev directory. |-||
| shell | Open the devenv shell for the specified instance. Requires `swdev start` to be run first and in parallel. Depending on your shell configuration this command will prompt your password.<br>Calls `devenv shell` internally. | --name ||
| start | Start the devenv process for the specified instance.<br>Calls `devenv up` internally. | --name ||
||| --quiet, -q | **WIP**: Run `devenv up` in the background. |
| stop | Stops the devenv process of the specified instance. | --name ||
