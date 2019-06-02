# Dependencies
## Build Dependencies

- C compiler (gcc tested)
- C standard library (glibc tested)
- pkg-config
- make
- ncurses (Tested on ncurses 5 and 6)

## Runtime Dependencies
- ncurses (ncurses 5 and 6 tested)
- C standard library (glibc tested)

# Installation

## Arch Linux

RepoCalc is available in the [AUR](https://aur.archlinux.org/packages/repocalc/). To install on Arch, make sure you have `base-devel` installed, then do:

```bash
$ git clone https://aur.archlinux.org/repocalc
$ cd repocalc
$ makepkg -si
```

## From Source

If you want to customize RepoCalc or it is not currently available through your system's package manager, this is how you install it from source. Ensure you have make, gcc, ncurses, pkgconf, and glibc installed, then run:

```bash
git clone https://github.com/drdonahue/repocalc
cd repocalc
make
sudo make install
```

This will install RepoCalc and its manpage under /usr/local. You can change this path by setting the PREFIX variable when doing make install/uninstall (eg. `make PREFIX=/usr/bin install`), or change the value in config.mk. If you want to edit the flags for compatibility with other systems, you can change these settings in config.mk prior to building.

If this process fails for any reason, please report it to the [Issues Page](https://github.com/drdonahue/repocalc/issues). Please include in the report:
- What operating system you are running (Linux disro, BSD, etc.)
- Your C standard library and version
- Your C compiler and version
- Your pkg-config version
- Your ncurses version (see man ncurses)

I hope for this program to be installable on as wide a base as possible, so I will attempt to fix any issues with the build process on other systems.



