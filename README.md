# `asciidoc` — Pure Blood Eclipse AsciiDoc Language Parser & Exporters

Independent pure-Blood (`v0.0.26`) implementation of the **Eclipse AsciiDoc Language Specification** (`asciidoc-lang`), providing a conditional preprocessor, document attribute engine, full block & inline AST parser, and **HTML5**, **DocBook 5.0 XML**, and **RFC 8259 JSON** exporters.

## Highlights

- **100% Pure & Freestanding:** `caps: []`, `deps: []`, `0 unsafe`, `0 extern service`, zero filesystem/OS I/O — works identically on native binaries, the BIR VM (`--engine vm`), and freestanding `wasm32-unknown-unknown`.
- **Hardened Against Adversarial Input:**
  - Deterministic SipHash-1-3 `std.SecureMap` for attribute tables, section/anchor ID registries, and virtual includes (HashDoS-safe under `caps: []`).
  - `max_depth = 64` recursion guard for blocks, inlines, and nested conditionals.
  - Attribute substitution cycle detection (`{a}` -> `{b}` -> `{a}`) with `DiagnosticKind.AttributeCycle` reporting and `max_attr_depth = 16`.
  - Strict HTML5 escaping (`&`, `<`, `>`, `"`), `HtmlOptions.safe()` (`allow_passthrough: false`), and URI scheme sanitization rejecting `javascript:`, `vbscript:`, and `data:text/html`.
  - Strict XML 1.0 escaping and C0 control-byte stripping in DocBook 5 export so arbitrary input always emits well-formed XML.
- **Optional Pure In-Memory `include::`:** Supply a `MemoryResolver` in `ParseOptions` to resolve `include::target[lines=...,tag=...,opts=optional]` strictly from memory with cycle protection and zero OS capabilities.

## Installation

Add to your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    caps: []
    deps: [
        Dep {
            name: "asciidoc"
            git: "https://github.com/Blood-Libs/asciidoc"
            tag: "v0.1.0"
        },
    ]
}
```

## Quick Start

```blood
namespace example

pub fn demo() -> str {
    let src: str = "= Eclipse AsciiDoc Guide\n"
        // Use std.text.join([...], "\n") for multi-line documents
    let doc: asciidoc.Document = asciidoc.parse("= Guide\nAda Lovelace <ada@example.org>\nv1.0, 2026-12-30: Initial\n:toc:\n\n== Intro\n\nHello *Blood* and `asciidoc`!")

    // Semantic HTML5 (fragment, safe, or standalone)
    let html: str = doc.to_html()
    let safe_html: str = asciidoc.render_html_safe("+++<script>alert(1)</script>+++")
    let standalone: str = doc.to_html_with(asciidoc.HtmlOptions.standalone())

    // Well-formed DocBook 5.0 XML
    let docbook: str = doc.to_docbook()

    // Full RFC 8259 JSON AST
    let json: str = doc.to_json()

    let _ = (safe_html, standalone, docbook, json)
    html
}
```

### Pure In-Memory `include::`

```blood
let res: asciidoc.MemoryResolver = asciidoc.MemoryResolver.new()
res.insert("snippet.rs", "// tag::demo[]\nfn main() {}\n// end::demo[]\n")

let opts: asciidoc.ParseOptions = asciidoc.ParseOptions.default()
opts.resolver = .Some(res)

let doc: asciidoc.Document = asciidoc.parse_with_options(
    "[source,rust]\n----\ninclude::snippet.rs[tag=demo]\n----\n",
    opts,
)
```

## Specification Coverage

| Area | Feature | Status |
|---|---|---|
| **Document Header** | `= Document Title`, author line (`First Middle Last <email>; ...`), revision line (`v1.0, 2026-12-30: Remark`), header attributes | Supported |
| **Attributes** | `:key: value`, `:!key:` / `:key!:`, multi-line ` \` & ` + \` values, dynamic body redefinition, initial `-a` attributes | Supported |
| **Built-in Attributes** | `{empty}`, `{sp}`, `{nbsp}`, `{zwsp}`, `{wj}`, `{apos}`, `{quot}`, `{lsquo}`, `{rsquo}`, `{ldquo}`, `{rdquo}`, `{deg}`, `{plus}`, `{brvbar}`, `{vbar}`, `{amp}`, `{lt}`, `{gt}`, `{startsb}`, `{endsb}`, `{caret}`, `{asterisk}`, `{tilde}`, `{backslash}`, `{backtick}`, `{two-colons}`, `{two-semicolons}`, `{cpp}`, `{pp}` + caption/TOC defaults | Supported |
| **Substitution Safety** | `\{attr}` escape, recursive expansion with cycle detection (`{a}` -> `{b}` -> `{a}`), `max_attr_depth` guard | Supported |
| **Conditionals** | `ifdef::attr[]`, `ifndef::attr[]`, single-line `ifdef::attr[text]`, OR `,`, AND `+`, `ifeval::[lhs op rhs]` (`==`, `!=`, `<`, `<=`, `>`, `>=`), `endif::[]`, nesting, `\ifdef::` escape | Supported |
| **In-Memory Includes** | `include::target[lines=a..b,tag=name,opts=optional]` via pure `MemoryResolver` with cycle detection | Supported |
| **Sections & TOC** | `=`..`======` (levels 0–5), nested section tree, auto-ID deduplication (`_title`, `_title_2`), `[[id]]` / `[#id.role]`, `[discrete]`, `:toc:`, `:toclevels:`, `:toc-title:`, `toc::[]` | Supported |
| **Block Metadata** | `.Block Title`, `[[id,reftext]]`, `[style#id.role%opt,pos,k=v]`, `[%collapsible%open]` | Supported |
| **Delimited Blocks** | Listing/Source (`----`), Literal (`....`), Example (`====`), Sidebar (`****`), Quote/Verse (`____`), Open (`--`), Passthrough (`++++`), Comment (`////`), line comments (`//`), masquerading paragraph styles | Supported |
| **Admonitions** | `NOTE:`, `TIP:`, `IMPORTANT:`, `WARNING:`, `CAUTION:` paragraphs and compound `[WARNING]\n====\n...\n====` blocks | Supported |
| **Lists** | Unordered (`*`..`*****`, `-`), Ordered (`.`..`.....`, `1.`, `[start=N]`, numbering styles), Checklists (`[x]`, `[*]`, `[ ]`), Description Lists (`term::`, `term:::`, `;;`, stacked terms), Callout Lists (`<1>`, `<.>`), `+` list continuation | Supported |
| **Pipe Tables** | `\|=== ... \|===`, `cols="1,2,1"` / `3*` / `<`/`^`/`>` / `.<`/`.^`/`.>` / `%`, auto & explicit header/footer, `2+\|` colspan, `.2+\|` rowspan, `3*\|` repeat, cell styles (`a\|`, `m\|`, `s\|`, `e\|`, `h\|`, `l\|`), `\\\|` escape | Supported |
| **Breaks & Block Macros** | Thematic break (`'''`), page break (`<<<`), `image::target[alt,width,height,link=...]`, generic `name::target[attrs]` | Supported |
| **Inline Formatting** | Constrained & unconstrained `*bold*`/`**un**`, `_italic_`/`__un__`, `` `mono` ``/```` ``un`` ````, `#mark#`/`##un##`, `^sup^`, `~sub~`, roles `[.red]#text#`, passthrough `+raw+`/`++raw++`/`+++raw+++`/`pass:[...]` | Supported |
| **Links, Xrefs & Macros** | Auto-URLs (`https://...` with optional `[label]`), `link:`, `mailto:`, `image:`, `<<id,label>>` (with forward auto-resolution), `xref:`, `[[anchor]]`, anonymous & named `footnote:`, `kbd:`, `btn:`, `menu:`, callout `<1>` | Supported |
| **Typography** | `(C)`, `(R)`, `(TM)`, `--` em-dash, `...` ellipsis, `->`, `<-`, `=>`, `<=`, hard line breaks (` +`) | Supported |
| **Exporters** | Semantic HTML5 (`fragment`, `safe`, `standalone`), DocBook 5.0 XML, full AST RFC 8259 JSON (`std.json.Writer`) | Supported |

## Known Limitations (Phase 2 Scope)

- **No filesystem I/O:** Disk-backed `include::` is intentionally omitted to preserve `caps: []` and `wasm32-unknown-unknown` compatibility (use `MemoryResolver` instead).
- **Table formats:** Pipe-delimited (`|===`) tables are supported; CSV/DSV/TSV (`format=csv`) table modes and nested tables inside `a|` cells with custom non-pipe separators (`!===`) are deferred to Phase 2.
- **Custom counter attributes & stem/math:** `{counter:name}` stateful counters and LaTeX/AsciiMath `stem:[...]` rendering are not yet implemented.
- **Syntax highlighting:** Source blocks emit `<pre class="highlight"><code class="language-..." data-lang="...">` ready for client-side or external highlighters rather than bundling language tokenizers.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Attribution

Licensed under the [MIT License](./LICENSE). See [NOTICE.md](./NOTICE.md) for Eclipse AsciiDoc Language Specification attribution.
