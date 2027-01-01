# `asciidoc` — Pure Blood Eclipse AsciiDoc Language Parser & Exporters

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/asciidoc/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/asciidoc/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/asciidoc@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/asciidoc/](https://blood-libs.github.io/asciidoc/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.704 ms | 2.482 ms | **Blood 1.46× faster** |
| WASM32 `Oz` gz | 108.6 KiB | 437.2 KiB | -75% |
| Native ELF / RSS | 488.3 KiB / 2188 KiB | 2427.4 KiB / 4680 KiB | -80% ELF |
| LLVM Tests | 26/26 passed (1.08s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `asciidork-ast` 0.38.0 + `asciidork-parser` 0.38.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`2879140211737477104`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 95-asciidoc Benchmark Workload (Eclipse AsciiDoc Full Document AST Parsing & Structural Extraction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.704 ms/call | 2.482 ms/call | **Blood 1.46× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2188 KiB | 4680 KiB | -53% |
| **Native ELF binary** (stripped release) | 488.3 KiB | 2427.4 KiB | -80% |
| **Release build time** (cold) | 4.6s | 18.7s | 4.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 4.500 ms/call | 3.003 ms/call | Rust 1.50× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 380.0 KiB / **136.6 KiB** | 1683.8 KiB / 568.3 KiB | -76% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 244.8 KiB / **108.6 KiB** | 1140.2 KiB / 437.2 KiB | -75% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (1.08s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.46× faster natively** (`1.704 ms` vs `2.482 ms`) and Rust leads **1.50×** in WASM32 (-75% `Oz` gz), with `0 unsafe`, `caps: []`, -80% native ELF, and -53% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the [MIT License](./LICENSE). See [NOTICE.md](./NOTICE.md) for Eclipse AsciiDoc Language Specification attribution.
