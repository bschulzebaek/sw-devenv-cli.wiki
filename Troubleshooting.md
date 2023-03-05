### Devenv can't restart if original terminal is closed ([see also](https://github.com/cachix/devenv/issues/303))

> Currently this needs to be resolved manually, e.g. by deleting the `.dirvenv` directory inside the project, and by killing the remaining processes manually. The used ports can be found in the projects `direnv.local.nix` file.<br><br>In some cases this can be resolved by sending SIGTERM (`kill -15 $pid`) to the pid found in `<project-dir>/.devenv/state/devenv.pid`.

### I see the following error page after running `swdev start`
![image](https://user-images.githubusercontent.com/23453578/221707812-4413184c-cec5-4aac-839c-df4198e09fb5.png)

> This is a good sign! This just means that you created a new project and need to set it up. Open a new terminal session, run `swdev shell --name <name>` and `composer setup`.

### Caddy can't bind to port 80

![image](https://user-images.githubusercontent.com/23453578/222973536-bde57f29-790e-4c57-8563-7704fc4742f1.png)

> You have a service that is already listening to port 80 and thus is blocking swdev. If you can't kill the process, you can also disable v-hosts in the swdev config and use ports instead. See the `useVhost` option in the [config section](https://github.com/bschulzebaek/sw-devenv-cli/wiki#configuration-optional) for more information.