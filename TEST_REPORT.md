# Test report — v1.1 candidate

## Passed checks

- Node syntax check of the executable inline JavaScript.
- Embedded schema parsed: 97 unique variable names, with section counts 6, 11, 15, 17, 28, 12, and 8 (97 total).
- Embedded metadata contains 62 categorical mapping sets and 377 value-label entries.
- `CLAVIEN_DINDO` is string-typed and retained as a string through the synthetic XLSX export/import logic check.
- Logic harness initialized the app with a minimal DOM shim and rendered 97 controls across the seven sections, exactly once per variable.
- Excel-safe CSV logic neutralized formula-like values after a tab or whitespace prefix and preserved a valid negative numeric value.
- JSON backup restoration retained a synthetic correction-history entry.
- Synthetic XLSX writer/reader logic round-tripped variable order, record count, formula-like text as literal text, leading-zero string ID, numeric negative value, date text, Unicode, multiline text, and `CLAVIEN_DINDO` string code. The harness used a local XML DOM shim; this is not a real-browser test.
- Static inspection found no external script or stylesheet dependency. The HTML is self-contained.

## Browser testing limitation

Actual browser runtime testing is **not complete**. Chrome headless attempts failed before producing a DOM; one attempt reported that its GPU process was unusable. Edge headless did not return within the test window. No Playwright or Puppeteer installation was present, and no package was installed. The Node logic harness is not a substitute for opening the file in a browser.

These checks still require manual or working browser automation: local-file startup and console errors; keyboard and form interaction; record review/edit and duplicate prompts; actual downloads; file-picker denial; unsaved-change warning; and offline network monitoring.

## SPSS validation limitation

The `.sps` generator ran in the logic harness, but its output has not been opened in IBM SPSS or a compatible environment. Full SPSS compatibility and date conversion remain unverified.
