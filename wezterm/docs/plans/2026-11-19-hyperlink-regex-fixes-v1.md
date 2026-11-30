# Hyperlink Regex Fixes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use 10x-engineer:subagent-driven-development (recommended) or 10x-engineer:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Correct the remaining raw-text URL recognition failures while preserving
Meta links, explicit hyperlinks, and hard-newline boundaries.

**Architecture:** Keep detection in the shared WezTerm rule list. Reuse the
installed defaults' URL delimiter handling, add the missing suffix/address
cases, and verify the resulting targets in the actual terminal. Diagnose W01
separately before assuming its truncation can be repaired with regex.

**Tech Stack:** Existing WezTerm Lua configuration, `/bin/bash`, temporary GUI
fixtures, and the existing personal/work configuration test.

**Spec:** [Hyperlink recognition design](../specs/2026-11-19-hyperlink-regex-design-v1.md).
**Status:** Approved and executed; merged in PR #7. See [Results](#results-2026-11-25).

**Planning baseline:** `7236362`, the current committed mouse fix. Refresh HEAD
and status before execution because this checkout may be rebased independently.

## Global Constraints

- Preserve the committed Command-click bindings and the existing OS sandbox.
- Keep Meta ID and source-reference functionality in `wezterm-work` only.
- Keep maintained test scripts beside the config and use `/bin/bash`.
- Use the installed WezTerm; do not introduce a production parser, dependency,
  or terminal upgrade as part of this change.
- Test target identity; localhost availability, synthetic diff existence, and
  browser authentication are not hyperlink-recognition acceptance criteria.
- Save any new unrelated working changes before editing. Commit only the named
  files for each logical change; this planning request does not authorize commits.

## Review Focus

1. An outer `)` versus an inner balanced `)`; add the wrapped-G13 fixture in Task 1.
2. Empty query values next to punctuation; add `?empty=,` and quoted-G12 fixtures in Task 1.
3. Native wraps versus app-inserted newlines; test both boundaries in Task 2.
4. Overlapping full URLs and embedded P/T/D IDs; check the full selected URI in Task 3.
5. OSC 8 labels resembling IDs; assert explicit-target precedence in Task 3.

## Requirements Trace

| Requirement | Owning task | Verifying evidence |
|---|---|---|
| REQ-001: Meaningful suffixes | 1 | G05-G13 and punctuation target receipts |
| REQ-002: Bare www | 1 | G14 HTTPS target and negative-prefix case |
| REQ-003: Localhost/IPv4 | 1 | G15/G16 exact targets, port/path/query variants |
| REQ-004: Soft wraps | 2 | W01 target at both ends and two terminal widths |
| REQ-005: Hard newlines | 2 | W02 target and second-line negative case |
| REQ-006: Meta recognition | 3 | M01-M12, source-reference targets, isolation test |
| REQ-007: Explicit targets | 3 | S/O receipts and manual TUI comparisons |

## File Map

| File | Responsibility |
|---|---|
| `wezterm/.config/wezterm/wezterm.lua` | Shared URL detection rules; production change |
| `wezterm/.config/wezterm/hyperlinks.test` | New adjacent harness, durable sample matrix, target receipts |
| `wezterm-work/.config/wezterm/config.test` | Existing personal/work isolation check; run unchanged |
| `wezterm-work/.config/wezterm/wezterm_work.lua` | Existing Meta rules; inspect, change only if a demonstrated collision requires it |
| `wezterm-work/README.md` | Document supported links, hard-newline behavior, and test command |

The current `/tmp/wezterm-link-samples-v1.sh` is a reference for fixture content,
not a durable dependency. Copy its G/M/S/O/W cases into the new harness.

### Task 1: Correct URL boundaries and supported host forms

**Requirements:** REQ-001, REQ-002, REQ-003.

**Files:** Modify the shared config; create `hyperlinks.test` beside it.

**Interfaces:** The test consumes the real `config.hyperlink_rules`. Its
`--manual` mode opens an isolated test GUI; an `open-uri(window, pane, uri)`
handler records the selected URI and returns false so no browser is launched.
`--emit-samples` prints the durable fixture matrix for later manual TUI checks.
Keep this instrumentation entirely in the test, not the production config.

- [x] **Step 1: Create the target-receipt harness and failing fixtures.**
  Load the actual shared config and give each clickable fixture a stable row ID.
  Include the literal expected targets below and surrounding-delimiter cases.

  | Fixture | Expected selected target |
  |---|---|
  | G12 `https://example.com/?empty=` | Same URL including `=` |
  | G13 `https://example.com/path_(part)` | Same URL including `)` |
  | `(https://example.com/path_(part))` | `https://example.com/path_(part)` |
  | `https://example.com/?empty=,` | `https://example.com/?empty=` |
  | G14 `www.example.com` | `https://www.example.com` |
  | `xwww.example.com` | No bare-www match |
  | G15 `http://localhost:8080/` | Same URL including port and slash |
  | G16 `http://127.0.0.1:8080/` | Same URL including port and slash |

- [x] **Step 2: Record RED against the current rules.**
  Run `bash wezterm/.config/wezterm/hyperlinks.test --manual` and Command-click
  the displayed cases. Require actual selected-target receipts for truncation
  cases; a visually styled label is not sufficient. Record non-recognition for
  G14-G16. Do not substitute Python regex matching or source-text assertions.
- [x] **Step 3: Replace the shared rule set with the smallest working URL rules.**
  Use `wezterm.default_hyperlink_rules()` as the delimiter/parenthesis reference.
  Retain its existing captures and `highlight` semantics where adopted. Replace
  the generic terminal-word-boundary assumption; accept meaningful `=` suffixes,
  scheme-bearing non-TLD hosts, and bare-www matches with `https://$0` formatting.
  Verify effective precedence instead of assuming first or last rule wins.
- [x] **Step 4: Verify GREEN and preserve existing mouse behavior.**
  Repeat the receipt test and run:
  `bash wezterm/.config/wezterm/mouse-bindings.test`,
  `bash wezterm-work/.config/wezterm/config.test`, and `git diff --check`.
  All Task 1 targets must match exactly, and the config tests must report PASS.
- [x] **Step 5: Review the logical change.**
  Confirm the only production edits are URL rules. If the user authorizes a
  commit, use `Fix raw terminal URL recognition` and name only the shared config
  and `hyperlinks.test`. Do not commit a standalone failing-test revision.

### Task 2: Isolate and resolve W01 wrapping behavior

**Requirements:** REQ-004, REQ-005.

**Files:** Extend `hyperlinks.test`; modify shared rules only if a regex cause is
demonstrated. Record any terminal limitation in the README.

**Interfaces:** Reuse Task 1's fixture IDs and selected-URI receipts. W01 emits
one uninterrupted URL; W02 emits two lines separated by a literal newline.

- [x] **Step 1: Add paired wrap fixtures.**
  W01 is `https://example.com/?probe=` + 240 zeroes + `&tail=END`, with no internal
  newline. W02 is `https://example.com/\n    continued-by-an-actual-newline`.
- [x] **Step 2: Reproduce at 80 and 160 terminal columns.**
  Record the emitted fixture bytes and terminal dimensions to establish that
  W01 crosses rows without an internal newline; click near each end of W01.
  Expected: both receipts equal the entire W01 URL. W02's first line must select
  only `https://example.com/`; its second line must not select a URL.
- [x] **Step 3: Distinguish the failure mechanism.**
  Compare shell-generated native wraps with raw text rendered by Codex. An
  app-inserted hard newline remains a boundary. If Task 1 already fixes native
  W01, keep the rules and add its regression evidence. If native W01 still fails,
  investigate terminal matching limits; do not infer a query bug from appearance.
- [x] **Step 4: Apply only a demonstrated configuration fix.**
  Change regex only when it can preserve native soft-wrap targets without joining
  W02. If the installed engine makes this impossible, stop this task and present
  the exact target receipts, emitted bytes, and dimensions for a separate terminal-level
  decision. Leave REQ-004 visibly unresolved rather than claiming full completion.
- [x] **Step 5: Verify and review.**
  Repeat Task 2 receipts and the Task 1/config checks. Any additional commit,
  when authorized, must include only its rule adjustment and regression evidence.

### Task 3: Verify Meta and styled links, then document the result

**Requirements:** REQ-006, REQ-007.

**Files:** Extend `hyperlinks.test`; update `wezterm-work/README.md`. Inspect the
work module's existing link rules; avoid edits unless target receipts show a bug.

**Interfaces:** Task 1's harness loads personal and work configurations separately
and supports literal/ANSI/OSC 8 fixtures with independently specified targets.

- [x] **Step 1: Add the remaining original sample matrix.**
  Preserve G01-G16, M01-M12, S01/S02, O01-O05, and W01/W02 IDs. Include supported
  source-reference samples and an OSC 8 label `T274221982` whose explicit target
  is `https://example.com/`.
- [x] **Step 2: Assert complete targets and optional-work isolation.**
  Bare IDs retain the existing fburl mapping; complete Meta URLs retain their
  full URI. Both OSC 8 terminators retain the explicit target. The intentionally
  different target on the ID-shaped label must remain `https://example.com/`.
  Run `bash wezterm-work/.config/wezterm/config.test` for isolation.
- [x] **Step 3: Repeat the user's manual TUI comparison.**
  Run `bash wezterm/.config/wezterm/hyperlinks.test --emit-samples` at a raw
  prompt. Print the same cases in Codex as literal text and Markdown links;
  repeat in Claude where available. Use Command-click and record the resulting
  target. Distinguish ANSI styling from an explicit hyperlink target. Plain
  clicks still invoke the sandboxed TUI opener and are not this fix's criterion.
- [x] **Step 4: Document observed behavior and limits.**
  Update the README with supported URL forms, the `--manual` receipt command,
  the soft-wrap/hard-newline distinction, and any unresolved W01 limitation.
- [x] **Step 5: Final verification and handoff.**
  Run both config checks, inspect the whole diff, and report the manual matrix
  and any unresolved requirement. Do not mark REQ-004 passed without runtime
  evidence. Commit documentation/test changes only if requested.

## Execution Recommendation

Use inline execution (`10x-engineer:executing-plans`): these tasks share one
small rule list and the same target-receipt harness. Review the plan and companion
requirements before implementation. GUI-selected targets are the decisive
evidence; configuration acceptance alone is not a hyperlink-recognition test.

## Results (2026-11-25)

Commits on `wezterm-hyperlink-regex`: `f1209ac`, `4ce7af1`, `7d96367`, `708905e`,
`28f3df0`, `a1d75b2`, `e8bdacd`. All 68 fixtures in `hyperlinks.test` have passing
Command-click receipts. `mouse-bindings.test` and `config.test` pass.

| Requirement | Result |
|---|---|
| REQ-001-003 | Pass. Raw URLs keep `=`, balanced `()` and `[]`; www, localhost and IPv4 match |
| REQ-004 | Pass for native soft wraps (W01 at 80 and 160 columns, both ends). Not fixable for TUIs that insert real newlines: Codex breaks after `?`, Claude Code at the window edge |
| REQ-005 | Pass. W02 stops at the newline |
| REQ-006 | Pass. Also fixed source references on padded rows (R fixtures) |
| REQ-007 | Pass. S and O fixtures |

Found during the TUI comparison and fixed: brackets inside URLs (`paths[0]`)
were excluded. Known WezTerm display quirk: the hover underline can cover only
part of a wrapped URL and marks every visible copy of the same URL; clicks are
unaffected.
