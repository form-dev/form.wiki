FORM 4.3.1 is a patch release, which contains the following 4 bug fixes. See the [full git logs](https://github.com/vermaseren/form/compare/v4.3.0...v4.3.1) for the full change history.

## Changelog - FORM 4.3.1 (2023-04-11)

### Fixed

- Fixed build errors on 32-bit machines
  ([#422](https://github.com/vermaseren/form/issues/422))

- Fixed integer overflows in `moebius_` with large numbers
  ([#430](https://github.com/vermaseren/form/issues/430))

- Fixed possible memory errors in expanding user-defined preprocessor macros
  ([#434](https://github.com/vermaseren/form/issues/434))

- Fixed an extremely rare bug in the long division with GMP
  ([#439](https://github.com/vermaseren/form/issues/439))
