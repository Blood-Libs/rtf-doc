# Changelog

All notable changes to `rtf_doc` (`Blood-Libs/rtf-doc`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Spans & Diagnostics (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span` and `RtfError` with byte-offset diagnostics and
    zero-allocation byte/whitespace utilities.
- **Codepage & Unicode Decoding (`codepage.blood`):**
  - Full Unicode lookup tables for Windows-1252, Windows-1250, Windows-1251, IBM CP437,
    IBM CP850, Apple Mac Roman, and raw Latin-1.
  - Signed 16-bit `\uN` decoding with UTF-16 surrogate pair reassembly, `U+FFFD` unpaired
    handling, and zero-allocation `Utf8Char` encoding.
- **Zero-Allocation Streaming Lexer (`lexer.blood`):**
  - 16-byte `@derive(Copy)` `RtfTokenIter` proven `@budget(max_heap_allocs: 0)` with
    SIMD `std.bytes.find_stop_nibble` plain-text scanning and `std.bytes.find_byte3`
    `skip_group` supporting `\binN` binary runs.
  - O(1) `ControlKind` classification across RTF 1.9.1 formatting, header, metadata,
    typography, and ignorable destination control words.
- **Header Tables & Structured Parser (`types.blood`, `header.blood`, `parser.blood`):**
  - Complete parsers for `\fonttbl` (flat & grouped + nested `{\*\falt}`), `\colortbl`
    (auto `;` + RGB), `\stylesheet` (`\sN` / `{\*\csN}`), and `\info` metadata/timestamps.
  - Anti-DoS bounded graphic-state stack (`MAX_GROUP_DEPTH = 64`) for `Painter` and
    `Paragraph`, coalesced `StyleBlock` construction (`parse`, `parse_bytes`,
    `parse_with_options`), zero-allocation `RtfDocStream`, and 1-pass plain-text extraction
    (`extract_plain_text`, `extract_plain_text_into`, `extract_plain_text_to_slice`).
  - `ParseOptions.rtf_parser_compat()` preset matching upstream `rtf-parser 0.5.0`.
- **Canonical RTF 1.9.1 Writer (`writer.blood`):**
  - `RtfWriter` and `to_rtf` with automatic escaping of `\`, `{`, `}`, `\par`, `\tab`,
    special hyphens/spaces, and Unicode `\uN?` (including UTF-16 surrogate pairs).
- **Verification Suite (`lexer_tests.blood`, `parser_tests.blood`, `property_tests.blood`):**
  - 33 BIR VM tests covering all codepages, Unicode/surrogates, header tables, graphic
    state nesting, ignorable destinations, writer round-trips, `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` property tests, and zero-trap fuzzing.
