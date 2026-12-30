# Third-Party Notices and Specification References

`hl7_v2` (`github:Blood-Libs/hl7-v2`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. HL7 Version 2.x Messaging Standard (v2.3 / v2.5.1 / v2.7 / v2.8)
- **Reference:** Health Level Seven International (HL7), *HL7 Messaging Standard Version 2.3 / 2.5.1 / 2.7 / 2.8* (<https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185>)
- **Scope:**
  - §2.5.3–§2.5.4: Empty (`""`) vs. explicit delete / HL7 null (`"\"\""`) field and component presence semantics.
  - §2.5.4–§2.6: Dynamic encoding characters read from `MSH-1` and `MSH-2` (field, component, repetition, escape, subcomponent, plus HL7 v2.7+ truncation character `#`), and identical encoding-header handling in `FHS` and `BHS`.
  - §2.7: Complete HL7 escape sequence codec (`\F\`, `\S\`, `\T\`, `\R\`, `\E\`, `\L\`, `\.br\`, `\.sp\`, `\Xdddd...\`, `\Cdddd\`, `\Mdddd\`/`\Mdddddd\`, `\H\`, `\N\`, and formatting/local directives).
  - §2.9: Original and enhanced mode Acknowledgment (`ACK`) generation (`AA`, `AE`, `AR`, `CA`, `CE`, `CR`) with automatic `SendingApp/Facility` ↔ `ReceivingApp/Facility` swapping, `MSA`, and `ERR` (HL7 Table 0008 and Table 0357).
  - §2.10: HL7 Batch Protocol (`FHS`/`BHS`/`BTS`/`FTS`) with independent file, batch, and per-message delimiter scoping and `BTS-1` message count verification.
  - Clinical segments & composite datatypes: `MSH` (`MSG`), `PID` (`CX`, `XPN`, `XAD`, `XTN`), `PV1` (`PL`, `XCN`), `OBR` (`CE`/`CWE`), `OBX`, `MSA`, `ERR`, and strict `DTM`/`TS` timestamps (`YYYY[MM[DD[HH[MM[SS[.SSSS]]]]]][±ZZZZ]`).

### 2. HL7 Version 2 Minimal Lower Layer Protocol (MLLP)
- **Reference:** Health Level Seven International (HL7), *HL7 Version 2 Messaging Standard — Transport Specification: MLLP (Minimal Lower Layer Protocol)*, Release 1 / Release 2
- **Scope:** Wire framing `0x0B <payload> 0x1C 0x0D` (`<VT> ... <FS><CR>`), incremental zero-allocation TCP stream frame scanning (`next_mllp_frame`), single-frame unwrap, multi-frame stream splitting, and embedded control-byte validation.

### 3. RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format
- **Reference:** T. Bray, *The JavaScript Object Notation (JSON) Data Interchange Format*, IETF RFC 8259, December 2017 (<https://datatracker.ietf.org/doc/html/rfc8259>)
- **Scope:** Structured JSON bridge (`to_json`) serialized over Blood's `std.json.Writer`.

## License & Trademarks

This library is licensed under the **MIT License** (see [LICENSE](LICENSE)).

HL7 and Health Level Seven are registered trademarks of Health Level Seven International. This project is an independent clean-room implementation and is not affiliated with or endorsed by Health Level Seven International.
