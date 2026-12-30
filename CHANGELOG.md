# Changelog

All notable changes to `hl7_v2` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Dynamic Delimiters & Complete HL7 v2.x Escape Codec (`encoding.blood`, `error.blood`):**
  - `EncodingChars` parsed dynamically from `MSH-1`/`MSH-2` (and `FHS`/`BHS`), supporting non-standard delimiters (`MSH#^~\&`) and HL7 v2.7+ truncation character (`#`).
  - Full escape codec (`escape_hl7`, `unescape_hl7`, `unescape_hl7_strict`, `unescape_hl7_bytes`, `tokenize_hl7_escapes`) supporting `\F\`, `\S\`, `\T\`, `\R\`, `\E\`, `\L\`, `\.br\`, `\.sp\`, `\Xdddd...\`, `\Cdddd\`, `\Mdddd\`/`\Mdddddd\`, `\H\`, `\N\`, and formatting/local directives.
- **MLLP Framing & Zero-Allocation Header Peek (`mllp.blood`):**
  - MLLP `0x0B <payload> 0x1C 0x0D` framing (`wrap_mllp`, `wrap_mllp_str`, `wrap_mllp_checked`, `unwrap_mllp`, `split_mllp_frames`, `next_mllp_frame`).
  - Zero-allocation `peek_msh_meta` extracting `EncodingChars`, routing spans, `message_type` (`MSH-9`), `message_code`, `trigger_event`, `control_id` (`MSH-10`), `processing_id` (`MSH-11`), and `version_id` (`MSH-12`).
  - Both `next_mllp_frame`, `unwrap_mllp`, and `peek_msh_meta` verified under `@budget(max_heap_allocs: 0)`.
- **Hierarchical AST, Parser, Batch Envelope & Lossless Serializer (`ast.blood`, `parser.blood`, `serializer.blood`):**
  - Full HL7 hierarchy (`Message -> Segment -> Field -> Repetition -> Component -> Subcomponent`) preserving `MSH-1`/`MSH-2` (and `FHS`/`BHS`) unbroken and distinguishing empty `""` vs explicit delete `"\"\""` (`Hl7ValueState`).
  - Ergonomic 1-based Terser query paths (`SEG[seg_idx]-field(rep).comp.subcomp`), e.g. `PID-5.1`, `OBX[2]-5.1`, `PID-3(1).4.2`.
  - Lenient (`\r`, `\r\n`, `\n`) and strict (`\r` only) parsing modes, MLLP message/stream parsers, structured `FHS`/`BHS`/`BTS`/`FTS` batch parser (`parse_hl7_batch`) with `BTS-1` count verification, and lossless canonical `format_hl7`.
- **Typed Clinical Segments & Strict `Hl7Timestamp` (`segments.blood`):**
  - Typed accessors for `MshSegment`, `PidSegment`, `Pv1Segment`, `ObrSegment`, `ObxSegment`, `MsaSegment`, and `ErrSegment`, with clinical composite datatypes (`MessageType`, `ExtendedCompositeId`, `ExtendedPersonName`, `ExtendedAddress`, `ExtendedTelecom`, `CodedElement`, `PersonLocation`, `ExtendedCompositeNameId`).
  - Strict Gregorian `Hl7Timestamp` (`YYYY[MM[DD[HH[MM[SS[.SSSS]]]]]][±ZZZZ]`) parser/validator/formatter, proved under `@budget(max_heap_allocs: 0)`.
- **Automatic ACK Generator, Fluent Builder & RFC 8259 JSON Bridge (`ack.blood`, `builder.blood`):**
  - HL7 v2.5.1 §2.9 `build_ack` / `build_ack_with_err` / `build_ack_mllp` supporting `AA`/`AE`/`AR`/`CA`/`CE`/`CR`, automatic `Sending` ↔ `Receiving` swapping, delimiter/version preservation, `MSA`, and `ERR`.
  - Fluent `MessageBuilder` (`new_msh`, `new_msh_with_encoding`, `add_segment`, `select_segment`, `set_field`, `set_field_null`, `set_field_raw`, `set_component`, `set_rep_component`, `set_subcomponent`, `build`, `build_hl7`, `build_mllp`).
  - Compact RFC 8259 JSON serializer (`to_json`) over `std.json.Writer`.
- **Verification Suite (`encoding_mllp_tests.blood`, `clinical_messages_tests.blood`, `property_budget_tests.blood`):**
  - 21 tests covering real clinical `ADT^A01`, `ORU^R01`, `ORM^O01`, `ADT^A08`, `FHS`/`BHS`/`BTS`/`FTS` batches, MLLP streaming, ACK generation, JSON bridge validation via `std.json.decode`, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property/fuzz suites.
