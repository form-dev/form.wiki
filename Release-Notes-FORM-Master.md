FORM 5.X.X is a minor/patch release, which contains the following changes and fixes.
See the [full git logs](https://github.com/vermaseren/form/compare/v5.0.0...v5.X.X) for the full change history.

## Changelog - FORM 5.X.X (2026-XX-XX)

### Added

- `On SortVerbose;` to provide additional information in sorting statistics
  ([#805](https://github.com/form-dev/form/pull/805))

### Changed

- `PolyRatFun` numerators and denominators may sometimes differ by an overall sign compared to previous behaviour.  
  If necessary, the old sign convention may be recovered by using `On OldPRFSign;` (which negatively impacts performance).

### Performance

- Improve performance of some expensive data copies, determined from profiling.  
  Worth 0-10% depending on code and system characteristics.
  ([#799](https://github.com/form-dev/form/pull/799))
- Allocate large arrays used by `Normalize` in global structs instead of on stack.  
  Worth 0-100% depending on code and system characteristics.
  ([#803](https://github.com/form-dev/form/pull/803))
- Improve parallelism of SortBot merging in TFORM.  
  Worth 0-40% depending on code and system characteristics.
  ([#831](https://github.com/form-dev/form/pull/831))
- Make `ModuleOption maximum` and `ModuleOption minimum` thread local during processing.  
  Worth 0-100% depending on code and system characteristics.
  ([#807](https://github.com/form-dev/form/pull/807))
- Improve performance of `PolyRatFun` used with FLINT, particularly for multivariate problems.  
  Worth 0-30% depending on code and system characteristics.
  ([#838](https://github.com/form-dev/form/pull/838))


### Fixed

- Fixed possible use-after-free in TFORM when using `ModuleOption maximum` or `ModuleOption minimum`
  ([#797](https://github.com/form-dev/form/pull/797))
  ([#813](https://github.com/form-dev/form/pull/813))
- Fixed discrepancy in minimum `LargeSize` calculation for master sort blocks, when using sortbots
  ([#806](https://github.com/form-dev/form/pull/806))
- Fixed typo in memory re-allocation in GetTable
  ([#811](https://github.com/form-dev/form/pull/811))
- Forbid declaration of symbols, functions etc with names starting with `$`
  ([#816](https://github.com/form-dev/form/pull/816))
- Fixed segfault after unrecognised `ModuleOption`
  ([#817](https://github.com/form-dev/form/pull/817))
- **SEVERE** Fixed sorting bug which lost terms if a higher-level sort created a sortfile during a ground-level stagesort.
  ([#843](https://github.com/form-dev/form/pull/843))
- [ParFORM] Fixed hangs caused by runtime errors
  ([#818](https://github.com/form-dev/form/pull/818))
- [ParFORM] Fixed reading expressions unhidden by `UnHide` in `InParallel` mode
  ([#818](https://github.com/form-dev/form/pull/818))