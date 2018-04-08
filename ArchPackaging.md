# Pure on Arch Linux

Permanent link to this page for bookmarking: https://pureaur.bitbucket.io

The [Pure](https://agraef.github.io/pure-lang/) packages for [Arch Linux](https://www.archlinux.org/) are maintained in the [Arch User Repositories][0] (AUR). This is a complete collection of all Pure-related packages, as well as a few dependencies which aren't packaged elsewhere. You can install directly from the AUR, e.g., with the [yaourt](https://wiki.archlinux.org/index.php/Yaourt) program, as follows:

    yaourt -S pure

Please note that this will build the package(s) from source, which may take a while. Of course, you can use your preferred [AUR helper program](https://wiki.archlinux.org/index.php/AUR_helpers) instead of yaourt, or just [download the build files](https://wiki.archlinux.org/index.php/Arch_User_Repository#Acquire_build_files) manually and use the [makepkg](https://wiki.archlinux.org/index.php/Makepkg) program to build and install the packages.

**Manjaro users:** For users of the Arch derivative [Manjaro](http://manjaro.org/) we also offer a complete collection of [binary packages](https://bitbucket.org/pureaur/pureaur.bitbucket.org/src) (x86_64 and i686) at Bitbucket. All you have to do to install from this repository is to add the following section to your `/etc/pacman.conf` file:

    [pure-aur]
    SigLevel = Never
    Server = https://pureaur.bitbucket.io/$arch

Then run `pacman -Sy` to synchronize your repository information. Once you've done this you'll also be able to install packages as usual with [pacman](https://wiki.archlinux.org/index.php/Pacman), e.g.:

    sudo pacman -S pure

Of course, you can also use Manjaro's [pamac](https://wiki.manjaro.org/index.php?title=Pamac), [octopi](http://wiki.manjaro.org/index.php?title=Octopi) or one of the other available [GUI frontends](https://wiki.archlinux.org/index.php/Pacman_GUI_Frontends) to pacman and/or makepkg instead.

**Arch users:** The binary packages for Manjaro often work on plain Arch systems as well. But since Manjaro is usually some 1-2 weeks behind the official Arch repositories, it's generally advisable to install the Pure packages directly from the AUR instead, so that they are compiled against the latest base libraries. (Real Arch users will prefer that method anyway.)

## EOL: 32 Bit Support

Please note that Arch and most of its derivatives don't support 32 bit systems any longer. As a result, while we still keep the 32 bit packages in this repository around for the time being, they won't be updated any longer. If you're still running a 32 bit Arch system, you should be able to install the latest version of these packages directly from the AUR instead, see below.

## Dependencies

All required dependencies should be readily available either in the official Arch repositories, in the binary Pure repositories (if you use those), or in the AUR. If you run into any missing dependencies then please let us know so that we can fix the issue.

**LLVM 3.5:** This legacy version of LLVM is currently required for Pure. It used to be available in the official Arch repositories, but recently got removed, so we now provide suitable packages both in the [AUR](https://aur.archlinux.org/packages/?O=0&SeB=B&K=llvm35) and in the binary Pure repositories (look for the [clang35](https://bitbucket.org/pureaur/pureaur.bitbucket.org/raw/master/x86_64/clang35-3.5.2-5-x86_64.pkg.tar.xz), [llvm35](https://bitbucket.org/pureaur/pureaur.bitbucket.org/raw/master/x86_64/llvm35-3.5.2-5-x86_64.pkg.tar.xz) and [llvm35-libs](https://bitbucket.org/pureaur/pureaur.bitbucket.org/raw/master/x86_64/llvm35-libs-3.5.2-5-x86_64.pkg.tar.xz) packages). **NOTE:** If you install these from the AUR, please note that llvm35 is a split package, thus you need to use an AUR helper such as aurman which supports that kind of thing (yaourt doesn't), or download a [snapshot](https://aur.archlinux.org/cgit/aur.git/snapshot/llvm35.tar.gz) and install manually using makepkg.

## Package Groups and Meta-Packages

At the time of this writing, the AUR Pure collection consists of some 60 packages, which includes the Pure interpreter, online documentation, addon modules and utilities, as well as various useful dependencies which aren't available elsewhere, such as Faust and Gnocl. To make it easier to handle the amount of packages available, we offer various **package groups** and **meta-packages** which both enable you to manage entire collections of Pure-related packages. At present the following package groups are provided:

* pure-base: interpreter, standard library, documentation and emacs mode
* pure-graphics: interfaces for graphics and GUI programming
* pure-math: interfaces to various 3rd party mathematical software
* pure-multimedia: interfaces to audio, MIDI, OSC, Faust, Pd
* pure-util: basic support utilities and libraries
* pure-web: interfaces for database and web programming
* pure-complete: the whole shebang

When installing from the binary package repository, you can use pacman to install an entire package group at once, using a command like the following:

    sudo pacman -S pure-base

There's also a pure-complete package group which lets you install the full Pure system in one go:

    sudo pacman -S pure-complete

In a similar fashion, you can remove an entire package group with a single command, e.g.:

    sudo pacman -R pure-multimedia

It is also possible to list all the packages contained in a specific group as follows:

    pacman -Sg pure-math

Please note that these facilities only work with the *binary* package repository, because the AUR doesn't support package groups right now.

Therefore, and as an alternative, we also provide a collection of Debian-style [meta-packages](https://aur.archlinux.org/packages/?K=pure-meta) which represent the same package collections. Each meta-package is simply an empty package which pulls in the packages from the corresponding group as its dependencies. For instance, when installing from the AUR using yaourt:

    yaourt -S pure-meta-base

There's also a [pure-meta-complete](https://aur.archlinux.org/packages/pure-meta-complete/) package which pulls in all the other meta-packages and thus installs the entire package collection:

    yaourt -S pure-meta-complete

The end result is pretty much the same as with package groups, but meta-packages work with both the AUR and the binary package repository, so if you install from AUR sources then this is the only way to go. Moreover, meta-packages can be updated if the collection of packages in a group changes, so that a subsequent upgrade using `pacman -Syu` or `yaourt -Syua` will automatically install any new packages in each package group. Last but not least, the meta packages also provide you with a quick way to install entire package groups with pamac, octopi or one of the other graphical pacman/yaourt frontends.

The downside is that meta-packages have hard dependencies on all the packages in the group, so that individual packages from a group can't be uninstalled unless the corresponding meta-package is removed as well. The Pure meta-packages are in their own pure-meta package group, so that they can all be removed at once using the following command:

    sudo pacman -R pure-meta

## Packages Built from Repository Sources

For users who like to live on the bleeding edge there are the [pure-git](https://aur.archlinux.org/packages/pure-git/) and [pure-docs-git](https://aur.archlinux.org/packages/pure-docs-git/) packages which will install the latest snapshots of the interpreter and the online documentation from Pure's Git repository:

    yaourt -S pure-git pure-docs-git

Please note that these packages aren't included in any of the package groups discussed above, so if you want to use them you'll have to install them separately, either beforehand, or by swapping out the pure and pure-docs packages if you already installed these or the pure-complete or pure-base package groups.

## The Rolling Pure Release

If you really want *all* the greatest and latest stuff, there's also a complete alternative set of packages built straight from the latest repository sources. This also includes all the addon modules and utilities. The packages are all created from a single PKGBUILD which can be found [here](https://bitbucket.org/purelang/pkgbuild/src/HEAD/pure-complete-git).

**Manjaro users:** We provide ready-made binary packages at Bitbucket. In order to use these, configure your pacman.conf as follows (note that the pure-aur repo is still needed as well for the various dependencies):

    [pure-aur-git]
    SigLevel = Never
    Server = https://pureaur.bitbucket.io/git/$arch

    [pure-aur]
    SigLevel = Never
    Server = https://pureaur.bitbucket.io/$arch

The Pure packages in the `pure-aur-git` repository are organized in the same way as those in the `pure-aur` repository, but the package groups and meta-packages all have an additional `-git` suffix. So they can be installed as follows:

    sudo pacman -S pure-complete-git

Or, if you prefer the meta-package:

    sudo pacman -S pure-meta-complete-git

This will give you a kind of "rolling release" of the Pure system, since the packages are updated regularly if there are any worthwhile changes in the source code repository.

**Arch users:** Again, the binary packages in the `pure-aur-git` repository will likely work on plain Arch systems as well. But of course you can also build the rolling release yourself from source. However, the process is a bit more involved because there are some bootstrapping issues (some parts of the Pure system are needed to build it). Also, the AUR doesn't support split packages very well, so you'll have to download the PKGBUILD manually. We also recommend getting the accompanying Makefile which simplies the process. You can download these as follows:

    wget https://bitbucket.org/purelang/pkgbuild/raw/HEAD/pure-complete-git/{PKGBUILD,Makefile}

Then please follow the instructions in the Makefile which explains the compilation process in detail.

## Package Maintenance

Alastair Pharo <asppsa at gmail.com> is our current AUR packaging overlord. Please mail him or post to the [Pure mailing list](http://groups.google.com/group/pure-lang) if you have any questions concerning Pure's AUR packaging. We also have a special [pure-aur mailing list](http://www.freelists.org/list/pure-aur) for the Pure AUR package maintainers at freelists.org, so if you have a question or would like to get involved, you can also subscribe to this list and post a message there. We're always looking for people who would like to provide a helping hand by adopting one or more AUR packages to maintain. There is a whole bunch of packages to look after, so this provides an easy way that any Arch user can contribute to the project.

The current list of packages can be found by using the search function of the [AUR website][0]. We also have a git repository with all the Pure-related package builds; you can find that [here](https://bitbucket.org/purelang/pkgbuild). The repository also offers some infrastructure for automated builds and uploads of source and binary packages.

To make it easier for potential contributors, Alastair has written up some basic instructions for those who are new to Arch packaging. You can find these below.

## A Quick Introduction to AUR Packaging

The basic AUR wiki pages to read are the [AUR User Guidelines][1] and the [Arch Packaging Standards][2].

The gist is that there are source packages, which are `.tar.gz` files that generally only contain a folder with the same name as the package, and a single file in that folder called `PKGBUILD`, which is a special bash script that contains a bunch of variable assignments and function definitions. The [packaging standards][2] document gives the details on what is and isn't allowed in a `PKGBUILD` file.

The source package is built into a binary package by extracting it somewhere, changing into the directory containing the `PKGBUILD` file, and running `makepkg` (comes with Arch). `makepkg` will by default create a binary package for the platform you are on at the time. You can then install that into your system using `pacman -U <package file>`. When you install a package from AUR using `yaourt`, it is just a wrapper for the above steps.

Hence, you can download and extract a source package (or create a fresh `PKGBUILD`), alter the `PKGBUILD` file, run `makepkg`, and then install the resulting package in order to test your `PKGBUILD` files without uploading them to the AUR first.

There are a couple of other things:

- You can install a helper tool call `namcap` that inspects `PKGBUILD` files for various common issues. This is highly recommended.

- You can use `yaourt` to download and extract source packages for you. E.g.: `yaourt -G pure`.

- If you're making a package from scratch, you would probably want to copy the `PKGBUILD` prototype from the [Arch Packaging Standards][2].

- Once you're happy with the package, you need to make the source package in order to submit it to AUR. You do this with `makepkg -S`.

- Uploading packages into AUR is a pain to do using the web interface, so many people use the `burp` tool (this can be installed using `pacman`).

[0]: https://aur.archlinux.org/packages/?SeB=m&K=pure-aur&PP=100
[1]: https://wiki.archlinux.org/index.php/AUR_User_Guidelines
[2]: https://wiki.archlinux.org/index.php/Arch_Packaging_Standards
