# `ebml_mkv` (`Blood-Libs/ebml-mkv`)

Pure Blood (`v0.0.26`) zero-allocation binary wire codec for **EBML (RFC 8794 — Extensible
Binary Meta Language)** and **Matroska (`.mkv` / `.mka`) / WebM (RFC 9559)** media containers.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, zero external
  dependencies (`std` only), 100% compatible with native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation streaming:** `EbmlReader`, `SimpleBlockView`, and `LaceFrameIter` run
  strictly inside `@budget(max_heap_allocs: 0)` using an inline `[MasterFrame; 32]` stack and
  a 256-byte `VINT_WIDTH_LUT`.

## Features

- **VINT & Element Payload Codec (`vint.blood`):**
  - 256-byte `VINT_WIDTH_LUT` width decoding (`1..=8` octets) with unrolled fast paths.
  - RFC 8794 §5 Element IDs (`1..=4` octets, preserving `VINT_MARKER`, validating shortest-form
    and non-reserved `VINT_DATA`) plus RFC 9559 Matroska compatibility for `ChapterDisplay` (`0x80`).
  - RFC 8794 §6 Element Data Sizes (`1..=8` octets) with detection of all 8 `UnknownSize`
    all-ones sentinels (`0x7F` .. `0x00FFFFFFFFFFFFFF`) and fixed-width / canonical minimal-width
    encoding.
  - Both RFC 9559 §10.3.3 range-shifted signed VINTs (`decode_lacing_svint` / `encode_lacing_svint`)
    and two's-complement signed VINTs (`decode_signed_vint` / `encode_signed_vint`).
  - Zero-allocation leaf payload decoders: `decode_uint` (`0..=8` B BE), `decode_int`
    (`0..=8` B two's-complement BE), `decode_float` / `decode_float_bits` (`0` B = `0.0`,
    `4` B `f32` BE, `8` B `f64` BE), `decode_date` (`0` B / `8` B signed nanoseconds from
    `2001-01-01T00:00:00Z`), `decode_ascii` (RFC 8794 §7.5 NUL trimming + printable ASCII check),
    and `decode_utf8` (RFC 8794 §7.6 NUL trimming + strict UTF-8 validation).
- **Matroska / WebM Schema & Block Lacing (`matroska.blood`):**
  - 100+ official RFC 8794 & RFC 9559 Element IDs covering `EBML`, `Segment`, `SeekHead`,
    `Info`, `Tracks`, `Video`, `Audio`, `Colour`, `Cues`, `Cluster`, `SimpleBlock`, `BlockGroup`,
    `Block`, `Tags`, `Chapters`, `Attachments`, `Void`, and `CRC32` with O(1) `tag_data_type`,
    `expected_parent_id`, `is_ended_by` (RFC 8794 §6.2), and `tag_name`.
  - Zero-allocation `SimpleBlock` / `Block` parser (`SimpleBlockView`, `parse_simple_block`,
    `parse_block`) and `LaceFrameIter` supporting **None**, **Xiph**, **Fixed-Size**, and
    **EBML** lacing modes.
  - High-level `probe_matroska(data: [u8]) -> MatroskaInfo` container inspector.
- **Streaming Reader (`reader.blood`):**
  - `EbmlReader` with inline `[MasterFrame; 32]` stack, known-size & Unknown-Size streaming
    Master tracking, exact LIFO `EndMaster` emission, strict/permissive unknown-ID modes,
    `skip_current_master`, and schema-agnostic `next_raw`.
- **Canonical Writer (`writer.blood`):**
  - `EbmlWriter` over `std.bytes.Bytes` supporting canonical minimal-width Master backpatching
    (`begin_master` / `end_master`), zero-shift fixed-width Master backpatching
    (`begin_master_fixed`), streaming Unknown-Size Masters (`begin_master_unknown`), minimal-width
    `write_uint` / `write_int`, `write_float_f32` / `write_float_f64` / `write_float_zero`,
    `write_date`, `write_ascii`, `write_utf8`, `write_binary`, `write_void`, `write_ebml_header`,
    and laced/unlaced `SimpleBlock` / `Block` encoders.

## Package Layout

| File | LOC | Purpose |
|---|---:|---|
| `package.blood` | 16 | Package manifest (`caps: []`) |
| `error.blood` | 89 | Zero-alloc `EbmlError` taxonomy & `ByteSpan` |
| `vint.blood` | 726 | `VINT_WIDTH_LUT`, Element ID/Size, signed VINTs & leaf decoders/encoders |
| `matroska.blood` | 1,026 | 100+ Matroska/WebM IDs, `tag_data_type`, `SimpleBlock` + lacing, `probe_matroska` |
| `reader.blood` | 359 | Zero-alloc streaming `EbmlReader` (`[MasterFrame; 32]`) & `EbmlEvent` |
| `writer.blood` | 454 | Single-pass canonical `EbmlWriter` & laced block encoders |
| `vint_tests.blood` | 453 | 14 unit tests for VINTs, IDs, Unknown-Size, leaf decoders & schema |
| `reader_writer_tests.blood` | 664 | 13 integration/error/lacing/round-trip tests |
| `matroska_property_tests.blood` | 429 | 2 `@budget(max_heap_allocs: 0)` proofs + 6 `std.Tape` property/fuzz tests |
| **Total** | **4,216** | **37 tests (100% pass), 0 lint findings** |

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT License — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
