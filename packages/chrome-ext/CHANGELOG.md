# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.1]

### Fixed

- Formatting no longer breaks a script so that Qlik refuses to load it. A long
  function call in the line of an `If`, `ElseIf`, `For`, `Do`, `Loop`,
  `Switch`, `Case`, `Call` or `Exit` was split across several lines, but Qlik
  requires each of these clauses to stay on one line. Such calls are now left
  whole.
- A subroutine named `Trace` is formatted like any other. `Sub Trace(...)` was
  taken for a `Trace` statement, which left its body up to the first `;`
  unformatted and put the lines after it at the wrong indent.

## [0.5.0]

### Added

- The options page marks every rule your settings change with a green bar
  beside it, the way VS Code marks a changed setting.
- `no-error-mode-zero` rule from the bundled Core engine, so a configuration on
  the `recommended` preset picks it up without any change. It reports every
  `ErrorMode = 0` as an error: with it, a reload skips a statement that fails
  and still ends as a success, so data that stopped loading goes unnoticed. A
  value that may come out as 0 at run time is reported too. Where skipping is
  intended, a `// qlinter-disable-next-line` directive confirms it.
- `explicit-target-table` rule from the bundled Core engine, also part of the
  `recommended` preset. It warns about a `Concatenate`, `Join` or `Keep` that
  names no table: such a prefix works on whichever table was loaded last, and
  silently lands in the wrong one once the script is reordered.

### Changed

- Expect new errors on a script that sets `ErrorMode` to 0, and new warnings on
  a `Concatenate`, `Join` or `Keep` without a table name, from the new rules
  above.
- The popup, the options page and the tooltip on a finding have a new look,
  modelled on VS Code in qlinter's colours. Findings carry outline icons for
  error, warning and info, and the popup shows its counts in a status bar.
- The extension now requires Chrome 111 or later, up from Chrome 93. Its
  styles are built with Tailwind CSS 4, which supports Chrome 111 and later.
  The previous minimum was already too low: injecting into the editor needs
  Chrome 102.

### Fixed

- The tooltip on a finding no longer opens from the empty space to the right
  of a line. It opens only while the pointer rests on the underlined text, or
  anywhere on an empty line a finding covers, such as a surplus blank line.

## [0.4.1]

### Fixed

- The Data Load Editor no longer stalls for a moment after each pause in
  typing. Redrawing the underlines on a script with many findings blocked the
  page for up to half a second; it now takes a few milliseconds.
- The tooltip on a finding no longer gets in the way while writing code. It
  opens only once the pointer rests on the finding for half a second, not while
  a selection is dragged, and it closes on typing, clicking into the editor,
  scrolling and on every relint.

## [0.4.0]

### Added

- Five rules that come from the bundled Core engine, so a configuration on the
  `recommended` preset picks them up without any change. `blank-line-after-table`
  requires a blank line below each table, the counterpart to
  `blank-line-before-table`. `comment-indent` indents a line holding only a
  comment like the code below it, so a comment stays with the code it describes
  when that code is reindented. `semicolon-style` puts a `;` on the last line of
  its statement instead of on a line of its own. `no-empty-statement` removes a
  `;` that ends nothing, such as one left over below a statement that already
  had its own. `no-rem` writes a remark as a `//` comment instead of a `Rem`
  statement.

### Changed

- Expect more findings on a script that passed under 0.3.0, from the five new
  rules above.
- `multiline-comment-block` folds a block comment directly above or below a run
  of `//` lines into the same block. A script could otherwise settle in two
  shapes, depending on the order the rules were configured in.

### Fixed

- Quick Fix and Ignore act only on the text their diagnostic was linted from.
  Linting runs 150 ms behind the last keystroke, so a click in that window
  applied the fix's offsets — or the ignore's line number — to text that had
  changed since, and edited the wrong characters. Such a click now does nothing;
  the pending lint redraws the marks, and the next click applies.
- Text Qlik does not read as script is no longer formatted: the command of a SQL
  statement, which the database driver receives exactly as written; the value
  of a `Set`, which the variable holds unevaluated, so `a,b` spaced into `a, b`
  was a different value; and the remark of a `Rem`. The spaces and line breaks
  around a `Set` value are still tidied, since Qlik drops them — measured in
  Qlik Sense Enterprise on Windows May 2025 Patch 19.
- A `///` line comment, which marks a script section when a script is stored as
  a text file, is kept as written instead of being respaced or folded into a
  block comment.
- An include whose file name is built from a variable —
  `$(Must_Include=[$(vLib)common.qvs])` — is read whole instead of spilling the
  rest of its file name out as script.
- A `;` on a line of its own after a SQL command or a `Trace` message is no
  longer indented; the indent became part of the text, and a `Trace` prints it.
- Fix All formats a script holding `Let vX =;`, `Set vX =;` or a `Rem` banner.
  Two rules undid each other's fix there until formatting gave up, and Fix All
  left the whole script untouched.

## [0.3.0]

### Added

- Ten rules that come from the bundled Core engine, so a configuration on the
  `recommended` preset picks them up without any change. Six of them own the
  blank lines of a script, which no rule claimed before: `blank-line-before-block`
  and `blank-line-after-block` require one above each block a script opens and
  below each one it closes; `blank-line-before-table` requires one above each
  table label; `padded-blocks` sets a block body off from its header and closing
  keyword (`padding: 'always' | 'never'`; an empty block is never padded);
  `no-blank-line-in-statement` disallows one inside a single statement;
  `no-leading-blank-lines` disallows them above the first line of content. Two
  own spacing that was left alone: `word-spacing` narrows a run of spaces or tabs
  between two words to one, and `semicolon-space` closes the gap between a
  statement and its `;`. `load-identifier-brackets` settles a quoted or
  grave-accented name inside a `Load` on brackets — the form `table-label-brackets`
  already produces — and leaves every `Select` and everything outside a `Load`
  alone, because a double-quoted name means something else there.
  `multiline-comment-block` folds a run of `//` lines into one `/* … */` block,
  stepping around disable directives and leaving decorative banners whole.
- A conformance score in the popup, beside the per-severity counts: the share of
  lines in the open script that no diagnostic points at, as a percentage. It comes
  from the bundled Core engine, updates with every lint pass, and stays hidden for
  a script under ten lines, which Core declines to score.

### Changed

- Expect more findings on a script that passed under 0.2.0. The blank-line rules
  above claim gaps nothing measured before, and on a hand-formatted script most
  of what they flag has an autofix, so a format pass settles it. A configuration
  that names its rules instead of a preset is unaffected: the new rules reach it
  only through `recommended` or by being listed.
- `multiline-call` breaks the call that made a line too long, not the innermost
  one that happened to fit. It used to skip any call already spanning lines, so
  in a nest of `If`s it broke apart a `Match` that was never the reason and left
  the line barely shorter. The arguments opening on the over-long line are now
  separated; a tail already broken onto lines of its own stays where it stands.
- `continuation-indent` counts the lines a continuation hangs below rather than
  the parentheses open above it. A line opening two — `If(Match(` — no longer
  gives its contents two levels while its closer comes back only one.
- `paren-spacing` narrows the gap between a closing parenthesis and the word
  after it to a single space, so `Sum(Amount)     as Total` is collapsed the way
  `Amount     as Total` already was. An empty gap stays empty: `$(vPrefix)Sales`
  is one name.
- Whitespace is read from the lexer instead of decided by each rule. Two things
  are visible in the editor: a gap holding a comment is left alone by the
  spacing rules rather than measured across, and a line inside inline data, a
  block comment or a multi-line string no longer counts as a blank line, so
  `no-multiple-empty-lines` never trims one there — that is content the script
  loads.
- An assignment written without `Let` is one statement per row, as Qlik reads
  it. `multiline-call` skips such a statement whole instead of breaking a call
  inside it across lines, which would leave a script the Data Load Editor
  refuses.

### Fixed

- A comment ahead of a line's first keyword travels with the line when its
  indentation is rewritten, instead of being replaced by the indent.
- Indent and spacing rules skip a line whose leading characters belong to inline
  data, a multi-line string or a block comment opened further up. Rewriting
  them changed what the script loaded.
- A doubled closing bracket inside a bracketed name (`[a]]b]`) lexes as the
  escape it is rather than ending the name early.
- `eol-last` leaves a file alone whose carriage returns are not part of a CRLF
  pair, instead of appending a newline and leaving two conventions mixed.

## [0.2.0]

### Added

- `comma-style` rule, which requires a comma to close the line of the operand it
  follows rather than open the next one. Comes from the bundled Core engine, so a
  configuration on the `recommended` preset picks it up without any change.
- Per-rule option controls on the settings page. Every rule that takes options
  now renders one control per option beneath its severity — a dropdown for an
  enum option, a number input carrying the option's own `min`/`max` and showing
  the rule's default as its placeholder. The controls are built from the option
  schemas the bundled Core engine ships, so what the page offers cannot drift
  from what the linter accepts. Setting an option no longer pins a severity on
  the rule: the entry is written as `"block-indent": [null, { "size": 2 }]`, and
  the rule keeps following whatever a preset or its own default gives it. An edit
  the configuration rejects never reaches storage — the error from Core is shown
  as it stands and the offending control resets itself.

### Changed

- Rule options are validated against the schema of the rule they belong to. An
  unknown option key, an enum value outside the declared set, or a number outside
  its `min`/`max` is now an error where it used to pass unnoticed. A stored
  configuration carrying one no longer loads at all: the extension falls back to
  an empty configuration — which lints nothing — and logs the reason to the
  console. A configuration hand-written against 0.1.x is worth opening the
  settings page for once.
- `comma-space` claims the space before a comma as well, which must now be empty
  (`Load A ,B` → `Load A, B`). It previously owned only the side after it.
- The `*` wildcard in a LOAD field list is a field like any other and takes its
  own line. It used to stay on the LOAD header line when it made up the whole
  field list, which formatted `Load *` and `Load Id` — structurally the same
  statement — two different ways.
- `Then` is cased by `builtin-keyword-case` along with every other keyword.

### Fixed

- A line break inserted by an autofix uses the line ending the script already
  uses, so a CRLF script no longer comes back with mixed terminators.
- A LOAD header torn across lines is no longer indented as a continuation of
  itself.

## [0.1.1]

### Added

- `include-no-spaces` rule, which repairs an `$(Include=…)` / `$(Must_Include=…)`
  expansion that already carries the spacing Qlik rejects. Comes from the bundled
  Core engine, so it is available in the editor without any configuration change
  beyond enabling the rule.

### Fixed

- Diagnostics are no longer lost when the Data Load Editor mounts late or is
  replaced. Leaving the script editor and coming back swaps the CodeMirror
  instance; the extension used to stay bound to the dead one — or, if its mount
  watch had already timed out, to none at all — while the popup still reported
  the editor as active. Both halves now re-arm on every in-app navigation, and a
  timed-out watch is no longer terminal.
- The popup no longer shows an active editor with no severity counts underneath.
  It reads the counts once, right after the content script reports `active`, and
  the debounced first lint pass lost that race often enough to matter. The
  initial pass now runs undebounced.
- `$(Include=…)` / `$(Must_Include=…)` is no longer broken by `operator-spacing`.
  Qlik forbids a space around the `=` of that dollar expansion, so the inserted
  spaces made the Data Load Editor reject the script. The expansion now lexes as
  a single opaque token and is left untouched.
- An unbracketed `lib://` path is no longer mangled. The scheme used to split
  into the `Lib` keyword plus a `//` line comment, which uppercased `LIB` and
  silently commented out the rest of the path. It now lexes as one token.

## [0.1.0]

### Added

- Manifest V3 Chrome extension that injects `@qlinter/core` into the Qlik Sense
  Data Load Editor on Qlik Sense Enterprise on Windows (QSEoW).
- Inline lint feedback rendered directly against the editor, with underlines on
  the offending tokens and hover tooltips that explain the rule.
- Severity-aware popup showing live error / warning / info counts for the
  active editor.
- "Format automatically" action that applies every available autofix to the
  current script in a single pass and writes the result back into the editor.
- Per-origin permission gating: the extension declares
  `optional_host_permissions: ["<all_urls>"]` and requests access only for the
  origin the user explicitly enables via the popup.
- English and German UI locales via `_locales/`, selected through
  `default_locale: "en"`.
- Fully client-side processing: the bundled Core engine runs entirely in the
  browser; scripts never leave the page.
- Settings page that persists a JSON lint configuration in
  `chrome.storage.sync` and applies it live to the editor lint pipeline
  without a tab reload. Presets are chosen explicitly from an add/remove list —
  nothing is applied implicitly, matching the CLI and VS Code extension — while
  individual rule severities are set via a per-rule list, and the raw
  configuration is editable inline via an embedded CodeMirror editor with JSON
  syntax highlighting, bracket matching, and auto-indent. A "Restore defaults"
  button writes back the same configuration a fresh install is seeded with —
  the only in-UI way back to it, since seeding never overwrites an existing
  config. The same JSON shape is accepted by the
  CLI's `--config` flag, so configs carry over between the two.
- A fresh install is seeded with the `recommended` preset, written to
  `chrome.storage.sync` as a real, explicit `presets` entry rather than applied
  as a hidden fallback — so the options page shows it selected and it can be
  removed like any other. Seeding keys off the absence of a stored config, so a
  configuration the user emptied (including via "Reset") is never overwritten
  on a later startup.
- Permission rationale in `docs/permissions.md` documenting every requested
  permission, the code that uses it, and what breaks without it — alongside the
  project [privacy policy](../../docs/PRIVACY.md).
