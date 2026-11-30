# Rules Reference

| Rule                                                      | Description                                                    |
| :-------------------------------------------------------- | :------------------------------------------------------------- |
| [blank-line-after-block](#blank-line-after-block)         | Require a blank line below each block a script closes.         |
| [blank-line-after-table](#blank-line-after-table)         | Require a blank line below each table a script builds.         |
| [blank-line-before-block](#blank-line-before-block)       | Require a blank line above each block a script opens.          |
| [blank-line-before-table](#blank-line-before-table)       | Require a blank line above each table a script builds.         |
| [block-comment-stars](#block-comment-stars)               | Align multi-line block comments with a leading ` *` rail.      |
| [block-indent](#block-indent)                             | Enforce consistent indentation for Qlik block constructs.      |
| [semicolon-space](#semicolon-space)                       | Disallow whitespace between a statement and its terminator.    |
| [semicolon-style](#semicolon-style)                       | Require a `;` to close the last line of its statement.         |
| [table-label-brackets](#table-label-brackets)             | Require table labels to be enclosed in brackets.               |
| [builtin-function-case](#builtin-function-case)           | Enforce canonical casing for Qlik built-in functions.          |
| [builtin-keyword-case](#builtin-keyword-case)             | Enforce canonical casing for Qlik keywords.                    |
| [comma-space](#comma-space)                               | Require one space after a comma and none before it.            |
| [comma-style](#comma-style)                               | Require a comma to close the line of the operand it follows.   |
| [comment-indent](#comment-indent)                         | Indent a comment line like the code it introduces.             |
| [comment-space](#comment-space)                           | Require a space after `//` and inside `/* */`.                 |
| [continuation-indent](#continuation-indent)               | Indent continuation lines one level per line they hang below.  |
| [eol-last](#eol-last)                                     | Require the file to end with exactly one newline.              |
| [explicit-target-table](#explicit-target-table)           | Require `Concatenate`, `Join` and `Keep` to name their table.  |
| [include-no-spaces](#include-no-spaces)                   | Disallow spaces around the `=` of an include expansion.        |
| [inline-comment-space](#inline-comment-space)             | Require exactly one space between code and a trailing comment. |
| [load-clause-newline](#load-clause-newline)               | Require each LOAD clause keyword to start its own line.        |
| [load-field-per-line](#load-field-per-line)               | Require each LOAD field to start on its own line.              |
| [load-identifier-brackets](#load-identifier-brackets)     | Bracket a quoted name inside a LOAD instead of quoting it.     |
| [load-indent](#load-indent)                               | Indent LOAD fields one step deeper than the LOAD keyword.      |
| [max-line-length](#max-line-length)                       | Limit how long a single line of script may be.                 |
| [multiline-call](#multiline-call)                         | Break the arguments of a call that made its line overlong.     |
| [multiline-comment-block](#multiline-comment-block)       | Require a multi-line comment to be one block comment.          |
| [no-blank-line-in-statement](#no-blank-line-in-statement) | Disallow a blank line inside a single statement.               |
| [no-empty-statement](#no-empty-statement)                 | Disallow a `;` that ends an empty statement.                   |
| [no-error-mode-zero](#no-error-mode-zero)                 | Disallow setting `ErrorMode` to anything but 1 or 2.           |
| [no-leading-blank-lines](#no-leading-blank-lines)         | Disallow blank lines above the first line of content.          |
| [no-legacy-path-variables](#no-legacy-path-variables)     | Disallow legacy QlikView-era path system variables.            |
| [no-multiple-empty-lines](#no-multiple-empty-lines)       | Limit how many consecutive empty lines may appear.             |
| [no-rem](#no-rem)                                         | Write a remark as a `//` comment instead of a `Rem` statement. |
| [one-statement-per-line](#one-statement-per-line)         | Require each statement to start on its own line.               |
| [operator-spacing](#operator-spacing)                     | Require exactly one space around binary operators.             |
| [padded-blocks](#padded-blocks)                           | Pad the inside edges of a block with a blank line.             |
| [paren-spacing](#paren-spacing)                           | Normalize the spacing on every side of a parenthesis.          |
| [trailing-whitespace](#trailing-whitespace)               | Disallow whitespace at the end of a line.                      |
| [variable-case](#variable-case)                           | Enforce a consistent casing style for user-defined vars.       |
| [variable-charset](#variable-charset)                     | Restrict user-defined variables to a safe identifier charset.  |
| [word-spacing](#word-spacing)                             | Require exactly one space between two adjacent words.          |

Every rule declares its options as a machine-readable schema, which is what
`validateConfig` checks a config against and what host settings UIs render from.
An option key that no rule declares, a value outside a listed enum, and a number
outside the **Range** column below are all rejected with an error naming the rule
and the option — a typo in a config fails loudly instead of quietly doing
nothing.

To change a rule's options without choosing a severity, put `null` in the
severity slot:

```json
{
  "presets": "recommended",
  "rules": {
    "block-indent": [null, { "size": 2 }]
  }
}
```

The rule then keeps whatever severity the preset — or its own default — gives
it, and follows along if that ever changes. Writing `["warning", { "size": 2 }]`
instead pins the severity to `warning` forever, which is rarely what someone
adjusting an indent width intends.

### Text no rule touches

**A SQL command reaches the database exactly as written.** Qlik does not read
the text after the `SQL` prefix; it hands it to the ODBC driver or OLE DB
provider, which interprets it in its own dialect — and a connector may not take
SQL at all, but JSON. So no rule recases, respaces or rebreaks it, whether the
statement is `SQL SELECT …`, `SQL EXEC …`, or a bare `Select`, whose `SQL`
prefix Qlik makes optional. The `SQL` prefix itself is Qlik's and is still
recased by [builtin-keyword-case](#builtin-keyword-case).

```qlik
SQL SELECT OrderId,Amount FROM dbo.Orders WHERE Amount>0;
```

The command runs to the first `;`, the same way a `Trace` message does.

**A `;` on a line of its own after such a text is left where it stands.** A SQL
command and a `Trace` message each run up to their `;` and take every line break
on the way, so the start of the `;`'s line is still inside them: indentation
written there would become part of the command or the message — and a `Trace`
does print its line breaks. None of the indent rules touches that line.

**The text of a `Rem` is kept exactly as written.** A `Rem` is a comment written
as a statement: everything between the keyword and the next `;` is remark text,
so it is not spaced, recased or rebroken, whatever script words it happens to
contain. The keyword itself is recased like any other, and
[no-rem](#no-rem) moves the remark into a `//` comment — its words unchanged.

```qlik
Rem ===== Begin of the calendar section =====;
```

**The value of a `Set` is kept exactly as written.** A `Set` assigns the text to
the right of its `=` without evaluating it — `Set x = 3 + 4;` holds `3 + 4`, and
`Set x = Today();` holds `Today()` — so a space, a comma or a letter's case
rewritten there is a different value. Whether that text is later expanded into an
expression, a path, a delimiter or an SQL fragment is decided where the variable
is used, which no rule can see. So the value itself is left alone.

Its edges are not part of it, and are spaced like any other gap. The reference
says nothing about them, so this rests on a measurement in Qlik Sense Enterprise
on Windows May 2025 Patch 19: `Set x = 1.2;`, `Set x =1.2;`,
`Set x =    1.2   ;` and `Set x = 1.2` with its `;` on the next line all hold
`1.2`, three characters long. A tab was not measured, and Qlik's stripping of
field values ([Verbatim](https://help.qlik.com/en-US/sense/May2025/Subsystems/Hub/Content/Sense_Hub/Scripting/SystemVariables/Verbatim.htm))
leaves tabs alone, so a tab at the edge is kept as part of the value. A `Let`
evaluates its right-hand side, which therefore stays ordinary script.

```qlik
Set vFields = OrderId,Amount;
Set vEmpty =;
Let vTotal = vA + vB;
```

---

## blank-line-after-block

Require a blank line below each block the script closes.

### Rule Details

`End Sub`, `EndIf`, `Next`, `Loop` and `EndSwitch` finish a stretch of script
that stood on its own. Butted straight against whatever follows, the closer
reads as part of the next thought rather than the end of the last one. This rule
is the counterpart to
[blank-line-before-block](#blank-line-before-block) on the other side.

**It only fires where nothing else already asks for that gap.** Three cases are
therefore exempt:

- **The end of the file.** There is nothing below to separate.
- **Another closer, an `Else` or a `Case` following.** That is the end of a nest
  or the boundary of a branch, not the end of a section, and the gap there
  belongs to [padded-blocks](#padded-blocks).
- **A statement that opens a section of its own** — another block, or a table.
  Those already ask for a blank line above themselves; claiming the gap here as
  well would fill it twice, and it would come out two lines wide.

A comment introducing what follows belongs to it, so the blank line goes _above_
the comment rather than between comment and statement.

The autofix inserts a single line terminator — the one the file already uses.

Examples of **incorrect** code for this rule:

```qlik
Sub LoadSales

    Let vCount = 0;

End Sub
Let vDone = 1;
```

Examples of **correct** code for this rule:

```qlik
Sub LoadSales

    If vRun Then

        Let vCount = 0;

    End If

End Sub

Let vDone = 1;
```

### Options

This rule has no options.

---

## blank-line-after-table

Require a blank line below each table the script builds.

### Rule Details

A table is a section of the script, and what follows it — a `Store`, a `Drop`,
a variable — is a statement of its own. Butted straight against the table, it
reads as one more line of the `Load` rather than the next step. This rule is the
counterpart to [blank-line-before-table](#blank-line-before-table) on the other
side, and counts as a table what that rule counts: a labeled statement, any
statement with a top-level `Load`, and any `Select`.

**Every statement is set off, whatever it does with the table.** A `Store` or
`Drop Table` naming the table above gets a blank line like any other statement;
the load, the store and the drop are three steps, and the blank line above the
next table already marks where they end.

**It only fires where nothing else already asks for that gap.** Four cases are
therefore exempt:

- **The end of the file.** There is nothing below to separate.
- **A closer, an `Else` or a `Case` following.** That is the edge of a body, and
  the gap there belongs to [padded-blocks](#padded-blocks).
- **A statement that opens a section of its own** — another table, or a block.
  Those already ask for a blank line above themselves; claiming the gap here as
  well would fill it twice.
- **A preceding load.** A `Load` naming no source reads its rows from the
  statement below it, and the two are one table.

A comment introducing what follows belongs to it, so the blank line goes _above_
the comment rather than between comment and statement.

The autofix inserts a single line terminator — the one the file already uses.

Examples of **incorrect** code for this rule:

```qlik
[Sales]:
Load
    OrderId
From [lib://qvd/sales.qvd] (qvd);
Store Sales into [lib://qvd/sales_out.qvd] (qvd);
Drop Table Sales;
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
Load
    OrderId
From [lib://qvd/sales.qvd] (qvd);

Store Sales into [lib://qvd/sales_out.qvd] (qvd);
Drop Table Sales;

[Orders]:
Load
    OrderId
;
SQL SELECT OrderId FROM dbo.Orders;
```

### Options

This rule has no options.

---

## blank-line-before-block

Require a blank line above each block the script opens.

### Rule Details

A `Sub`, `If`, `For`, `Do` or `Switch` opens a stretch of script that stands on
its own, often for dozens of lines. Butted straight against the statement above
it, the reader has to find its start by reading rather than by looking. This
rule gives every such header a blank line above it, the same separation
[blank-line-before-table](#blank-line-before-table) gives a table.

**Only a header that opens a block of its own.** `Else`, `ElseIf`, `Case` and
`Default` bound a body from inside a block they did not open, and the gap above
them is that body's edge — it belongs to [padded-blocks](#padded-blocks). The
closing keywords are nobody's business here either.

Three cases are exempt:

- **The first statement in the file.** There is nothing above it to separate it
  from.
- **A block that opens another block's body.** A `Sub` nested directly inside a
  `Sub`, or a `For` as the first statement of an `If`, needs no gap between
  itself and the header it belongs to. This is also what keeps the rule from
  fighting [padded-blocks](#padded-blocks) when that is set to `never`: the gap
  under a header is that rule's to remove, and this one does not put it back.
- **A comment introducing the block.** The comment belongs to the block, so the
  blank line is required _above_ the comment rather than between comment and
  header. Line and block comments are both walked.

A block following a closing keyword is **not** exempt: `End Sub` ends a section,
and the next `Sub` starts a new one.

The autofix inserts a single line terminator — the one the file already uses —
above the block, or above any comment introducing it.

Examples of **incorrect** code for this rule:

```qlik
Let vRun = 1;
Sub LoadSales

    Let vCount = 0;

End Sub
// Products are handled separately.
Sub LoadProducts

    Let vCount = 0;

End Sub
```

Examples of **correct** code for this rule:

```qlik
Let vRun = 1;

Sub LoadSales

    Let vCount = 0;

    If vRun Then

        Let vDone = 1;

    End If

End Sub

// Products are handled separately.
Sub LoadProducts

    Let vCount = 0;

End Sub
```

### Options

This rule has no options.

---

## blank-line-before-table

Require a blank line above each table the script builds.

### Rule Details

A load script is read as a sequence of tables, and the blank line above a table
is what makes that sequence visible at a glance. Without it a screenful of
`Load` statements reads as one undifferentiated block, and finding where a
table begins means parsing the script by eye. This rule is the lower bound on
blank lines; the upper bound is a separate question and belongs to
[no-multiple-empty-lines](#no-multiple-empty-lines).

A **table label is optional in Qlik**. An unlabeled `Load` still builds a table
— Qlik auto-names it, or auto-concatenates it onto a table with matching fields
— and a prefixed one (`Concatenate(...) Load`, `Left Join(...) Load`,
`Mapping Load`) builds or extends one too. The rule therefore keys off what the
statement _does_, not off whether it was given a name: a labeled statement
(`[Sales]:`, `Sales:`, `"Sales":`), any statement containing a top-level `Load`,
and any `Select` all count as a table.

Four cases are deliberately exempt:

- **The first statement in the file.** There is nothing above it to separate it
  from.
- **The first statement in a block.** A table opening a `Sub`, `If`, `For`,
  `Switch`, `Case` or `Else` body needs no gap between itself and the header it
  belongs to. A table following the block's `End Sub` / `Next` / `End If` is
  not exempt — that is a new section of the script.
- **The source half of a preceding load.** A `Load` that names no source clause
  (`From`, `Resident`, `Inline`, `AutoGenerate`, `From_Field`, `Extension`)
  reads its rows from the statement directly below it. The two are one table,
  and a blank line between them would say otherwise. A filter clause such as
  `Where` or `Group By` is not a source and does not end the pair.
- **A comment introducing the table.** The comment belongs to the table, so the
  blank line is required _above_ the comment rather than between comment and
  table. Line and block comments are both walked.

The autofix inserts a single line terminator — the one the file already uses —
at the top of the table's own lines, above any introducing comment.

Examples of **incorrect** code for this rule:

```qlik
Set vYear = 2026;
[Sales]:
Load
    OrderId
From [lib://qvd/sales.qvd] (qvd);
// Products are loaded next.
Load
    ProductId
From [lib://qvd/products.qvd] (qvd);
```

Examples of **correct** code for this rule:

```qlik
Set vYear = 2026;

[Sales]:
Load
    OrderId,
    Upper(Region) as Region;
Load
    OrderId,
    Region
From [lib://qvd/sales.qvd] (qvd);

// Products are loaded next.
Load
    ProductId
From [lib://qvd/products.qvd] (qvd);

Sub LoadCustomers
    [Customers]:
    Load
        CustomerId
    From [lib://qvd/customers.qvd] (qvd);
End Sub
```

### Options

This rule has no options.

This rule and [no-multiple-empty-lines](#no-multiple-empty-lines) at `max: 0`
state opposite requirements for the same line. Formatting a script under both
raises a non-convergence error rather than silently picking one; leave `max` at
`1` or higher, or turn one of the two off.

---

## block-comment-stars

Align every line of a multi-line block comment with a leading ` *`.

### Rule Details

A `/* … */` block that spans more than one line is structurally a doc-style
comment — the kind that benefits from a uniform vertical rail down its left edge
so the body reads as one connected paragraph. Without a convention, multi-line
blocks drift between several styles in the same script (flush-left content, no
stars at all, randomly indented stars, the closing `*/` glued to the end of a
content line), and a quick scan can no longer tell where the comment ends.

The rule walks every block comment and, when it spans multiple lines, normalises
it to a single JSDoc-like shape:

- `/*` and `*/` each occupy their own line.
- Every line in between starts with a ` *` whose `*` is one column to the right
  of the opening `/` — so middle lines and the closing `*/` share the same
  prefix and form a clean vertical rail.
- A single space follows the leading `*` before any content. Blank middle lines
  collapse to a bare ` *`.

The rule only triggers when `/*` sits at the start of its line (preceded by
whitespace only). Block comments mid-line (`LET x = 1; /* note */ y`) and
single-line block comments (`/* foo */`) are left alone — both common idioms
that the doc-style alignment does not apply to.

The autofix rewrites the whole comment in one pass: moves content off the
opening and closing lines, inserts missing stars, realigns misaligned ones, and
preserves the source's existing indentation and line-ending style (LF / CRLF).
The fix is idempotent.

This rule is complementary to [comment-space](#comment-space): `comment-space`
governs the whitespace immediately after `//`, after `/*`, and before `*/`;
`block-comment-stars` governs the structure of the lines in between for
multi-line blocks.

Examples of **incorrect** code for this rule:

```qlik
/*
hello
world
*/

/*
* misaligned star
* second line
*/

/*
 * content sits on the closing line */
```

Examples of **correct** code for this rule:

```qlik
/*
 * hello
 * world
 */

/* single-line block comments are untouched */

/*
 * blank middle lines stay as a bare ' *':
 *
 * second paragraph
 */
```

### Options

This rule has no options. The JSDoc-like shape is intentionally fixed — making
it configurable would invite every project to redefine "well-formatted block
comment", which defeats the point of an opinionated linter.

---

## block-indent

Enforce consistent indentation for Qlik block constructs (`Sub`, `If`, `For`,
`Do`, `Switch`).

### Rule Details

Qlik does not require indentation — block structure is defined by keywords
(`Sub`/`End Sub`, `If`/`End If`, `For`/`Next`, `Do`/`Loop`, `Switch`/`End Switch`),
not by whitespace. Without a convention, scripts mix flat and indented styles and
nested blocks become hard to scan. The rule walks the token stream, tracks the
open block depth, and flags every statement whose leading whitespace does not
match the expected level.

The rule only checks statement-start lines. Multi-line continuations — an `If`
header that spans several lines before `Then`, a `LOAD` body broken across
fields, a long `WHERE` clause — are intentionally **not** enforced; their layout
is a separate concern. This keeps the rule focused on block structure and out of
the way of formatting choices for long statements.

Where one statement ends and the next begins is read from the tokens: a `;`, a
table label's `:`, a block closer, or a header keyword that Qlik keeps on one
row. An assignment written without `Let` also ends where its row does, with or
without a `;` — Qlik reads such a statement as a control statement, and one
"must be contained within a single script row and may be terminated either with
a semicolon or end-of-line". So the second line below starts a statement of its
own and is checked as one, rather than hanging off the first as a continuation:

```qlik
vFirst = 1
vSecond = 2
```

Indentation rules for the supported constructs:

- `Sub … End Sub`, `If … End If`, `For … Next`, `Do … Loop`, `Switch … End Switch`
  open a new block; the body is indented one level deeper.
- `Else` / `ElseIf` align with the surrounding `If`.
- `Case` / `Default` are indented one level **inside** the surrounding `Switch`;
  their bodies are indented one level deeper again.

A line is checked against the _exact_ expected indent string, not just its
width: a line indented with four tabs where four spaces are expected (or a
tab/space mix that happens to add up to the right column) is flagged, so the
configured `style` is enforced on its own — the rule does not rely on any
other rule to catch the wrong indent character.

The autofix replaces the leading whitespace of each offending line with the
expected indent. Lines whose first token is part of a function call named `If(…)`
are not treated as block openers — the lexer distinguishes the keyword from the
built-in function.

Examples of **incorrect** code for this rule (default `style: 'space'`, `size: 4`, shown with `·` for a space):

```qlik
Sub greet
Trace hello;
········End Sub

If vYear = 2026 Then
········LET vMsg = 'this year';
····Else
············LET vMsg = 'other';
End If

Switch vMode
Case 'A'
Trace mode A;
End Switch
```

Examples of **correct** code for this rule:

```qlik
Sub greet
····Trace hello;
End Sub

If vYear = 2026 Then
····LET vMsg = 'this year';
ElseIf vYear < 2026 Then
····LET vMsg = 'past';
Else
····LET vMsg = 'other';
End If

Switch vMode
····Case 'A'
········Trace mode A;
····Default
········Trace unknown;
End Switch
```

A line may open with a comment ahead of its first keyword. Indentation is then
measured and rewritten from the comment, so the comment travels with the line
instead of being replaced by it.

Where the characters ahead of a line's first content belong to a construct that
opened further up — inline data, a multi-line string, a block comment — the line
is skipped. Those characters are content the script carries rather than
indentation, and rewriting them would corrupt the construct that owns them.

### Options

| Option  | Type               | Default   | Range   | Description                             |
| :------ | :----------------- | :-------- | :------ | :-------------------------------------- |
| `size`  | `number`           | `4`       | `1`–`8` | Number of indent units per block level. |
| `style` | `'space' \| 'tab'` | `'space'` | —       | Character used for one indent unit.     |

- `size` — how many `style` units make up one indent level. With the default
  `style: 'space'`, `size: 4` is the qlinter default and matches how the Qlik
  Sense Data Load Editor renders a level (four columns wide).
- `style: 'space'` — indent with ASCII spaces (the default). `size` counts
  spaces per level; the default is `4`.
- `style: 'tab'` — indent with literal tab characters. `size` then counts tabs
  per level; almost every team that picks `'tab'` keeps `size: 1`. The display
  width of a tab is the editor's concern, not the linter's — the rule only
  inserts the literal `\t` byte.

Example configuration (override the default to tab-based indentation):

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'block-indent': ['warning', { style: 'tab', size: 1 }],
  },
});
```

With `{ style: 'tab', size: 1 }`, the following is **correct** (`→` marks a tab):

```qlik
Sub greet
→Trace hello;
End Sub
```

---

## semicolon-space

Disallow whitespace between a statement and its terminator.

### Rule Details

A `;` belongs to the statement it closes, and a gap in between makes it read as
a token of its own. The counterpart on the other side of a comma is settled by
[comma-space](#comma-space); this rule settles the terminator.

The gap is measured **between the two tokens**, never by walking backwards
through the source. That is what keeps the rule off characters a token owns: the
body of a `Trace` runs all the way to its terminator, so the spaces before that
`;` are message text and not spacing anyone chose. Reading the gap between
tokens makes it empty there, and the rule has nothing to say.

Two more gaps are left alone, for the same reason they are left alone elsewhere:

- **A terminator that opens its own line.** Whatever stands before it is
  indentation, and belongs to the indent rules.
- **A gap carrying a comment.** Closing it would mean taking over comment
  placement.

The autofix deletes the whitespace.

Examples of **incorrect** code for this rule:

```qlik
Let vYear = 2026 ;

[Sales]:
Load
    OrderId
Resident Src ;
```

Examples of **correct** code for this rule:

```qlik
Let vYear = 2026;

[Sales]:
Load
    OrderId
Resident Src;

Trace loading sales   ;
```

### Options

This rule has no options.

---

## semicolon-style

Require a `;` to close the last line of its statement.

### Rule Details

A `;` belongs to the statement it closes, and a script reads that way when it
stays on that statement's last line. Written on a line of its own, the
terminator reads as a statement of its own — and a line added below the
statement lands outside it.

The autofix pulls the `;` up behind the statement's last token and drops the
whitespace and blank lines it leaves behind. Comments are carried, not dropped:
a comment trailing the statement stays on its line behind the `;`, and a comment
line between the two keeps its line below it. A statement following the `;` on
its line keeps that line to itself.

Moving the `;` changes nothing Qlik loads, with one construct to look at: a
`Set` assigns the text to the right of its `=` unevaluated. The reference is
silent on whether a line break before its `;` is part of the value, so this rests
on a measurement in Qlik Sense Enterprise on Windows May 2025 Patch 19:
`Set x = 1.2` with its `;` on the next line holds `1.2`, three characters long,
just as `Set x = 1.2;` does. See [Text no rule touches](#text-no-rule-touches).

Three terminators are left where they stand:

- **After a `Trace` message, a SQL command or a `Rem`.** Each runs up to its `;`
  and takes every line break on the way, so those breaks are part of the text.
  A `Trace` prints them — measured in the same Qlik — and how a database driver
  reads the edges of a SQL command has not been measured.
- **A `;` directly after another `;`.** It ends an empty statement, which has no
  line to join; [no-empty-statement](#no-empty-statement) removes it.
- **A `;` on the same line as the statement.** Any space between the two is
  [semicolon-space](#semicolon-space)'s to remove.

Examples of **incorrect** code for this rule:

```qlik
Let vYear = 2026
;

[Sales]:
Load
    OrderId
Resident Src
;

Drop Table Src // done
    ;
```

Examples of **correct** code for this rule:

```qlik
Let vYear = 2026;

[Sales]:
Load
    OrderId
Resident Src;

Drop Table Src; // done

Trace
loading sales
;
```

### Options

This rule has no options. Set `severity: 'off'` to opt out entirely.

---

## table-label-brackets

Require table labels to be enclosed in square brackets.

### Rule Details

Qlik allows table labels to be written with or without brackets. Unbracketed
labels break as soon as the name contains a space, a reserved word, or a special
character, and they read inconsistently against the bracketed form that `RESIDENT`
and field references already use. Requiring brackets everywhere removes that class
of error and keeps label syntax uniform across the script.

Examples of **incorrect** code for this rule:

```qlik
TableA:
Load
    Field1,
    Field2
Resident [TableA];
```

Examples of **correct** code for this rule:

```qlik
[TableA]:
Load
    Field1,
    Field2
Resident [TableA];
```

### Options

This rule has no options.

---

## builtin-function-case

Enforce the canonical casing for Qlik built-in functions.

### Rule Details

Qlik resolves built-in function names case-insensitively, so `sum`, `Sum`, and
`SUM` all work. That tolerance lets casing drift across a script and between
authors, which obscures the line between built-in functions and user-defined
fields or variables. Pinning each function to its canonical spelling (as listed
in the Qlik documentation) keeps calls visually consistent and makes built-ins
easy to distinguish from surrounding identifiers.

Examples of **incorrect** code for this rule:

```qlik
[Totals]:
Load
    sum(Value) as Total
Resident [TableA];
```

Examples of **correct** code for this rule:

```qlik
[Totals]:
Load
    Sum(Value) as Total
Resident [TableA];
```

### Options

| Option  | Type                             | Default    | Description                                |
| :------ | :------------------------------- | :--------- | :----------------------------------------- |
| `style` | `'pascal' \| 'lower' \| 'upper'` | `'pascal'` | Casing applied to built-in function names. |

- `'pascal'` — use the canonical spelling from the Qlik documentation (e.g. `Sum`, `Date`, `RangeSum`).
- `'lower'` — lowercase the canonical spelling (e.g. `sum`, `date`, `rangesum`).
- `'upper'` — uppercase the canonical spelling (e.g. `SUM`, `DATE`, `RANGESUM`).

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'builtin-function-case': ['warning', { style: 'upper' }],
  },
});
```

With `style: 'upper'`, the following is **correct**:

```qlik
[Totals]:
Load
    SUM(Value) as Total
Resident [TableA];
```

---

## builtin-keyword-case

Enforce the canonical casing for Qlik script keywords.

### Rule Details

Qlik parses keywords case-insensitively, so `LOAD`, `Load`, and `load` are all
accepted. Without a rule, casing drifts across a script and between authors.
Pinning each keyword to its canonical spelling (as listed in the Qlik
documentation) keeps statements visually consistent and makes the script's
structure easy to scan.

Examples of **incorrect** code for this rule:

```qlik
[Totals]:
LOAD
    Sum(Value) as Total
Resident [TableA];
```

Examples of **correct** code for this rule:

```qlik
[Totals]:
Load
    Sum(Value) as Total
Resident [TableA];
```

### Options

| Option  | Type                             | Default    | Description                        |
| :------ | :------------------------------- | :--------- | :--------------------------------- |
| `style` | `'pascal' \| 'lower' \| 'upper'` | `'pascal'` | Casing applied to script keywords. |

- `'pascal'` — use the canonical spelling from the Qlik documentation (e.g. `Load`, `Resident`, `From`).
- `'lower'` — lowercase the canonical spelling (e.g. `load`, `resident`, `from`).
- `'upper'` — uppercase the canonical spelling (e.g. `LOAD`, `RESIDENT`, `FROM`).

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'builtin-keyword-case': ['warning', { style: 'upper' }],
  },
});
```

With `style: 'upper'`, the following is **correct**:

```qlik
[Totals]:
LOAD
    Sum(Value) as Total
RESIDENT [TableA];
```

---

## comma-space

Require exactly one space after a comma and none before it.

### Rule Details

Commas separate arguments, fields, and list elements. When the next token sits on
the same line, a single space after the comma keeps the boundary visible without
inflating the line; no space at all (`If(x>0,'pos','neg')`) makes arguments
visually run together, and runs of two or more spaces (or a tab) are usually
leftover alignment that bloats diffs whenever a sibling token changes length.

Before the comma there should be nothing at all. A comma closes the operand in
front of it, so a space wedged between the two (`Load A ,B`) reads as if the
comma belonged to neither — and the same alignment habit that produces run-on
spacing after a comma produces it here.

The rule walks the token stream, finds every comma, and inspects the whitespace
touching it on each side. Both sides are checked independently, so a comma can
produce two findings, and the autofix settles both in one pass.

The rule is intentionally narrow:

- Commas inside string literals (`'a,b,c'`), bracket identifiers (`[Order,Items]`),
  and `Trace` bodies are absorbed by the lexer into a single token and never
  reach this rule.
- If the next non-whitespace character after the comma is on a new line — the
  common multi-line case (`LOAD A,\n B,\n C`) — that side is left alone. Trailing
  whitespace after the comma but before the newline (`LOAD A,   \n B`) is the
  domain of [trailing-whitespace](#trailing-whitespace).
- A comma directly before a `;` gets no space after it: that gap belongs to the
  terminator, which [semicolon-space](#semicolon-space) keeps empty.
- A comma that _opens_ its line is left alone entirely: which line a comma
  belongs on is a placement question owned by [comma-style](#comma-style), and
  flagging that line's indentation here would have the two rules fighting over
  the same characters. The backward scan stops at the line break, so the two
  never overlap.
- A space is required before an inline block comment that follows the comma
  (`If(x, /* hint */ 'a', 'b')`), consistent with how
  [inline-comment-space](#inline-comment-space) treats other inline comments.

The autofix collapses the whitespace after the comma to a single space and
removes it before the comma entirely, so `If(x,'a','b')`, `If(x,   'a',\t'b')`
and `If(x ,'a' , 'b')` all converge on `If(x, 'a', 'b')` in one format pass.

Examples of **incorrect** code for this rule:

```qlik
LET vSum = RangeSum(1,2,3);
LET vIf = If(vSum > 0,'pos','neg');
LET vMix = If(vSum > 0,  'pos', 'neg');
LET vBlock = If(vSum > 0,/* hint */ 'pos', 'neg');
LET vBefore = If(vSum > 0 ,'pos' , 'neg');
LOAD A ,B, C
FROM [lib://x/y.qvd];
```

Examples of **correct** code for this rule:

```qlik
LET vSum = RangeSum(1, 2, 3);
LET vIf = If(vSum > 0, 'pos', 'neg');
LET vBlock = If(vSum > 0, /* hint */ 'pos', 'neg');

LOAD
    A,
    B,
    C
FROM [lib://x/y.qvd];

LET vStr = 'a,b,c';
LOAD [Order,Items] AS OrderItems FROM [lib://x/y.qvd];
Trace loading a,b,c;
```

### Options

This rule has no options. "One space after a comma, none before" is the
universally expected convention; offering toggles for zero spaces or alignment
runs would defeat the purpose of an opinionated linter. The two sides are one
question — how a comma is spaced — and stay in one rule rather than splitting
into a pair that could be half-enabled into an inconsistent style.

---

## comma-style

Require a comma to close the line of the operand it follows.

### Rule Details

A comma closes the operand before it, and a script reads that way when the comma
stays on that operand's line. The leading-comma style puts it at the head of the
next line instead:

```qlik
LOAD
    OrderId
    , CustomerId
FROM [lib://x/orders.qvd];
```

Both forms are valid Qlik, and this rule picks the trailing one. That is not
only taste: it is the shape [load-field-per-line](#load-field-per-line) and
[multiline-call](#multiline-call) already produce when they break a jammed list
apart, so the two styles cannot both survive a format pass anyway.

The rule flags a comma that is the first token on its line, and nothing else.
Its autofix relocates that one comma to the end of the previous operand's line,
carrying the author's line break and indentation across unchanged — the
surrounding shape survives, and the field list is not reflowed.

The rule is intentionally narrow:

- The space on either side of a comma belongs to [comma-space](#comma-space), the column
  each line starts at to the indent rules, and whether a field earns its own
  line at all to [load-field-per-line](#load-field-per-line).
- Commas inside string literals, bracket identifiers (`[Order,Items]`), and
  `Trace` bodies are absorbed by the lexer into a single token and never reach
  this rule.
- A comma that trails a token spanning several lines (`[Foo\nBar], X`) already
  closes its operand and is left alone, even though it is technically the first
  token whose own line is that one.

Comments are carried, not dropped. A comment that sat between the operand and
the comma keeps its line, and a comment trailing the operand stays on it:

```qlik
LOAD           LOAD
    Amount         Amount,
    // note   ->   // note
    , Currency     Currency
```

A comma that sat alone on its line takes that line with it, since the break
after it already separates the two operands.

Examples of **incorrect** code for this rule:

```qlik
LOAD
    OrderId
    , CustomerId
    , OrderDate
FROM [lib://x/orders.qvd];

LOAD
    ProductId
    ,
    ProductName
RESIDENT Products;

LET vLabel = If(vTotal > 0
    , 'pos'
    , 'neg');
```

Examples of **correct** code for this rule:

```qlik
LOAD
    OrderId,
    CustomerId,
    OrderDate
FROM [lib://x/orders.qvd];

LOAD
    Amount,
    // net, not gross
    Currency
RESIDENT Sales;

LET vLabel = If(vTotal > 0,
    'pos',
    'neg');
```

### Options

This rule has no options. Comma placement has exactly two defensible answers and
an opinionated formatter has to pick one; the other rules that break lists apart
already emit the trailing form, so a `leading` setting would only put this rule
in a fight it cannot win. Set `severity: 'off'` to opt out entirely.

---

## comment-indent

Indent a comment line like the code it introduces.

### Rule Details

A comment on a line of its own is about the code below it, so it stands at that
code's column. The indent rules place every line that holds code; a line holding
only a comment falls to none of them, and without this rule it keeps whatever
column it was written at — however far the code around it has since moved.

The rule claims the lines a comment opens and no code starts on, and indents
each like the next line of code below it, across blank lines and further
comments. The indent is copied as that line has it, tabs included, so the rule
never decides a width of its own: once the code is where it belongs, its
comments follow on the next format pass. A multi-line block comment moves by
its first line, and [block-comment-stars](#block-comment-stars) realigns the
rest.

Below the last line of code there is nothing left to introduce, so a comment
there takes the indent of the last line of code above it instead: it closes
what is above rather than opening anything.

Directly above a line that ends a body — `End Sub`, `EndIf`, `Next`, `Else`,
`Case` — a comment may belong to either side, so both the level of the body and
the level of the closing line are accepted.

Left alone:

- **A comment sharing its line with code**, whose line the code's indent rule
  places.
- **A line opening with a third slash**, such as the `///$tab Main` marker tools
  write where a script section begins. It is kept exactly as written, and its
  column is part of that.

Examples of **incorrect** code for this rule:

```qlik
Sub LoadCalendar

            // Too deep for the line it introduces.
    Let vYear = 2026;

End Sub
```

Examples of **correct** code for this rule:

```qlik
Sub LoadCalendar

    // Inside a block, it follows the body.
    Let vYear = 2026;

End Sub
```

---

## comment-space

Require a single space between a comment marker and its body.

### Rule Details

Comments without separating whitespace (`//foo`, `/*foo*/`) read as one
continuous blob and make a quick scan of the script harder. A consistent single
space between the marker and the text keeps comments visually aligned with the
surrounding code and matches the convention used by every other linter in the
ecosystem.

The rule walks every comment token and enforces:

- `//` line comments must be followed by whitespace before any text.
- `/* … */` block comments must have whitespace immediately after `/*` and
  immediately before `*/` (a newline counts as whitespace, so multi-line block
  comments that open with a line break are fine).

Three intentional exceptions keep the rule out of the way of common idioms:

- Empty markers (`//`, `/**/`) are accepted.
- A line comment opening with a third slash is kept as written. That covers
  the decorative banner of nothing but slashes (`////////////////`) that Qlik
  scripts use to delimit pipeline stages, and the `///$tab Main` line that tools
  write where a script section begins when they store a script as a text file.
  The Qlik reference does not describe that format, so the rule reads no
  meaning into a third slash — but a space inserted after `//` would turn
  `///$tab` into `// /$tab`, and whatever reads the file back would find one
  section fewer.
- A block banner of nothing but asterisks (`/****/`) is accepted likewise.

The autofix inserts a single space at each offending position. A tight
`/*foo*/` becomes `/* foo */` in one format pass.

Examples of **incorrect** code for this rule:

```qlik
//No space after slashes
SET vYear = 2026;

/*tight block*/
LET vMonth = 6;

/* missing-at-end*/
LET vDay = 1;
```

Examples of **correct** code for this rule:

```qlik
///$tab Main
// Comment with a space
SET vYear = 2026;

//
LET vMonth = 6;

////////////////////////////////////////
// Decorative banner
////////////////////////////////////////

/* spaced block */
LET vDay = 1;

/*
 * multi-line block comment
 * stays untouched
 */
LET vHour = 12;
```

### Options

This rule has no options. The single-space convention is intentionally fixed —
making it configurable would invite every project to redefine "well-formatted
comment", which defeats the point of an opinionated linter.

---

## continuation-indent

Indent continuation lines one level per line they hang below, relative to the
line they continue.

### Rule Details

[block-indent](#block-indent) owns statement starts and [load-indent](#load-indent)
owns the header, field and clause lines of a `Load`. What is left over are
_continuation lines_: the lines inside a wrapped expression — a broken
`&`-concatenation chain, a multi-line `Where` condition, the arguments of a call
spread over several lines. This rule owns those.

A `Load` header torn across lines is explicitly **not** one of them. `Left
Join(X)` on one line with its `Load` on the next is a statement head split in
two, not a wrapped expression; hanging the `Load` one level in would put it at
the same column as the fields it introduces. Those lines are anchors, owned by
[load-indent](#load-indent) at the statement's own indent. A prefix whose
_argument list_ is wrapped is a different matter and stays a continuation:

```qlik
[Tree]:
Hierarchy(NodeId, ParentId,
    NodeName)                  // continuation — one level, this rule
Load                           // header line — base, load-indent
    NodeId
From [lib://qvd/tree.qvd] (qvd);
```

The expected indent hangs off the nearest preceding **anchor** — the statement
start or field/clause line the continuation belongs to — plus one level for
every **line** that left a parenthesis open above it. Following the nesting is
what keeps it readable instead of flattening every continuation to the same
column:

```qlik
Let vFlag = If(Status = 'A',   // anchor, base 0
    If(Region = 'North',       // one line open above — level 1
        1,                     // two — level 2
        2),
    0);
```

The unit is the **line**, not the parenthesis. A line opening two of them is
still one line, and everything it contains sits one level in:

```qlik
Let vFlag = If(Match(
    Region,
    'North'
), 1, 0);
```

Counting the parentheses instead would put those arguments two levels in while
the closing line came back only one, leaving it aligned with neither the
arguments above it nor the line that opened them.

A continuation carries a level of its own, so a parenthesis it opens starts from
there rather than from the anchor:

```qlik
Let vTotal = 1
    + Sum(
        Amount
    );
```

A continuation that is not inside parentheses at all still gets one level, which
is what makes a broken condition or `&`-chain hang below its clause. A line that
_starts_ with a closing parenthesis returns to the level of the line that opened
the parenthesis — the same shape [multiline-call](#multiline-call) emits when it
breaks an over-long call apart, so the two rules never rewrite each other.

Because the rule derives the full indent rather than adjusting what is there, it
fixes the indent _character_ as a side effect: a tab-indented continuation line
in a space-configured file is rewritten along with everything else. This is why
there is no separate character-level rule.

The anchor's **actual** indent is used, not its expected one — the same choice
[load-indent](#load-indent) makes for its base. When the anchor is itself
misindented, its owning rule corrects it and the autofix loop re-derives the
continuations on the next pass.

The check keys off the first _code_ token of each line, so lines that carry no
token of their own are never inspected:

- the interior and rail lines of a multi-line block comment (governed by
  [block-comment-stars](#block-comment-stars)),
- the interior of a multi-line string literal,
- the rows of an `Inline [...]` data block — a single bracket token, exactly as
  [load-indent](#load-indent) already treats it.

A line where a token started earlier and ends here (the `];` closing an `Inline`
block, for instance) is skipped too: its leading characters belong to the
previous token, and rewriting them would corrupt it.

Examples of **incorrect** code for this rule (default `size: 4`, `style: 'space'`):

```qlik
[Labelled]:
Load
    'Prefix: '
& Region as Label
From [lib://x.qvd] (qvd);

// Nesting flattened instead of following the lines it hangs below.
Let vFlag = If(Status = 'A',
    If(Region = 'North',
    1,
    2),
    0);

// Two parentheses on one line indented as if they were two lines.
Let vDouble = If(Match(
        Region,
        'North'
    ), 1, 0);

// A continuation whose parenthesis contents are flattened against it.
Let vTotal = 1
    + Sum(
    Amount
);
```

Examples of **correct** code for this rule:

```qlik
[Labelled]:
Load
    'Prefix: '
        & Region as Label
From [lib://x.qvd] (qvd)
Where Id > 0
    And Region <> 'n/a';

Let vFlag = If(Status = 'A',
    If(Region = 'North',
        1,
        2),
    0);

// A leading closing parenthesis returns to the line that opened it.
Let vName = ApplyMap('MapX',
    Region,
    'unknown'
);

// Two parentheses opened on one line still make one level.
Let vDouble = If(Match(
    Region,
    'North'
), 1, 0);

// What a continuation opens hangs off that line, not off the anchor.
Let vTotal = 1
    + Sum(
        Amount
    );

// Nested calls follow the same rule, however many parentheses a line opens
// or closes, and whether the anchor is a statement start or a field.
[Nested]:
Load
    If(Match(Flag, 'True'), 1,
        If(Match(Flag, 'False'), 0,
            Flag
        )
    ) as Flag,
    If(Match([Region Name], 'North'), 1,
        If(Match([Region Name], 'South'), 0, [Region Name]
        )) as Compass
From X;
```

A continuation line may open with a comment. Indentation is then measured and
rewritten from the comment rather than from the first code token behind it.

A line whose leading characters belong to a construct opened further up — inline
data, a multi-line string, a block comment — carries no indentation to speak of
and is skipped.

### Options

| Option  | Type               | Default   | Range   | Description                               |
| :------ | :----------------- | :-------- | :------ | :---------------------------------------- |
| `size`  | `number`           | `4`       | `1`–`8` | Spaces per level (ignored under `'tab'`). |
| `style` | `'space' \| 'tab'` | `'space'` | —       | Character each indent level is made of.   |

Keep `size` and `style` in sync with [block-indent](#block-indent) and
[load-indent](#load-indent) — a file whose statement lines are indented with
spaces while continuation lines demand tabs reads worse than either convention
on its own.

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'continuation-indent': ['warning', { size: 2, style: 'space' }],
  },
});
```

---

## eol-last

Require the file to end with exactly one newline.

### Rule Details

A file should end with a single line terminator. A missing final newline leaves
the last line incomplete: many tools render it with a "no newline at end of
file" marker, and editing that line later shows up in the diff as a change to
the newline as well as the content. Trailing blank lines at the other extreme
are pure padding that inflate diffs without conveying anything. Pinning the end
of the file to exactly one newline removes both.

The rule inspects only the very end of the file:

- A file whose last line has content but no terminator is flagged, and the
  autofix appends one newline.
- A file that ends with more than one line terminator (one or more trailing
  blank lines) is flagged, and the autofix trims the run back to a single
  newline.
- An empty file, or a file that is nothing but newlines, is left alone — there
  is no content to terminate.

A file carrying a carriage return that is not part of a CRLF pair is skipped
entirely — no finding, no fix. Qlik's reference never defines what ends a line:
the page on commenting says a `//` comment runs to the end of "the same row"
without saying what a row is, and the syntax overview requires only that a
statement end with a semicolon. Whether such a file is already terminated is
therefore not a question this project can answer, and appending a newline to it
would mix two conventions inside one file on a guess.

The autofix reuses the source's dominant line ending: `\r\n` if the file
contains any CRLF, otherwise `\n`. Trailing spaces on the last line are not
this rule's concern — they are stripped by
[trailing-whitespace](#trailing-whitespace) — and blank-line runs in the middle
of the script belong to [no-multiple-empty-lines](#no-multiple-empty-lines);
the three compose so that the whole file, including its end, converges in one
format run.

Examples of **incorrect** code for this rule (`¬` marks the end of the file):

```qlik
SET vYear = 2026;
LET vMonth = 6;¬
```

```qlik
SET vYear = 2026;
LET vMonth = 6;

¬
```

Examples of **correct** code for this rule:

```qlik
SET vYear = 2026;
LET vMonth = 6;
¬
```

### Options

This rule has no options. "Exactly one newline at end of file" is the universal
convention; making it configurable would defeat the point of an opinionated
linter.

---

## explicit-target-table

Require `Concatenate`, `Join` and `Keep` to name the table they work on.

### Rule Details

Each of these prefixes takes an optional table name in parentheses. Without
one, Qlik uses the last table loaded before the statement. That is right on the
day the script is written and wrong as soon as somebody moves a section, loads
another table in between, or wraps the previous load in a condition. The data
then lands in the wrong table, and the reload still succeeds.

The rule covers `Concatenate`, `Join` with or without `Inner`, `Outer`, `Left`
or `Right`, and `Keep` after `Inner`, `Left` or `Right`. The name may be
written plain, in brackets or in double quotes. `NoConcatenate` does not combine
tables and is not reported, and neither is a `JOIN` inside a SQL command, which
reaches the database unread.

There is no autofix: which table was loaded last depends on sections, include
files, conditions and loops the linter cannot follow, and a guessed name would
be worse than none.

**Not covered:** Qlik also concatenates two loads without any prefix when they
have exactly the same fields. Telling that apart needs the field list of every
table, which the linter does not build.

Examples of **incorrect** code for this rule:

```qlik
[Orders]:
Load * From [lib://Files/orders_2025.qvd] (qvd);

Concatenate
Load * From [lib://Files/orders_2026.qvd] (qvd);

Left Join
Load CustomerId, CustomerName From [lib://Files/customers.qvd] (qvd);
```

Examples of **correct** code for this rule:

```qlik
[Orders]:
Load * From [lib://Files/orders_2025.qvd] (qvd);

Concatenate (Orders)
Load * From [lib://Files/orders_2026.qvd] (qvd);

Left Join ([Orders])
Load CustomerId, CustomerName From [lib://Files/customers.qvd] (qvd);
```

### Options

This rule has no options.

---

## include-no-spaces

Disallow whitespace around the `=` of a `$(Include=…)` / `$(Must_Include=…)`
expansion.

### Rule Details

An include expansion is not an assignment. Qlik matches `Include=` as a fixed
literal form and its documentation states outright that no space may appear
before or after the equal sign. A script that carries one does not merely read
oddly — the Data Load Editor fails to recognise the construct and rejects the
statement with a syntax error, so the included file is never loaded.

This makes the rule a correctness rule rather than a style rule, which is why it
defaults to `error`. It is also the reason the whole expansion is tokenized as a
single unit: [operator-spacing](#operator-spacing) would otherwise treat that `=`
as a binary operator and introduce exactly the spaces this rule removes. The unit
runs to the parenthesis that closes the expansion, so a file name built from
variables — `$(Must_Include=$(vLib)helpers.qvs)` — is kept whole as well; Qlik
[nests dollar-sign expansions](https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/dollar-sign-expansions.htm).

The autofix deletes the offending whitespace and touches nothing else. The
include target is preserved byte for byte, because a data connection path may
legitimately contain spaces of its own.

The evaluation expansion `$(= …)` is a different construct and is out of scope —
its leading `=` is an evaluation marker, and Qlik accepts a space after it.

Examples of **incorrect** code for this rule:

```qlik
$(Include = abc.txt);
$(Must_Include =[lib://DataFiles/helpers.qvs]);
$(Must_Include= lib://DataFiles/more.qvs);
```

Examples of **correct** code for this rule:

```qlik
$(Include=abc.txt);
$(Must_Include=[lib://DataFiles/helpers.qvs]);
$(Must_Include=lib://DataFiles/more.qvs);

// A path may carry spaces of its own; only the equal sign is enforced.
$(Must_Include=[lib://Data Files/my helpers.qvs]);

// An evaluation expansion is a different construct entirely.
LET vEval = $(=Max(OrderDate));
```

### Options

This rule has no options. The spacing it forbids is a syntax error in Qlik, not
a matter of taste.

---

## inline-comment-space

Require exactly one space between code and a trailing comment on the same line.

### Rule Details

When a comment shares a line with code, the gap between the last code token and
the comment marker tends to drift — no space at all (`LET x = 1;// note`), a
single tab, or a long alignment run (`LET x = 1;        // note`). Each variant
reads differently and inflates diffs whenever an unrelated edit nudges the
column. Pinning that gap to exactly one ASCII space keeps trailing annotations
visually attached to the code they describe and removes the temptation to
hand-align comments into columns.

The rule walks every comment token, looks at what sits before it on the same
line, and only triggers when there is non-whitespace code before the marker. If
the gap between the last code character and the comment marker is not exactly
one space (`' '`), the rule flags the comment.

This rule is intentionally narrow:

- Standalone-line comments — where the comment is the first non-whitespace
  token on its line — are **not** flagged. Their leading whitespace is the
  domain of [block-indent](#block-indent), and the spacing _inside_ the
  marker is covered by [comment-space](#comment-space).
- Both `//` line comments and `/* … */` block comments are checked. A
  multi-line block comment that starts after code on a line is still treated
  as inline for the purpose of its leading gap; only the gap before `/*` is
  enforced.
- Comments hidden inside a `Trace` body are absorbed into the trace message
  by the lexer and never reach this rule.

The autofix replaces the whitespace between the last code character and the
comment marker with a single space, so `LET x = 1;// note` and
`LET x = 1;    // note` both converge on `LET x = 1; // note` in one format
pass.

Examples of **incorrect** code for this rule:

```qlik
SET vYear = 2026;// no space
LET vMonth = 6;    // too many spaces
LET vDay = 1;	// tab before comment
SET vHour = 12;/* tight inline block */
```

Examples of **correct** code for this rule:

```qlik
SET vYear = 2026; // exactly one space
LET vMonth = 6; /* spaced block */

// standalone-line comments are untouched
LET vDay = 1;

/*
 * a standalone block comment is also untouched
 */
LET vHour = 12;
```

### Options

This rule has no options. The single-space convention is intentionally fixed —
making it configurable would invite every project to redefine "well-formatted
inline comment", which defeats the point of an opinionated linter.

---

## load-clause-newline

Require each top-level clause of a `LOAD` statement to begin on its own line.

### Rule Details

A Qlik `LOAD` is built from a small set of clauses: the field list, a source
(`From`, `Resident`, `Inline`, `AutoGenerate`, `Extension`, `From_Field`), an
optional filter (`Where` / `While`), and optional `Group By` / `Order By`. When
two clauses share a physical line, the structural shape of the statement is
hidden — a long field list and an inlined `Where` read as one undifferentiated
blob, diffs become harder, and a quick scan can no longer tell what the
statement actually does.

The rule walks each statement, locates the `LOAD` keyword, and flags every
clause-starter keyword that is not the first non-whitespace token of its line.
Detection happens at parenthesis depth zero, so a stray `Where` or `Distinct`
inside an expression (`Concat(Distinct CustomerId, ', ')`, `If(Where = 1, …)`)
is not mistaken for a clause. Statements without a `LOAD` keyword — standalone
`SQL SELECT …`, `Hierarchy`-only forms, control flow — are ignored.

The rule is intentionally narrow. It does **not**:

- enforce one field per line — that is a separate concern;
- enforce indentation of the field list — same;
- require the `Load` header (`[NoConcatenate] Load [Distinct]`) to sit on a
  single line — those are modifiers, not clauses. A header spread over several
  lines is accepted; [load-indent](#load-indent) puts each of those lines at the
  statement's own indent;
- touch the bracketed data block that follows `Inline [...]`, which stays
  attached to its clause keyword and may span as many lines as it needs.

The autofix replaces the whitespace between the previous token and the
offending clause keyword with a single `\n`. Any comment sitting in that gap is
preserved — the fix range starts after the last comment that ends before the
keyword. The fix does not reindent the new line; that is left to
[block-indent](#block-indent) and any future LOAD-body indent rule.

`Group By` and `Order By` are treated as one clause each: only the `Group` /
`Order` head needs to start the line; the trailing `By` stays attached.

Recognised clause-starter keywords: `From`, `From_Field`, `Resident`, `Inline`,
`AutoGenerate`, `Extension`, `Where`, `While`, `Group`, `Order`.

The break the autofix inserts matches the source's dominant line ending —
`\r\n` if the file contains any CRLF, otherwise `\n`.

Examples of **incorrect** code for this rule:

```qlik
[A]: Load Id, Name From [lib://x.qvd] (qvd) Where Active = 1 Order By Id;

[B]:
NoConcatenate Load
    Id, Name From [lib://x.qvd] (qvd);

[C]:
Load
    Id
From [lib://x.qvd] (qvd) Where Active = 1 Order By Id;
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
NoConcatenate Load Distinct
    OrderId,
    CustomerId,
    Amount,
    If(Region = 'EU', Amount * 1.2, Amount) as AmountEUR
From [lib://qvd/sales.qvd] (qvd)
Where Year >= 2020
Group By OrderId
Order By OrderId;

// Header torn apart — also accepted; the rule does not police modifiers. The
// column those lines land in is load-indent's business, not this rule's.
[Numbers]:
NoConcatenate
Load
Distinct
    n,
    n * 2 as Double
Inline [
    n
    1
    2
];

// Standalone SQL passthrough — no LOAD keyword, not inspected.
SQL Select Id, Name From dbo.Customers Where Active = 1 Order By Id;
```

### Options

This rule has no options. The set of recognised clause keywords is fixed by the
Qlik grammar.

---

## load-field-per-line

Require each field of a `LOAD` statement to start on its own line.

### Rule Details

A long field list packed onto one line — or, more commonly, a field list that
is _almost_ one-per-line except for one stragger glued to a neighbour — hides
the shape of the LOAD: which fields are renamed, which are derived from
expressions, and where a long expression ends. The rule walks every LOAD
statement, identifies the field list, and flags every field-start token that
shares a line with the token immediately before it.

The field list runs from the first token after `Load` (skipping a single
`Distinct` modifier) up to the first top-level clause keyword (`From`,
`Resident`, `Inline`, `Where`, ...) or the closing `;`. Detection happens at
parenthesis depth zero, so commas inside expressions
(`If(x, y, z)`, `Concat(Name, ', ')`) are not treated as field separators.
Comma-separated lists _after_ a clause keyword (`Group By A, B, C`,
`Order By Total desc, Region asc`, `Where Status In ('A', 'B')`) sit beyond
the field-list boundary or inside parens and are not checked.

The rule enforces two things per LOAD:

- The first field token sits on a different line than the `Load [Distinct]`
  header that precedes it.
- After every top-level comma inside the field list, the next token starts a
  new line.

The wildcard `*` is a field like any other and takes its own line, whether it
stands alone (`Load * From X`, `Load * Inline [...]`) or shares the list with
real fields (`Load *, Field1, ...`). It used to be exempt when it made up the
whole field list; that left `Load *` and `Load Id` — structurally the same
statement — formatted two different ways, and left the `*` line unclaimed by
this rule for [continuation-indent](#continuation-indent) to pick up by
default.

The autofix replaces the whitespace between the previous token and the
offending field with a single line break, preserving any comment in the gap.
The break matches the source's dominant line ending — `\r\n` if the file
contains any CRLF, otherwise `\n` — so formatting a Windows script does not
leave it with mixed terminators. The fix does not reindent the new line; that
is left to the existing
[block-indent](#block-indent) rule and any future LOAD-body indent rule.

This rule pairs naturally with [load-clause-newline](#load-clause-newline):
together they break a fully jammed LOAD into its canonical multi-line shape.
Each rule stays in its own lane — clause keyword placement vs. field
placement — so they can be enabled or disabled independently.

Examples of **incorrect** code for this rule:

```qlik
[A]: Load Id, Name, Total From X;

[B]:
Load Id
From X;

[D]:
Load
    A,
    B, C
From X;

[E]:
NoConcatenate Load Distinct OrderId, CustomerId
From X;
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
NoConcatenate Load Distinct
    OrderId,
    CustomerId,
    Amount,
    If(Region = 'EU', Amount * 1.2, Amount) as AmountEUR
From [lib://qvd/sales.qvd] (qvd)
Where Year >= 2020
Group By OrderId
Order By OrderId;

// The wildcard takes its own line like any other field.
[Wildcard]:
Load
    *
From [lib://x.qvd] (qvd);

// Multi-line field expressions are fine — only field starts are checked.
[LongExpr]:
Load
    Id,
    If(
        Status = 'A',
        1,
        0
    ) as Flag,
    Sum(Amount)
        & ' (' & Region & ')'
        as Label
From [lib://x.qvd] (qvd);
```

### Options

This rule has no options.

---

## load-identifier-brackets

Bracket a quoted name inside a LOAD instead of quoting it.

### Rule Details

Qlik accepts three ways of writing a name that needs delimiting inside a LOAD:
square brackets, double quotation marks and grave accents. `[Order Id]`,
`"Order Id"` and `` `Order Id` `` mean exactly the same thing. A script using
more than one reads as if the forms differed, and the reader spends attention
deciding whether they do. This rule settles on brackets, the form
[table-label-brackets](#table-label-brackets) already produces for table labels.

**Only inside a Qlik `Load`.** There the rule reaches a name wherever it
appears: a field, a table label, a `Resident` table, an argument inside a
function call, a `Where` comparison.

Everywhere else a double-quoted name is left alone, because it does not mean the
same thing. Qlik's reference is explicit: "Outside a LOAD statement, in places
where Qlik Sense expects an expression, double quotation marks denote a variable
reference and not a field reference." Bracketing `"vOther"` in `Let vX = "vOther"`
would turn a variable reference into a field reference and silently change what
the script does.

**A `Select` is never touched either**, for a different reason: its text reaches
the database untouched, so the delimiter for a name there follows that
database's dialect rather than Qlik's. `"Order Id"` is the ANSI delimited
identifier that SQL Server, PostgreSQL, Oracle and SQLite all accept, while
`[Order Id]` is SQL Server's alone and a syntax error on the rest. In a
preceding load over SQL the `Load` half is rewritten and the `Select` below it
is left as written.

**Quotes and accents are rewritten, never brackets.** The forms are not mirror
images: a quoted or accented token is always a name, while bracketed text is
not. Inline data (`Load * Inline [...]`) and a bracketed file path
(`[lib://out/sales.qvd]`) are brackets meaning something else entirely, and
rewriting them would change what the script loads or where it writes. Single
quotes are string literals and are left alone for the same reason.

A doubled quote inside a quoted name stands for one quote, and the autofix
unescapes it accordingly — Qlik's reference gives `"Michael said ""It's a
beautiful day"."` as loading the text with plain quotes around the sentence.
A name carrying `]` keeps it: brackets escape asymmetrically, so only the
closing bracket doubles and `"Order]Id"` becomes `[Order]]Id]`. Grave accents
appear among the quoting characters but not among the escaping ones, so the text
inside a pair of those is taken literally.

**An empty name is not flagged.** There is nothing to delimit, so there is no
bracketed form to move it to.

Examples of **incorrect** code for this rule:

```qlik
"Sales":
Load
    "Order Id",
    `Customer Id`,
    Sum("Amount") as Total
Resident "Src";
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
Load
    [Order Id],
    [Customer Id],
    Sum([Amount]) as Total
Resident [Src];

// Outside a Load a double-quoted name is a variable reference, not a field.
Let vThreshold = "vDefaultThreshold" + 1;

// A Select reaches the database as written, where "..." is the ANSI form.
[Orders]:
SQL Select "Order Id" From orders;
```

### Options

This rule has no options. Brackets are the one form this project takes a
position on; quoting every name instead would collide with what bracketed text
means outside a name.

---

## load-indent

Indent the field list of a `LOAD` statement one step deeper than the `LOAD`
keyword, and keep clause keywords aligned with `LOAD`.

### Rule Details

Once a `LOAD` is broken across multiple lines (by
[load-field-per-line](#load-field-per-line) and
[load-clause-newline](#load-clause-newline)), its body still needs a
convention for where each line begins horizontally. Without one, fields and
clauses drift between flush-left and various tab stops in the same script and
the visual shape of a LOAD stops carrying meaning. This rule pins down the
structural levels of the LOAD statement:

- Every **header line** — a prefix broken off its `Load` (`Left Join(X)`,
  `NoConcatenate`), the `Load` keyword itself, a `Distinct` pushed onto its own
  line — sits at `base`.
- Every line that **starts a new field** sits at `base + step`.
- Every line that **starts a clause** (`From`, `Resident`, `Where`,
  `Group`, `Order`, ...) sits at `base`.

`base` is the indent of the line that **opens the LOAD statement**, so a LOAD
that lives inside a `Sub` (or any other [block-indent](#block-indent)-managed
construct) inherits the surrounding indent automatically — fields land at
"Sub body + one step", header and clauses land at "Sub body".

The opening line itself belongs to [block-indent](#block-indent) and is never
reported here, only measured. Everything the statement spends on its own head
after that line is a header line: the base is taken from the opening line, so a
misindented `Load` is pulled back into place instead of dragging the field list
sideways with it.

```qlik
[MyTable]:
Left Join(X)    // opens the statement — block-indent, base 0
Load            // header line — base
Distinct        // header line — base
    Id          // field — base + step
Resident Z;     // clause — base
```

Only header lines that _begin_ at parenthesis depth zero count. A prefix whose
argument list is wrapped is a genuine continuation of an expression and stays
with [continuation-indent](#continuation-indent):

```qlik
[Tree]:
Hierarchy(NodeId, ParentId,
    NodeName)   // continuation-indent, one level
Load            // header line — base
    NodeId
From [lib://qvd/tree.qvd] (qvd);
```

The rule is deliberately narrow:

- It only checks tokens that are already the first non-whitespace token of
  their line. Field tokens that share a line with the previous token are left
  to [load-field-per-line](#load-field-per-line) to surface first.
- **Continuation lines are not enforced.** A multi-line `If(...)` field, a
  long `&`-concatenation chain, a wrapped `Where` condition — anything that
  is not itself a header, a new field or a new clause keeps whatever indent the
  author chose here; [continuation-indent](#continuation-indent) governs it
  separately.
- It says nothing about _where the header breaks_. `Left Join(X) Load Distinct`
  on one line and the same header spread over three lines are both accepted;
  the rule only fixes the horizontal position of whatever lines exist.
- A `*` field list is indented like any other, matching
  [load-field-per-line](#load-field-per-line), which breaks it onto its own
  line in the first place.

Like [block-indent](#block-indent), a header-, field- or clause-start line is
compared against the exact expected indent string, not just its width: a
right-width run of the wrong character (tabs under the space style, or a
tab/space mix) is still flagged, so `style` is enforced independently of any
other rule.

The autofix replaces the leading whitespace of each offending line with the
expected indent string (`step` repeated to the expected width). The indent
character and step width are governed by the same `style` / `size` options
as [block-indent](#block-indent), so the two rules format scripts
consistently.

Examples of **incorrect** code for this rule (default `style: 'space'`,
`size: 4`, shown with `·` for a space):

```qlik
[A]:
Load
Id
From X;

[B]:
Load
········Total
From X;

[C]:
Load
····Id
····From X;

// Header lines indented as if they were continuations.
[D]:
Left Join([E])
····Load
····Distinct
····Id
From X;
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
NoConcatenate Load Distinct
····OrderId,
····CustomerId,
····If(Region = 'EU', Amount * 1.2, Amount) as AmountEUR
From [lib://qvd/sales.qvd] (qvd)
Where Year >= 2020
Group By OrderId
Order By OrderId;

// LOAD nested in a Sub — base is the Sub-body indent.
Sub loadIt
····[Inner]:
····Load
········Id,
········Name
····From [lib://x.qvd] (qvd);
End Sub

// Multi-line field expression — continuation lines are unchecked.
[LongExpr]:
Load
····Id,
····Sum(Amount)
············& ' (' & Region & ')'
············as Label,
····Other
From [lib://x.qvd] (qvd);

// Header torn across lines — every header line sits at base, so the field
// list one step deeper still reads as subordinate to it.
[Torn]:
Left Join([M])
Load
Distinct
····Id
Resident [Src];

// Same, nested in a Sub — base is the Sub-body indent.
Sub mapIt
····Left Join([M]) IntervalMatch (Stichtag, PERNR)
····Load
········BEGDA,
········PERNR
····Resident [Src];
End Sub
```

A header, field or clause line may open with a comment. Indentation is then
measured and rewritten from the comment, so the comment keeps its place on the
line instead of being replaced by the indent.

A line whose leading characters belong to a construct opened further up — inline
data, a multi-line string, a block comment — is skipped: there is no indentation
on such a line, only content that happens to sit at the start of it.

### Options

| Option  | Type               | Default   | Range   | Description                              |
| :------ | :----------------- | :-------- | :------ | :--------------------------------------- |
| `size`  | `number`           | `4`       | `1`–`8` | Number of `style` units per indent step. |
| `style` | `'space' \| 'tab'` | `'space'` | —       | Character used for one indent step.      |

The semantics mirror [block-indent](#block-indent): with the default
`style: 'space'` the rule inserts ASCII spaces and `size` counts spaces per
step (the default is `4`); with `style: 'tab'` it inserts literal `\t` bytes
and `size` counts tabs per step (almost always `1`). Keep this rule's options
in sync with `block-indent` — a script formatted with a space-based
`block-indent` and a tab-based `load-indent` would produce mixed indentation
that no editor agrees on.

Example configuration (override both indent rules to tab-based indentation):

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'block-indent': ['warning', { style: 'tab', size: 1 }],
    'load-indent': ['warning', { style: 'tab', size: 1 }],
  },
});
```

With `{ style: 'tab', size: 1 }`, the following is **correct** (`→` marks a tab):

```qlik
[Sales]:
Load
→OrderId,
→CustomerId
From [lib://x.qvd] (qvd);
```

---

## max-line-length

Limit how long a single line of script may be.

### Rule Details

Long lines force horizontal scrolling, hide statement structure, and make diffs
harder to read. The rule walks the source line by line and flags every line
whose character count exceeds the configured maximum. CRLF and LF endings are
both counted the same way — only the visible characters of the line contribute
to the length.

The default of `120` was chosen because Qlik scripts have structurally long
constructs (`lib://...` data-connection paths, embedded SQL, function chains
like `Date(Timestamp#(...), '...')`) that make tighter defaults noisy on real
scripts. Teams that want a stricter limit can lower it via the `max` option.

There is no autofix: mechanically wrapping a Qlik line would risk cutting
string literals, SQL fragments, or data-connection paths and breaking syntax.

Examples of **incorrect** code for this rule (default `max: 120`):

```qlik
[Sales]:
Load
    Date(Timestamp#(OrderTimestamp, 'YYYY-MM-DDThh:mm:ss')) as OrderDate, CustomerName, ProductCategory, Region, Channel, Subtotal as RevenueLine
From [lib://Sales/orders.qvd] (qvd);
```

Examples of **correct** code for this rule (default `max: 120`):

```qlik
[Sales]:
Load
    Date(Timestamp#(OrderTimestamp, 'YYYY-MM-DDThh:mm:ss')) as OrderDate,
    CustomerName,
    ProductCategory,
    Region,
    Channel,
    Subtotal as RevenueLine
From [lib://Sales/orders.qvd] (qvd);
```

### Options

| Option | Type     | Default | Range       | Description                          |
| :----- | :------- | :------ | :---------- | :----------------------------------- |
| `max`  | `number` | `120`   | `20`–`1000` | Maximum allowed characters per line. |

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'max-line-length': ['warning', { max: 100 }],
  },
});
```

---

## multiline-call

Break the top-level arguments of a built-in function call apart once the line
it opens on exceeds the configured maximum length.

### Rule Details

Long nested expressions like
`If(condA, 'really long branch a', 'really long branch b')` are readable when
they fit on one line and unreadable as soon as they spill past the right
margin. Splitting each top-level argument onto its own line — with the
closing `)` realigned under the call's own indent — restores the visual
structure of the call and makes diffs of individual branches local instead of
shifting whole strings of arguments around.

The rule walks the token stream and inspects every built-in function call
(`If`, `Pick`, `Match`, `Alt`, `RangeSum`, ...). A call is flagged when **all**
of the following hold:

- The call **opens** on a line longer than `maxLineLength`.
- At least one of its top-level commas sits on that line — there is otherwise
  nothing on it to separate, and a single-argument call cannot be split at all.

The call does **not** have to close on the same line. Requiring that was the
rule's blind spot: in a nest like

```qlik
If(Match(Region, 'North'), 1,
    If(Match(Region, 'South'), 0, Region
    ))
```

the call that made the second line long is the inner `If`, which closes two
lines down. Passing over it left the innermost call that _did_ fit on one
line — the `Match` — as the only candidate, so the rule exploded an argument
that was never the problem and left the line barely shorter.

Only the outermost qualifying call on a line is flagged per pass. Nested calls
are reached on subsequent format passes once their parent has been broken, so
each level is handled in turn without overlapping fixes.

User-defined function calls (`MyFunc(a, b)`) and `Call myFunc(...)` syntax
are intentionally out of scope — only built-in functions are considered.

An assignment written without `Let` is skipped whole. Qlik accepts the short
form, but the statement is then a control statement, and one "must be contained
within a single script row and may be terminated either with a semicolon or
end-of-line" — so a call broken across lines inside it would leave a script the
Data Load Editor refuses. Written with `Let`, the same call is broken as usual.
The line is still reported by [max-line-length](#max-line-length); there is
simply nothing this rule can safely do about it.

```qlik
// Skipped: dropping Let binds the statement to this one row.
vCategory = If(vYear >= 2025 and vMonth >= 6, 'late 2025 or later', 'before mid-2025');
```

The same goes for every clause of a control statement — the row of an `If`,
`ElseIf`, `For`, `For Each`, `Do`, `Loop`, `Switch`, `Case`, `Sub`, `Call` or
`Exit`. Qlik ends each clause "with either a semicolon or end-of-line", so it
"must not cross a line boundary"
([If..then](https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/ScriptControlStatements/If.htm),
[Script control statements](https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/ScriptControlStatements/script-control-statements.htm)).
Calls on such a row are left whole, however long the row.

```qlik
// Skipped: breaking FieldNumber apart would split the If clause across rows.
If NoOfRows('$(vTable)') > 0 and FieldNumber('$(vField)', '$(vTable)') > 0 Then
```

That includes an `If` whose condition is parenthesised, `If (x > 0) Then`.

The autofix puts each argument that _opens on the over-long line_ on a line of
its own. A call that also closes there is separated whole, its closing `)`
moved onto its own line as well; one that reaches further down keeps everything
past its last comma on that line exactly where it stands, already-broken tail
included. It writes no indentation of its own:
the lines it creates are continuation lines, and
[continuation-indent](#continuation-indent) indents them on the next format
pass — one step deeper for the arguments, back under the call for the closing
paren. The breaks it inserts match the source's dominant line ending — `\r\n`
if the file contains any CRLF, otherwise `\n`. Anything after the closing paren
on the original line (e.g. `As Field`, an operator, a semicolon) is preserved
verbatim.

Examples of **incorrect** code for this rule (with `maxLineLength: 80`):

```qlik
LET vCategory = If(vYear >= 2025 and vMonth >= 6, 'late 2025 or later', 'before mid-2025');
LET vTotal = RangeSum(vSalesA, vSalesB, vSalesC, vSalesD, vSalesE, vSalesF, vSalesG);
```

Examples of **correct** code for this rule:

```qlik
LET vCategory = If(
    vYear >= 2025 and vMonth >= 6,
    'late 2025 or later',
    'before mid-2025'
);

// The nested call is broken at its own arguments; the Match inside one of
// them fits and is left whole.
LET vFlag = If(vYear = 2025,
    If(
        Match(vRegionName, 'North', 'South'),
        'in scope',
        'out of scope'
    ));

LET vSimple = If(vYear = 2025, 'this year', 'other');
LET vTotal = Sum(vRevenue);
```

### Options

| Option          | Type     | Default | Range       | Description                                            |
| :-------------- | :------- | :------ | :---------- | :----------------------------------------------------- |
| `maxLineLength` | `number` | `120`   | `20`–`1000` | Threshold above which a call's line must be broken up. |

The rule has no indentation options. It decides _where_ the call is broken and
emits bare newlines; [continuation-indent](#continuation-indent) owns the
indentation of the lines that appear, exactly as
[load-clause-newline](#load-clause-newline) and
[load-field-per-line](#load-field-per-line) leave theirs to
[load-indent](#load-indent). Configure the indent width and character once, on
the indent rules, and this rule follows automatically.

Run without `continuation-indent` and the broken-out arguments are left flush
left — the break is still correct, just not indented by anyone.

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'multiline-call': ['warning', { maxLineLength: 100 }],
  },
});
```

---

## multiline-comment-block

Require a comment spanning more than one line to be a single block comment.

### Rule Details

A remark that runs over several lines can be written two ways: as a run of `//`
lines, or as one `/* … */` block. Both are valid Qlik, and a script that uses
both reads as though the choice meant something. It does not, so this rule
settles it: `//` is the one-line form, `/* … */` is the multi-line form.

Two or more comment lines directly below one another, with nothing else on any
of them, are one remark and become one block. A single `//` line is untouched,
and so is a `//` comment that trails code — neither is a multi-line remark. A
blank line, a line of script, or a comment line that may not be folded (see
below) ends a run, so two paragraphs separated by a blank line become two
blocks rather than one.

The autofix keeps every line's text and drops the markers, drawing the ` *`
rail from the indentation the run opens at. The individual `//` lines' own
indentation does not survive — the run gets the first line's.

**A block comment directly above or below such a run joins it.** A `//` line
glued to a `/* … */` block is still one remark in two syntaxes, so the block's
lines are folded in with the rest; blank lines inside the block stay, the
padding at its edges does not. This also means a script reaches the same block
however its comments got there — whether a run was folded before or after the
line beside it became a line comment. Two blocks beside each other with no `//`
line among them are left as they are, and so are a banner of asterisks
(`/*****/`) and a block that shares its line with code.

Two kinds of line may not go inside a block. Such a line steps out of the run
instead of stopping it from being folded: it ends the run where it sits, the
prose above and below it folds as usual, and the line itself stays a `//` line.

- **Disable directives.** `// qlinter-disable-next-line` is read off the raw
  line it sits on. Inside a block it would still read as prose to a person and
  as nothing at all to the runner, silently dropping the suppression. The lines
  explaining why a directive is there are ordinary prose and do fold; the
  directive stays put, directly above the line it suppresses.
- **Lines whose prose carries a block-comment marker.** Qlik documents that a
  section between `/*` and `*/` is a comment, and says nothing about what a
  further marker inside one does or where such a comment then ends. Putting
  such a line into a block would rest on an answer the reference does not give.

A run holding any line that opens with a third slash is left whole rather than
folded around:

- **Decorative banners.** A line whose body is nothing but further slashes
  (`////////////////`) is a section divider marking a section header, and the
  rails and the text between them are one unit. Folding the text would leave a
  block comment sandwiched between two rails, which is not a shape anyone writes
  by hand.
- **Section markers.** Tools that store a script as a text file write
  `///$tab Main` where each script section begins. The Qlik reference does not
  describe that format, so nothing here reads meaning into it — but folded into
  a block comment, the line would no longer be one, and whatever reads the file
  back would find one section fewer. The same goes for any other `///` line.

Examples of **incorrect** code for this rule:

```qlik
// Builds the calendar every chart filters on.
// The window is the current year and the two before it.
SET vFirstYear = 2024;

// Wrong_Case is spelled this way by the source system.
// Renaming it here would break the mapping downstream.
// qlinter-disable-next-line variable-case
SET Wrong_Case = 1;
```

Examples of **correct** code for this rule:

```qlik
/*
 * Builds the calendar every chart filters on.
 * The window is the current year and the two before it.
 */
SET vFirstYear = 2024;

/*
 * Wrong_Case is spelled this way by the source system.
 * Renaming it here would break the mapping downstream.
 */
// qlinter-disable-next-line variable-case
SET Wrong_Case = 1;

// A single line on its own stays a line comment.
SET vLastYear = 2026; // and so does one sitting after code

////////////////////////////////////////
// Calendar
////////////////////////////////////////
```

### Options

This rule has no options. Which of the two forms a multi-line comment takes is
the question the rule exists to answer, and answering it twice would leave the
inconsistency it was written to remove. `severity: 'off'` remains the way out.

---

## no-blank-line-in-statement

Disallow a blank line inside a single statement.

### Rule Details

A statement is one thought, and a blank line in the middle of it reads as a
break between two. A LOAD split across a dozen lines already relies on the
reader taking the whole run as one unit; a gap in the field list, or one between
the last field and its `From`, undoes exactly that. This rule keeps every
statement a solid block.

The statement is taken from the line that opens it through the line that closes
it, which means a table label and the `Load` under it count as one statement,
as does a prefix (`Concatenate(...)`, `Left Join(...)`) and the `Load` it
modifies. A blank line between those is a break inside a statement, not between
two.

**A blank line the statement carries is not a blank line the author chose.**
Inline data, a block comment, and a string literal running across a line break
all lex as a single token whose interior is not Qlik syntax, and the rule skips
every line inside one. Blanking out a row of `Inline` data would change what the
script loads.

Comment-only lines are not blank and are left alone: a comment annotating one
field of a long field list belongs where it is.

Runs of several blank lines are reported once, and the autofix removes the whole
run. Gaps _between_ statements are a different question and belong to
[no-multiple-empty-lines](#no-multiple-empty-lines),
[blank-line-before-table](#blank-line-before-table) and
[padded-blocks](#padded-blocks).

Examples of **incorrect** code for this rule:

```qlik
[Sales]:
Load
    OrderId,

    Amount

From [lib://qvd/sales.qvd] (qvd);
```

Examples of **correct** code for this rule:

```qlik
[Sales]:
Load
    OrderId,
    // The amount is already net.
    Amount
From [lib://qvd/sales.qvd] (qvd);

[Regions]:
Load * Inline [
RegionId, RegionName
1, North

2, South
];
```

### Options

This rule has no options.

---

## no-empty-statement

Disallow a `;` that ends an empty statement.

### Rule Details

A `;` ends the statement before it. One that opens the script, or follows
another `;` with nothing but whitespace and comments in between, ends a
statement that says nothing — usually what is left over after the statement in
front of it was deleted or commented out. The autofix removes it, together with
its line when it stood alone there, or with the blanks separating it from the
code before it.

Only a `;` the lexer reads as a terminator counts. One inside a string, a quoted
or bracketed name, a `Set` value, inline data or a comment is part of that text
and never reaches this rule — `';;' as Separator` in a `Load` is a field.

**After a SQL command or a `Trace` message, the `;` is reported but not
removed.** Both run up to the first `;`, and whether Qlik reads a `;` inside
quotes there as their end has not been measured. If it does not,
`SQL SELECT ';;' FROM t;` is one command, and what looks like an empty statement
after its end is part of the query. The same holds for every `;` that follows in
a row. A `Rem` ends at the next `;` by definition, so the fix applies after one.

Examples of **incorrect** code for this rule:

```qlik
;
Let vYear = 2026;
;

Drop Table Src;;
```

Examples of **correct** code for this rule:

```qlik
Let vYear = 2026;

Load
    ';;' as Separator
Resident Src;
```

### Options

This rule has no options.

---

## no-error-mode-zero

Disallow setting `ErrorMode` to anything but 1 or 2.

### Rule Details

With `ErrorMode` at `0`, Qlik skips a statement that fails and carries on with
the next one. The reload still ends as a success, so a source that stopped
delivering — a broken connection, a missing file — goes unnoticed while the app
keeps serving the data of the last good reload. `1`, the default, halts the
script; `2` fails it at once without prompting.

Every assignment of `0` is reported, also one that a later `Set ErrorMode = 1`
undoes: whether the statements in between check `ScriptError` is not something
a linter can tell, and a reset at the very end of the script protects nothing.
Where skipping a failure is intended, say so in the script with
`// qlinter-disable-next-line no-error-mode-zero` above the assignment. The
directive then documents the decision for the next reader and the next review.

A value other than a plain `1` or `2` — a dollar-sign expansion, an
expression, a quoted `'0'` — is reported as well, because it may come out as
`0` when the script runs. The rule offers no autofix: only the author knows
whether the reload should stop there.

The rule looks at `Set`, at `Let` and at an assignment written without either
keyword, and matches the name in any case. The Qlik reference calls variable
names case sensitive, but does not say whether that holds for `ErrorMode`, and
an `errormode = 0` that Qlik does honour is exactly the failure this rule is
for. A comparison such as `If ErrorMode = 0 Then`
reads the setting and is not reported.

**Not seen:** an assignment in a file pulled in with `$(Include=…)`, or one
made by `Call`ing a subroutine, is outside the file being linted.

Examples of **incorrect** code for this rule:

```qlik
Set ErrorMode = 0;

[Orders]:
Load * From [lib://SAP/orders.qvd] (qvd);

Set ErrorMode = 1;
Let ErrorMode = $(vMode);
```

Examples of **correct** code for this rule:

```qlik
Set ErrorMode = 1;

// qlinter-disable-next-line no-error-mode-zero
Set ErrorMode = 0;
[Optional]:
Load * From [lib://Files/optional.qvd] (qvd);
Set ErrorMode = 1;

If ScriptErrorCount > 0 Then
    Trace Optional source missing;
End If
```

### Options

This rule has no options.

---

## no-leading-blank-lines

Disallow blank lines above the first line of content.

### Rule Details

A script starts at its first statement, not after a run of empty rows. Leading
blank lines carry nothing, cost a screenful at the top of every file, and show
up in a diff the first time anyone tidies them. This rule is the counterpart at
the top of the file to [eol-last](#eol-last) at the bottom.

It owns only the run above the first line that holds something. A comment
counts as content, so a blank line above a file header comment is flagged while
the comment itself stays put. Whitespace-only lines count as blank.

A file with no content at all — empty, or nothing but blank lines — is left
alone. There is nothing for the blank lines to be leading, and deleting the
entire file is not a formatting decision.

Everything below the first content line belongs to another rule; see
[no-multiple-empty-lines](#no-multiple-empty-lines) for the general limit.

The autofix deletes the leading run.

Examples of **incorrect** code for this rule:

```qlik

[Sales]:
Load
    OrderId
From [lib://qvd/sales.qvd] (qvd);
```

Examples of **correct** code for this rule:

```qlik
// The first line of the file holds content.

[Sales]:
Load
    OrderId
From [lib://qvd/sales.qvd] (qvd);
```

### Options

This rule has no options.

---

## no-legacy-path-variables

Disallow the legacy QlikView-era path system variables (`CD`, `Floppy`,
`QvPath`, `QvRoot`, `QvWorkPath`, `QvWorkRoot`, `WinPath`, `WinRoot`).

### Rule Details

These variables come from the QlikView era, when scripts referenced files
directly via local operating-system paths. The Qlik Sense documentation still
lists them on the system variables reference page, but Qlik Sense executes
scripts server-side and resolves file access through `lib://` data connections.
The legacy variables are tied to concepts that no longer apply (local floppy
and CD drives, an installed QlikView client, a Windows-shaped working
directory) and their appearance is almost always a sign of code copied
verbatim from a QlikView script.

The rule does not offer an autofix because there is no mechanical replacement —
the script needs a real data connection, which is a configuration decision
outside the source file.

Examples of **incorrect** code for this rule:

```qlik
LET vRoot = QvRoot;

[Files]:
Load
    WinPath as Path
AutoGenerate 1;
```

Examples of **correct** code for this rule:

```qlik
LET vRoot = 'lib://MyDataLake/';

[Files]:
Load
    '$(vRoot)' as Path
AutoGenerate 1;
```

### Options

This rule has no options.

---

## no-multiple-empty-lines

Limit how many consecutive empty lines may appear in the script.

### Rule Details

Consecutive blank lines break the visual flow of a script and inflate diffs
without conveying information. Most scripts use a single blank line to separate
related blocks; runs of two or more blanks are usually leftover artifacts from
copy-and-paste or block deletions. The rule walks the source line by line,
tracks runs of empty (whitespace-only) lines, and flags any run that exceeds
the configured maximum.

A line counts as empty when it contains nothing but whitespace. Comment-only
lines are **not** considered empty — a `// section break` between two single
blank lines does not fuse them into one over-long run. CRLF and LF line
endings are treated identically; the autofix preserves whichever ending the
source uses.

A blank line that a token carries is not counted and never trimmed. The lexer
keeps a construct whose interior is not Qlik expression syntax as a single
opaque token — inline data, a block comment, a string literal running over a
line break — and a run inside one of those is content the script loads rather
than spacing anyone chose. Trimming it would change the loaded value.

The autofix collapses each over-long run down to the configured maximum by
deleting the excess line terminators.

Examples of **incorrect** code for this rule (default `max: 1`):

```qlik
SET vYear = 2026;



SET vMonth = 6;


SET vDay = 1;
```

Examples of **correct** code for this rule (default `max: 1`):

```qlik
SET vYear = 2026;

SET vMonth = 6;

// section break
SET vDay = 1;
```

### Options

| Option | Type     | Default | Range    | Description                              |
| :----- | :------- | :------ | :------- | :--------------------------------------- |
| `max`  | `number` | `1`     | `0`–`10` | Maximum allowed consecutive empty lines. |

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'no-multiple-empty-lines': ['warning', { max: 2 }],
  },
});
```

With `max: 2`, the following is **correct**:

```qlik
SET vYear = 2026;


SET vMonth = 6;
```

---

## no-rem

Write a remark as a `//` comment instead of a `Rem` statement.

### Rule Details

Qlik offers three ways to comment a script: `//` to the end of the line,
`/* … */` around any stretch, and the `Rem` statement, whose remark runs from the
keyword to the next `;`
([Rem](https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/ScriptRegularStatements/Rem.htm)).
`Rem` is current and fully supported, but it is the odd one out: it reads like a
statement, ends at a semicolon a reader can easily miss, and is handled by none
of the comment rules. Writing every remark as a comment keeps one way of saying
one thing.

The autofix writes the remark as a line comment and drops the `;` that ended it.
A remark over several lines becomes one `//` line per line, at the indent the
`Rem` stood at. Several remarks in a row become several line comments, which
[multiline-comment-block](#multiline-comment-block) then folds into one block —
so a stack of `REM` lines ends up as a single `/* … */` after a format pass.

A remark is flagged but **not rewritten** where the rewrite would change more
than the syntax:

- **It holds a dollar-sign expansion** (`$(…)`). The reference does not say
  whether Qlik expands one inside a remark, nor inside a line comment, so
  moving it from one to the other could change what runs.
- **It would become a disable directive.** `Rem qlinter-disable-next-line …` is
  prose to qlinter; as `// qlinter-disable-next-line …` it would start
  suppressing findings nobody asked to suppress.
- **Something follows its `;` on the same line.** A line comment would swallow
  it. Once that statement stands on a line of its own, the remark is rewritten.
- **It shares its line with the statement before it** (`Exit Script; REM why;`).
  [one-statement-per-line](#one-statement-per-line) moves it onto a line of its
  own first, and the rewrite follows there. Waiting for that keeps a single way
  to the result, whatever order the rules are configured in.

A `Rem` where no statement begins is not a remark at all, and is not flagged:
`Rem` is a statement, so in `LOAD a, REM, b RESIDENT MyTable;` the word is a
field name. Rewriting it would comment out the rest of the `Load`.

Examples of **incorrect** code for this rule:

```qlik
REM Default configuration for the calendar;
Let vYear = 2026;

REM Quarters are numbered from the start of the fiscal year;
REM which begins in April;
Let vFirstMonth = 4;
```

Examples of **correct** code for this rule:

```qlik
// Default configuration for the calendar
Let vYear = 2026;

/*
 * Quarters are numbered from the start of the fiscal year
 * which begins in April
 */
Let vFirstMonth = 4;
```

---

## one-statement-per-line

Require each statement to start on its own line.

### Rule Details

Qlik allows multiple statements to be packed onto a single physical line by
separating them with semicolons (`SET vYear = 2026; LET vMonth = 6;`). The
syntax is legal, but every extra statement on a line hides from a scan-read of
the script and complicates diffs — a one-character change can rewrite the
meaning of half the line.

The rule walks the token stream and flags any token that shares a line with
the semicolon immediately preceding it. Multi-line `LOAD` bodies are not
affected because their field separators are commas, not semicolons. Trailing
comments after a semicolon are also not affected, because the lexer routes
comment tokens to a separate group — only real code on the same line triggers
a finding.

Implicit terminators like `End Sub`, `Next`, and `Loop` end a statement only
across a line break; on the same line Qlik itself rejects a chained statement
unless an explicit semicolon is added, so they collapse to the same
semicolon-based check.

The autofix replaces the gap between the semicolon and the next token with a
single newline, so `SET x = 1;  SET y = 2;` becomes
`SET x = 1;\nSET y = 2;`. Any indentation of the new line is left to a
dedicated indent rule.

Examples of **incorrect** code for this rule:

```qlik
SET vYear = 2026; LET vMonth = 6;

[TableA]:
Load
    Field1,
    Field2
Resident [Source]; SET vDone = 1;
```

Examples of **correct** code for this rule:

```qlik
SET vYear = 2026;
LET vMonth = 6; // trailing comments are fine

[TableA]:
Load
    Field1,
    Field2
Resident [Source];

Sub greet
    Trace hello;
End Sub
SET vDone = 1;
```

The autofix replaces the whitespace between the terminator and the statement
after it, and nothing else. The run is consumed backwards from that statement,
so whatever else sits in the gap stays where it is — a comment, or a character
the lexer could not read in a script that is already broken elsewhere. Where the
gap holds nothing but such content, the fix reduces to a line break inserted
ahead of the statement.

### Options

| Option       | Type                       | Default  | Description                                         |
| :----------- | :------------------------- | :------- | :-------------------------------------------------- |
| `lineEnding` | `'auto' \| 'lf' \| 'crlf'` | `'auto'` | Line ending the autofix inserts between statements. |

- `'auto'` — match the source: `'\r\n'` if the source contains any CRLF, `'\n'` otherwise.
- `'lf'` — always insert `'\n'`.
- `'crlf'` — always insert `'\r\n'`.

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'one-statement-per-line': ['warning', { lineEnding: 'crlf' }],
  },
});
```

---

## operator-spacing

Require exactly one space on both sides of a binary operator.

### Rule Details

Operators packed tight against their operands (`vX=1`, `'a'&vName`, `Amount>0`)
read as one run of characters and hide the structure of an expression. A single
space on each side of the operator restores that structure, keeps assignments
and comparisons visually uniform, and removes the temptation to hand-align
runs of spaces that bloat diffs.

The rule walks the token stream and enforces exactly one space around a fixed
set of **unambiguously binary** operators:

- assignment / equality: `=`
- relational: `<`, `>`, `<=`, `>=`, `<>`
- string concatenation: `&`

The multi-character relational operators (`<=`, `>=`, `<>`) are treated as a
single unit — spacing is enforced around the whole operator, never between its
two characters.

Two boundaries are deliberately left alone, because there the layout belongs to
another concern:

- An operator whose side sits against a **line boundary** — leading
  indentation, or an operator that ends its line for a wrapped expression
  (`'Prefix: '\n    & Region`) — is not flagged on that side. Multi-line
  `&`-chains and wrapped conditions keep whatever indent the author chose;
  that is the domain of [block-indent](#block-indent) and
  [load-indent](#load-indent).
- The leading `=` of a `$(= …)` dollar-sign expansion is an evaluation marker,
  not a binary operator, and is left untouched.
- The `=` of an `$(Include=…)` / `$(Must_Include=…)` expansion belongs to a fixed
  form that Qlik matches literally. Qlik's documentation is explicit that no
  space may appear on either side of it, so a space there is a syntax error in
  the Data Load Editor rather than a style choice. The whole expansion is
  tokenized as one unit and never touched.
- The gap between an operator and a `;` right after it belongs to the
  terminator, and [semicolon-space](#semicolon-space) keeps it empty. An empty
  `Let vX =;` — the form that clears a variable — therefore stays as it is.
- The `=` of a `Set` is spaced like any other: the spaces at the edges of a
  `Set` value are not part of it (see
  [Text no rule touches](#text-no-rule-touches)).

Arithmetic operators (`+`, `-`, `*`, `/`) are intentionally **out of scope**.
`+` and `-` are ambiguously unary (`LET x = -1`), and `*` doubles as the
`Load *` wildcard — a mechanical space around any of them could change what the
script means. They are left for the author to space by hand.

The autofix replaces the whitespace on each offending side with a single space,
so `vX=1`, `vX =1`, and `vX  =  1` all converge on `vX = 1` in one format pass.

Examples of **incorrect** code for this rule:

```qlik
LET vYear=2026;
SET vStart= 2025;
LET vFlag = If(vYear>=2025, 'new', 'old');
LET vLabel = 'Year: '&vYear;
LET vGap = vYear  &  ' end';
```

Examples of **correct** code for this rule:

```qlik
LET vYear = 2026;
SET vStart = 2025;
LET vFlag = If(vYear >= 2025, 'new', 'old');
LET vLabel = 'Year: ' & vYear;
LET vEval = $(=Max(OrderDate));

// An include expansion is a fixed form; its "=" is never spaced.
$(Must_Include=[lib://DataFiles/helpers.qvs]);

// Arithmetic and the Load wildcard are not enforced.
LET vSum = 1+2;
LET vNeg = -1;

[Sales]:
Load *
Resident [Raw];

// A wrapped concatenation keeps its multi-line layout.
[Labelled]:
Load
    'Prefix: '
        & Region
        as Label
Resident [Raw];
```

### Options

This rule has no options. "Exactly one space around a binary operator" is the
universally expected convention; offering toggles for tight or aligned operators
would defeat the purpose of an opinionated linter.

---

## padded-blocks

Pad the inside edges of a block with a blank line.

### Rule Details

The right number of blank lines is not the same everywhere in a script, and a
block's inside edges are one of the places where it is fixed rather than left to
the author. This rule owns those two gaps: the one between a block header and
the first line of its body, and the one between the last line of the body and
the closing keyword.

`Sub`, `If`, `For`, `Do` and `Switch` open a body; `End Sub`, `EndIf`, `Next`,
`Loop` and `EndSwitch` close one. `Else`, `ElseIf`, `Case` and `Default` do
both: they end the body above them and start the one below, so both of their
gaps are edges.

**A block with no body is never padded.** Where an opening edge and a closing
edge are the same gap there is nothing between them to set off — an empty
`Sub`, an empty `Then` branch, a `Switch` header meeting its first `Case`, or
one `Case` following another. The rule leaves all of these alone under either
setting.

Under `always` the requirement is **at least one** blank line, not exactly one.
How many blank lines may run consecutively is a different question and belongs
to [no-multiple-empty-lines](#no-multiple-empty-lines); requiring an exact count
here would have the two rewriting each other.

A comment counts as body. The blank line therefore goes _above_ a comment that
opens the body and _below_ one that closes it, which makes the two settings
exact inverses of each other.

The rule claims only those two gaps. The blank line _above_ a block header sits
outside the block and is not its business, and neither are blank lines in the
middle of a body.

Examples of **incorrect** code for this rule (default `padding: 'always'`):

```qlik
Sub LoadSales
    [Sales]:
    Load
        OrderId
    Resident [Src];
End Sub
```

Examples of **correct** code for this rule (default `padding: 'always'`):

```qlik
Sub LoadSales

    [Sales]:
    Load
        OrderId
    Resident [Src];

End Sub

Sub LoadArchive
End Sub
```

### Options

| Option    | Type                  | Default    | Range | Description                                     |
| :-------- | :-------------------- | :--------- | :---- | :---------------------------------------------- |
| `padding` | `'always' \| 'never'` | `'always'` | —     | Whether a block body is set off by blank lines. |

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'padded-blocks': ['warning', { padding: 'never' }],
  },
});
```

With `padding: 'never'`, the following is **correct**:

```qlik
Sub LoadSales
    [Sales]:
    Load
        OrderId
    Resident [Src];
End Sub
```

---

## paren-spacing

Disallow the space between a built-in function and its opening parenthesis and
any padding immediately inside parentheses, and require exactly one space
between a closing parenthesis and the word after it.

### Rule Details

Parentheses carry structure in a Qlik expression, and inconsistent spacing
around them blurs it. A call written `Sum (Amount)` reads as if `Sum` and
`(Amount)` were two separate things; padding like `If( x, y )` pushes the
arguments away from the parens that bound them and invites hand-alignment that
bloats diffs. The rule pins every side down:

- **Function calls.** A built-in function name sits flush against its opening
  paren — `Sum(x)`, never `Sum (x)`. Only built-in functions are considered
  (the same scope as [multiline-call](#multiline-call)); the space between a
  **keyword** and a grouping paren (`Where (x > 0)`, `Not (a and b)`) is left
  alone, because gluing a keyword to a paren reads worse, not better.
- **Inner padding.** No space directly after `(` or directly before `)`, so
  `( x )` becomes `(x)` and `Rand( )` becomes `Rand()`. This applies to every
  paren, grouping ones included.
- **After a closing paren.** Exactly one space between `)` and the word that
  follows it, so `Sum(Amount)      as Total` becomes `Sum(Amount) as Total`. A
  run of spaces or tabs there is almost always a hand-aligned alias column, and
  it is the one side of a paren no rule used to claim — `Amount     as Total`
  was collapsed by [word-spacing](#word-spacing) while `Sum(Amount)     as Total`
  survived a format pass untouched.

Only a **word** counts as the thing after `)`. A closing paren followed by `,`,
`;`, `=` or an operator keeps its gap, because that gap belongs to
[comma-space](#comma-space), [semicolon-space](#semicolon-space) or
[operator-spacing](#operator-spacing).

The rule only ever rewrites a gap that is **pure spaces or tabs**, and only one
that already exists. Three situations are therefore left untouched by design:

- A gap that spans a **line break** — the broken-out argument list produced by
  [multiline-call](#multiline-call), where `(` ends its line and `)` starts its
  own — keeps its layout; that is owned by the indent rules.
- A gap that contains a **comment** (`Sum /* note */ (x)`, `Sum(x) /* note */ as y`)
  is not collapsed, so the comment survives.
- An **empty** gap stays empty, on every side. A dollar-sign expansion is
  spliced into the script as text, so a `)` closing one can sit in the middle of
  a name: `$(vPrefix)Sales` is a single field, and a space inserted there would
  split it into two tokens. The rule narrows a gap, it never opens one — see
  [Dollar-sign expansion using a variable](https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/Variables/dollar-sign-expansion-using-variable.htm).

The autofix deletes the offending whitespace, or collapses it to a single space
where one is required. `Sum ( x )` converges on `Sum(x)` in one format pass.

Examples of **incorrect** code for this rule:

```qlik
LET vTotal = Sum (Amount);
LET vSign = If( Amount > 0, 'pos', 'neg' );
LET vEmpty = Rand( );

[Sales]:
Load
    Sum(Amount)          as Total,
    Count(Amount)        as Rows
Resident [Raw]
Where ( Amount > 0 );
```

Examples of **correct** code for this rule:

```qlik
LET vTotal = Sum(Amount);
LET vSign = If(Amount > 0, 'pos', 'neg');
LET vEmpty = Rand();
LET vEval = $(=Max(OrderDate));

// A keyword keeps its space before a grouping paren.
[Sales]:
Load
    Sum(Amount) as Total,
    // A dollar-sign expansion glued to a name stays glued.
    $(vPrefix)Sales as Prefixed
Resident [Raw]
Where (Amount > 0);

// A broken-out call keeps its multi-line layout.
LET vRange = RangeSum(
    1,
    2
);
```

### Options

This rule has no options. The no-call-space / no-padding / one-space-after
convention is intentionally fixed — making it configurable would defeat the
point of an opinionated linter.

---

## trailing-whitespace

Disallow spaces or tabs at the end of a line.

### Rule Details

Trailing whitespace is invisible in most editors but shows up as noise in
diffs and version-control blame: editing the visible content of a line that
already carried trailing spaces produces a multi-character diff for what reads
as a single-character change. It also bloats whitespace-only lines into
"non-empty blank" lines that are harder to reason about. The rule walks the
source line by line and flags every line whose final character is a space or
tab.

CRLF and LF line endings are both recognised and preserved by the autofix —
only the whitespace immediately before the terminator is removed. Whitespace
on a line without a trailing newline (e.g. the very last line of a file) is
handled the same way.

The autofix strips the trailing whitespace from each offending line. This
composes cleanly with [no-multiple-empty-lines](#no-multiple-empty-lines):
whitespace-only lines first become truly empty under `trailing-whitespace`,
and the subsequent format pass collapses any over-long blank runs.

Examples of **incorrect** code for this rule (`·` marks a space, `→` marks a tab):

```qlik
SET vYear = 2026;···
SET vMonth = 6;→
SET vDay = 1;·→·
LET vHour = 12;
```

Examples of **correct** code for this rule:

```qlik
SET vYear = 2026;
SET vMonth = 6;
SET vDay = 1;
LET vHour = 12;
```

Whitespace inside a construct the lexer keeps as a single token is not trailing
whitespace. Inline data, a multi-line string literal and a block comment all
carry their own line endings, and the spaces before those endings are content the
script loads rather than layout. Lines ending inside such a construct are
skipped, the line it opens on included. Whitespace past its end is flagged as
usual.

### Options

This rule has no options. The no-trailing-whitespace convention is
intentionally fixed — making it configurable would invite every project to
redefine "well-formatted line", which defeats the point of an opinionated
linter.

---

## variable-case

Enforce a consistent casing style for user-defined variables.

### Rule Details

In Qlik script, user-defined variables can only be introduced through a `SET` or
`LET` statement. Without a convention, the same script ends up mixing styles
(`vMaxDate`, `max_date`, `MaxDate`), which makes it harder to tell variable
references apart from fields, table names, or built-in identifiers.

The rule checks the identifier that follows each `SET` / `LET` keyword and flags
it when it does not match the configured style. Qlik system variables (such as
`DateFormat`, `ThousandSep`, `ErrorMode`) are recognised by the lexer as a
distinct token type and are intentionally excluded — their names are fixed by
the platform and are covered by other rules.

There is no autofix: converting between casing styles requires knowing where
the word boundaries are (`maxdate` could become `maxDate`, `MaxDate`, or
`max_date`), and guessing them mechanically would produce wrong names.

Examples of **incorrect** code for this rule (default `style: 'camel'`):

```qlik
SET BadName = 'first';
LET other_var = 1;
```

Examples of **correct** code for this rule (default `style: 'camel'`):

```qlik
SET vYear = 2026;
LET vMaxDate = Today();
Set someValue = 'ok';

// system variables stay untouched regardless of style
Let DateFormat = 'YYYY-MM-DD';
```

### Options

| Option  | Type                                             | Default   | Description                                 |
| :------ | :----------------------------------------------- | :-------- | :------------------------------------------ |
| `style` | `'camel' \| 'pascal' \| 'snake' \| 'upperSnake'` | `'camel'` | Casing required for user-defined variables. |

- `'camel'` — `myVariable`, `vYear`, `someValue`.
- `'pascal'` — `MyVariable`, `VYear`, `SomeValue`.
- `'snake'` — `my_variable`, `v_year`, `some_value`.
- `'upperSnake'` — `MY_VARIABLE`, `V_YEAR`, `SOME_VALUE`.

Example configuration:

```ts
import { lint } from '@qlinter/core';

lint(source, {
  rules: {
    'variable-case': ['warning', { style: 'snake' }],
  },
});
```

With `style: 'snake'`, the following is **correct**:

```qlik
SET max_date = Today();
LET row_count = NoOfRows('Sales');
```

---

## variable-charset

Restrict user-defined variables to a safe identifier charset.

### Rule Details

Qlik's tokenizer accepts almost anything as a variable name — leading `$`/`#`/`@`,
trailing dots, consecutive dots, non-ASCII letters, and other characters that
would be rejected by virtually every other language. Names like `v$Path`,
`vFoo.`, or `vÖÄÜ` parse without an error but read poorly, break grep,
trip up surrounding tooling, and turn into a different variable on every typo.

The rule checks the identifier that follows each `SET` / `LET` keyword and flags
it when it falls outside an opinionated, conservative charset:

- The name consists of one or more segments separated by dots (for the common
  Qlik namespacing convention like `vL.LocalVar` or `vG.Sys.Path`).
- Each segment must start with an ASCII letter or underscore and may then
  contain ASCII letters, digits, and underscores.

Consequences of that pattern: leading dot, trailing dot, consecutive dots,
segments starting with a digit, and any character outside `[A-Za-z0-9_.]` are
all rejected. Qlik system variables (such as `DateFormat`, `ThousandSep`,
`ErrorMode`) are recognised by the lexer as a distinct token type and are
intentionally excluded — their names are fixed by the platform.

There is no autofix: there is no mechanical way to rewrite `v$Path` or
`vÖÄÜ` into a sensible replacement without changing meaning.

This rule is complementary to [variable-case](#variable-case): casing and
charset are independent concerns. `vFüßBär` is valid camelCase, but its
characters are still outside the safe charset.

Examples of **incorrect** code for this rule:

```qlik
SET vFoo. = 1;
LET vL..Bar = 2;
Set v$Path = 'x';
Let vÖÄÜ = 'y';
```

Examples of **correct** code for this rule:

```qlik
SET vYear = 2026;
LET _privateVar = 1;
Set vL.MyVar = 'ok';
Let vG.Sys.Path = 'y';

// system variables stay untouched
SET DateFormat = 'YYYY-MM-DD';
```

### Options

This rule has no options. The charset is intentionally fixed — making it
configurable would invite every project to redefine "valid identifier", which
defeats the point of an opinionated linter.

---

---

## word-spacing

Require exactly one space between two adjacent words.

### Rule Details

`Let    vY` and `Load  Distinct` read as though the extra room meant something.
This rule narrows every such gap to a single space.

A **word** is anything that is not punctuation: a keyword, a name in any of its
delimited forms, a literal. That boundary is what keeps the rule off gaps other
rules already own — the space around a comma belongs to
[comma-space](#comma-space), around a binary operator to
[operator-spacing](#operator-spacing), around a call's parentheses to
[paren-spacing](#paren-spacing), and before a terminator to
[semicolon-space](#semicolon-space).

**The arithmetic characters `+ - * /` stay outside this rule as well**, and that
is a decision rather than an oversight. `operator-spacing` declines them because
the same character is unary in `= -1`, binary in `a - b`, and the field wildcard
in `Load *`, and the tokenizer cannot tell those apart. Taking the gaps over
here would quietly undo that.

**The fix only ever narrows a gap, never opens one.** Two words with no space at
all would have lexed as a single token, so there is no separation for the rule
to invent — it sees a run of whitespace or it sees nothing. A single tab counts
as a run: it is whitespace, but it is not one space.

Read between the two tokens rather than backwards through the source, the gap
excludes anything a token owns, so the spacing inside a `Trace` message, inside
`Inline` data and inside a string literal is out of reach. A gap carrying a line
break is left to the indent rules, and one carrying a comment to whoever placed
the comment.

Examples of **incorrect** code for this rule:

```qlik
Let    vYear = 2026;

[Sales]:
NoConcatenate  Load  Distinct
    OrderId
Resident    Src
Group   By OrderId;
```

Examples of **correct** code for this rule:

```qlik
Let vYear = 2026;

[Sales]:
NoConcatenate Load Distinct
    OrderId
Resident Src
Group By OrderId;
```

### Options

This rule has no options.
