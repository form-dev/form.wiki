This page describes changes on the [4.3 branch](https://github.com/vermaseren/form/tree/4.3) of the repository after the [[latest release|Release-Notes-FORM-4.3.1]]. The format is more or less the same as [Keep a Changelog](https://keepachangelog.com/). It will be occasionally updated. See also the [full git logs](https://github.com/vermaseren/form/compare/v4.3.1...4.3).

# Changelog - FORM (Unreleased)

### Changes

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
  This change avoids problems caused by differences in the syntax of FORM and Mathematica.

### Fixed

- Fixed `ModuleOption` to correctly parse `PolyFun f` or `PolyRatFun f`
  ([#473](https://github.com/vermaseren/form/issues/473)).

- Fixed a memory error caused by workspace overflow during optimization
  ([#481](https://github.com/vermaseren/form/issues/481)).

- Fixed a memory error caused by an array index being out of bounds when printing an empty set by `On names`/`On codes`
  ([#487](https://github.com/vermaseren/form/issues/487)).

- Fixed a memory error in `RemoveSpectator` after making holes in the spectator array
  ([#488](https://github.com/vermaseren/form/issues/488)).

- Fixed typos in error messages for the `#breakdo` instruction
  ([ef56e9e](https://github.com/vermaseren/form/commit/ef56e9e77b1e6563593eb9b98bcc3f08c05d13fc)).
