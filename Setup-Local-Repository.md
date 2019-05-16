To testing or debugging a package, local repository is useful.

1. Create local repo by mini-dinstall
1. Setup local repo

    Create `/etc/apt/sources.list.d/local.list`

    ```
    deb file:///home/debug/archive xenial/
    deb-src file:///home/debug/archive xenial/
    ```

1. `sudo apt update`