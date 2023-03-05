All listed commands are a subcommand to `swdev`, so they are called like `swdev create 6.5-test --branch 6.5.0.0`.

| Command | Description | Arguments | |
| ------- | --------- | ----------- |-- |
| create \<name> | Create a new shopware platform clone and add pre-configured devenv config files to it. | --branch | Clone a specific Shopware branch. |
| create-config \<name> | Create a new devenv.local.nix config file.<br>This is useful, if you manually cloned Shopware or want to reset the config.<br>This command will assign new ports for to setup. | -y | Confirm overriding config. |
| delete \<name> | Completely remove the project directory and all local git branches. | | |
| help | List all available commands. |-||
| list | List all local instances. |-||
| self-update | Run `git fetch && git pull` in the swdev directory. |-||
| shell \<name> | Open the devenv shell for the specified instance. Requires `swdev start` to be run first and in parallel.<br>Calls `devenv shell` internally. |||
| start \<name> | Start the devenv process for the specified instance.<br>Calls `devenv up` internally. | --quiet, -q | **WIP**: Run `devenv up` in the background. |
| stop \<name> | Stops the devenv process of the specified instance. |||
