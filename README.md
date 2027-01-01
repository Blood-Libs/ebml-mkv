# `ebml_mkv` (`Blood-Libs/ebml-mkv`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ebml-mkv/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ebml-mkv/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ebml-mkv@v0.1.0 --name ebml_mkv`
> **Docs & Benchmarks:** [blood-libs.github.io/ebml-mkv/](https://blood-libs.github.io/ebml-mkv/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.156 ms | 0.186 ms | **Blood 1.19× faster** |
| WASM32 `Oz` gz | 6.5 KiB | 27.3 KiB | -76% |
| Native ELF / RSS | 173.5 KiB / 1912 KiB | 336.3 KiB / 2136 KiB | -48% ELF |
| LLVM Tests | 37/37 passed (0.80s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ebml-iterable` 0.7.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`11190819231563952487`), ABBA interleaving, and `5×` liveness gates. Full harness and all 148 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 147-ebml-mkv Benchmark Workload (RFC 8794 EBML & RFC 9559 Matroska / WebM Streaming Parse)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.156 ms/call | 0.186 ms/call | **Blood 1.19× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 2136 KiB | -10% |
| **Native ELF binary** (stripped release) | 173.5 KiB | 336.3 KiB | -48% |
| **Release build time** (cold) | 1.6s | 4.2s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.158 ms/call | 0.218 ms/call | **Blood 1.38× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 29.8 KiB / **8.4 KiB** | 66.4 KiB / 26.7 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.0 KiB / **6.5 KiB** | 60.5 KiB / 27.3 KiB | -76% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (0.80s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.19× faster natively** (`0.156 ms` vs `0.186 ms`) and **Blood is 1.38× faster in WASM32** (-76% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -10% Peak RSS.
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

MIT License — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
