# `hl7_v2`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/hl7-v2/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/hl7-v2/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/hl7-v2@v0.1.0 --name hl7_v2`
> **Docs & Benchmarks:** [blood-libs.github.io/hl7-v2/](https://blood-libs.github.io/hl7-v2/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.599 ms | 2.551 ms | **Blood 1.60× faster** |
| WASM32 `Oz` gz | 12.3 KiB | 18.8 KiB | -34% |
| Native ELF / RSS | 162.5 KiB / 1896 KiB | 322.7 KiB / 2412 KiB | -50% ELF |
| LLVM Tests | 21/21 passed (0.95s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **HL7 v2.x Clinical Healthcare Engine (v2.3 / v2.5.1 / v2.7 / v2.8)** and **MLLP Wire Framing** library.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (Blood `std` only, including `std.json.Writer`).
- **Freestanding `wasm32-unknown-unknown`, Blood BIR VM, and native LLVM compatible** — 100% pure in-memory `[u8]` / `str` operations with zero OS, network, filesystem, or clock I/O.
- **Zero-allocation hot paths** verified under **`@budget(max_heap_allocs: 0)`**: `next_mllp_frame`, `unwrap_mllp`, `peek_msh_meta`, `parse_encoding_chars_at`, and `Hl7Timestamp.parse_bytes`.
- **Full clinical fidelity**: dynamic delimiters (including custom `MSH#^~\&` and HL7 v2.7+ truncation `#`), complete HL7 escape codec, hierarchical AST with `MSH`/`FHS`/`BHS` special field-1/2 rules, empty `""` vs explicit delete `"\"\""` distinction, 1-based Terser query paths (`PID-5.1`, `OBX[2]-5.1`, `PID-3(1).4.2`), typed clinical segments (`MSH`, `PID`, `PV1`, `OBR`, `OBX`, `MSA`, `ERR`), strict `Hl7Timestamp`, automatic HL7 v2.5.1 §2.9 `ACK` generator, fluent `MessageBuilder`, and RFC 8259 JSON bridge.

## Installation

```sh
blood pkg add github:Blood-Libs/hl7-v2@v0.1.0
```

## Quick Examples

### Zero-Allocation MLLP Framing & `MSH` Header Peek

```blood
// Scan an incoming TCP byte buffer with 0 heap allocations (`@budget(max_heap_allocs: 0)`)
let framed: Vec<u8> = hl7_v2.wrap_mllp_str(
    "MSH|^~\\&|EPIC|MAIN_HOSP|LAB|MAIN_HOSP|20261230120000||ORU^R01|CTRL-1|P|2.5.1\rPID|1||MRN-1||DOE^JANE\r",
)
match hl7_v2.next_mllp_frame(framed.view_of()) {
    .Complete(start, end, _next_off) => {
        let payload: [u8] = framed.view_of()[start..end]
        let meta: hl7_v2.MshMeta = hl7_v2.peek_msh_meta(payload)?
        assert meta.message_code.slice_eq(payload, "ORU")
        assert meta.trigger_event.slice_eq(payload, "R01")
        assert meta.control_id.slice_eq(payload, "CTRL-1")
        assert meta.version_id.slice_eq(payload, "2.5.1")
    },
    .Incomplete => assert false,
    .Invalid(_) => assert false,
}
```

### Parsing Clinical Messages, Typed Segments & 1-Based Query Paths

```blood
let wire: str = "MSH|^~\\&|LAB_LIS|CENTRAL|EMR|HOSP|20261230153010||ORU^R01^ORU_R01|LAB-9001|P|2.5.1\r"
wire.push("PID|1||MRN-88412^^^HOSP&2.16.840.1.113883&ISO^MR~999-11-2222^^^SSA^SS||DOE^JANE||19850412|F\r")
wire.push("OBR|1|PLACER-1|FILLER-2|58410-2^CBC Panel^LN||20261230140000|20261230143000||||||||||||||||||F\r")
wire.push("OBX|1|NM|718-7^Hemoglobin^LN||13.8|g/dL|12.0-16.0|N|||F\r")
wire.push("OBX|2|NM|6690-2^Leukocytes^LN||18.4|10*3/uL|4.5-11.0|HH|||F\r")

let msg: hl7_v2.Message = hl7_v2.parse_hl7(wire)?

// Ergonomic 1-based Terser query paths: SEG[seg_idx]-field(rep).comp.subcomp
assert msg.get_path("PID-5.1")? == .Some("DOE")
assert msg.get_path("PID-3(1).4.2")? == .Some("2.16.840.1.113883")
assert msg.get_path("PID-3(2).1")? == .Some("999-11-2222")
assert msg.get_path("OBX[2]-5.1")? == .Some("18.4")

// Typed clinical segment accessors
let obxs: Vec<hl7_v2.ObxSegment> = msg.obxs()
assert obxs.len() == 2u64
assert obxs[1u64].abnormal_flags == ["HH"]

// Canonical lossless round-trip
assert hl7_v2.format_hl7(msg, .Cr) == wire
```

### Automatic HL7 v2.5.1 §2.9 ACK Generator & JSON Bridge

```blood
// Automatically swaps Sending <-> Receiving app/facility, preserves delimiters/version/processing ID,
// builds MSH + MSA (+ ERR on AE/AR/CE/CR)
let ack: hl7_v2.Message = hl7_v2.build_ack(
    msg,
    .AA,
    "ACK-9001",
    "20261230153011",
    .Some("Processed"),
)?
assert ack.msh()?.sending_application == "EMR"
assert ack.msh()?.receiving_application == "LAB_LIS"
assert ack.msa()?.message_control_id == "LAB-9001"

// Compact RFC 8259 JSON via std.json.Writer
let json_str: str = hl7_v2.to_json(msg)
let doc: std.json.Value = std.json.decode<std.json.Value>(json_str)?
assert doc.is_object()
```

### Fluent `MessageBuilder`

```blood
let b: hl7_v2.MessageBuilder = hl7_v2.MessageBuilder.new_msh(hl7_v2.MshHeader {
    sending_application: "EHR",
    sending_facility: "CLINIC",
    receiving_application: "LIS",
    receiving_facility: "CLINIC",
    timestamp: "20261230160000",
    message_code: "ADT",
    trigger_event: "A01",
    control_id: "MSG-100",
})
let _ = b.add_segment("PID")?
b.set_field(1u64, "1")
b.set_component(5u64, 1u64, "DOE")
b.set_component(5u64, 2u64, "JOHN")
b.set_field_null(6u64) // Explicit HL7 delete `""`
let mllp_frame: Vec<u8> = b.build_mllp()
```

## Module & API Overview

| Module | Key Types & Functions |
|---|---|
| `error.blood` | `Hl7Error` (`@derive(Copy, Eq, Show)` + `.format()`) |
| `encoding.blood` | `EncodingChars` (`.standard`, `.standard_v27`, `.is_valid`, `.is_delimiter`, `.field_str`, `.msh2_str`), `parse_encoding_chars_at` *(0-alloc)*, `escape_hl7`, `unescape_hl7`, `unescape_hl7_strict`, `unescape_hl7_bytes`, `Hl7TextToken`, `tokenize_hl7_escapes` |
| `mllp.blood` | `MLLP_START_BLOCK` (`0x0B`), `MLLP_END_BLOCK` (`0x1C`), `MLLP_CR` (`0x0D`), `Span`, `MllpScan`, `next_mllp_frame` *(0-alloc)*, `wrap_mllp`, `wrap_mllp_str`, `wrap_mllp_checked`, `unwrap_mllp` *(0-alloc)*, `split_mllp_frames`, `MshMeta`, `peek_msh_meta` *(0-alloc)* |
| `ast.blood` | `Hl7ValueState` (`Empty`/`ExplicitNull`/`Present`), `Subcomponent`, `Component`, `Repetition`, `Field`, `Segment`, `Message`, `QueryPath`, `parse_query_path`, `Message.get_path`, `Message.get_path_raw`, `Message.get_path_state` |
| `parser.blood` | `ParseOptions` (`.default`, `.strict`), `parse_hl7`, `parse_hl7_bytes`, `parse_hl7_with`, `parse_hl7_bytes_with`, `parse_mllp_message`, `parse_mllp_stream`, `Hl7Batch`, `parse_hl7_batch` |
| `serializer.blood` | `LineEnding` (`Cr`/`CrLf`/`Lf`), `format_hl7`, `format_hl7_bytes`, `format_mllp`, `format_segment`, `format_field`, `format_repetition`, `format_component` |
| `segments.blood` | `Hl7Timestamp` (`.parse`, `.parse_bytes` *(0-alloc)*, `.format`), `is_valid_hl7_timestamp` *(0-alloc)*, `MessageType`, `ExtendedCompositeId` (`CX`), `ExtendedPersonName` (`XPN`), `ExtendedAddress` (`XAD`), `ExtendedTelecom` (`XTN`), `CodedElement` (`CE`/`CWE`), `PersonLocation` (`PL`), `ExtendedCompositeNameId` (`XCN`), `MshSegment`, `PidSegment`, `Pv1Segment`, `ObrSegment`, `ObxSegment`, `MsaSegment`, `ErrSegment` |
| `ack.blood` | `AckCode` (`AA`/`AE`/`AR`/`CA`/`CE`/`CR`), `AckErrorDetail`, `build_ack`, `build_ack_with_err`, `build_ack_mllp` |
| `builder.blood` | `MshHeader`, `MessageBuilder` (`.new_msh`, `.new_msh_with_encoding`, `.add_segment`, `.select_segment`, `.set_field`, `.set_field_null`, `.set_field_raw`, `.set_component`, `.set_rep_component`, `.set_subcomponent`, `.build`, `.build_hl7`, `.build_mllp`), `to_json` |

## Specification Coverage & Known Limitations

| Area | Coverage | Notes |
|---|---|---|
| **HL7 v2.x Delimiters & Escapes** | **100%** | Dynamic `MSH-1`/`MSH-2` (4-char v2.1–v2.6 & 5-char v2.7+ `#` truncation), `\F\`, `\S\`, `\T\`, `\R\`, `\E\`, `\L\`, `\.br\`, `\.sp\`, `\Xdddd\`, `\Cdddd\`, `\Mdddddd\`, `\H\`/`\N\`, formatting & local directives |
| **AST, Null Semantics & Serialization** | **100%** | Lossless round-trip across `\r`/`\r\n`/`\n`, `MSH`/`FHS`/`BHS` special header field rules, empty `""` vs explicit delete `"\"\""`, custom delimiters, and `FHS`/`BHS`/`BTS`/`FTS` batch containers |
| **MLLP Framing & Header Peek** | **100%** | `0x0B ... 0x1C 0x0D` framing, streaming multi-frame & partial-frame scanner, zero-alloc `next_mllp_frame` & `peek_msh_meta` proved under `@budget(max_heap_allocs: 0)` |
| **Clinical Segments & Timestamps** | **Core Set** | Typed accessors for `MSH`, `PID`, `PV1`, `OBR`, `OBX`, `MSA`, `ERR`, plus strict Gregorian `Hl7Timestamp`; arbitrary segments (`AL1`, `DG1`, `ORC`, `NTE`, `EVN`, `Z*`, etc.) remain fully accessible via AST and 1-based query paths |
| **ACK Generator, Builder & JSON** | **100%** | HL7 v2.5.1 §2.9 `AA`/`AE`/`AR`/`CA`/`CE`/`CR` with `MSA` + `ERR`, fluent `MessageBuilder`, and RFC 8259 JSON export via `std.json.Writer` |
| **Character Set Transcoding** | **UTF-8 / ASCII** | `\Cdddd\`/`\Mdddddd\` ISO 2022 escape switches are validated and tokenized (`Hl7TextToken.CharsetSingle`/`CharsetMulti`), without bundled legacy EBCDIC/JIS transcoding tables (deferred to phase 2 if needed) |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `hl7-parser` 0.3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`6410315188055394355`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 91-hl7-v2 Benchmark Workload (HL7 v2.5.1 Clinical Message Parse, Hierarchical AST & Escape Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.599 ms/call | 2.551 ms/call | **Blood 1.60× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 2412 KiB | -21% |
| **Native ELF binary** (stripped release) | 162.5 KiB | 322.7 KiB | -50% |
| **Release build time** (cold) | 2.1s | 5.8s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.089 ms/call | 3.114 ms/call | **Blood 1.01× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 36.7 KiB / **14.3 KiB** | 54.8 KiB / 21.6 KiB | -34% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 26.0 KiB / **12.3 KiB** | 41.5 KiB / 18.8 KiB | -34% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (0.95s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.60× faster natively** (`1.599 ms` vs `2.551 ms`) and **Blood is 1.01× faster in WASM32** (-34% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -21% Peak RSS.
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

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
