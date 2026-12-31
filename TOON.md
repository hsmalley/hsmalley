# TOON (Token-Oriented Object Notation)

Use with `AGENTS.md`. Target spec v4.4 (<https://github.com/toon-format/spec>).

## Policy

Write data that only a machine or a model will read in TOON, not in JSON.
This covers data files, fixtures, and payloads that go into a prompt. JSON
syntax costs tokens that no human reads.

## When to use JSON instead

- A tool, a schema, or the harness requires JSON. Tool call arguments are
  always JSON.
- The data has deep nesting or mixed shapes. Compact JSON is then as small
  or smaller.

## Validate

Strict decode is the lint. Run one of these before you commit or send a
file. Both implement spec v4.4:

```bash
npx @toon-format/cli file.toon -o /dev/null && echo valid
uvx --from toon-format python -c \
  'import sys,toon_format; toon_format.loads(open(sys.argv[1]).read())' file.toon \
  && echo valid
```

Fix the line that the error names. Do not use non-strict mode to pass a
bad file.

## Write

- Generate `[N]` with an encoder. Do not count rows by hand.
- When you prompt a model to output TOON, show one tabular example.
- To format, decode and re-encode the file with the same commands, then
  diff.

## Traps

- Use only libraries that state spec v4.4. `toonpy` and `toon-parser`
  target v3.0 and produce files that current decoders reject.
- `toonkit2` is a different format that reuses the name.
- Decoders return floats. Quote integers above 2^53 that must stay exact.
