| Command | Description | Arguments | |
| ------- | --------- | ----------- |-- |
| swdev create | foo bar | --name | Name of the project directory. The name will be used for most further commands.  |
||| --branch | Clone a specific Shopware branch. |
| swdev create-config | Create a new devenv.local.nix config file.<br>This is useful, if you manually cloned Shopware or want to reset the config.<br>This command will assign new ports for to setup. | --name | |
| swdev delete | Completely remove the project directory and all local git branches. | --name | |
| swdev help | List all available commands. |-||
| swdev list | List all local instances. |-||
| swdev shell | Open the devenv shell for the specified instance. Requires `swdev start` to be run first and in parallel. Depending on your shell configuration this command will prompt your password.<br>Calls `devenv shell` internally. | --name ||
| swdev start | Start the devenv process for the specified instance.<br>Calls `devenv up` internally. | --name ||
||| --quiet, -q | **WIP**: Run `devenv up` in the background. |
| swdev stop | Stops the devenv process of the specified instance. | --name ||
