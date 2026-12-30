# Changelog

All notable changes to `Blood-Libs/asciidoc` are documented in this file.

## [0.1.0] — 2026-12-30

### Added
- **Pure Blood (`v0.0.26`) Eclipse AsciiDoc Language parser and exporters** (`caps: []`, `deps: []`, `0 unsafe`, `wasm32-unknown-unknown` compatible).
- **Document Header, Attributes & Preprocessor (`attr.blood`, `error.blood`):**
  - Title, multi-author (`;`-separated with emails & initials), revision line (`v1.0, 2026-12-30: Remark`), header & dynamic body attribute entries (`:key: val`, `:!key:`, `:key!:`, multi-line ` \` / ` + \`).
  - Full built-in AsciiDoc character replacement attribute set (`{empty}`, `{sp}`, `{nbsp}`, `{zwsp}`, `{wj}`, `{apos}`, `{quot}`, `{lsquo}`, `{rsquo}`, `{ldquo}`, `{rdquo}`, `{deg}`, `{plus}`, `{brvbar}`, `{vbar}`, `{amp}`, `{lt}`, `{gt}`, `{startsb}`, `{endsb}`, `{caret}`, `{asterisk}`, `{tilde}`, `{backslash}`, `{backtick}`, `{two-colons}`, `{two-semicolons}`, `{cpp}`, `{pp}`).
  - Cycle-safe `{name}` substitution (`DiagnosticKind.AttributeCycle`) and `\{name}` escape.
  - Conditional preprocessor (`ifdef::`, `ifndef::`, `ifeval::`, `endif::`) supporting single-line and multi-line forms, `,` (OR) and `+` (AND), numeric/string comparisons, nesting, and `\ifdef::` escaping.
  - Pure in-memory `MemoryResolver` for `include::target[lines=...,tag=...,opts=optional]` with cycle detection and zero OS I/O.
  - Deterministic SipHash-1-3 `std.SecureMap` for HashDoS-resistant attribute and ID tables.
- **Block Parser & AST (`block.blood`, `ast.blood`):**
  - Sections `=`..`======` with hierarchical tree folding, deduplicated auto-IDs, explicit `[[id]]` / `[#id.role]` shorthands, discrete headings, and TOC extraction.
  - All delimited blocks (`----`, `....`, `====`, `****`, `____`, `--`, `++++`, `////`), line comments `//`, `[%collapsible%open]`, source callout extraction (`// <1>`, `# <1>`, etc.), and masquerading paragraph styles.
  - Admonitions (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`) in paragraph and compound block forms.
  - Unordered, ordered, checklist (`[x]`/`[*]`/`[ ]`), description (`::`/`:::`/`;;`), and callout (`<1>`/`<.>`) lists with `+` continuation blocks.
  - Pipe tables (`|=== ... |===`) with `cols` specs, multipliers, alignments, automatic/explicit headers & footers, `colspan`, `rowspan`, cell repetition, and cell styles (`a|`, `m|`, `s|`, `e|`, `h|`, `l|`).
  - Thematic breaks (`'''`), page breaks (`<<<`), block images (`image::`), block macros, and `max_depth = 64` nesting guard.
- **Inline Parser (`inline.blood`):**
  - Constrained & unconstrained formatting (`*`/`**`, `_`/`__`, `` ` ``/```` `` ````, `#`/`##`, `^`, `~`), attributed roles (`[.red]#text#`), passthroughs (`+`/`++`/`+++`/`pass:[]`), backslash escapes, auto-URLs, `link:`, `mailto:`, `image:`, forward-resolving `<<xref>>` & `xref:`, anonymous & named `footnote:`, `kbd:`, `btn:`, `menu:`, callout `<1>`, typographic replacements, and hard line breaks (` +`).
- **Exporters (`html.blood`, `docbook.blood`, `json.blood`, `asciidoc.blood`):**
  - Semantic HTML5 exporter (`render_html`, `render_html_safe`, `document_to_html`) with optional standalone wrapper, TOC, footnotes, strict escaping, and URL sanitization.
  - Well-formed DocBook 5.0 XML exporter (`render_docbook`, `document_to_docbook`).
  - Full AST RFC 8259 JSON exporter via `std.json.Writer` (`render_json`, `document_to_json`, `document_to_json_pretty`).
- **Verification Suite (`asciidoc_tests.blood`, `property_tests.blood`):**
  - 22 targeted unit/integration tests + 4 `std.Tape` property & fuzz tests verifying determinism, XSS/`javascript:` defenses, XML well-formedness, RFC 8259 JSON decoding, and trap-free arbitrary `[u8]` fuzzing.
