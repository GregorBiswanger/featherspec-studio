# JetBrains Marketplace follow-up after the first review

**Status:** Draft

Split off from 0036 on 2026-11-28 (Gregor's decision to close 0036 on the release day). The signed plugin 0.1.0 was uploaded on
2026-11-28 as plugin 36558 (`https://plugins.jetbrains.com/plugin/36558-featherspec-studio`) and waits for JetBrains' review
(about two business days). VS Code 0.2.0, the GitHub releases `v0.2.0` and `jetbrains-v0.1.0` and the cleanup are done (0036).

## 1. Problem

Everything that can only follow JetBrains' review is still open, and the Plugin Verifier of the Marketplace reports API usages
that a later IDE version may break.

## 2. Draft acceptance criteria

- **AC-001** (from 0036 AC-031) The approval date and any review remark are recorded in `docs/release-checklist.md`; a rejection
  ships its fix as `0.1.1` with a new tag `jetbrains-v0.1.1` (0036 §6.1).
- **AC-002** (from 0036 AC-032) *FeatherSpec Studio* installed from **Settings | Plugins | Marketplace** in Rider and WebStorm shows
  0.1.0, installs without a signature warning and opens the Studio on `C:\projects\test\tip-splitter`; versions recorded.
- **AC-003** (from 0036 AC-018) The Marketplace page shows three Rider screenshots of 1280 × 800 (the Overview beside the tool
  window, the Board, a detail with Send to Claude Code; copies under `media/screenshots/jetbrains/`) and a short *Getting
  Started*; every link and picture loads.
- **AC-004** (from 0036 §6.10 item 6) The environment secret `PUBLISH_TOKEN` exists after the approval, so the next update can
  use `jetbrains-release.yml` in mode `publish`.
- **AC-005** The Marketplace verifier mail of 2026-11-28 (IntelliJ IDEA 2025.3.6.3, 2026.1.5.2, 2026.2.5.1, 2026.3.1 rc:
  compatible; 1–2 usages of *scheduled for removal* API, 15–20 of deprecated API, 40 of experimental API) is resolved: no usage
  of a scheduled-for-removal API is left, deprecated usages are replaced where a stable successor exists, and the verifier
  failure level in `build.gradle.kts` adds `SCHEDULED_FOR_REMOVAL_API_USAGES`.

## 3. Notes

- The upload's page fields set on 2026-11-28: licence MIT, source code, tags AI and Productivity (the list has no Project
  Management), documentation `README.md#jetbrains-ides`, bug tracker GitHub issues, vendor Gregor Biswanger (non-trader).
