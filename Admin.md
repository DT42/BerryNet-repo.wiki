Notes

1. Add `.buildinfo` into local dev repository manually

    * `.buildinfo` is incuded in a changes file, so you will need it when running `dput` with a changes.
        * E.g., you want to migrate a package from distro1 to distro2, and you do not have the original source packages on hand.
    * `.buildinfo` is not included in a public repository by default because
        * It's only used for verifying that package is not modified manually, so it's secure.
        * It's not necessary for downloading binary or source package (`.dsc`).
        * So if you do not preserve it, you might have a trouble when running `dput` in the future.