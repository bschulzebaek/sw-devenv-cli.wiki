All listed commands are a subcommand to `swdev`, so they are called like `swdev create 6.5-test --branch 6.5.0.0`.

| Command | Description | Arguments | |
| ------- | --------- | ----------- |-- |
| create \<name> | Create a new shopware platform clone and add pre-configured devenv config files to it. | --branch | Clone a specific Shopware branch. |
| create-config \<name> | Create a new devenv.local.nix config file.<br>This is useful, if you manually cloned Shopware or want to reset the config.<br>This command will assign new ports to the setup. | -y | Confirm overriding config. |
| delete \<name> | Completely remove the project directory and all local git branches. Make sure to push any working branches beforehand! | | |
| help | List all available commands. |-||
| info \<name> | List all services for the specified instance. |-||
| list | List all local instances. |-||
| open \<name> | Open the specified instance in your default browser. WIP: This command might not work depending on your operating system. Use swdev info <name> in this case. |-||
| self-update | Runs `git fetch && git pull` in the swdev directory. |-||
| shell \<name> | Open the devenv shell for the specified instance. Requires `swdev start` to be run first and in parallel.<br>Calls `devenv shell` internally. |||
| start \<name> | Start the devenv process for the specified instance.<br>Calls `devenv up` internally. | --quiet, -q | **WIP**: Run `devenv up` in the background. |
| stop \<name> | Stops the devenv process of the specified instance.
You can also hit `CTRL+C` in the terminal if the `swdev start` process is not hidden. |||
