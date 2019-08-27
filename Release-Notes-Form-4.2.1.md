This release is a minor update from [4.2.0](https://github.com/vermaseren/form/wiki/Release-Notes---Form-4.2.0) and mostly contains bug fixes. Below, the most notable changes are listed.

For a full overview of all the changes made, see the [full git logs](https://github.com/vermaseren/form/compare/v4.2.0...v4.2.1).

### Changelog - FORM 4.2.1 (2019-02-01)

#### Caveats

- The default memory usage has been increased: `400MB` -> `2GB` for the 64-bit sequential version
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

### Added

#### Command line options

- `-z <TIMEOUT>` sets a timelimit in second for the program
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

- `-Z` removes the `.str` file on crash
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

#### Setup parameters

- `JumpRatio` controls whether the lookup of cases in `Switch` constructs (at runtime) should be done by means of a jumptable or by binary searching, depending on the sparseness of the cases
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

#### Preprocessor instructions

- `#If`
  - `sizeof()` gives the size of an expression or a $-variable in WORD
    ([f942350](https://github.com/vermaseren/form/commit/f942350fe00b5d8c4ecca33ccdd2d5d7cd632231))
- `#System`
  - (undocumented) `-e` option ignores an error returned by the `system()` C-library function. The error code is stored in `SYSTEMERROR_`
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))
- `#TimeoutAfter` starts a timer to terminate the current program with a given timeout
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))
- `#Write`
  - In new `%+e` and `%+E` formats, each term starts on a new line
    ([f942350](https://github.com/vermaseren/form/commit/f942350fe00b5d8c4ecca33ccdd2d5d7cd632231))

#### Preprocessor variables

- (undocumented) `SYSTEMERROR_`: see `#System -e`
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

#### Statements

- (undocumented) Added `<filename>` option in the executable `Print` statement
  ([f94c1c8](https://github.com/vermaseren/form/commit/f94c1c8eb0d1b01ac40b31a63fec7cbe2ae70387))
- Added the `ordered` option for `Set` declarations
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))
- [Switch construction (at runtime)](https://www.nikhef.nl/~form/maindir/documentation/reference/online/online.html#substaswitch)
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))
  - `Switch` ... `EndSwitch`
  - `Case`
  - `Default`
  - `Break`

  They are used for making a switch construction.

#### Functions

- `sizeof_` gives the size of an expression or a $-variable in WORD
  ([f942350](https://github.com/vermaseren/form/commit/f942350fe00b5d8c4ecca33ccdd2d5d7cd632231))

- `topologies_` is used for [diagram generation](https://www.nikhef.nl/~form/maindir/documentation/reference/online/online.html#diagrams)
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

### Improved

- Replaced the obsolete [`ftime()`](http://pubs.opengroup.org/onlinepubs/009604499/functions/ftime.html) function with [`clock_gettime()`](http://pubs.opengroup.org/onlinepubs/9699919799/functions/clock_getres.html) when the latter is available
  ([#276](https://github.com/vermaseren/form/issues/276))
- Improved the algorithms of division and reminder for non-monic multivariate polynomials
  ([#281](https://github.com/vermaseren/form/issues/281))
- Removed an inefficiency when many expressions are defined
  ([a261560, 536e778, 7599180](https://github.com/vermaseren/form/compare/8e3cac5c34e1c6b4dca7424efd120d1a40b4c75a...7599180782adfa9ca63b9d9cf1de0fd4ff590f21?w=1
); see also [#215 (comment)](https://github.com/vermaseren/form/issues/215#issuecomment-365271437))
- Improved the merge sort inside memory based on [Timsort](https://en.wikipedia.org/wiki/Timsort)
  ([f1b83ae](https://github.com/vermaseren/form/commit/f1b83ae78e33cbc35b2a7d3c66e0dd0012beaa15))

### Fixed

- Fixed a bug that caused a pattern matching failure for restricted numbers in ex-Polyratfun
  ([#55](https://github.com/vermaseren/form/issues/55))
- Fixed crashes in routines for gzip decompression
  ([#95](https://github.com/vermaseren/form/issues/95))
- Fixed `content_` for polynomials with constant terms
  ([#185](https://github.com/vermaseren/form/issues/185))
- Fixed some portability issues
  ([#217](https://github.com/vermaseren/form/issues/217),
   [#223](https://github.com/vermaseren/form/issues/223))
- Fixed corrupted characters from the prepreocessor calculator when the result is the most negative integer
  ([#219](https://github.com/vermaseren/form/issues/219))
- Fixed a crash on accessing the first `#factdollar` factor of an integer
  ([#222](https://github.com/vermaseren/form/issues/222))
- Fixed memory leaks in routines for gzip compression
  ([#248](https://github.com/vermaseren/form/issues/248))
- Fixed a memory bug for local $-variables in TFORM
  ([#253](https://github.com/vermaseren/form/issues/253))
- Fixed a bug that made `gcd_` give wrong results
  ([#258](https://github.com/vermaseren/form/issues/258))
- Fixed a bug in the polynomial GCD routine
  ([#260](https://github.com/vermaseren/form/issues/260))
- Fixed a wrong "Division by zero" runtime error by `mul_(x,0)`
  ([#261](https://github.com/vermaseren/form/issues/261))
- Fixed a bug that caused wrong results in code optimization
  ([#272](https://github.com/vermaseren/form/issues/272))
- Fixed `transform,addargs` for the case that the result becomes `0`
  ([#277](https://github.com/vermaseren/form/issues/277))
- Fixed some bug in LHS patterns with poly(rat)fun and symbols
  ([8e8b0ae](https://github.com/vermaseren/form/commit/8e8b0ae7b5b660165e55088db411314b050bf5d0))
- Fixed the problem that `content_` did not handle functions properly
  ([6eae467](https://github.com/vermaseren/form/commit/6eae467b6188054b47b110a4d3b921ad338c98bb))