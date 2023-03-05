Welcome to the sw-devenv-cli wiki!

## Setup

### Prerequisites

* [Git](https://git-scm.com/)
* [Nix, devenv](https://devenv.sh/getting-started/)
* [Optional: Cachix](https://devenv.sh/getting-started/) (Speed up installations)

### Installation

```bash
# e.g. cd /home/$USER/tools/
git clone https://github.com/bschulzebaek/sw-devenv-cli

# Symlink to the executable so you can call 'swdev' anywhere
sudo ln -s /<full-path>/sw-devenv-cli/swdev /usr/local/bin/swdev

# Validate installation
swdev
```

### Configuration (Optional)

#### Changing swdev config

Create a `config.local.yaml` file to override default properties. Changing the config requires restarting your projects.

| Property | Description | Default |
| ------- | ----------- | -------- |
| base.directory | Shopware instances are stored here. | "$HOME/swdev-projects/" |
| base.remote | The Git remote to use for cloning new instances. | "git@github.com:shopware/platform.git" |
| devenv.useVhost | 1 = \<project-name>.dev.localhost<br>0 = `localhost:port`. <br><br> Use `swdev info <name>` to see the host of a specific project. | 1 |
| devenv.useSsl | Enable SSL for Shopware. | 0 |
| devenv.ports.start | Only use ports in this range for new instances. Use with `devenv.ports.end` | 8000 |
| devenv.ports.end | Only use ports in this range for new instances. Use with `devenv.ports.start` | 10000 |

#### Changing devenv config

By default, this tool will copy the `devenv.template.nix` file into every project it creates and replace the placeholders mentioned below. 

You should not directly change this file, since your changes will be lost after every update. Instead, you can create a copy named `devenv.template.local.nix` inside the `sw-devenv-cli` directory. 
* This file always has priority over the default file and will be copied to project directories instead
* It is ignored by Git

Please refer to the official [devenv](https://devenv.sh/basics/) and nix documentation for further information regarding package options.

During the copy process, the following placeholders are replaced in order to make each devenv config work in parallel. 

| Placeholder Name | Description |
| ------- | ----------- |
| `__APP_PROTOCOL__` | |
| `__APP_URL__ `| Url or `localhost:port`, depending on your config.yaml |
| `__REDIS_PORT__` | |
| `__DATABASE_PORT__` | |
| `__ADMINER_PORT__` | |
| `__INSTALLER_PORT__` | |