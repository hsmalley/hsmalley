# TOON (Token-Oriented Object Notation)

Use this document with `AGENTS.md`. When you write TOON, target spec v4.4
(<https://github.com/toon-format/spec>).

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

Use a strict decode to lint the file. Run one of these commands before you
commit or send a file. Both commands target spec v4.4:

```bash
uvx --from toon-format python -c \
  'import sys,toon_format; toon_format.loads(open(sys.argv[1]).read())' file.toon \
  && echo valid
npx @toon-format/cli file.toon > /dev/null && echo valid  # needs Node 24+
```

Correct the line that the error names. Do not use non-strict mode to pass
an invalid file.

## Write

- Generate `[N]` with an encoder. Do not count rows by hand.
- When you prompt a model to output TOON, show one tabular example.
- To format the file, decode it and re-encode it with the same commands.
  Then compare the two files with `diff`.

## Traps

- Use only libraries that state spec v4.4. `toonpy` (PyPI: `toontools`) and
  `toon-parser` are v3.0-era or older. Current decoders accept their
  output, but the decoded data differs. Key folding turns
  `cfg.server.host: x` into one literal dotted key instead of nested keys.
  In TOON, a dot in a key has no structural meaning.
- `toonkit2` is a different format ("Typed Object Oriented Notation") that
  reuses the name TOON.
- Float64-based decoders silently corrupt integers above 2^53. The
  JavaScript reference decoder uses float64. Python `toon_format` keeps
  exact integers. Quote integers above 2^53 that must stay exact. A quoted
  value decodes as a string.
- Strict decode catches decode errors. It does not catch non-canonical
  encoder output. Examples: trailing spaces, a trailing newline, `key[0]:`,
  and `1.5000`. To check the canonical form, use the format step in Write.
