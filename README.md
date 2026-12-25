# Zero-Upload JSON / YAML / CSV Converter

Convert between JSON, YAML and CSV entirely in your browser — pretty-print or minify JSON, turn config files into spreadsheets and back, and check data before it goes anywhere near a server. Nothing is uploaded: your data never leaves your device.

**Try it live:** https://freeopensourcetools.com/json-yaml-csv-converter/

## Features

- Input formats: JSON, YAML, CSV (comma, semicolon or tab, auto-detected), or auto-detect from the content
- Output formats: JSON (pretty), JSON (minified), YAML, CSV — with copy, download (correct extension and type) and input/output swap
- CSV: quoted fields, commas and line breaks inside quotes, escaped double quotes, optional header row, duplicate headers de-duplicated, rows wider than the header preserved under generated `column_N` names, blank lines skipped, BOM ignored
- YAML: nested mappings, lists, lists of mappings, plain and quoted scalars, numbers, booleans, null, comments; strings are quoted on output whenever they could be misread (for example `"true"` or `"0123"`)
- Honest YAML limits, named in a clear error rather than producing wrong output: anchors and aliases, merge keys, block scalars, custom tags, multiple documents and tab indentation are not supported
- Nested values converted to CSV are flattened one level into their cell as compact JSON text, with a note saying so; CSV values stay strings, so leading zeros are never corrupted
- Sample data for each format, local file loading (the file is read on your device only), character/line counts, copyable embed snippet with attribution
- 100% client-side: no uploads, no tracking, no external dependencies; works offline once loaded

## Licence

MIT — see [LICENSE](LICENSE). Created by [FreeOpenSourceTools.com](https://freeopensourcetools.com/).
