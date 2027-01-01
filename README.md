# `rtf_doc` — Pure Blood Microsoft RTF 1.9.1 Lexer, Parser, Plain-Text Extractor & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rtf-doc/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rtf-doc/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rtf-doc@v0.1.0 --name rtf_doc`
> **Docs & Benchmarks:** [blood-libs.github.io/rtf-doc/](https://blood-libs.github.io/rtf-doc/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.508 ms | 1.260 ms | **Blood 2.48× faster** |
| WASM32 `Oz` gz | 14.0 KiB | 28.0 KiB | -50% |
| Native ELF / RSS | 175.3 KiB / 2124 KiB | 344.9 KiB / 2384 KiB | -49% ELF |
| LLVM Tests | 33/33 passed (0.76s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation streaming and full structured document toolkit for
**Microsoft Rich Text Format (RTF) v1.9.1** in pure **Blood `v0.0.26`**, featuring
behavioral parity with [`d0rianb/rtf-parser`](https://github.com/d0rianb/rtf-parser) (`0.5.0`)
plus full RTF 1.9.1 codepage decoding, `\stylesheet` and `\info` parsing, 1-pass plain-text
extraction, and a canonical `RtfWriter`.

## Capabilities & Scope

- **Zero-Allocation Streaming Lexer (`lexer.blood`):**
  - 16-byte `@derive(Copy)` `RtfTokenIter` over `[u8]`, proven `@budget(max_heap_allocs: 0)`.
  - SIMD-accelerated plain-text scanning (`std.bytes.find_stop_nibble`, zero false positives
    across `\`, `{`, `}`, `\r`, `\n`) and SIMD group skipping (`std.bytes.find_byte3`).
  - Complete RTF 1.9.1 lexical coverage: `{` / `}` groups, `\*` ignorable destinations,
    escaped `CRLF` (`\\\n`/`\\\r`/`\\\r\n`) vs ignored bare CR/LF, signed control words
    consuming exactly one optional space delimiter, `\\`/`\{`/`\}` escapes, `\~` NBSP,
    `\_` non-breaking hyphen, `\-` optional hyphen, `\'hh` hex bytes, and `\binN` binary runs.
- **Codepage & Unicode Decoder (`codepage.blood`):**
  - Exact single-byte lookup tables for Windows-1252 (`\ansicpg1252`), Windows-1250
    (`\ansicpg1250`), Windows-1251 (`\ansicpg1251`), IBM CP437 (`\pc`), IBM CP850 (`\pca`),
    Apple Mac Roman (`\mac`), and raw Latin-1.
  - Signed 16-bit `\uN` decoding with UTF-16 surrogate pair reassembly, `U+FFFD` replacement
    for unpaired surrogates, and `\ucN` fallback character skipping.
- **Header Tables, Graphic State & Document Model (`types.blood`, `header.blood`, `parser.blood`):**
  - `RtfHeader`: `\rtfN`, charset (`\ansi`/`\mac`/`\pc`/`\pca`), `\ansicpgN`, `\deffN`,
    `\fonttbl` (flat, grouped, multiline, nested `{\*\falt}`), `\colortbl` (auto color `;`
    plus RGB entries), `\stylesheet` (`\sN` paragraph styles & `{\*\csN}` character styles),
    and `\info` (`title`, `author`, `subject`, `keywords`, `operator`, `creatim`, `revtim`).
  - Anti-DoS bounded graphic-state stack (`MAX_GROUP_DEPTH = 64`): `Painter` (`\b`/`\b0`,
    `\i`/`\i0`, `\ul`/`\ulnone`, `\strike`, `\super`/`\sub`/`\nosupersub`, `\scaps`, `\fN`,
    `\fsN`, `\cfN`, `\cbN`/`\highlightN`, `\plain`) and `Paragraph` (`\pard`,
    `\ql`/`\qc`/`\qr`/`\qj`, `\sb`/`\sa`/`\sl`/`\slmult`, `\li`/`\ri`/`\fi`, `\pardeftabN`).
  - Safe skipping of `\*` and non-body destinations (`\pict`, `\object`, `\header*`,
    `\footer*`, `\footnote`, `\listtable`, `\listoverridetable`, `\rsidtbl`, `\revtbl`,
    `\generator`, `\themedata`, `\colorschememapping`, `\latentstyles`, `\filetbl`).
  - Three ergonomic APIs sharing the same core engine:
    1. `parse` / `parse_bytes` / `parse_with_options` -> `RtfDocument` (`header` + coalesced `body: Vec<StyleBlock>` + `to_plain_text()`).
    2. `RtfDocStream` -> zero-allocation streaming events (`Font`, `Color`, `TextSpan`, `TextChar`, `current_painter()`, `current_paragraph()`), proven `@budget(max_heap_allocs: 0)`.
    3. `extract_plain_text` / `extract_plain_text_into` / `extract_plain_text_to_slice` -> 1-pass direct text extraction.
- **Canonical RTF 1.9.1 Writer (`writer.blood`):**
  - `RtfWriter` and `to_rtf` emit valid RTF 1.9.1 documents with automatic escaping of `\`,
    `{`, `}`, `\par`, `\tab`, and Unicode `\uN?` (including surrogate pairs), round-tripping
    cleanly through both `rtf_doc.parse` and upstream `rtf-parser 0.5.0`.

## Installation

Add `rtf_doc` to your `package.blood`:

```blood
Package {
    name: "my_doc_app"
    src: "."
    deps: [
        Dep { name: "rtf_doc", git: "https://github.com/Blood-Libs/rtf-doc", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Extracting Plain Text

```blood
let rtf: str = r"{\rtf1\ansi\ansicpg1252\deff0{\fonttbl{\f0\fswiss\fcharset0 Helvetica;}}{\colortbl;\red0\green0\blue0;\red30\green64\blue175;}\pard\f0\fs24\cf1 Hello {\b\cf2 RTF} world\emdash caf\'e9!\par}"

let doc: rtf_doc.RtfDocument = rtf_doc.parse(rtf)?
let plain: str = doc.to_plain_text()
// plain == "Hello RTF world—café!\n"

// 1-pass direct plain-text extraction (skips header & style-block allocations):
let fast_plain: str = rtf_doc.extract_plain_text(rtf)?
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let stream: rtf_doc.RtfDocStream = rtf_doc.RtfDocStream.new(rtf_bytes)
loop {
    let .Some(ev) = stream.next(rtf_bytes)? else { break }
    match ev {
        .Font { id, family, name, .. } => {
            let _ = (id, family, name.slice(rtf_bytes))
        },
        .TextSpan { span } => {
            let p: rtf_doc.Painter = stream.current_painter()
            let _ = (p.bold, p.font_size, span.slice(rtf_bytes))
        },
        .TextChar { ch } => {
            let _ = ch
        },
        _ => {},
    }
}
```

### Writing Canonical RTF 1.9.1

```blood
let w: rtf_doc.RtfWriter = rtf_doc.RtfWriter.new()
w.open_group()
w.control_word_param("rtf", 1i32)
w.control_word("ansi")
w.control_word_param("ansicpg", 1252i32)
w.control_word_param("deff", 0i32)
w.write_text("Invoice #42\tCaf\u{00E9} {OK}\n")
w.close_group()
let emitted: str = w.to_str()?
```

## Coverage & Parity Matrix

| Area | Feature | Status | Notes |
|---|---|---|---|
| Lexer | `RtfTokenIter` (`{`, `}`, `\*`, `CRLF`, control words, symbols, `\'hh`, `\binN`, plain text) | Complete | `@derive(Copy)`, SIMD nibble scan, `@budget(max_heap_allocs: 0)` |
| Decoding | `\uN` signed 16-bit + `\ucN` fallback skip + UTF-16 surrogate pairs | Complete | Unpaired surrogates emit `U+FFFD` |
| Codepages | CP1252, CP1250, CP1251, CP437 (`\pc`), CP850 (`\pca`), MacRoman (`\mac`), Latin-1 | Complete | Full 128-entry Unicode tables |
| Header | `\fonttbl` (flat & grouped + nested `{\*\falt}`), `\colortbl` (auto `;` + RGB) | Complete | Parity with `rtf-parser 0.5.0` + full `\fcharset` |
| Header | `\stylesheet` (`\sN` / `{\*\csN}`), `\info` (`title`, `author`, `subject`, `keywords`, `operator`, `creatim`, `revtim`) | Complete | Extends beyond `rtf-parser 0.5.0` |
| Graphic State | `Painter` stack (`MAX_GROUP_DEPTH = 64`), `Paragraph` layout, `\plain`, `\pard` | Complete | Includes `\cbN`/`\highlightN` & `\nosupersub` |
| Destinations | `\*` + `\pict`, `\object`, `\header*`, `\footer*`, `\footnote`, `\listtable`, `\rsidtbl`, `\generator`, `\themedata`, `\colorschememapping`, `\latentstyles` | Complete | Fast SIMD `skip_group` with `\binN` awareness |
| Streaming & Text | `RtfDocStream`, `extract_plain_text`, `extract_plain_text_into`, `extract_plain_text_to_slice` | Complete | Zero-alloc streaming + 1-pass plain-text extraction |
| Writer | `RtfWriter` & `to_rtf` canonical RTF 1.9.1 output | Complete | Round-trips through `rtf_doc` & `rtf-parser 0.5.0` |
| Tables & Images | RTF table cell AST (`\trowd`/`\cell`/`\row`) and embedded `\pict` image decoding | Phase 2 | Table text extracts cleanly; `\pict` safely skipped |
| Legacy CJK MBCS | Multi-byte double-byte ANSI codepages (Shift-JIS 932 / GBK 936 / Big5 950) | Phase 2 | `\uN` Unicode escapes handle all CJK scripts fully |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rtf-parser` 0.5.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`6200225877924486562`), ABBA interleaving, and `5×` liveness gates. Full harness and all 220 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 218-rtf-doc Benchmark Workload (Microsoft RTF 1.9.1 Lexing, Header Tables & Style-Block Document Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.508 ms/call | 1.260 ms/call | **Blood 2.48× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2124 KiB | 2384 KiB | -11% |
| **Native ELF binary** (stripped release) | 175.3 KiB | 344.9 KiB | -49% |
| **Release build time** (cold) | 3.0s | 5.3s | 1.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.756 ms/call | 1.995 ms/call | **Blood 2.64× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 38.8 KiB / **14.9 KiB** | 73.2 KiB / 29.1 KiB | -49% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 33.3 KiB / **14.0 KiB** | 62.5 KiB / 28.0 KiB | -50% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (0.76s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.48× faster natively** (`0.508 ms` vs `1.260 ms`) and **Blood is 2.64× faster in WASM32** (-50% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -11% Peak RSS.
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

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
