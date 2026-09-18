# FORM 5.0 Patch release notes:

[v5.0.2](#changelog---form-502-2026-09-18) (2026-09-18)

[v5.0.1](#changelog---form-501-2026-06-24) (2026-06-24)

[v5.0.0](#changelog---form-500-2026-01-27) (2026-01-27)

---

<a name="v5.0.2"></a>

## Changelog - FORM 5.0.2 (2026-09-18)

FORM 5.0.2 is a patch release, which contains the following changes and fixes.
See the [full git logs](https://github.com/form-dev/form/compare/v5.0.1...v5.0.2) for the full change history.

### Added

- Print a warning if script setup commands are ignored due to being provided out of order.
  ([#879](https://github.com/form-dev/form/pull/879))

### Changed

- Tamed the scaling of the threadbuckets with `MaxTermSize`, greatly reducing FORM's memory allocation
  size for larger values.
  ([#829](https://github.com/form-dev/form/pull/829))
- `On SortVerbose;` also prints the maximal term size encountered during processing.
  ([#875](https://github.com/form-dev/form/pull/875))

### Performance

- Added an extra level to TFORM's parallel merge, parallelising term comparisons and writing expressions to disk.  
  Worth 0-7% depending on code and system characteristics.
  ([#903](https://github.com/form-dev/form/pull/903))
- Improved performance of `CopySpectator` in TFORM.  
  Worth 0-100% depending on code and system characteristics.
  ([#905](https://github.com/form-dev/form/pull/905))

### Fixed

- Fixed problems when removing non-symbol content from input before creating extrasymbols and calling polynomial routines.
  ([#814](https://github.com/form-dev/form/pull/814))
- **SEVERE** Fixed a bug in the FLINT interface, which lost overall factors of univariate
  polynomials in modules which change FORM's sort ordering (`On highfirst;`) and also call `FactArg`.
  ([#860](https://github.com/form-dev/form/pull/860))
- Fixed erroneous truncation of the Hide file when expressions are read from it in `InParallel;` mode.
  ([#865](https://github.com/form-dev/form/pull/865))
- Fixed misaligned stats print when expression names are very long.
  ([#872](https://github.com/form-dev/form/pull/872))
- Fixed crashes and erroneous output when making replacements in nested function arguments.
  ([#874](https://github.com/form-dev/form/pull/874))
- Fixed units error in `On HumanStats;`
  ([#896](https://github.com/form-dev/form/pull/896))
- Fixed memory error when using `Transform` argument wildcards.
  ([#894](https://github.com/form-dev/form/pull/894))
- Fixed incorrect termination when using GRCC's maximal number of couplings, and increased the default number of couplings and legs.
  ([#901](https://github.com/form-dev/form/pull/901)]
- Properly clean up expressions which are redefined multiple times in a single module.
  ([#901](https://github.com/form-dev/form/pull/900))
- Fixed crashes due to products of vector wildcards.
  ([#901](https://github.com/form-dev/form/pull/900))
- Use of `InExpression` now works correctly for expressions which were redefined in the current module.
  ([#901](https://github.com/form-dev/form/pull/900))
- Fixed an issue which caused large amounts of unnecessary file overwriting when using `TableBase` `AddTo`.
  ([#907](https://github.com/form-dev/form/pull/907))
- Fixed an issue which caused `replace_` to be applied to multiple or nested denominator functions too early and for denominators containing only numbers to not be properly normalized.
  ([#912](https://github.com/form-dev/form/pull/912))

---

<a name="v5.0.1"></a>

## Changelog - FORM 5.0.1 (2026-06-24)

FORM 5.0.1 is a patch release, which contains the following changes and fixes.
See the [full git logs](https://github.com/form-dev/form/compare/v5.0.0...v5.0.1) for the full change history.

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

---

<a name="v5.0.0"></a>

## Changelog - FORM 5.0.0 (2026-01-27)

We introduce FORM 5.0.0, a new major release. We have made 50 bug fixes related to features available up to version 4.3.1, and introduced a variety of major and minor new features, which are detailed below.

### Caveats
- FORM 5.0.0 introduces optional dependencies on `mpfr`, `flint`, and `zstd`. If these libraries are not available, some features will be disabled. Linking against these libraries (as well as `gmp` and `zlib`) is strongly recommended.
- The experimental `topologies_` function has been removed in favour of `diagrams_` with `TopologiesOnly_`. For save-file compatibility, FORM still recognises it, but reports an error. In the future, save files containing `topologies_` may be interpreted differently, as the internal ID number for `topologies_` may be reused for a new function.

### Added
#### Diagram generator based on GRACE
- Added an interface to the graph generator of the GRACE system, enabling graph generation from within FORM scripts
  ([295c9bb](https://github.com/form-dev/form/commit/295c9bb8ce520d938712391b59613a89332fd0fb),
  [#716](https://github.com/form-dev/form/pull/716),
  [#744](https://github.com/form-dev/form/pull/744))

#### Arbitrary precision floating-point coefficients
- Added support for arbitrary precision floating point coefficients and numerical evaluation of common functions and MPL
  ([6a744e8](https://github.com/form-dev/form/commit/6a744e8d0315b7d6a10280104b98b73361e2c277),
  [#532](https://github.com/form-dev/form/pull/532),
  [#680](https://github.com/form-dev/form/pull/680),
  [#724](https://github.com/form-dev/form/pull/724),
  [#725](https://github.com/form-dev/form/pull/725))

#### FLINT interface
- Added an interface to the FLINT library, for greatly improved polynomial arithmetic performance ([#644](https://github.com/form-dev/form/pull/644)).

#### Other additions
- Implemented `#continuedo` to break out of pre-processor `#do` loops
  ([#443](https://github.com/vermaseren/form/pull/443)) and ([#740](https://github.com/form-dev/form/pull/740)).
- `On SortReallocate` and `#SortReallocate` to control the reallocation of the sort buffer at the end of modules
  ([#537](https://github.com/vermaseren/form/pull/537)).
- Read-only mode for `TableBase`, allows the opening of tablebase files without write permissions
  ([#513](https://github.com/form-dev/form/pull/531))
- To ease debugging efforts, FORM can now print a stack trace on termination on Linux systems, if enabled at compile time
  and `eu-addr2line` or `addr2line` are available ([#526](https://github.com/form-dev/form/pull/526)).
- Added support for compression of sort files with Zstandard, resulting in a small performance improvement for heavy disk-based sorts
  ([#541](https://github.com/form-dev/form/pull/541)).
- Added `On HumanStats;` to include human-readable numbers in the sorting statistics
  ([#678](https://github.com/form-dev/form/pull/678)).
- Added command-line switch `-vv` to print verbose version information
  ([#780](https://github.com/form-dev/form/pull/780)).
- Added the `SubSubVersion_` pre-processor variable, which gives the patch version
  ([#784](https://github.com/form-dev/form/pull/784)).



### Changed

- Print a more useful error message in case of `MaxTermSize`-related crashes
  ([#289](https://github.com/form-dev/form/pull/289)).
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
- FORM now warns when saving expressions with too-long names (over 16 characters), which are truncated in save files
  ([#500](https://github.com/vermaseren/form/pull/500), [#503](https://github.com/vermaseren/form/pull/503), [#555](https://github.com/vermaseren/form/pull/555)).
- FORM now tries to create the sort file at startup to validate `TempSortDir`
  ([#527](https://github.com/vermaseren/form/pull/527), part of [#511](https://github.com/vermaseren/form/pull/511)).
- Improved memory allocation for sorting buffers by splitting a large single memory allocation into smaller, individual allocations
  ([#529](https://github.com/vermaseren/form/pull/529)).
  This change is intended to ease buffer overrun detection.
  Unused memory was identified and removed, reducing memory usage (typically 16 MB for sequential FORM and 24 MB per thread for TFORM).
  The default values for the 3 setup parameters `SubLargeSize`, `SubSmallExtension` and `SubSmallSize` have been updated.
- In the debug build, FORM now warns when any sort buffer sizes are altered
  ([#529](https://github.com/vermaseren/form/pull/529), [#590](https://github.com/vermaseren/form/pull/590)).
- Enabled deprecation warnings by default for several features (native Windows, 32-bit systems, ParFORM and Checkpoint)
  ([#573](https://github.com/vermaseren/form/pull/573)).
  See also [#627](https://github.com/vermaseren/form/issues/627).
- Changed Fortran output to append a floating-point suffix to integer literals exceeding `2^31-1`, which fixes issues caused by overly large integer literals when using 64-bit Fortran compilers
  ([#584](https://github.com/vermaseren/form/pull/584)).
- FORM now always uses "multirun" mode for temporary file names, to avoid clashes when running multiple concurrent FORM jobs with a
  shared FORMTMP or FORMTMPSORT location ([#591](https://github.com/form-dev/form/pull/591)).
- `IntoHide;` now correctly hides all active expressions at the end of the module. `NIntoHide` has been added to negate this,
  similar to `Drop`/`NDrop` and `Hide`/`NHide`
  ([#671](https://github.com/form-dev/form/pull/671)).
- Warnings due to missed `ModuleOption`s for the handling of dollar variables in TFORM and ParFORM are now enabled by default,
  rather than only when `On AllWarnings;` is set
  ([#649](https://github.com/form-dev/form/pull/649)).
- The default build no longer specifies `-march=native` to avoid crashes when running FORM on heterogeneous computing clusters
  ([#706](https://github.com/form-dev/form/pull/706)).
- `putfirst_` can now be used with tensors
  ([#751](https://github.com/form-dev/form/pull/751)).
- Relaxed placement restrictions for `ModuleOption` statements controlling the handling of $-variables during parallel execution ([#762](https://github.com/vermaseren/form/pull/762)).
- A warning is now printed when conflicting dollar-variable moduleoptions are specified
  ([#779](https://github.com/form-dev/form/pull/779)).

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
  ([#490](https://github.com/vermaseren/form/pull/490), [#519](https://github.com/vermaseren/form/pull/519)).
- Fixed data races in TFORM thread statistics
  ([#493](https://github.com/vermaseren/form/pull/493)).
- Fixed a freeze bug in parsing complex conjugate operators 
  ([#502](https://github.com/vermaseren/form/pull/502)).
- Fixed a memory leak in the `MakeInteger` statement associated with handling terms with multiple instances of target functions, which has been present since version 4.2.0
  ([#509](https://github.com/vermaseren/form/pull/509)).
- On Windows, FORM now switches the standard output to binary mode, resolving newline character issues in the output
  ([#511](https://github.com/vermaseren/form/pull/511)).
- Fixed incorrect error reporting for buffer overflows in `SubSmallExtension`
  ([#513](https://github.com/vermaseren/form/issues/513)).
- Fixed a bug that could result in termination due to "too small SmallExtension" even when `SmallExtension` had available space
  ([#513](https://github.com/vermaseren/form/issues/513)).
- Fixed possible buffer shortages in sorting function arguments and dollar variables
  ([#515](https://github.com/vermaseren/form/pull/515)).
- Fixed bugs in `Transform` that caused crashes for `mulargs` when the result size was large
  ([#516](https://github.com/vermaseren/form/pull/516)).
- Fixed bugs that led to crashes/nonsense results in TFORM with `PolyRatFun`
  ([#517](https://github.com/vermaseren/form/pull/517)).
- Fixed a bug in ParFORM where the `redefine` statement failed to handle multiple expressions correctly
  ([#530](https://github.com/vermaseren/form/pull/530)).
- Fixed workspace-related issues that caused failures during output optimization with large expressions
  ([#535](https://github.com/vermaseren/form/pull/535)).
- Fixed bugs in `FactArg` that caused crashes when the argument to be factorized or one of the resulting factors was large
  ([#565](https://github.com/vermaseren/form/pull/565)).
- Fixed bugs in `PolyRatFun` that allowed the use of non-symbols (such as vectors, indices and functions) in rational functions, resulting in incorrect results
  ([#570](https://github.com/vermaseren/form/pull/570)).
- Fixed wrong signs caused by pattern matching with negative vectors
  ([#583](https://github.com/vermaseren/form/pull/583)).
  This bug has been present since version 4.2.0.
- Fixed `isnumerical` in the `#if` instruction
  ([#586](https://github.com/vermaseren/form/pull/586)).
- Fixed crashes that occur with `Off Compress`
  ([#592](https://github.com/vermaseren/form/pull/592)).
- Fixed a bug that caused crashes during compression when built without zlib
  ([#593](https://github.com/vermaseren/form/pull/593)).
- Fixed rare crashes that occur when loading save files
  ([#594](https://github.com/vermaseren/form/pull/594)).
- Fixed a sign handling bug in set element processing where `+` signs were incorrectly interpreted as unary minus operators
  ([#601](https://github.com/vermaseren/form/pull/601)).
- Fixed a crash when using an empty implicitly-declared set
  ([#601](https://github.com/vermaseren/form/pull/601)).
- Alleviated lock contention in the load balancing mechanism of TFORM
  ([#613](https://github.com/vermaseren/form/pull/613)).
- Fixed typos in error messages for the `#breakdo` instruction
  ([2319a49](https://github.com/vermaseren/form/commit/2319a49ef0a2add63c6caac011e482d0d5d8737f)).
- Fixed a memory leak when working inside dollar variables
  ([#652](https://github.com/form-dev/form/pull/652)).
- Fixed missed application of antisymmetric function properties after `ChainIn`
  ([#657](https://github.com/form-dev/form/pull/657)).
- Fixed a bug when `putfirst_` is used on un-equally sized arguments
  ([#658](https://github.com/form-dev/form/pull/658)).
- Fixed missed termination after syntax errors in `FindLoop`/`ReplaceLoop`
  ([#660](https://github.com/form-dev/form/pull/660)).
- Fixed incorrect output formatting of `FactArg` applied to a function of a negative vector
  ([#661](https://github.com/form-dev/form/pull/661)).
- Fixed problems with the `#timeout` mechanism under TFORM
  ([#672](https://github.com/form-dev/form/pull/672)).
- Fixed a crash when `Transform addargs` or `mulargs` is applied to a function with no arguments
  ([#688](https://github.com/form-dev/form/pull/688)).
- Fixed an issue with `Repeat` when an enclosed `Sum` creates dummy indices
  ([#689](https://github.com/form-dev/form/pull/689)).
- Fixed a memory leak in the final stage of sorting in the "sub" buffers
  ([#691](https://github.com/form-dev/form/pull/691)).
- Fixed an issue which caused TFORM performance degradation in some benchmarks
  ([#701](https://github.com/form-dev/form/pull/701)).
- Fixed an out-of-bounds read when reading the setup parameters
  ([#714](https://github.com/form-dev/form/pull/714)).
- Fixed a memory leak due to nested `#procedure` definitions
  ([#722](https://github.com/form-dev/form/pull/722)).
- Fixed a memory leak when a dollar variable is incremented by the pre-processor
  ([#720](https://github.com/form-dev/form/pull/720)).
- Fixed a crash in the tokeniser due to heavy use of bracket substitutions
  ([#731](https://github.com/form-dev/form/pull/731)).
- Fixed infinite loops in the parser after syntax errors
  ([#732](https://github.com/form-dev/form/pull/732)).
- Fixed a bug when using hidden expressions on the RHS when using `InParallel;` mode
  ([#733](https://github.com/form-dev/form/pull/733)).
- Fixed a bug when using built-in macros in a procedure with an argument-field wildcard
  ([#734](https://github.com/form-dev/form/pull/734)).
- Fixed problems with dummy index renumbering, in combination with `Keep Brackets;`
  ([#737](https://github.com/form-dev/form/pull/737)).
- Fixed a memory leak when factorised dollar variables are factorised again
  ([#752](https://github.com/form-dev/form/pull/752)).
- Removed stray `&` characters from warnings ([#762](https://github.com/vermaseren/form/pull/762)).
- Made warnings for illegal information in number-of-arguments properties of functions non-fatal ([#762](https://github.com/vermaseren/form/pull/762)).
- Fixed an incorrect error message in the `InParallel` statement ([#762](https://github.com/vermaseren/form/pull/762)).
