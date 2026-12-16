# Changelog

All notable changes to `simaptic-pack-csharp-ccob` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [Unreleased]

## [1.0.0]

### Added

- Initial release: 1 `csharp-ccob` module.
  - `csharp_management_sharpblock`: wraps CCob's SharpBlock EDR-DLL-entry-point
    blocker; library source ships under `pack/module_source/csharp/SharpBlock/`
    (also carries the in-tree copy of `cobbr/SharpSploit` SharpBlock depends on),
    pinned to upstream commit `c7f6fcb` and compiled in CI.

### Dropped (planned but not shipped)

- `csharp_privesc_sweetpotato` (CCob/SweetPotato). Source vendors cleanly, but
  upstream references `NtApiDotNet` (`using NtApiDotNet.*;` in `PrintSpoofer.cs`,
  `EfsRpc.cs` and the two Ndr-marshaller files -- 800+ references across 4
  files). `NtApiDotNet.dll` is not in Empire-Compiler's
  `Data/AssemblyReferences/net46/`, and pack rules forbid shipping a managed
  DLL (`ci/package.py` rejects tracked `.dll`/`.exe`/`.compiled` files). A
  source-only port would need either an Empire-Compiler update that bundles
  `NtApiDotNet`, or vendoring the upstream NtApiDotNet library tree. Deferred.
- `csharp_privesc_remotepotato0` (issue #1465 "CCob/RemotePotato0"). The repo
  `github.com/CCob/RemotePotato0` does not exist. The real RemotePotato0 is
  `antonioCoco/RemotePotato0`, which is a native C++ project (MIT). Empire-
  Compiler compiles C# only, so RemotePotato0 cannot ship as a `csharp-ccob`
  module. The upstream url and form-factor in #1465 need to be corrected.
