# NOTICE

`rtf_doc` (`Blood-Libs/rtf-doc`) is an independent, clean-room pure Blood
implementation of a Microsoft Rich Text Format (RTF 1.9.1) zero-allocation
streaming lexer, structured header and style-block document parser, codepage and
Unicode decoder, single-pass plain-text extractor, and canonical RTF writer.

## Upstream References Studied

- **Project:** `d0rianb/rtf-parser` (crate `rtf-parser` `0.5.0`)
  - **Repository:** <https://github.com/d0rianb/rtf-parser>
  - **Commit SHA studied:** `53bb7a88d81dce535f9129a241494b5202b883a8` (tag `0.5.0`)
  - **Original Author:** Dorian Beauchesne and contributors
  - **Original License:** MIT License (`Copyright (c) 2024 Dorian Beauchesne`)
- **Specification:** Microsoft Rich Text Format (RTF) Specification, Version 1.9.1
  - **Reference:** Microsoft Word 2007 RTF Specification v1.9.1

## Scope Implemented

- **Zero-Allocation Streaming Lexer (`lexer.blood`):**
  - `@derive(Copy)` 16-byte `RtfTokenIter` over `[u8]` proven `@budget(max_heap_allocs: 0)`
    with SIMD nibble-table plain-text scanning (`std.bytes.find_stop_nibble`) and SIMD
    group skipping (`std.bytes.find_byte3`).
  - Full RTF 1.9.1 tokenization: `{` / `}` groups, `\*` ignorable destinations, escaped
    `CRLF` (`\\\n`, `\\\r`, `\\\r\n`) vs ignored bare CR/LF, signed control words consuming
    exactly one optional delimiting space, `\\`/`\{`/`\}` escapes, `\~`/`\_`/`\-` symbols,
    `\'hh` hex bytes, and `\binN` binary runs.
- **Codepage & Unicode Decoding (`codepage.blood`):**
  - Complete single-byte decoding tables for Windows-1252 (`\ansicpg1252`), Windows-1250
    (`\ansicpg1250`), Windows-1251 (`\ansicpg1251`), IBM CP437 (`\pc`), IBM CP850 (`\pca`),
    Apple Mac Roman (`\mac`), and raw Latin-1.
  - Signed 16-bit `\uN` decoding with UTF-16 surrogate pair reassembly, U+FFFD handling
    for unpaired surrogates, and `\ucN` fallback character skipping.
- **Header Tables & Structured Document Model (`header.blood`, `parser.blood`, `types.blood`):**
  - `RtfHeader`: `\rtfN`, `\ansi`/`\mac`/`\pc`/`\pca`, `\ansicpgN`, `\deffN`, `\fonttbl`
    (flat & grouped + nested `{\*\falt}`), `\colortbl` (auto color `;` + RGB entries),
    `\stylesheet` (paragraph `\sN` and character `{\*\csN}` styles), and `\info`
    (`title`, `author`, `subject`, `keywords`, `operator`, `creatim`, `revtim`).
  - Bounded graphic-state stack (`MAX_GROUP_DEPTH = 64`): `Painter` (`\b`, `\i`, `\ul`,
    `\ulnone`, `\strike`, `\super`, `\sub`, `\nosupersub`, `\scaps`, `\fN`, `\fsN`, `\cfN`,
    `\cbN`/`\highlightN`, `\plain`) and `Paragraph` (`\pard`, `\ql`/`\qc`/`\qr`/`\qj`,
    `\sb`/`\sa`/`\sl`/`\slmult`, `\li`/`\ri`/`\fi`, `\pardeftabN`, `\sN`).
  - Safe skipping of `\*` and known non-body destinations (`\pict`, `\object`, `\header*`,
    `\footer*`, `\footnote`, `\listtable`, `\listoverridetable`, `\rsidtbl`, `\revtbl`,
    `\generator`, `\themedata`, `\colorschememapping`, `\latentstyles`, `\filetbl`).
  - `RtfDocument` with coalesced `StyleBlock`s, `RtfDocStream` zero-allocation streaming
    parser, and 1-pass `extract_plain_text` / `extract_plain_text_into` / `extract_plain_text_to_slice`.
- **Canonical RTF 1.9.1 Writer (`writer.blood`):**
  - `RtfWriter` and `to_rtf` emitting valid, deterministic RTF 1.9.1 documents with
    automatic escaping of `\`, `{`, `}`, `\par`, `\tab`, and Unicode `\uN?`.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
