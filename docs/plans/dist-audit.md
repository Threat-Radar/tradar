# Plan: `tradar dist`, measuring a Linux distribution release

Status: **draft plan, nothing built yet.** Drafted 2026-12-18 with Claude Code at the
sponsor's (@nymble) request.

## Summary

Add a `dist` command group to tradar that measures one release of a Linux
distribution built as a disk image: what is in it, how big each part is, why it is
there, where it came from, and which known vulnerabilities it carries. tradar
measures; [tmodel](https://github.com/Threat-Radar/tmodel) holds the knowledge
graph, the reviews and the risk (tmodel `project/PLAN-0005`). The first customer is
[Trillium Base](https://github.com/nymble/trillium-base), a Raspberry Pi 5
distribution, starting with release 0.4.0-beta.5.

Decided 2026-12-18 by the sponsor: **tradar measures, tmodel models.**

## Why tradar

tradar already wraps Syft and Grype, diffs SBOMs, extracts licences, builds a
vulnerability graph and produces dashboard data with an executive summary. It
measures Docker images only, and it has no idea of size, provenance, review or a
release.

| tradar piece | Reuse | Change needed |
| --- | --- | --- |
| `core/syft_integration.py`, `core/sbom_operations.py` | Generate and read SBOMs; Syft already scans a directory | A rootfs and an `.img.xz` target beside Docker |
| `core/grype_integration.py`, `core/cve_storage_manager.py` | Scans and stored results | Pin the Grype database per release and record its digest; keep Grype's own JSON (tmodel DL-0092 finding 2) |
| `utils/sbom_utils.py` (`compare_sboms`, `get_version_changes`, `extract_licenses`) | Release-to-release diff, licence summary | Byte deltas in the diff |
| `utils/comprehensive_report.py` (`DashboardData`, executive summary) | Summary at the top, stat cards | Size, tier, provenance and review cards; AI-written text marked as proposed |
| `graph/` (`CONTAINS`, `HAS_VULNERABILITY`, `DEPENDS_ON`, `EXPOSES`) | Edge names and queries | Stable ids from purls; hand off to tmodel rather than grow a second graph |
| `environment/` (`schema_v1.json`) | Exposure and criticality | Describe a device's services and ports |

## What `tradar dist` measures

One row per component (Debian package, Rust crate, source-built program, firmware,
kernel, or a data "pod" such as a sample library).

| Measure | Recorded | Source |
| --- | --- | --- |
| Size | Installed bytes, file count, share of the image; exclusive closure bytes (what removing it frees) | dpkg `status` and `info/*.list` in the rootfs; pod manifests; a walk of unowned files |
| Category | Role, Debian section and priority, essential flag | Debian metadata plus the distribution's catalog |
| Why installed | Manual root or dependency, and the chain to a root | `apt-mark showmanual`, the dpkg dependency graph, profile files |
| Risk inputs | Vulnerabilities by state (fixable, no fix, will not fix, kernel lead); runs as root; setuid; listens on the network; runs as a service | Grype, osv-scanner, systemd units, file modes |
| Provenance | Origin, digest, how signed or built, level P0 to P4 | SPDX, CycloneDX, apt `Release` signatures, `Cargo.lock`, source pins, build attestations |

Provenance levels: **P0** unknown origin; **P1** digest pinned; **P2** signed by its
archive; **P3** built from pinned source with a build attestation; **P4** P2 or P3
and reviewed by k of n (the review itself is recorded in tmodel).

Rootfs SBOMs from rpi-image-gen (SPDX via Syft) carry no installed sizes, so size
comes from the dpkg database, not from the SBOM.

## Commands (proposed)

```
tradar dist measure IMAGE.img.xz|ROOTFS --release 0.4.0-beta.5 --platform linux/arm64/v8 -o OUT/
tradar dist diff OUT-old/ OUT-new/
tradar dist closure OUT/ --profile core.yaml [--profile addons.yaml]
tradar dist report OUT/ -f json|md|html
```

`measure` writes, under `OUT/`:

- `facts/*.jsonl`: components, placements (bytes, tier, why), findings, provenance
- `sbom.cdx.json` and `grype.json`: Syft's CycloneDX and Grype's own JSON, as tmodel
  `import-sbom` reads them
- `snapshots.json`: digests of the Grype DB and any other pinned catalog
- `report.json` and `summary.md`: dashboard data with the summary at the top

The same inputs and snapshots must give byte-identical facts, so a report can be
rebuilt offline.

## Milestones

1. **Measure beta.5.** Rootfs and image targets, dpkg sizes, why-installed chains,
   provenance levels, pinned Grype DB, `report.json` and `summary.md`. Done when
   Trillium Base 0.4.0-beta.5 has a committed report.
2. **Diff and closure.** Release-to-release diff with bytes; profile closures and
   exclusive bytes; removal candidates.
3. **Hand-off to tmodel.** Outputs import cleanly with tmodel `import-sbom` for a
   disk image (tmodel PLAN-0005 milestone 1).
4. **CI.** A GitHub Action a distribution can run at release time.

## Open questions

- Does tradar's main (last change 2026-09-10) still pass its tests on a current Python?
- Keep tradar's Docker dependency optional, so `dist` runs without Docker installed?
- Where do pod manifests come from for distributions other than Trillium Base?
