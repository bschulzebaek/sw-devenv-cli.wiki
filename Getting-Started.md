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