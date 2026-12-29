# Data integrity report — v1.1 candidate

## Embedded schema checks

| Check | Result |
|---|---:|
| Variables | 97 |
| Unique names | 97 |
| Section 0 — Patient identification | 6 |
| Section 1 — Clinical history & neoadjuvant therapy | 11 |
| Section 2 — Tumour assessment | 15 |
| Section 3 — Surgery & reconstruction | 17 |
| Section 4 — Histopathology | 28 |
| Section 5 — Adjuvant therapy | 12 |
| Section 6 — Recurrence & follow-up | 8 |
| Categorical mapping sets | 62 |
| Individual value-label mappings | 377 |
| User-defined missing definitions in embedded schema | 0 |

`CLAVIEN_DINDO` has schema type `String`, width 1, and string category codes. The v1.1 form/import/export paths retain its raw string code rather than converting it to numeric.

## Source-file limitation

The authorized project directory did not contain `Tongue DATA_MK_18.12.26 (1).sav`, `Tongue_DATA.csv`, or `Variable_View.xlsx`. Accordingly, the figures above were independently counted in the current embedded schema and match the supplied reference figures, but they are not an independent re-audit against the original files. Original names, ordering, type definitions, formats, labels, and missing-value semantics remain unverified against the source dictionary.

No patient records are embedded in the candidate; its working record array initializes empty. Synthetic values were used in logic checks.

## Export behavior and limitations

- XLSX string cells are emitted as inline literal string cells; schema-numeric values are emitted as numeric cells only when they pass the existing precision check. Synthetic export/import checks passed in the local logic harness.
- Raw Research CSV preserves raw values and is labeled for controlled statistical import; opening it directly in spreadsheet software can still interpret formula-like text.
- Excel-safe CSV is explicitly transformed and prefixes formula-like text after leading whitespace/control characters. It does not change the in-memory dataset. Valid numeric negatives remain unprefixed.
- The candidate no longer writes into an imported workbook. It creates a separate XLSX export, avoiding loss of unrelated workbook sheets and formatting.
- JSON backup import now validates and restores correction-history entries. Client-side history is not tamper-proof.
- SPSS syntax is generated from the embedded schema, but date and syntax compatibility have not been verified in SPSS. No complete SPSS round-trip claim is made.

## Encoding

The HTML contains a UTF-8 charset declaration. Direct UTF-8 code-point inspection found the displayed middle dots and em dashes were correctly encoded in the original; the apparent mojibake was from console decoding. Clinical terms and category labels were not altered.
