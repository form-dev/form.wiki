This page describes changes in the repository after the [[latest release|Release-Notes---Form-4.2.0]].
It will be occasionally updated. See also the [full log](https://github.com/vermaseren/form/compare/v4.2.0...master).

## Changelog - FORM (Unreleased)

## Fixed

- Fixed a bug that caused a pattern matching failure for restricted numbers in ex-Polyratfun
  ([#55](https://github.com/vermaseren/form/issues/55))
- Fixed crashes in routines for gzip decompression
  ([#95](https://github.com/vermaseren/form/issues/95))
- Fixed some portability issues
  ([#217](https://github.com/vermaseren/form/issues/217),
   [#223](https://github.com/vermaseren/form/issues/223))
- Fixed corrupted characters from the prepreocessor calculator when the result is the most negative integer
  ([#219](https://github.com/vermaseren/form/issues/219))
- Fixed a crash on accessing the first `#factdollar` factor of an integer
  ([#222](https://github.com/vermaseren/form/issues/222))
- Fixed memory leaks in routines for gzip compression
  ([#248](https://github.com/vermaseren/form/issues/248))
- Fixed a bug that made `gcd_` may give wrong results
  ([#258](https://github.com/vermaseren/form/issues/258))
- Fixed a bug in the polynomial GCD routine
  ([#260](https://github.com/vermaseren/form/issues/260))
- Fixed a wrong "Division by zero" runtime error by `mul_(x,0)`
  ([#261](https://github.com/vermaseren/form/issues/261))
- Fixed some bug in LHS patterns with poly(rat)fun and symbols
  ([8e8b0ae](https://github.com/vermaseren/form/commit/8e8b0ae7b5b660165e55088db411314b050bf5d0))