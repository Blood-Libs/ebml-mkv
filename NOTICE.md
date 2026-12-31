# NOTICE

`ebml_mkv` (`Blood-Libs/ebml-mkv`) is an independent, clean-room pure Blood
implementation of the Extensible Binary Meta Language (EBML, RFC 8794) and the
Matroska / WebM container specification (RFC 9559).

## Upstream Reference Studied

- **Project:** `ebml-iterable` (`austinleroy/ebml-iterable`)
- **Repository:** <https://github.com/austinleroy/ebml-iterable>
- **Repository HEAD SHA studied:** `1e7cf300fc4023fe79f11568a8bb9d8eb1c8adbd` (2026-12-31)
- **Rust crate studied & benchmarked:** `ebml-iterable` `0.7.1` (crates.io, VCS SHA `1e7cf300fc4023fe79f11568a8bb9d8eb1c8adbd`) and `ebml-iterable-specification` `0.4.0`
- **Original Author:** Austin Blake (`austinl3roy@gmail.com`)
- **Original License:** MIT License

## Standards & Specifications Implemented

- **RFC 8794 (Extensible Binary Meta Language — EBML):** Variable-Size Integers
  (VINT), Element IDs (`1..=4` octets with shortest-form & reserved-value validation),
  Element Data Sizes (`1..=8` octets + Unknown-Size streaming elements), and all EBML
  Element Data Types (Unsigned Integer, Signed Integer, IEEE-754 Float, Date,
  ASCII String, UTF-8 String, Binary, Master).
  <https://www.rfc-editor.org/rfc/rfc8794>
- **RFC 9559 (Matroska Media Container Format Specification) & WebM:**
  `EBML`, `Segment`, `SeekHead`, `Info`, `Tracks`, `Video`, `Audio`, `Cues`,
  `Cluster`, `SimpleBlock`, `BlockGroup`, `Block`, Xiph / Fixed-Size / EBML lacing,
  `Tags`, `Chapters`, and `Attachments`.
  <https://www.rfc-editor.org/rfc/rfc9559>

This repository contains no code copied verbatim from `ebml-iterable`; all Blood
source files are original implementations written to conform byte-for-byte with
RFC 8794 and RFC 9559 and are licensed under the MIT License (see `LICENSE`).
