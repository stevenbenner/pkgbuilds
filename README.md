# AUR PKGBUILDs

These are the PKGBUILD scripts that I maintain for myself and perhaps also
publish on the [Arch User Repository][aur] (AUR).

This software is licensed under the [MIT-0 license][license].

[aur]: https://aur.archlinux.org/
[license]: LICENSE.txt

## Package release process

The packages in this repository are maintained as a collection of git subtrees
managed by [aurpublish][aurpublish]. This tool makes it convenient to use a
single git repository track multiple packages, which are themselves git repos on
the AUR server.

It does this via git commit hooks installed on the local repo and a bash script
providing a couple management functions. This is process mostly transparent
during development, except for setup and syncing with the AUR git server.

[aurpublish]: https://github.com/eli-schwartz/aurpublish

### Preparing the local repository

Clone this repository and run the following command to install the hooks:

```sh
aurpublish setup
```

### Creating a new package

 1. Create a subdirectory in this repo with the package name.
 2. Put the PKGBUILD and any associated files in that directory.
 3. Commit the files normally.

The aurpublish hooks will generate and stage a .SRCINFO file automatically. As
well as prepare a good default commit message.

### Updating a package

Just make your changes and commit normally. Again, the hooks will take care of
the rest, including the .SRCINFO file.

### Uploading a package

Run the following command to push the changes to the AUR server:

```sh
aurpublish packagename
```
