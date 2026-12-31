# TOON (Token-Oriented Object Notation)

Target spec v4.4 (<https://github.com/toon-format/spec>). TOON encodes
the JSON data model in fewer tokens than JSON.

## Policy

Write data in TOON when only a machine or a model reads it. Do not write
that data in JSON. This rule covers data files, fixtures, and payloads for
prompts. JSON syntax costs tokens that no human reads.

## When to use JSON instead

- A tool, a schema, or the harness requires JSON. Tool call arguments are
  always JSON.
- The data has deep nesting or mixed shapes. Then compact JSON is no
  larger than TOON.

## Validate

Strict decoding is the lint. Run one of these commands before you commit
or send a file. Both commands implement spec v4.4 and default to strict
mode:

```bash
uvx --from toon-format python -c \
  'import sys,toon_format; toon_format.loads(open(sys.argv[1]).read())' file.toon \
  && echo valid
npx @toon-format/cli file.toon > /dev/null && echo valid  # needs Node 24+
```

Correct the line that the error names. Do not use non-strict mode to
pass an invalid file.

## Write

- Generate `[N]` with an encoder. Do not count rows by hand.
- When you prompt a model to output TOON, show one tabular example.
- To check the canonical form, decode the file, encode it again, and
  compare the two files with `diff`. Strict decoding catches syntax
  errors, not non-canonical output such as trailing spaces, `key[0]:`,
  or `1.5000`.

## Traps

- Use only libraries that state spec v4. `toonpy` (PyPI: `toontools`) and
  `toon-parser` (npm) target spec v3.0 or earlier. A v3 encoder may fold
  nested keys into a dotted path: `{cfg: {server: {host: "x"}}}` becomes
  `cfg.server.host: x`. Spec v4 removed key folding, so a current decoder
  reads that line as one literal key, `cfg.server.host`. A dot has no
  structural meaning in TOON v4.
- `toonkit2` is a different format, "Typed Object Oriented Notation", that
  reuses the TOON name.
- Decoders built on JavaScript numbers (float64) silently corrupt
  integers above 2^53. The JavaScript CLI turns `9007199254740993` into
  `9007199254740992`. Python `toon_format` keeps exact integers. Quote
  integers above 2^53 that must stay exact. A quoted value decodes as a
  string.
