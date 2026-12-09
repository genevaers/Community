# GenevaERS Releases

This document is the **single authoritative reference** for the GenevaERS release process.
It describes what constitutes a GenevaERS release, how the component versions relate to each other,
and what the release coordinator is responsible for.

Each component has its own RELEASE.md for the mechanics specific to that repo.
This document links to all of them and provides the cross-component view.

## Component repositories

| Repository | Role | Per-repo release doc |
|---|---|---|
| [Workbench](https://github.com/genevaers/Workbench) | GUI / metadata editor (Windows/Mac) | [RELEASE.md](https://github.com/genevaers/Workbench/blob/main/RELEASE.md) |
| [Run-Control-Apps](https://github.com/genevaers/Run-Control-Apps) | Java apps: VDP/JLT/XLT generation | [RELEASE.md](https://github.com/genevaers/Run-Control-Apps/blob/main/RELEASE.md) |
| [Performance-Engine](https://github.com/genevaers/Performance-Engine) | z/OS assembler execution engine | [RELEASE.md](https://github.com/genevaers/Performance-Engine/blob/main/RELEASE.md) |
| [Performance-Engine-Extensions](https://github.com/genevaers/Performance-Engine-Extensions) | Optional PE extensions | — |
| [DevOps](https://github.com/genevaers/DevOps) | z/OS build and deployment scripts | [README.md](https://github.com/genevaers/DevOps/blob/main/README.md) |

## Version table

This table is updated at every GenevaERS release. The **GenevaERS Release** column is the umbrella
label (the RC branch used as the coordination vehicle across all repos).

| GenevaERS Release | Workbench | Run-Control-Apps | Performance Engine | Date | Shepherd | Notes |
|---|---|---|---|---|---|---|
| **RC29** *(in progress)* | `WB_4.21.1_RC20` | `4.1.0_RC27` | `PM_5.01.009.B0207` | Dec 2026 | — | Snyk vulnerability fixes |
| RC19 | `WB_4.21.1_RC19` | `4.1.0_RC25` | `PM_5.01.009.B0206` | Oct 2026 | — | Last stable public release |
| RC18 | `WB_4.21.1_RC18` | `4.1.0_RC24` | — | Jul 2026 | — | |
| RC17 | `WB_4.21.1_RC17` | `4.1.0_RC23` | — | Jun 2026 | — | |
| RC16 | `WB_4.21.1_RC16` | `4.1.0_RC23` | — | May 2026 | — | |
| RC15 | `WB_4.21.1_RC15` | `4.1.0_RC22` | — | Apr 2026 | — | |

> **For maintainers:** When cutting a new release, update this table first — before tagging any repo.
> Fill in the GenevaERS Release label, the version of each component included, the date, and your
> GitHub handle as shepherd.

## Versioning conventions

Each component has its own versioning scheme. Understanding how they relate avoids confusion.

### Workbench

- **Format:** `WB_<major>.<minor>.<patch>_RC<n>` — e.g. `WB_4.21.1_RC19`
- **RC counter** resets to RC1 when the minor version increments (e.g. 4.21 → 4.22)
- **Source of truth:** the `VERSION` file in the repo root
- **Branch name:** the release branch is named `RC<n>` matching the RC counter, e.g. `RC29`

### Run-Control-Apps

- **Format:** `<major>.<minor>.<patch>_RC<n>` — e.g. `4.1.0_RC27`
- **RC counter** is **global** (never resets); it is an ever-increasing build counter across all versions
- **Source of truth:** the `<revision>` property in the root `pom.xml`
- **Tag format:** `RCA_<version>` — e.g. `RCA_4.1.0_RC27`
- **WB dependency:** Workbench declares which RCA version it requires in `prebuild/RCAPPS_VERSION`

### Performance Engine

- **Format:** `PM_<V>.<MAJ>.<MIN>.B<####>` — e.g. `PM_5.01.009.B0207`
- Versions are set via environment variables in DevOps: `BUILD_VERSION`, `BUILD_MAJOR`, `BUILD_MINOR`
- Build numbers (`B####`) are auto-incremented per z/OS build run
- PE releases are **independent** of WB and RCA releases; a PE build is not required for every GenevaERS RC

## Release coordination checklist

The release coordinator runs through this checklist for each GenevaERS release.

### Before tagging

- [ ] Confirm the RCA version to be included; verify it is tagged in Run-Control-Apps (`RCA_<version>`)
- [ ] Update `Workbench/prebuild/RCAPPS_VERSION` if the RCA version has changed, then run
  `./prebuild/updateRcappsVersionFromTo.sh <old> <new>`
- [ ] Update the version table in this file with the new release row (leave Date as TBD until tags are cut)
- [ ] Verify there are no open critical/high security vulnerabilities across WB and RCA

### Tagging

1. Tag Workbench: `WB_<version>_RC<n>` — see [Workbench RELEASE.md](https://github.com/genevaers/Workbench/blob/main/RELEASE.md)
2. Tag Run-Control-Apps: `RCA_<version>` — see [RCA RELEASE.md](https://github.com/genevaers/Run-Control-Apps/blob/main/RELEASE.md)
3. Tag Grammar repo with the same `WB_<version>_RC<n>` label
4. If a PE build was produced for this release, tag it: `PM_<version>.B<####>`

### After tagging

- [ ] Create a GitHub Release on Workbench (upload the zip artifact)
- [ ] Update the version table in this file: fill in the Date field
- [ ] Announce on [OMP Slack #genevaers](https://openmainframeproject.slack.com/) channel

## Building GenevaERS

There are two separate build processes:

**Workbench** (runs on Windows or Mac): self-contained build that also clones and builds RCA as a
dependency. See [Workbench/README.md](https://github.com/genevaers/Workbench/blob/main/README.md).

**Performance Engine and RCA standalone** (runs on z/OS): driven by DevOps scripts.
See [DevOps/README.md](https://github.com/genevaers/DevOps/blob/main/README.md).

### Prerequisites summary

| Component | Java | Maven | Platform |
|---|---|---|---|
| Workbench | 17+ (developed on 17.0.6) | 3.9.9 | Windows / Mac |
| Run-Control-Apps | 11+ | 3.8.4+ | z/OS USS / Windows |
| Performance Engine | — | — | z/OS (High Level Assembler) |
