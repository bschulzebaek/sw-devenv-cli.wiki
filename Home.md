Welcome to the sw-devenv-cli wiki!

## Table of Contents

* [Getting Started](https://github.com/bschulzebaek/sw-devenv-cli/wiki/Getting-Started)
* [Command Reference](https://github.com/bschulzebaek/sw-devenv-cli/wiki/Command-Reference)
* [Troubleshooting](https://github.com/bschulzebaek/sw-devenv-cli/wiki/Troubleshooting)

## Installation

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

### Configuration

Create a `config.local.yaml` file to override default properties.

| Property | Description | Default |
| ------- | ----------- | -------- |
| base.directory | Shopware instances are stored here. | "/home/$USER/.swdev-projects" |
| base.remote | The Git remote to use for cloning new instances. | "git@github.com:shopware/platform.git" |
| devenv.ports.start | Only use ports in this range for new instances. Use with `devenv.ports.end` | 8000 |
| devenv.ports.end | Only use ports in this range for new instances. Use with `devenv.ports.start` | 10000 |