This page describes changes in the repository after the [[latest release|Release-Notes-FORM-4.3.1]]. The format is more or less the same as [Keep a Changelog](https://keepachangelog.com/). It will be occasionally updated. See also the [full git logs](https://github.com/vermaseren/form/compare/v4.3.1...master).

# Changelog - FORM (Unreleased)

### Added

- Many changes (TODO: demystify them).
  - diagram generation
  - floating point numbers
  - ...

- Partially implemented `#continuedo`
  ([#443](https://github.com/vermaseren/form/pull/443)).

### Changed

- `Format Mathematica` now encloses dot products
  ([#472](https://github.com/vermaseren/form/pull/472))
  as well as entire expressions
  ([#491](https://github.com/vermaseren/form/pull/491))
  in parentheses. Example:
  
  ```form
  V p,q;
  L F = (1 + p.q)^3;
  Format Mathematica;
  P +s;
  .end
  ```
  ```
     F = (
         + 1
         + 3*(p.q)
         + 3*(p.q)^2
         + (p.q)^3
        );
  ```
  This change avoids problems caused by syntax differences between FORM and Mathematica.

### Fixed

- Fixed `ModuleOption` to correctly parse `PolyFun f` or `PolyRatFun f`
  ([#473](https://github.com/vermaseren/form/issues/473)).

- Fixed a memory error caused by workspace overflow during optimization
  ([#481](https://github.com/vermaseren/form/issues/481)).

- Fixed `PolyRatFun` bugs due to an incorrect clean flag
  ([#482](https://github.com/vermaseren/form/pull/482)).

- Fixed a memory error caused by an array index being out of bounds when printing an empty set by `On names`/`On codes`
  ([#487](https://github.com/vermaseren/form/issues/487)).

- Fixed a memory error in `RemoveSpectator` after making holes in the spectator array
  ([#488](https://github.com/vermaseren/form/issues/488)).

- Fixed crashes in pattern matching when argument wildcards match with more than 8191 arguments
  ([#490](https://github.com/vermaseren/form/pull/490)).

- Fixed data races in TFORM thread statistics
  ([#493](https://github.com/vermaseren/form/pull/493)).

- Fixed typos in error messages for the `#breakdo` instruction
  ([2319a49](https://github.com/vermaseren/form/commit/2319a49ef0a2add63c6caac011e482d0d5d8737f)).

<!-- Example:

### Fixed

- Fixed build errors on 32-bit machines
  ([#422](https://github.com/vermaseren/form/issues/422))

- Fixed integer overflows in `moebius_` with large numbers
  ([#430](https://github.com/vermaseren/form/issues/430))

- Fixed possible memory errors in expanding user-defined preprocessor macros
  ([#434](https://github.com/vermaseren/form/issues/434))

- Fixed an extremely rare bug in the long division with GMP
  ([#439](https://github.com/vermaseren/form/issues/439))

## Added

### Command-line options

- Input filename `-` to use the standard input
  ([#265](https://github.com/vermaseren/form/pull/265))

- Added `-C` flag to specify a custom log filename
  ([b0e72a8](https://github.com/vermaseren/form/commit/b0e72a834eb5d1d057e91202201ff21013838be4))

### Statements

- Added `allfloat` option for `Format`
  ([#216](https://github.com/vermaseren/form/issues/216))

### Functions

- Added the Möbius function `moebius_`
  ([0da2724](https://github.com/vermaseren/form/commit/0da2724bb54e47a9ee5b571095fec8df5a644216))

### Documentation

- Added the [FORM cookbook](https://github.com/vermaseren/form/wiki/FORM-Cookbook) with practical examples
  ([#409](https://github.com/vermaseren/form/issues/409))
- Documentation for features that were undocumented in the previous release (changed default setup parameters, `#System -e`, `SYSTEMERROR_`, `Print <filename>`).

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

-->