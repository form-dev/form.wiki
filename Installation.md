## Using a package manager

The easiest way to install a stable version of FORM would be to use
a package manager, although package managers tend to have old versions
of FORM in their official repositories or FORM may be not available
(see [Repology](https://repology.org/metapackage/form/versions)).
As of the beginning of February 2019, there are a few user repositories for package managers
to install FORM 4.2.1:
- [AUR](https://aur.archlinux.org/) (Arch Linux)
```
pacaur -S form
```
- [Homebrew](https://brew.sh/) (macOS) / [Linuxbrew](http://linuxbrew.sh/) (Linux)
```
brew install tueda/form/form
```

## Building from the source distribution

You can build your own FORM binaries on Unix-like systems. To compile
FORM sources, you need reasonably modern C and C++ compilers and the
`make` utility. We recommend to build FORM with two external libraries,
[GMP](https://gmplib.org/) and [zlib](https://zlib.net/). All of them
can be installed by:
- Debian or Ubuntu
```
sudo apt-get update
sudo apt-get install build-essential libgmp-dev zlib1g-dev
```
- Fedora 29
```
sudo dnf install gcc-c++ gmp-devel make zlib-devel
```
- CentOS 7
```
sudo yum install gcc-c++ gmp-devel make zlib-devel
```
- Cygwin (with apt-cyg)
```
apt-cyg update
apt-cyg install gcc-g++ libgmp-devel make zlib-devel
```
Source distributions of stable versions of FORM can be found in the
[Releases](https://github.com/vermaseren/form/releases) page as
files with the name `form-<version>.tar.gz`. (The page also contains
pre-built reference manuals and binaries for some specific systems).
As of February 2019, the latest source distribution is
[form-4.2.1.tar.gz](https://github.com/vermaseren/form/releases/download/v4.2.1/form-4.2.1.tar.gz).
After downloading the  source distribution and unpacking it, you need
to type the following commands in the generated directory:
```
./configure
make
sudo make install
```
By default, `make install` installs binaries into `/usr/local/bin`.  This
installation path can be changed by passing the `--prefix=DIR` option
to the `./configure` script. You can also manually copy the compiled
binary `sources/form` to any directory. In addition to `form`, `tform` will be
compiled when POSIX Threads are available. More advanced options are
found in the help message shown by `./configure --help`.
The file "[INSTALL](https://github.com/vermaseren/form/blob/master/INSTALL)"
also contains description of some options.

## Building from the source repository

If you are not satisfied with a release version for some reason, you can
build FORM from the development repository. This requires additional
software: [Git](https://git-scm.com/) and
[Autoconf](https://www.gnu.org/software/autoconf/)/[Automake](https://www.gnu.org/software/automake/).
Moreover, it is highly recommended to run
the [test suite](https://github.com/vermaseren/form/tree/master/check/),
which needs [Ruby](https://www.ruby-lang.org/en/) with the so-called
`test/unit` library. They can be installed by:
- Debian or Ubuntu
```
sudo apt-get update
sudo apt-get install automake git ruby
```
- Fedora 29
```
sudo dnf install automake git ruby rubygem-test-unit
```
- CentOS 7
```
sudo yum install automake git ruby rubygem-minitest
```
- Cygwin (with apt-cyg)
```
apt-cyg update
apt-cyg install automake git ruby
```
Then, you can clone the repository by
```
git clone https://github.com/vermaseren/form
```
which generates a `form` directory. Type the following commands in
the generated directory:
```
autoreconf -i
./configure
make
make check
sudo make install
```
