# Dependencies
## Build Dependencies

- C compiler (gcc tested)
- C standard library (glibc tested)
- pkg-config
- make
- ncurses (Tested on ncurses 6)

## Runtime Dependencies
- ncurses (ncurses 6 tested)
- C standard library (glibc tested)

# Installation

Currently, RepoCalc is not in any distribution's repositories. To install from source:

```bash
git clone https://github.com/drdonahue/repocalc
cd repocalc
make
sudo make install
```

This will install RepoCalc and its manpage under /usr/local. If you want to change the install location or edit the flags for compatibility with other systems, you can change these settings in config.mk prior to building.

If this process fails for any reason, please report it to the [Issues Page](https://github.com/drdonahue/repocalc/issues). Please include in the report:
-What operating system you are running (Linux disro, BSD, etc.)
- Your C standard library and version
- Your C compiler and version
- Your pkg-config version
- Your ncurses version (see man ncurses)

I hope for this program to be installable on as wide a base as possible, so I will attempt to fix any issues with the build process on other systems.



