# TM INFRA — Canvas mirror runbook

This document describes the current Canvas acquisition flow used for TM INFRA.

## Scope

This runbook covers only:

```text
Canvas
  ↓
canvas-downloader
  ↓
canvas-mirror
```

The mirror is the acquisition layer. `_tooling` orchestrates staged downloader acquisition and transactional mirror replacement. Do not write directly into the production mirror with ad-hoc downloader commands.

OneDrive semantic materialization and specialist ingestion are downstream stages; the shared `_context/architecture/COURSE_LIBRARY_WORKFLOW.md` contract governs them.

## Local layout

```text
C:\Users\Jaske\source\repos\EA-ICT\
├── canvas-downloader\
│   ├── bin\
│   │   └── canvas-downloader.exe
│   ├── src\
│   └── target\
└── canvas-mirror\
    ├── Network Architecture (YT0745 _ 2026)\
    ├── PHP & MySQL (YT0708 _ 2026)\
    ├── Python (YT0895 _ 2026)\
    ├── Virtualisation (YT0747 _ 2026)\
    ├── Practice Enterprise ICT - advanced_ Theory (YT6101 _ 2026)\
    └── raw\
```

The operational executable is kept under `canvas-downloader\bin\`, not inside the mirror.

`bin/` is ignored by Git.

## Current source repository

Upstream:

```text
https://github.com/aik2mlj/canvas-downloader
```

Fork:

```text
https://github.com/Jaskejaske1/canvas-downloader
```

The fork was reset to current upstream before adding the syllabus attachment feature.

Relevant commits:

```text
a95ea76 feat: download files embedded in syllabi
5182697 chore: ignore local binary output
```

## Build requirements on Windows

Required local tooling:

```text
Rust / Cargo
CMake
NASM
```

Validated versions during setup:

```text
rustc 1.99.0
cargo 1.99.0
cmake 4.4.4
NASM 3.02
```

Build and test:

```powershell
cargo fmt --check
cargo test --locked
cargo build --release --locked
```

Copy the release binary into the operational location:

```powershell
New-Item -ItemType Directory -Force ".\bin" | Out-Null
Copy-Item ".\target\release\canvas-downloader.exe" ".\bin\canvas-downloader.exe" -Force
```

## Current course selection and normal operation

The canonical acquisition list is `pingu-devs/_tooling/config/course-library.json`. As of 2026-12-11, five courses are enabled:

- Network Architecture (YT0745 | 2026)
- PHP & MySQL (YT0708 | 2026)
- Python (YT0895 | 2026)
- Virtualisation (YT0747 | 2026)
- Practice Enterprise ICT - advanced: Theory (YT6101 | 2026)

PE Advanced belongs to term 292, while the older four-course configuration used term 294. Do not apply a single term filter to the full list. Hacking Explained remains outside this flow.

Normal operator commands:

```powershell
Update-EAWorkspace
Import-Module (Join-Path $env:EA_ICT_REPOS_ROOT '_tooling\powershell\EA.ICT.psd1') -Force
Sync-EACourseLibrary
Test-EACourseLibrary
```

The tooling resolves the existing Canvas config and operational binary, downloads each configured exact course name into a temporary staging tree with `--no-submissions`, detects `--yes` support, validates and replaces the mirror, then applies ownership-safe semantic changes. For a live read-only library comparison use `Test-EACourseLibrary -RefreshCanvas`. This still performs real downloads into a temporary shadow, not into the production mirror. Keep Canvas tokens and raw student metadata out of Git.

## 2026-12-11 — CLI safeguards release acceptance

- Fork version remains 0.4.2; tested source commit `9cceab1775d54130585ba302f5ee8a2d677afa27`, merged by [PR #1](https://github.com/Jaskejaske1/canvas-downloader/pull/1) into `master` at `f1663bd85c525a21fff4b3f69026fa3546a7d7d4`.
- [CI run 48743394808](https://github.com/Jaskejaske1/canvas-downloader/actions/runs/48743394808) passed.
- Operator Windows build: Cargo 1.99.0, locked dependencies, nine unit tests passed, release build successful.
- Negative live tests: unknown course, partial course selection and stdin EOF each returned exit 1 with the expected diagnostic. EOF is tested on a nonempty binary download queue; metadata may already have been written in staging.
- Live candidate shadow: five courses, no confirmation prompt, 197 mapped, 191 unchanged, six protected local edits with unchanged provider bytes.
- Operational binary installed from the exact tested candidate. Previous SHA-256: `9980192F3CF00605D0570ED6C033F68D389D366C972C91051610F19E86FC431F`. Installed SHA-256: `A9F1A1354A9B116D523587292CE69E894E1DE91FF7D9359DD88F96A81D4A468D`.
- Normal production `Sync-EACourseLibrary` (without explicit downloader override) refreshed all five courses without a prompt, verification PASS; immediate TEST returned 191 unchanged and six protected edits, no new outputs or reported conflicts. Tooling commit `4255891801dc3572cbcd00d70af26e06e14cfa5f`.
- Evidence: operator terminal output; binary hashes reported by local Get-FileHash, not independently reproduced on the agent host. Other workstation deployment is not confirmed. Operator cleanup confirmed on 2026-12-11: generated target/, smoke/ and temporary previous executable removed; git worktree list shows only the primary master worktree; installed SHA-256 rechecked unchanged after cleanup and workspace update. This workstation rollout is closed.

For another workstation, fetch the merged source, build and test with `--locked` in isolation, record that workstation's actual binary SHA-256, back up its existing executable, deploy the tested executable and verify the normal workflow. Do not require independently compiled binaries to match the first machine's hash.

## Reliability backlog

- Propagate asynchronous task failures to a nonzero process exit status: `src/macros.rs` currently logs errors from spawned operations without necessarily returning failure to main. Audit expected optional/permission-denied endpoints before changing behavior; test real failures and partial acquisition without risking production mirror state.
- Evaluate stable course-ID selection separately from exact name/code selection. No course-ID CLI support was added by PR #1.

## Syllabus attachment behavior

The downloader now processes Canvas files embedded in syllabus HTML.

It detects both:

```text
<a href="/courses/<course>/files/<id>">
```

and Canvas image preview URLs such as:

```text
<img src="/courses/<course>/files/<id>/preview?...">
```

For Canvas file objects, the downloader resolves the file ID through:

```text
/api/v1/files/<id>
```

This preserves the canonical Canvas filename instead of saving preview URLs as files named `preview`.

Repeated references to the same Canvas file are de-duplicated before they enter the download queue.

## Historical Python validation

The original syllabus-attachment test exposed 11 Canvas assets (historical fixture; not the current inventory):

```text
Banner-1.PNG
python-logo_only_500px.jpg
Python-PPT-Lab-Project.pdf
Sample_Exam.pdf
Sample_Exam_with_solutions.pdf
Python-PPT-Chapter-1-Python-Basics.pdf
Python-PPT-Chapter-2-FlowControl.pdf
Python-PPT-Chapter-3-Functions.pdf
ex1.pdf
ex2.pdf
ex3.pdf
```

They are downloaded to:

```text
canvas-mirror\Python (YT0895 _ 2026)\syllabus\
```

The acquisition test confirmed:

```text
11 unique files
no duplicate Python-PPT-Lab-Project.pdf
no files named preview
successful real download
```

## Mirror semantics

The mirror is intentionally provider-shaped.

Examples:

```text
modules\
assignments\
discussions\
syllabus\
raw\
```

Do not manually reorganize these files inside the mirror.

Course-specific cleanup, semantic classification, filename normalization, and OneDrive publication happen downstream.

## Downstream ownership

Use the existing `_tooling` semantic library and specialist ingestion contracts. Do not maintain a second course source inventory in this runbook.
