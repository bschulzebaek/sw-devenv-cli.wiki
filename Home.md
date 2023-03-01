Welcome to the sw-devenv-cli wiki!

## Setup

### Prerequisites

* [Git](https://git-scm.com/)
* [Nix, devenv](https://devenv.sh/getting-started/)
* [Optional: Cachix](https://devenv.sh/getting-started/) (Speed up installations)
* [Optional: direnv](https://developer.shopware.com/docs/guides/installation/devenv#direnv) (If accessing projects manually, skip running `devenv shell`)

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

Create a `config.local.yaml` file to override default properties.

| Property | Description | Default |
| ------- | ----------- | -------- |
| base.directory | Shopware instances are stored here. | "/home/$USER/.swdev-projects"<br>Note for Mac users: This option needs to be replaced with an absolute path for now. |
| base.remote | The Git remote to use for cloning new instances. | "git@github.com:shopware/platform.git" |
| devenv.ports.start | Only use ports in this range for new instances. Use with `devenv.ports.end` | 8000 |
| devenv.ports.end | Only use ports in this range for new instances. Use with `devenv.ports.start` | 10000 |

#### Changing devenv config

By default, this tool will copy the `devenv.template.nix` file into every project it creates (and replace placeholders with proper ports). 

You should not directly change this file, since your changes will be lost after every update. Instead, you can create a copy named `devenv.template.local.nix` inside the `sw-devenv-cli` directory. 
* This file always has priority over the default file and will be copied to project directories instead
* It is ignored by Git

Please refer to the official [devenv](https://devenv.sh/basics/) and nix documentation for further information regarding package options.

During the copy process, the following placeholders are replaced in order to make each devenv config work in parallel. 

| Placeholder Name | Description |
| ------- | ----------- |
| `__HOST_PORT__` | |
| `__DATABASE_PORT__ `| |
| `__ADMINER_PORT__` | |
| `__REDIS_PORT__` | |