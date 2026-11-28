# Faster in-IDE change on Windows

**Status:** Draft

Found while verifying 0034 AC-020 in CI. On Windows an edit saved inside the IDE reaches tree, panel and status in about
0.3–0.5 s in most runs, but in some runs in 0.9–1.1 s (budget 500 ms, Windows trend limit 750 ms). The 0034 diagnostics
locate the time inside the core: VFS event 14 ms, first scan 269 ms, first read of the edited spec 673 ms, surfaces 965 ms
(run 45917334596), against 64 / 347 / 427 / 496 ms in a fast run (run 45866766685).

## 1. Problem

Every file access of the core is a round trip through the IDE host (JCEF query, reply on the event thread). When the IDE is
busy right after a save, these round trips add up, and the tree updates about a second late. The 200 ms rescan debounce of
the shared core (`discoveryController.ts`, `specRepository.ts`) is a fixed part of every change.

## 2. Draft acceptance criteria

- **AC-001** On Windows, an edit saved inside the IDE shall reach the tree, the panel and the status entry within 500 ms in
  at least 9 of 10 CI runs.
- **AC-002** A change shall cost at most one read round trip per changed file (no re-read of unchanged specs).
- **AC-003** VS Code keeps its behaviour and timings; the shared core changes only behind a host capability.

## 3. Notes

- Diagnostic rows "AC-020 diag: …" of 0034 stay the measuring tool.
- Not before the JetBrains release 0.2.0 (decision 2026-11-27).
