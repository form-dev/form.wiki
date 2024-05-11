<!--
TODO:
- homebrew/core/form?
- Check installation on each OS.
-->

## Using a package manager

The easiest way to install a stable version of FORM would be to use
a package manager, although package managers tend to have old versions
of FORM in their official repositories or FORM may not be available
(see [Repology](https://repology.org/metapackage/form/versions)).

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

## Building from the source distribution

You can build your own FORM binaries on Unix-like systems
(e.g., Linux, macOS,
[Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/)
or [Cygwin](https://www.cygwin.com/)).
To compile
FORM sources, you need reasonably modern C and C++ compilers and the
`make` utility. We recommend building FORM with two external libraries,
[GMP](https://gmplib.org/) and [zlib](https://zlib.net/).
Moreover, it is highly recommended to run
the [test suite](https://github.com/vermaseren/form/tree/master/check/)
to check whether executables are correctly compiled,
which needs [Ruby](https://www.ruby-lang.org/en/) with the so-called
`test/unit` library.
All of them can be installed by:
- Debian or Ubuntu
```
sudo apt-get update
sudo apt-get install build-essential libgmp-dev ruby zlib1g-dev
```
- Fedora
```
sudo dnf install gcc-c++ gmp-devel make ruby rubygem-test-unit zlib-devel
```
- CentOS
```
sudo yum install gcc-c++ gmp-devel make ruby rubygem-minitest zlib-devel
```
- Cygwin (with apt-cyg<sup>[1](#myfootnote-apt-cyg)</sup>)
```
apt-cyg update
apt-cyg install gcc-g++ libgmp-devel make ruby ruby-test-unit zlib-devel
```
Source distributions of stable versions of FORM can be found in the
[Releases](https://github.com/vermaseren/form/releases) page as
files with the name `form-<version>.tar.gz`.
As of April 2023, the latest source distribution is
[form-4.3.1.tar.gz](https://github.com/vermaseren/form/releases/download/v4.3.1/form-4.3.1.tar.gz).
Note that GitHub provides "Source code (zip)" and "Source code (tar.gz)" links,
but these are really "only source code" and insufficient for building.
The page also contains pre-built reference manuals and binaries for some specific systems.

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
The file "[INSTALL](https://github.com/vermaseren/form/blob/master/INSTALL)"
also contains descriptions of some options.

## Building from the source repository

If you are not satisfied with a release version for some reason, you can
build FORM from the development repository. This requires additional
software: [Git](https://git-scm.com/) and
[Autoconf](https://www.gnu.org/software/autoconf/)/[Automake](https://www.gnu.org/software/automake/).
Note that the current source repository, as version 5.0beta, also requires [GNU MPFR](https://www.mpfr.org/).
They can be installed by, in addition to the packages shown in the previous section:
- Debian or Ubuntu
```
sudo apt-get install automake git  # add libmpfr-dev for 5.0beta
```
- Fedora
```
sudo dnf install automake git  # add mpfr-devel for 5.0beta
```
- CentOS
```
sudo yum install automake git  # add mpfr-devel for 5.0beta
```
- Cygwin (with apt-cyg)
```
apt-cyg install automake git  # add libmpfr-devel for 5.0beta
```
Then, you can clone the repository by
```
git clone https://github.com/vermaseren/form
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

<a id="myfootnote-apt-cyg"><sup>1</sup></a>
Unfortunately, the original `apt-cyg` development has been [discontinued](https://github.com/transcode-open/apt-cyg/issues/74).
Several forks can be found [here](https://github.com/kou1okada/apt-cyg) and [elsewhere](https://github.com/kou1okada/apt-cyg/blob/master/other_forks.md).
Of course, you can also use the official GUI program `setup-x86_64.exe` to install the dependencies.
