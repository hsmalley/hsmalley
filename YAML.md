# YAML (YAML Ain't Markup Language)

Target YAML 1.2 (<https://yaml.org/spec/1.2.2/>). Most parsers, including
PyYAML, apply YAML 1.1 rules by default. See Traps.

## Policy

Write YAML when a human authors it and a human reviews it in git. This
rule covers Kubernetes manifests, Helm values, continuous integration
(CI) pipelines, compose files, and Ansible playbooks. Comments, block
strings, and a hand-editable layout earn their cost there.

Do not write YAML for data that only a machine or a model reads. Use a
compact format such as TOON (Token-Oriented Object Notation) or
minified JSON. YAML is one of the most
token-expensive common formats, and models trip on its indentation and
implicit typing rules.

## When to use something else

- Machine-to-machine payloads, tool results, model output: a compact
  format, not YAML.
- Prose documents: Markdown. YAML is a data format, not a document
  format.
- Flat tables with no nesting: CSV or a database.

## Validate

Lint and parse before you commit. Both steps, always:

```bash
yamllint -d '{extends: default, rules: {line-length: disable}}' file.yaml
python -c 'import sys,yaml; yaml.safe_load(open(sys.argv[1]))' file.yaml \
  && echo parses
```

`yamllint` catches style and duplicate keys. The parse catches structure
errors. Neither catches wrong values. Validate against a schema where
one exists: `kubeconform` for Kubernetes, `check-jsonschema` with a schema
file for anything schema-shaped.

## Write

- Indent with spaces, two per level. Never tabs.
- Use explicit `true` and `false` for booleans, never `yes` and `no`.
- Quote any string a YAML 1.1 parser would read as another type: `no`,
  `yes`, `y`, `n`, `on`, `off`, version numbers (`"1.20"`), and anything
  that looks numeric or null-ish (`"0777"`, `"null"`, `"~"`). One
  unquoted `no` becomes `false` in most parsers. This is the Norway
  problem, and it ships to production regularly.
- Keep one document per file. Avoid `---` multi-document streams unless
  a tool requires them.
- Prefer plain keys over anchors, aliases, and merge keys (`<<`). Every
  reader knows what a key is. Not every reader tracks an anchor.

## Traps

- YAML 1.1 and 1.2 disagree on core types. PyYAML's `safe_load` applies
  1.1 rules: `no` decodes as `false`, `0777` as octal, `0o777` as a
  string, and `1:30` as the number 90. If you need 1.2 semantics, use
  `ruamel.yaml` and say so in the code.
- Never decode untrusted YAML with `yaml.UnsafeLoader` or `yaml.Loader`.
  A `!!python/object/apply:os.system` tag in the input is remote code
  execution. Use `yaml.safe_load()` or `SafeLoader`, always.
- Alias expansion is a denial-of-service attack ("billion laughs"). Bound
  document size and alias depth where untrusted YAML enters.
- Duplicate keys are not an error. Parsers silently keep one value, and
  which one varies. Reject them in validation.
- Tabs in indentation and a `: ` inside an unquoted value look legal but
  fail the parse or read differently across parsers. Lint catches most
  of these.
- Token cost is not a style opinion. Pretty YAML is among the most
  expensive common formats to feed a model. If the reader is a model,
  this is the wrong format.
