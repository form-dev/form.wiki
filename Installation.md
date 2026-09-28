<!--
TODO:
- homebrew/core/form?
- Check installation on each OS.
- flint-devel for centos/etc.
-->

## Using a package manager

The easiest way to install a stable version of FORM would be to use
a package manager, although package managers tend to have old versions
of FORM in their official repositories or FORM may not be available
(see [Repology](https://repology.org/metapackage/form/versions)<sup>[1](#myfootnote-repology)</sup>).

<!--

As of November 2022, at least the following user repositories for package managers to install FORM 4.3.0 are available:
- [AUR](https://aur.archlinux.org/) (Arch Linux)
```
pacaur -S form
```
- [Homebrew](https://brew.sh/) (macOS/Linux)
```
brew install tueda/form/form
```

-->

On [PyPI](https://pypi.org/project/form-bin/), precompiled TFORM binaries are available for some platforms and can be run through the `form` wrapper script.

## Building from the source distribution

You can build your own FORM binaries on Unix-like systems
(e.g., Linux, macOS,
[Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/)
or [Cygwin](https://www.cygwin.com/)).
To compile
FORM sources, you need reasonably modern C and C++ compilers and the
`make` utility. We recommend building FORM with the external libraries,
[GMP](https://gmplib.org/), [MPFR](https://www.mpfr.org/), [zlib](https://zlib.net/),
[zstd](https://github.com/facebook/zstd) and [FLINT](https://flintlib.org/)
(note that FLINT >= v3.2 is required, which may not yet be provided by your package repository).
Moreover, it is highly recommended to run
the [test suite](https://github.com/form-dev/form/tree/master/check/)
to check whether executables are correctly compiled,
which needs [Ruby](https://www.ruby-lang.org/en/) with the so-called
`test/unit` library.
All of them can be installed by:
- Debian or Ubuntu
```
sudo apt-get update
sudo apt-get install build-essential ruby libgmp-dev libmpfr-dev zlib1g-dev libzstd-dev libflint-dev
```
- Fedora
```
sudo dnf install gcc-c++ make ruby rubygem-test-unit gmp-devel zlib-devel libzstd-devel flint-devel
```
- CentOS
```
sudo yum install gcc-c++ gmp-devel make ruby rubygem-minitest zlib-devel libzstd-devel
```
- Cygwin (with apt-cyg<sup>[2](#myfootnote-apt-cyg)</sup>)
```
apt-cyg update
apt-cyg install gcc-g++ libgmp-devel make ruby ruby-test-unit zlib-devel
```
Source distributions of stable versions of FORM can be found in the
[Releases](https://github.com/form-dev/form/releases) page as
files with the name `form-<version>.tar.gz`.
As of September 2026, the latest source distribution is
[form-5.0.2.tar.gz](https://github.com/form-dev/form/releases/download/v5.0.2/form-5.0.2.tar.gz).
Note that GitHub provides "Source code (zip)" and "Source code (tar.gz)" links,
but these are really "only source code" and insufficient for building.
The page also contains pre-built reference manuals and binaries for several platforms.
They are built on GitHub Actions runners, and the binaries are statically linked where possible.

After downloading the  source distribution and unpacking it, you need
to type the following commands in the generated directory:
```
./configure
make
make check
sudo make install
```
By default, `make install` installs binaries into `/usr/local/bin`.  This
installation path can be changed by passing the `--prefix=DIR` option
to the `./configure` script. You can also manually copy the compiled
binary `sources/form` to any directory. In addition to `form`, `tform` will be
compiled when POSIX Threads are available. More advanced options are
found in the help message shown by `./configure --help`.
The file "[INSTALL](https://github.com/form-dev/form/blob/master/INSTALL)"
also contains descriptions of some options.

## Building from the source repository

If you are not satisfied with a release version for some reason, you can
build FORM from the development repository. This requires additional
software: [Git](https://git-scm.com/) and
[Autoconf](https://www.gnu.org/software/autoconf/)/[Automake](https://www.gnu.org/software/automake/).
They can be installed by, in addition to the packages shown in the previous section:
- Debian or Ubuntu
```
sudo apt-get install automake git
```
- Fedora
```
sudo dnf install automake git
```
- CentOS
```
sudo yum install automake git
```
- Cygwin (with apt-cyg)
```
apt-cyg install automake git
```
Then, you can clone the repository by
```
git clone https://github.com/form-dev/form
```
which generates a `form` directory. Note that [shallow clones](https://git-scm.com/docs/shallow) may not work because the build system needs to find the release tag.
Then, type the following commands in
the generated directory:
```
autoreconf -i
./configure
make
make check
sudo make install
```


## Brewed libraries

If you want to link the GMP and MPFR libraries installed via [Homebrew](https://brew.sh/), you may need to specify their installation paths during the configuration step:

```
./configure --with-gmp=$(brew --prefix gmp) --with-mpfr=$(brew --prefix mpfr)
```


## Continuous integration

A GitHub Action ([setup-form](https://github.com/marketplace/actions/set-up-form)) is available.


## Footnotes

<a id="myfootnote-repology"><sup>1</sup></a>
Temporary URL due to a [domain problem](https://github.com/repology/repology-rs/issues/560): https://repology.amdmi3.ru/project/form/versions.

<a id="myfootnote-apt-cyg"><sup>2</sup></a>
Unfortunately, the original `apt-cyg` development has been [discontinued](https://github.com/transcode-open/apt-cyg/issues/74).
Several forks can be found [here](https://github.com/kou1okada/apt-cyg) and [elsewhere](https://github.com/kou1okada/apt-cyg/blob/master/other_forks.md).
Of course, you can also use the official GUI program `setup-x86_64.exe` to install the dependencies.
