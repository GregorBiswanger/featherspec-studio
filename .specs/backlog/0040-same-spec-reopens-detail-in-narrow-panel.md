# Same spec from the tree reopens the detail in a narrow panel

**Status:** Draft

Found by the Copilot review of PR #5 (2026-11-28). Since 0022 AC-030 (amended 2026-11-24, VS Code and JetBrains IDEs), a click
on an area tab below 900 px shows that area's list with the selected spec still marked. When the developer then picks the
same spec again in the native Specs tree, the detail stays hidden: the host selects the spec, but the selection the panel
receives is unchanged, so the webview's `showDetail()` effect (`src/webview/App.tsx`, keyed on the selection) does not run.
Workaround: choose the marked entry in the list, or another spec first.

## 1. Problem

The webview cannot tell a host selection of the same spec from an ordinary refresh with the same view. 0022 AC-030 says the
detail shows alone again "when the host selects a spec", which includes the spec that is already selected.

## 2. Draft acceptance criteria

- **AC-001** While the Studio panel is narrower than 900 px and an area's list shows after a tab click, when the developer
  chooses the already selected spec in the native Specs tree (VS Code and JetBrains IDEs), the detail shall show alone again.
- **AC-002** An ordinary refresh with an unchanged selection (file change, theme change, settings change) shall keep the list
  shown.
- **AC-003** The signal from the host is a protocol change: the VS Code guards of 0034 AC-039 and 0035 AC-026 record it as a
  deliberate change, and VS Code shows no other difference.

## 3. Notes

- Not before the JetBrains release 0.1.0 / VS Code 0.2.0 (found at the PR, low impact, workaround above).
