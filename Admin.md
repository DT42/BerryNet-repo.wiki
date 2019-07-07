Notes

1. Add `.buildinfo` into local dev repository manually

    * `.buildinfo` is incuded in a changes file, so you will need it when running `dput` with a changes.
        * E.g., you want to migrate a package from distro1 to distro2, and you do not have the original source packages on hand.
    * `.buildinfo` is not included in a public repository by default because
        * It's only used for verifying that package is not modified manually, so it's secure.
        * It's not necessary for downloading binary or source package (`.dsc`).
        * So if you do not preserve it, you might have a trouble when running `dput` in the future.

Build BerryNet deb

* Steps to upgrade to 3.6.0 release for gbp repo.

    ```
    gbp clone --pristine-tar --debian-branch=debian/sid git@github.com:DT42/BerryNet.git
    cd BerryNet
    uscan
    gbp import-orig --pristine-tar ../berrynet_3.6.0.orig.tar.gz
    gbp dch
    git commit -a -s
    gbp buildpackage
    # modify package and commit.
    debclean ; gbp buildpackage
    gbp dch --release
    git commit -a -s
    gbp buildpackage --git-tag
    ```