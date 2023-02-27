Create a `config.local.yaml` file to override default properties.

| Property | Description | Default |
| ------- | ----------- | -------- |
| base.directory | Shopware instances are stored here. | "/home/$USER/.swdev-projects" |
| base.remote | The Git remote to use for cloning new instances. | "git@github.com:shopware/platform.git" |
| devenv.ports.start | Only use ports in this range for new instances. Use with `devenv.ports.end` | 8000 |
| devenv.ports.end | Only use ports in this range for new instances. Use with `devenv.ports.start` | 10000 |