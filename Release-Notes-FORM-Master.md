FORM 5.X.X is a minor/patch release, which contains the following changes and fixes.
See the [full git logs](https://github.com/vermaseren/form/compare/v5.0.0...v5.X.X) for the full change history.

## Changelog - FORM 5.X.X (2026-XX-XX)

### Changed

### Performance

- Improve performance of some expensive data copies, determined from profiling.  
  Worth 0-10% depending on code and system characteristics.
  ([#799](https://github.com/form-dev/form/pull/799))
- Allocate large arrays used by `Normalize` in global structs instead of on stack.  
  Worth 0-100% depending on code and system characteristics.
  ([#803](https://github.com/form-dev/form/pull/803))

### Fixed

- Fixed possible use-after-free in TFORM when using `ModuleOption maximum` or `ModuleOption minimum`
  ([#797](https://github.com/form-dev/form/pull/797))
  ([#813](https://github.com/form-dev/form/pull/813))
- Fixed discrepancy in minimum `LargeSize` calculation for master sort blocks, when using sortbots
  ([#806](https://github.com/form-dev/form/pull/806))
- Fixed typo in memory re-allocation in GetTable
  ([#811](https://github.com/form-dev/form/pull/811))
- [ParFORM] Fixed hangs caused by runtime errors
  ([#818](https://github.com/form-dev/form/pull/818))
- [ParFORM] Fixed reading expressions unhidden by `UnHide` in `InParallel` mode
  ([#818](https://github.com/form-dev/form/pull/818))