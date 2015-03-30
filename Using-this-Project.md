This project contains several different Vagrant boxes, to mirror the different environments on 3ev's servers. Each environment has its own branch.

To setup different environments, you'll need to have **one clone of this repo for each**, in different directories. You can then just checkout the branch for the environment you want to use, checking out a different branch for each clone.

An example directory on your host machine might look like:

```
- ~/Code
    - /servers
        - /tev-staging
            - Vagrantfile
        - /tev-production
            - Vagrantfile
```

####Shared folders

You should typically have one shared vhosts directory per box. Each directory will contain the projects that should be run on that box.

####Running multiple boxes at once

This project assumes you'll be running one box at a time (i.e stopping a server and starting the next one you want to work on). If you want to run multiple boxes at once, you'll want to change the SSH host and network IP for each.