# recomp-mod-core

Current licensing and the grant for existing owner contributions are documented in [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

Reusable native mod-package services with a C interface and an optional C++ archive
interface. This library builds without an emulator, launcher,
SDL, retail images, generated guest code or network service.

The implementation extracts working Virtual Boy/SNES package machinery: versioned
catalogs, strict manifest parsing, validated feature options, required resources,
stored/DEFLATE ZIP imports, containment and CRC checks, persistent selections,
exclusive plugin claims and content-derived committed identity. SNES feature
requirements use `requires = "package/feature, other/feature"`; commit rejects
unsatisfied requirements. Selection is explicit rather than automatically enabling
dependencies.

Reimporting identical contents at an installed id/version succeeds without
replacing files or resetting feature choices. Different or invalid contents at
the same version are rejected; installed files are preserved.

Opaque contexts own catalogs, selections and trusted-plugin registrations.
Different contexts can run on different threads; serialize calls on one context.
Only statically registered callbacks can be selected by a package. Host-side
activation callbacks can inspect the selected options/assets/resources.

Launchers can enumerate installed features with `rmod_feature_at`, then query
their package labels and option/resource counts with `rmod_feature_details_get`.
`rmod_option_at`, `rmod_choice_at` and `rmod_resource_at` expose the selected
package's validated descriptions, limits, choices and staged values. These
read-only queries do not persist settings or activate plugins. Returned strings
remain borrowed until a catalog or selection mutation on that context. The
queries are additive; existing C API structures and entry points are unchanged.

Engines with richer manifests can keep their format and system-specific resource
or hook logic as extensions. After validating selection, original-image identity
and resource contents, they bind their resolved SHA-256 plan with `rmod_bind_plan`
and use the same `rmod_apply` guards and transaction implementation. The
`rmod_sha256_bytes` helper provides the shared digest implementation for those
adapters. A rejected binding leaves the previous committed identity intact.

`recomp_mod/archive.hpp` exposes the bounded stored/DEFLATE parser and extractor
for compatible importers. Extraction accepts unchanged entries from `parse_zip`
and the same archive bytes; the caller owns isolated staging and publication.
The parser rejects traversal, symbolic-link and reparse metadata. C++20 builds
retain UTF-8 relative asset names when computing path-independent identities.

`rmod_apply` is the engine installation seam. It accepts patches to named engine
memory spaces, expected bytes, replacement bytes and trusted hook identifiers.
It checks overlapping claims and every expected byte before mutation, copies
operation inputs, binds them and target identity into a fingerprint, and restores
bytes on failure. The engine transaction owns exclusion and hook/private-state
rollback. A failed byte restoration returns `-1`; the caller must halt guest
execution. `ram` and `cartridge` are both valid writable engine spaces. The core
never patches disk images. `rmod_commit` hashes the original image through a
bounded streaming buffer, without opening it for writing.

Engine adapters must accept guarded patches to loaded code as well as data;
overlap with compiled code alone is not grounds for refusal. After a `write`
callback returns success, subsequent guest execution must observe the modified
bytes, for example by invalidating compiled mappings and dispatching affected
code to an interpreter. If the engine cannot make the change effective in the
selected execution mode, the transaction must fail and roll back. Original game
files remain read-only.

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure --timeout 0
```

Add this source package with `add_subdirectory` and link
`recomp-mod-core::core`. The C ABI is in `include/recomp_mod.h`; C++17 is required
to build the implementation. A CMake install exports the same target.

## Package profile and integration limits

This first profile uses the inherited format-version-1 manifest fields and the
`.rmod` ZIP extension. Archives are limited to 256 MiB compressed/expanded and
4,096 entries. Unknown fields fail explicitly. Existing console-specific
manifest extensions require consumer profile adapters; this is not a promise
that every existing console package can be imported unchanged.

The core does not define console memory maps, instruction hooks, asset conversion,
native save serialization or a launcher provider. The consuming system supplies
those and its original-image picker/extraction flow. Resource paths come from
that flow or programmatic host configuration; this library does not open dialogs.
The existing recomp-ui Mods page remains the user-facing owner of controls,
including default-enabled diagnostics/recording and saved player choices.

The component suite covers real manifests and archives, dependencies, options,
resources, target identity, exclusive claims, instance separation, persisted
selections, mutable loaded RAM/cartridge writes and transactional failures. It
does not establish gameplay acceptance, a performance improvement, or speaker
audio quality.

## License

The current aggregate license is MIT under the existing owner grant; retained
notices and the grant's scope are documented in `LICENSE-SCOPE.md`. The CRC
helper retains its donor MIT notice in
`LICENSES/vbrecomp-MIT.txt`. SHA-256 is a public-domain reference implementation
adapted to incremental input. See `PROVENANCE.json` for exact donor identities.

The incremental C API in `recomp_mod/sha256.h` owns portable SHA-256 state and
partial-block handling. `recomp-mod-core::hash` links only this C primitive;
C-only source consumers may include `cmake/RecompModHash.cmake` directly.
The package target links the same implementation. Complete input blocks are
processed directly; only partial blocks require staging. Optional native crypto
provider selection and media/file traversal remain consumer extensions.

## Used by

Public repositories that pin this core as a submodule today:

- [psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp) — Sony PlayStation
- [snesrecomp](https://github.com/RetroPortingToolKit/snesrecomp) — Super Nintendo
- [cdirecomp](https://github.com/mstan/cdirecomp) — Philips CD-i
- [gbarecomp](https://github.com/mstan/gbarecomp) — Game Boy Advance
- [gbcllr](https://github.com/mstan/gbcllr) — Game Boy / Game Boy Color
- [nesrecomp](https://github.com/mstan/nesrecomp) — NES
- [segagenesisrecomp](https://github.com/mstan/segagenesisrecomp) — Sega Genesis / Mega Drive
- [smsggrecomp](https://github.com/mstan/smsggrecomp) — Sega Master System / Game Gear
- [vbrecomp](https://github.com/mstan/vbrecomp) — Virtual Boy

---

<p align="center">
  <sub><b>R.A.I.D. — Retro AI Development</b> · a Discord for AI-assisted retro reverse-engineering, decomp &amp; recomp</sub>
</p>

<p align="center">
  <a href="https://discord.gg/Ad9BwSzctP"><img src=".github/raid-discord.png" alt="Join the Retro AI Development (R.A.I.D.) Discord" width="200"></a>
</p>
