This page describes changes in the repository after the [[latest release|Release-Notes-Form-4.2.1]]. The format is more or less the same as [Keep a Changelog](https://keepachangelog.com/). It will be occasionally updated. See also the [full git logs](https://github.com/vermaseren/form/compare/v4.2.1...master).

# Changelog - FORM (Unreleased)

## Added

### Command-line options

- Input filename `-` to use the standard input
  ([#265](https://github.com/vermaseren/form/pull/265))

- Added `-C` flag to specify a custom log filename
  ([b0e72a8](https://github.com/vermaseren/form/commit/b0e72a834eb5d1d057e91202201ff21013838be4))

### Statements

- Added `allfloat` option for `Format`
  ([#216](https://github.com/vermaseren/form/issues/216))
  (~~no test~~ test prepared, undocumented)

### Functions

- Added the Möbius function `moebius_`
  ([0da2724](https://github.com/vermaseren/form/commit/0da2724bb54e47a9ee5b571095fec8df5a644216))

### Documentation

- Added the [FORM cookbook](https://github.com/vermaseren/form/wiki/FORM-Cookbook) with practical examples
  ([#409](https://github.com/vermaseren/form/issues/409))

## Changed

- Changed behaviour of `On fewerstatistics 0`
  ([#285](https://github.com/vermaseren/form/issues/285))

- The setup parameter`ContinuationLines` now affects all languages in addition to Fortran and `0` means infinity
  ([#394](https://github.com/vermaseren/form/pull/394))

- The `Format` statement (except `Format <number>`) now does not reset the number of characters per line
  ([dd1a71c](https://github.com/vermaseren/form/commit/dd1a71ce1dfceacdd4e4279c08bb32df84a6c759))

## Fixed

- Fixed crash for `#optimize` a trivial expression with `Bracket`
  ([#7](https://github.com/vermaseren/form/issues/7))

- Fixed `Exit` statement in TFORM
  ([#14](https://github.com/vermaseren/form/issues/14))

- Fixed crash by `replace_` for nested functions
  ([#307](https://github.com/vermaseren/form/issues/307))

- Fixed *disaster* in adding many tables into a tablebase
  ([#318](https://github.com/vermaseren/form/issues/318))

- Fixed implicitly or autodeclared dimension of autodeclared indices
  ([#324](https://github.com/vermaseren/form/issues/324), [#325](https://github.com/vermaseren/form/issues/325), [#405](https://github.com/vermaseren/form/issues/405))

- Fixed crash when `ArgToExtraSymbol` is used for a function containing `g5_`
  ([#340](https://github.com/vermaseren/form/issues/340))

- Fixed incorrectly sorted `PolyRatFun` function arguments when `Argument` environment is used
  ([#345](https://github.com/vermaseren/form/issues/345))

- Fixed `FactArg,(0)`
  ([#353](https://github.com/vermaseren/form/issues/353))

- Fixed unreplaced power signs by dictionaries
  ([#358](https://github.com/vermaseren/form/issues/358))

- Fixed inconsistent power signs with `Format reduce`
  ([#359](https://github.com/vermaseren/form/issues/359))

- Fixed `Denominators` for nested denominator functions
  ([#400](https://github.com/vermaseren/form/issues/400))


# Undocumented changes - FORM 4.2.1 (2019-02-01)

They should be documented in the reference manual???

## Caveats

- (undocumented; need to change the default setup parameters in the manual)
  The default memory usage has been increased: `400MB` -> `2GB` for the 64-bit sequential version
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

## Added

### Preprocessor instructions

- `#System`
  - (undocumented) `-e` option ignores an error returned by the `system()` C-library function. The error code is stored in `SYSTEMERROR_`
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

### Preprocessor variables

- (undocumented) `SYSTEMERROR_`: see `#System -e`
  ([689b72d](https://github.com/vermaseren/form/commit/689b72dd76f3da7b52ee0fd9bd00d325c1cc0c9b))

### Statements

- (undocumented) Added `<filename>` option in the executable `Print` statement
  ([f94c1c8](https://github.com/vermaseren/form/commit/f94c1c8eb0d1b01ac40b31a63fec7cbe2ae70387))
