To testing or debugging a package, local repository is useful.

1. Install mini-dinstall

    ```
    $ sudo apt install mini-dinstall
    ```

1. Create local repo by mini-dinstall

    ```
    $ cat ~/.dput.cf
    [local]
    fqdn = localhost
    method = local
    incoming = ~/archive/mini-dinstall/incoming
    allow_unsigned_uploads = 1
    post_upload_command = mini-dinstall --batch

    $ cat ~/.mini-dinstall
    [DEFAULT]
    archivedir = ~/archive/
    ```

1. Setup local repo

    Create `/etc/apt/sources.list.d/local.list`

    ```
    deb file:///home/debug/archive xenial/
    deb-src file:///home/debug/archive xenial/
    ```

1. `sudo apt update`