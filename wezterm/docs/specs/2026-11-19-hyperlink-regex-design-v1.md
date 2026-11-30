# WezTerm Hyperlink Recognition

**Status:** Implemented 2026-11-25 in PR #7 (`f1209ac`..`e8bdacd`). All
requirements pass with Command-click receipts from `hyperlinks.test`. The
original text is kept as the design of record; "As built" notes mark where the
implementation departed from or went beyond it. Results by requirement are in
the [implementation plan](../plans/2026-11-19-hyperlink-regex-fixes-v1.md#results-2026-11-25).

**Invariant format:** tenx/v1

**Spec ID:** dotfiles-wezterm-hyperlinks

## Intent

Make raw terminal URLs as reliable to click as explicit links rendered by TUIs.
The Command-click fix is already committed and manually verified. This work
addresses detection and the resulting URL, independently of browser launch.

## Approaches

1. Extend the single current regex: small initial diff, but continues duplicating
   WezTerm's handling of surrounding delimiters and parentheses.
2. Reuse the installed WezTerm URL rules and add narrowly scoped rules for the
   missing cases: recommended. Validate rule precedence against actual selected
   targets before adopting the defaults as a whole.
3. Add a custom URI parser or click-time reconstruction: substantially more
   machinery and can join text that is not a URL. Outside this change.

## Design

Keep the rules in the shared config's `config.hyperlink_rules`. The optional work
module continues appending Meta ID and source-reference rules. Start from the
installed defaults' delimiter/parenthesis handling, then accommodate terminal
`=` and bare `www` addresses. Scheme-bearing localhost and IPv4 URLs must not
require an alphabetic top-level domain.

Verify the complete selected target using WezTerm itself. The installed build
has `default_hyperlink_rules()` but no Lua `regex_match` API; configuration
loading or matching with Python's different regex engine cannot prove target
correctness. A temporary GUI `open-uri` handler can record the selected target
and return false to avoid launching a browser.

For W01, determine whether text crosses native soft-wrap boundaries or newlines
inserted by the TUI. If the installed terminal cannot match across native soft
wraps, report that limitation before expanding beyond configuration changes.
Do not invent a rule that joins hard-newline-separated text.

> **As built:** The defaults were a reference only, not adopted. Two hand-written
> rules replace the old one: a scheme rule with no TLD requirement, and a bare-www
> rule. The www rule matches the preceding character to reject `xwww.` and
> embedded hosts, so it captures the address and formats `https://$1` with
> `highlight = 1` rather than `https://$0`.

## Constraints

- Preserve the committed Command-click bindings and the existing OS sandbox.
- Keep Meta ID and source-reference functionality in `wezterm-work` only.
- Keep maintained test scripts beside the config and use `/bin/bash`.
- Use the installed WezTerm; do not introduce a production parser, dependency,
  or terminal upgrade as part of this change.
- Test target identity; localhost availability, synthetic diff existence, and
  browser authentication are not hyperlink-recognition acceptance criteria.

## Requirements

### REQ-001: Preserve meaningful URL suffixes

**Applies when:** A raw URL contains a query ending in `=` or balanced path
parentheses, including when surrounding prose supplies punctuation.

**Obligation:** Detection MUST preserve URL characters while excluding external
delimiters.

**Acceptance criteria:** G12 opens `https://example.com/?empty=`; G13 opens
`https://example.com/path_(part)`. Parenthesizing the entire G13 URL does not add
the outer `)` to the target. Surrounding quotes, backticks, brackets, a comma,
or a sentence-ending period are not included in the target.

**Verification needs:** Actual WezTerm selected-target receipts for raw and
ANSI-styled fixtures, including the existing G05-G13 cases.

> **As built:** Balanced `[]` also stay in the URL, like balanced `()`, so
> source links with `paths[0]=` open in full; only unbalanced brackets are
> treated as delimiters (`28f3df0`, G17-G17c). A trailing `?` is treated as
> sentence punctuation and excluded (G18).

### REQ-002: Recognize bare www addresses

**Applies when:** `www.example.com` appears as raw or styled text without a scheme.

**Obligation:** Detection MUST recognize the address and supply HTTPS.

**Acceptance criteria:** G14 opens `https://www.example.com`; attached surrounding
punctuation is excluded. `xwww.example.com` is not recognized as a `www` address.

**Verification needs:** Selected-target receipts and a negative recognition case.

### REQ-003: Recognize localhost and IPv4 URLs

**Applies when:** A scheme-bearing URL names localhost or an IPv4 host with a port.

**Obligation:** Detection MUST recognize the entire URL without requiring an
alphabetic top-level domain.

**Acceptance criteria:** G15 opens `http://localhost:8080/`; G16 opens
`http://127.0.0.1:8080/`. Their port, path, and any query remain in the target.

**Verification needs:** Selected-target receipts, without depending on an HTTP
server listening on port 8080.

### REQ-004: Preserve URLs across native soft wraps

**Applies when:** One continuous W01 URL spans rows because of terminal width,
without an actual newline in the URL.

**Obligation:** Detection MUST retain the complete URL, including its query.

**Acceptance criteria:** W01 opens `https://example.com/?probe=` followed by
exactly 240 zeroes and `&tail=END`, when clicked near the beginning and near the
end. Wide and narrow terminal widths produce the same target.

**Verification needs:** Runtime evidence of native wrap boundaries and selected
targets. A terminal-engine limitation leaves this requirement unresolved;
passing configuration loading is not sufficient evidence.

> **As built:** Native soft wraps already worked with no rule change: W01 opens
> in full from either end at 80 and 160 columns (`4ce7af1`). The reported
> failure came from TUIs inserting real newlines (Codex after `?`, Claude Code at
> the window edge), which REQ-005 correctly treats as a boundary; this is
> documented as a limitation rather than fixed. WezTerm's hover underline can
> cover only part of a wrapped URL; clicks are unaffected.

### REQ-005: Respect hard-newline boundaries

**Applies when:** W02 is emitted with a newline after `https://example.com/` and
then a second line containing `continued-by-an-actual-newline`.

**Obligation:** Detection MUST stop at the hard newline.

**Acceptance criteria:** The target is `https://example.com/` only. The second
line is not appended and has no URL target of its own.

**Verification needs:** Runtime selected-target and negative recognition checks,
paired with the native-soft-wrap case.

### REQ-006: Preserve existing Meta recognition

**Applies when:** The optional work module is installed.

**Obligation:** Existing Meta IDs, full Meta URLs, and source-reference links
MUST keep their intended targets.

**Acceptance criteria:** Bare P/T/D IDs retain the existing
`https://fburl.com/b/<ID>` routing. Full Meta URLs retain their full targets
rather than being reduced to an embedded bare-ID redirect. Existing source
references still use the source-link service. Personal config has no Meta rules.

**Verification needs:** Existing M01-M12 fixtures, representative source-reference
receipts, and the personal/work isolation test.

> **As built:** Receipts showed source references broken on padded rows, because
> WezTerm matches whole rows including trailing blank cells. `wezterm_work.lua`
> now stops paths at whitespace and line/column colons, and uses `highlight` so
> only the reference is clickable, not its `-->`, `---`/`+++` or `>>> Lint for`
> prefix (`7d96367`, R01-R05 and negative R fixtures).

### REQ-007: Preserve explicit hyperlink targets

**Applies when:** ANSI styling or an explicit OSC 8 hyperlink is rendered.

**Obligation:** Styling MUST NOT corrupt a detected URL, and an explicit link
MUST retain its supplied target.

**Acceptance criteria:** S01/S02 resolve like their raw counterparts. O01-O05
retain their explicit targets, including both OSC 8 terminators. A label that
resembles a Meta ID but has a different explicit target retains that target.

**Verification needs:** Native OSC 8 target receipts and a manual literal-text /
Markdown-link comparison in Codex and Claude where those TUIs are available.

## Remaining Diagnosis

G12/G13 truncation and G14-G16 non-recognition are reported failures. W01 is also
a reported failure, but its precise wrap mechanism has not been isolated. W02 is
expected behavior, not a defect to fix. Plain-click browser launch remains the
separate Meta launcher issue already diagnosed in the conversation.

> **As built:** G12-G16 were fixed in `f1209ac` (11 of 23 fixtures failed
> before, all passed after). W01 was not a terminal defect; see REQ-004.
