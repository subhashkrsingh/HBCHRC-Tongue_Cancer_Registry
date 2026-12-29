# Changelog

## Version 1.1 candidate

- Added the seven approved section labels and initialized navigation from them, fixing the undefined `SECTIONS` startup error.
- Added startup checks for the 97-variable count, unique variable names, and valid section assignments; made progress and import widths use the schema length.
- Kept all clinical codes and variable types, including string-typed `CLAVIEN_DINDO`.
- Added an Excel-safe CSV export that prefixes formula-like text after leading whitespace or controls while leaving valid numeric values, including negative numbers, unchanged. Raw Research CSV remains unchanged and is labeled for controlled SPSS import only.
- Added an SPSS syntax export generated from embedded schema metadata. It emits variable definitions, labels, categorical mappings, levels, and formats; no user-missing commands are emitted because the embedded schema contains none.
- Restored and validated correction history when importing JSON backups.
- Removed direct writes to a connected workbook. Import remains available; XLSX exports are separate files so the source workbook’s sheets and formatting are not overwritten.
- Wrote the candidate as UTF-8. Code-point inspection found the original punctuation was already valid UTF-8; the earlier garbled display came from console decoding, so clinical labels were left unchanged.

The original `HBCHRC_Tongue_Registry.html` was not modified.
