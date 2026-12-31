# Changelog

All notable changes to `ebml_mkv` (`Blood-Libs/ebml-mkv`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **RFC 8794 VINT & Payload Codec (`vint.blood`):**
  - 256-byte `VINT_WIDTH_LUT` lookup table and unrolled decoders/encoders for `1..=4` byte
    Element IDs (`decode_element_id`, `decode_element_id_matroska`, `encode_element_id`,
    `encode_element_id_matroska`), `1..=8` byte raw VINTs and Element Data Sizes with all 8
    `UnknownSize` sentinels, RFC 9559 §10.3.3 range-shifted EBML lacing signed VINTs, and
    two's-complement signed VINTs.
  - Zero-allocation leaf decoders: `decode_uint`, `decode_int`, `decode_float`,
    `decode_float_bits`, `decode_date`, `decode_ascii`, and `decode_utf8`.
- **RFC 9559 Matroska / WebM Schema & Lacing (`matroska.blood`):**
  - 100+ official EBML / Matroska / WebM Element ID constants with O(1) `tag_data_type`,
    `expected_parent_id`, `is_ended_by`, and `tag_name`.
  - Zero-allocation `SimpleBlock` / `Block` parser (`SimpleBlockView`, `parse_simple_block`,
    `parse_block`) and `LaceFrameIter` covering None, Xiph, Fixed-Size, and EBML lacing.
  - High-level `probe_matroska(data)` container metadata & track/cluster/block summary API.
- **Zero-Allocation Streaming Reader (`reader.blood`):**
  - `EbmlReader` with inline `[MasterFrame; 32]` stack, strict & permissive modes,
    known-size and Unknown-Size Master handling, `skip_current_master`, and `next_raw`.
- **Canonical Writer (`writer.blood`):**
  - `EbmlWriter` over `std.bytes.Bytes` with canonical minimal-width backpatching, fixed-width
    zero-shift backpatching, Unknown-Size streaming Masters, all EBML leaf encoders, and
    laced/unlaced block payload encoders.
- **Test & Verification Suite (`*_tests.blood`):**
  - 37 tests including `@budget(max_heap_allocs: 0)` proofs across full multi-track
    Matroska/WebM containers and `std.Tape` property/fuzz suites (`0` traps, `0` lint findings).
