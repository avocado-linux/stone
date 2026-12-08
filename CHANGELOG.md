# Changelog

Notable changes to `stone`, newest first.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow [semantic versioning](https://semver.org/spec/v2.0.0.html), where the
public interface is the manifest schema and the CLI, not the Rust API.

Started at 2.3.0. For 2.2.0 and earlier, see the annotated tags and `git log`.

## [Unreleased]

## [2.7.0] - 2026-12-08

### Added

- `update.health` declares the conditions a device checks before it commits a
  new slot (units, commands, default route, settle and deadline times).
  `stone bundle` carries it into `bundle.json`; `stone validate` rejects a
  `health` with no condition, a `deadline_seconds` outside 30 to 3600 or less
  than 30 above `settle_seconds`, more than 16 units or 16 commands, a unit
  name outside letters, digits and `: - _ . @ \`, longer than 255 characters
  or starting with `@`, or a template unit with no
  instance (`getty@.service`, `getty@`), including one that only an overlay
  introduces. avocadoctl applies the same bounds on the device. A
  device whose avocadoctl predates the gate ignores it, so the first update to
  a gated avocadoctl is ungated. See `docs/update-health.md`.
- `update.fallback` states that a board has no loader-level recovery from a
  slot that does not boot. It is not carried to the device; `stone bundle`
  prints a warning with the reason.
- Run `cargo audit` weekly and on pull requests and pushes to `main`.
  [stone#41](https://github.com/avocado-linux/stone/pull/41)

### Security

- Update the following dependencies for RustSec advisories.
  [stone#42](https://github.com/avocado-linux/stone/pull/42)
  - `serde_json` 1.0.141 to 1.0.157 fixes `RUSTSEC-2026-0649` and `RUSTSEC-2026-0650`.
  - `tar` 0.4.44 to 0.4.45 fixes `RUSTSEC-2026-0067` and `RUSTSEC-2026-0068`.
  - `zstd` 0.13.3 to 0.13.4 fixes `RUSTSEC-2026-0391`.
  - `zstd-safe` 7.2.4 to 7.4.0 fixes `RUSTSEC-2026-0398` and `RUSTSEC-2026-0403`,
    and clears the other advisories in the `RUSTSEC-2026-0395` through
    `RUSTSEC-2026-0406` range.
  - `zstd-sys` 2.0.16+zstd.1.5.7 to 2.1.2+zstd.1.5.7 fixes `RUSTSEC-2026-0410`.
  - `rustix` 1.0.8 to 1.1.6 fixes `RUSTSEC-2026-0486`.
- Update `tar` 0.4.45 to 0.4.46 for `GHSA-3pv8-6f4r-ffg2` (PAX header
  desynchronization).
  [stone#43](https://github.com/avocado-linux/stone/pull/43)

## [2.6.0] - 2026-11-11

### Changed

- A device stops rebooting on app-only deploys, because the bundle bytes no
  longer change when only applications do. Extension services that used to be
  restarted by that reboot now need the runtime to restart them after an update.
  Ship this with an avocadoctl that does.
- Bundle bytes differ from 2.5.0 for the same inputs: tar headers are fixed, and
  when more than one storage device has partitions, `bundle.json` takes its
  layout from the first by name instead of an arbitrary one.

### Fixed

- OS bundles (`.aos`) are now byte-reproducible, so an app-only deploy no longer
  ships an OS update. The device compares the whole bundle's sha256 to decide
  whether a release carries an OS update, and three things changed the bytes on
  every build of the same inputs:
  - FAT image entries were stamped with the build host's wall clock. They now
    carry the FAT epoch (1980-01-01 00:00:00).
  - Each tar entry carried the artifact's mtime, uid and gid. Entries now get
    fixed headers (mtime, uid/gid 0, no owner names).
  - The artifact order followed a hash map, so a bundle with several artifacts
    could reorder its tar entries and its `bundle.json` between runs. Artifacts,
    images and storage devices are now kept in name order.
- `describe-manifest` accepts every size unit for partition offsets. It took only
  bytes and blocks, so it refused any manifest with an offset in kibibytes or
  mebibytes, every i.MX manifest among them.

## [2.5.0] - 2026-09-14

### Fixed

- `bundle` now carries the manifest's `update.commit` actions into
  `bundle.json`. The `Update` struct had no `commit` field, so serde discarded
  it on parse and the generator emitted only `activate` and `rollback`. The
  device's pending-update marker was therefore built without the commit step,
  so the post-boot finalize (`avocado-bls bless` on systemd-boot A/B, which
  renames the tries-suffixed UKI back to its plain name) never ran: every
  deployed entry stayed counting down, was re-renamed on the ESP every boot,
  and a healthy OS still rolled back once its tries reached zero.

## [2.4.0] - 2026-08-30

### Added

- `provision` emits `AVOCADO_PARTITION_<NAME>_FLAGS` for every partition:
  `0x0100000000000000` when the manifest says `expand: "true"`, `0` otherwise,
  so the fwup templates can write it as the partition's GPT attribute flags. An
  image written to a file and flashed later cannot be expanded at flash time, and
  nothing else on the device knows what the manifest asked for; with the bit on
  the partition the initramfs can grow it to the disk before `/var` is opened.
  Bits 48-63 are the partition type owner's; 56 is Avocado's grow-to-disk mark.
  It squats an unassigned bit in the Discoverable Partitions Specification's
  type-owned range — the templates default `var` to the DPS `/var` GUID and
  stone does not control the type.

### Changed

- **`expand: "true"` must be the last partition and must be named**, in every
  form, not only when `size` is omitted. Now that the flag leaves the build as a
  GPT attribute the device acts on, a sized expand partition followed by another
  would have had the device grow it over its neighbour (fwup only catches that
  when a template wires `expand =` for it), and an unnamed one silently got no
  `AVOCADO_PARTITION_<NAME>_FLAGS` at all. Both are rejected at manifest
  validation. This refuses manifests that parsed under 2.3.0, but such a manifest
  was already not getting what it asked for; the coverage fixture was one.

## [2.3.0] - 2026-08-12

### Added

- `files_append` on a `fat` `build_args`: a second FAT file list, merged onto
  `files` at build time and deduplicated by output path. Lets a delivery hook
  contribute one file to a boot partition without knowing or restating the base
  list. Two overlays that each append a file keep both — `deep_merge_json`
  concatenates this key rather than replacing it.
- `label` on a `fat` `build_args`: sets the FAT volume label. `src/fat.rs` could
  always write it; there was no manifest field to plumb it from.
- `describe-manifest` reports `label` and `files_append`, and lists appended
  entries in the merged `Files` block rather than only counting them.

### Changed

- **Unknown keys inside `build_args` are now refused rather than ignored.** This
  rejects manifests that parsed under 2.2.0 — any carrying a stray or misspelled
  key there. Kept out of a major bump because such keys were never honoured: a
  manifest this breaks was already not getting what it asked for, silently. It is
  also how the missing `label` field was found.
- Parse failures name the offending key and list the valid ones, e.g. ``unknown
  field `file_append`, expected one of `variant`, `files`, `files_append`,
  `label` ``. `Image`'s `Deserialize` is hand-written to make this possible;
  under `#[serde(untagged)]` serde discarded the inner error and reported `data
  did not match any variant of untagged enum Image`, positioned past the actual
  mistake. Applies to any malformed image object — an omitted `size_unit` now
  reports `missing field size_unit`.

### Fixed

- `bundle` staged only base `files`, so a bundle could reference an appended
  source it had not copied and `provision` then failed a command later. All four
  consumers (`bundle`, `create`, `validate`, `describe-manifest`) now read the
  merged list.
- An appended entry colliding with an existing output is a build-time error
  instead of a silent overwrite. Comparison normalizes case and path form,
  because fatfs resolves names case-insensitively and `create_file` returns the
  existing entry *without* truncating — so `overlays/VC4.DTBO` written over
  `overlays/vc4.dtbo` produced one file holding the new bytes followed by the
  tail of the old one. An entry whose `{in,out}` matches one already present
  collapses instead, so a hook re-emitting on every rebuild is a no-op.
- Manifests setting `"label": "BOOT"` were built with the `FATFS` default. Three
  shipped meta-avocado manifests (`stm32mp25-dk`, `orangepi-5-plus`,
  `rzv2n-sr-som`) were affected. Manifests without the key are unchanged.
- Error messages no longer print `[ERROR]` twice. 18 error strings carried a
  literal prefix that doubled against the one `log_error` adds.

### Notes

- Duplicate outputs *within* base `files` are still allowed. Such manifests built
  before `files_append` existed, and the dedup is a property of appending.
- Parse strictness covers `build_args` only. A misspelled key elsewhere is still
  silently ignored — `expnd` for `expand` yields a non-expanding partition with no
  warning.

[Unreleased]: https://github.com/avocado-linux/stone/compare/2.7.0...HEAD
[2.7.0]: https://github.com/avocado-linux/stone/compare/2.6.0...2.7.0
[2.6.0]: https://github.com/avocado-linux/stone/compare/2.5.0...2.6.0
[2.5.0]: https://github.com/avocado-linux/stone/compare/2.4.0...2.5.0
[2.4.0]: https://github.com/avocado-linux/stone/compare/2.3.0...2.4.0
[2.3.0]: https://github.com/avocado-linux/stone/compare/2.2.0...2.3.0
