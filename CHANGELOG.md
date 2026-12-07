# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.10] - 2026-12-07

Go toolchain only.

### Changed

- Go toolchain 1.26.10 → 1.26.11 in `go.mod`, CI (`ci.yml`, `smoke.yml`, `release.yml` `go-version`), the musl build image default (`scripts/build-musl.sh`), the packaging test assertion (`internal/config/packaging_artifacts_test.go`), and current-pin docs (`docs/dev.md`, `docs/install.md`, `docs/release.md`); go1.26.11 includes security fixes to cgo, the go command, the compiler, the linker and net/http.

## [0.1.9] - 2026-10-26

Go toolchain and test-only race fixes.

### Changed

- Go toolchain 1.26.9 → 1.26.10 in `go.mod`, CI (`ci.yml`, `smoke.yml`, `release.yml` `go-version`), the musl build image default (`scripts/build-musl.sh`), and current-pin docs (`docs/dev.md`, `docs/install.md`, `docs/release.md`). 1.26.9 lacks the crypto/x509 fix for GO-2026-6809.

### Fixed

- Tests: drop `t.Parallel()` on `TestCheckConvertSpace` / `TestCheckZipRepackSpace` so `SetFreeBytesFunc` is not swapped while other convert tests run (`go test -race ./internal/convert/`). Fixes #6.
- Tests: run the hook-swapping mounter orphan tests (`TestClearStaleMountHolders_killsOthers`, `TestReconcileOrphanMounts_killsUntracked`) serially instead of with `t.Parallel()` (#5).

## [0.1.8] - 2026-10-19

Go toolchain only.

### Changed

- Go 1.25.0 → 1.26.9 in go.mod, CI, and the musl build image (1.25 is out of security support; 1.26.0–1.26.8 lack the stdlib fixes for GO-2026-6603..6617).
- Hand-written OpenAPI (`docs/openapi.yaml`) **info.version** **0.1.8**.

## [0.1.7] - 2026-09-07

Operator polish after v0.1.6: default web port, doctor launchd harden, nested
space-saved, per-mount FUSE RSS, convert race/basename, orphan FUSE kill.
Mount backend remains **ratarmount-rs only**.

### Added

- Per-mount FUSE process **RSS**: sample `mount_pid` RSS (Linux
  `/proc/<pid>/status` `VmRSS`; Darwin `ps -o rss=`) and Linux peak
  (`VmHWM`) when computing metrics. Surfaces: per-archive `mount_rss_bytes` /
  `mount_rss_peak_bytes` / `mount_pid`; summary `total_mount_rss_*` +
  `archives_with_mount_rss`; Prometheus `mount_wrapper_mount_rss_bytes` (+
  peak + count); SPA SavingsBar second line + table column; CLI human
  metrics.

### Changed

- Default **`web_port`** is **8788** (was 8787). Bind remains loopback
  `127.0.0.1` unless configured; Vite dev proxy and packaging examples track
  the new default. Constants: `config.DefaultWebPort` / `DefaultWebHost`.
- Hand-written OpenAPI (`docs/openapi.yaml`) **info.version** **0.1.7**;
  `GET /api/doctor` description documents live/platform checks that never
  hard-fail offline (`control_socket_live`, `pidfile_live`, `systemd_unit`,
  `launchd_agent`). Codegen residual (D11) unchanged.
- Doctor **`launchd_agent`** (Darwin): stricter **loaded** classification —
  requires a clear `launchctl list` line containing Label
  `com.hilather.mount-wrapper` or a `print` success shape (`label = {` /
  starts with the label). Other non-empty diagnostics that are not
  not-loaded phrases → **warn** “cannot classify” (never hard-fail; was
  previously treated as loaded/info). `list` empty+err still falls back to
  `print`.

### Fixed

- Space-saved for nested/embedded archives: use deep-leaf extracted size when
  index flatten is complete; flag opaque nested members without inventing
  deep sizes from packed blobs; promote mount walks for live mounts so
  savings reflect browsable recursive content.
- Convert race / basename: prevent duplicate convert/mount attempts during
  post-convert transitions (`BeginMount` skips `converting` / active convert
  job; reuse `ExistingConvertedPath`); preserve operator-visible
  `archive_basename` instead of UUID paths under `converted/`.
- Orphan ratarmount FUSE children: reconcile untracked PIDs at boot, clear
  stale holders before FUSE spawn, and skip duplicate `BeginMount` spawns
  when a live child or mount is already up.

## [0.1.6] - 2026-08-01

Operator polish and convert/doctor inventory after v0.1.5. Mount backend remains
**ratarmount-rs only**.

### Added

- Fixture **`testdata/nestedzip/`** (`nested-with-archives.zip` + manifest) and
  convert tests: offline `ShouldRepackZip` on real zip bytes; when `7z` is on
  `PATH`, `RunZipRepack` success produces stored `.7z` + convert metadata
  (skips without 7z so default `make test` stays green). No stream-flatten.
- Prometheus **`GET /metrics`** aggregate size/savings gauges (no per-archive
  series): `mount_wrapper_archive_size_bytes`, `…_index_size_bytes`,
  `…_extracted_size_bytes`, `…_space_saved_bytes`,
  `…_archives_with_extracted_size`, `…_archives_with_convert_metadata`, and
  optional convert totals. Default scrape uses status `include_sizes`
  (`metrics_summary`) with metrics-op fallback; may be slower than count-only.
  Opt out in-process via `api.ServerOptions.PrometheusOmitSizeGauges`.
- CLI **`metrics`** human multi-line output by default (summary + per-archive
  sizes); **`--json`** for the control payload. Flags unchanged:
  `[ARCHIVE_ID]`, `--no-cache`, `--prefer-mount`.
- CLI **`status --sizes`** without **`--json`**: human status plus a sizes
  appendix (no longer forces JSON-only). **`--sizes --json`** still dumps full
  status JSON with `metrics_summary` / per-row `metrics`.
- CLI control ops human default (like **`reload`/`stop`/`metrics`**): **`rescan`**,
  **`retry`**, **`mount`**, **`unmount`**, **`purge`**, **`hooks list`**,
  **`hooks status`** print operator success lines/summaries by default;
  **`--json`** dumps the control payload. (**`hooks rerun`** already had this.)
- Doctor **`control_socket_live`**: when config has `control_socket`, stat the
  path and send a short control `status` request. Missing sock / dial failure /
  auth denied → **warn** (group `mount-wrapper` hint; never hard-fail); reachable
  → **info** with serve version when available.
- Doctor **`pidfile_live`**: when config has `pid_file`, stat the path, parse
  the PID, and probe process liveness (injectable). Missing / unreadable /
  invalid / stale PID → **warn** (never hard-fail); alive → **info**.
- Doctor **`systemd_unit`**: on Linux when systemd is PID 1, best-effort
  `systemctl is-active` / `is-enabled` for `mount-wrapper.service` (injectable).
  Inactive / failed / not-found / systemctl unavailable → **warn** (never
  hard-fail); active → **info**.
- Doctor **`launchd_agent`**: on Darwin, best-effort `launchctl list` /
  `print` for Label `com.hilather.mount-wrapper` (packaging example; injectable).
  Not loaded / launchctl unavailable → **warn** (never hard-fail); loaded →
  **info**. Omitted on non-Darwin.

### Fixed

- Outer nonsolid cache hit without convert sidecar: best-effort size-only
  metadata write (`original`/`converted` from Stat, method `outer-nonsolid-cli`,
  duration omitted) on fast-path and under-lock re-check hits so status/metrics
  do not depend on a repopulate for sizes.

## [0.1.5] - 2026-08-01

Operator surfaces and boot hygiene after v0.1.4. Mount backend remains
**ratarmount-rs only**.

### Added

- Cleaner **`DefaultPathInUse`**: orphan ratarmount `/tmp/.tmp*` prune uses Linux
  `/proc/*/fd` (other platforms: `fuser` best-effort).
- CLI **`stop`** / **`reload --json`**; control **`hooks_run`** + CLI
  **`hooks rerun [--force]`**; HTTP **POST `/api/hooks`** + SPA Force re-run.

### Changed

- SPA connection badge: **`live (SSE)`** / **`poll (SSE down)`**.

### Fixed

- Outer nonsolid cache: post-populate solid verify (re-list; reject still-solid).
- `ControlActive` / `InotifyActive` under `opMu` (race with Shutdown).

## [0.1.4] - 2026-08-01

Correctness and operator UX after v0.1.3. Mount backend remains
**ratarmount-rs only**.

### Added

- Doctor **`--fix-systemd --dry-run`**: preview drop-in unit text without writing.
- SPA sticky **restart-required** banner after Settings Apply (`web_*` etc.).
- CLI tests: control `PERMISSION_DENIED` → exit **5**; `UNAVAILABLE` → **4**.
- Playwright e2e for nested-skip warn chip + subtitle on Archives.

### Fixed

- Hooks hard-fail/retry preserve nested-skip advisories in `last_error`.
- `metrics.Cache` concurrent-safe (`RWMutex`); dual-key PreferMount unchanged.
- Service `opMu`: serialize `Tick` + `HandleRequest`; `config_set` reloads once.
- `Shutdown` + `ConfigSnapshot`/`APIBackend.Config` under safe locking (race tests).

## [0.1.3] - 2026-08-01

Operator polish and correctness after v0.1.2. Mount backend remains
**ratarmount-rs only**.

### Added

- Nested automount skip visibility on **mounted** rows (`nested_skips_count` /
  `nested_skips_summary` + SPA warning chip).
- SPA SSE fine-grained events: `archive` / `scan` / `low_disk` / `metrics`
  (row patch without full table wipe; metrics preserved on partial status).
- Hot-reload: `log_level` → slog at serve + reload; `MOUNT_WRAPPER_LOG_LEVEL`
  override; inotify re-sync; CLI **`reload`** (`reload scheduled`).
- Doctor `windows_visible_parent_ox` (Linux UNC `o+x` parent walk).

### Fixed

- Nested-skip advisory durability across **index→mount** and **remount**.
- Metrics cache dual-keyed by `(archive_id, prefer_mount)` (no stale index
  sizes for `--prefer-mount`).

### Changed

- Doctor `--fix-systemd` drop-in includes custom absolute data roots
  (`mount_root`, `index_dir`, `overlay_dir`, convert cache / AC output) as
  `ReadWritePaths` (deduped; sources still RO).
- `web_enabled` / `web_token` **restart-required** (honest bind/token model).
- Man EXIT STATUS **0 / 1 / 2 / 4 / 5**.

## [0.1.2] - 2026-08-01

Patch after v0.1.1: convert outer-cache production path, packaging inventory,
doctor contracts, SPA e2e, and operator install polish. Mount backend remains
**ratarmount-rs only**.

### Added

#### Convert / metrics
- Outer nonsolid cache **flock** on `{cacheKey}.lock` (concurrent populate safe).
- Convert **metrics sidecar** wiring (`ConvertSidecarMeta`) + store convert
  columns on mount claim when cache path differs from source.
- Outer-cache **edge hardening** (fail-closed `7z l`, size floor, partial
  cleanup, encrypted extract messaging).
- Cleaner **nonsolid cache hygiene** (partials, stale locks, age prune via
  `cleanup_after`).

#### Packaging / install
- First-install **config seed** (`seed-config.sh`, never overwrites).
- Deb package content smoke (`scripts/smoke-package-contents.sh`, CI job) +
  always-on **tar member inventory** fixture under `make test`.
- Homebrew formula sketch **0.1.2** + `scripts/update-homebrew-formula.sh`
  (tap publish still residual).

#### Doctor / API / SPA
- Doctor probes: `web_bind_security`, `convert_cache_dir`, Darwin
  `control_socket_path_length`; check-name inventory freeze; JSON structural
  golden; SPA `DoctorReport` types tightened.
- Hand-written OpenAPI **0.1.3** with response schemas (codegen residual).
- Playwright e2e: archives actions + doctor panel (`RUN_E2E=1`).

### Fixed

- macOS CI: bash 3.2 parity script parse; short Unix socket test paths;
  doctor no longer suggests `serve --foreground`.

### Changed

- Packaging docs mark deb/rpm + postinstall + config seed done on `v*` tags.
- SPA settings schema drift guard vs `config.PublicKeys()`.

## [0.1.1] - 2026-08-01

### Changed

- **Mount backend is `ratarmount-rs` only.** Reject `mount_backend` values
  `python` / `ratarmount` and related aliases. Config defaults, backend
  resolver, doctor checks, optional FUSE smoke, SPA settings schema, and docs
  assume `rust` (`ratarmount-rs`) exclusively. Python-only single-phase /
  in-memory index special cases removed.

### Added

- **Ubuntu + Rocky 8 binary smoke CI** (`.github/workflows/smoke.yml`): build
  and run `scripts/smoke-binary.sh`; Rocky via container
  (`scripts/smoke-rocky8.sh`); optional FUSE job on workflow dispatch.
- **Musl/static path (D7):** `scripts/build-musl.sh`, `make build-musl` /
  `smoke-musl` / `package-musl`; CI musl smoke; **release workflow** attaches
  optional `*_linux_*_musl.tar.gz` after GoReleaser and refreshes `SHA256SUMS`.
  Primary published packages remain pure-Go `CGO_ENABLED=0`.
- **macOS CI:** unit tests + `CGO_ENABLED=0` build + binary smoke
  (`macos-unit-smoke` in `ci.yml`). No macFUSE in default CI.
- **Convert hardening:** encrypted 7z detect (`7z l -slt`), outer nonsolid
  cache populate (`EnsureNonsolidCachedCopy`) and engine wire-up.
- **Nested automount skip summary:** drain ratarmount-rs stderr; enrich
  `last_error` with `skipped N nested mounts: …` on mount failure.
- **Field-test checklist:** `docs/field-test.md`.
- **SPA:** Playwright Settings e2e (`RUN_E2E=1`); shared e2e helpers.
- **Packaging:** Homebrew formula sketch polish.
- **OpenAPI sketch:** `docs/openapi.yaml` (hand-written; SPA still uses TS types).
- **Tests / docs:** ShouldPreconvert matrix; packaging artifact tests;
  CHANGELOG + `docs/release.md`.

### Docs

- Install/dev/parity/architecture notes for smoke matrix, musl optional path,
  macOS CI scope, and ratarmount-rs-only engine policy.

## [0.1.0] - 2026-07-31

First release of the Go rewrite of [tarmount-wsl](https://github.com/mbrewer/tarmount-wsl):
feature-complete orchestrator with multi-arch packaging.

### Added

- **Daemon / CLI (`mount-wrapper`):** config load/validate (YAML schema
  `version: 1`), SQLite lifecycle store, archive discovery/scanner, mounter
  engine (ratarmount-rs child process management), convert runners (7z/zip/
  archiveconverter), hooks, reconcile, cleaner, doctor, metrics.
- **Control plane:** Unix socket JSON-lines server/client with peercred auth;
  operator CLI (offline + socket-backed ops).
- **HTTP / SSE / SPA:** embedded Svelte 5 dashboard, `/api/*`, SSE live updates,
  optional Bearer `web_token`, Prometheus `GET /metrics`.
- **Packaging:** GoReleaser multi-arch (linux/darwin amd64+arm64), deb/rpm,
  systemd/launchd examples, man page sketch.

### Notes

- Engines not bundled: install **ratarmount-rs**, fuse3/macFUSE, optional
  archiveconverter and 7z separately.

[Unreleased]: https://github.com/hilather/mount-wrapper/compare/v0.1.10...HEAD
[0.1.10]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.10
[0.1.9]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.9
[0.1.8]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.8
[0.1.7]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.7
[0.1.6]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.6
[0.1.5]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.5

[0.1.4]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.4
[0.1.3]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.3
[0.1.2]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.2
[0.1.1]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.1
[0.1.0]: https://github.com/hilather/mount-wrapper/releases/tag/v0.1.0
