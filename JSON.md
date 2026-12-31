# JSON (JavaScript Object Notation)

Target Request for Comments (RFC) 8259 (<https://www.rfc-editor.org/rfc/rfc8259>)
for syntax and JSON Schema Draft 2020-12
(<https://json-schema.org/draft/2020-12/release-notes>) for schemas.

## Policy

Write JSON when a tool, a schema, an application-programming interface
(API), or a harness requires it. Tool call arguments are always JSON.
This document covers the wire: tool calls, tool results, API payloads,
and model output.

Do not pretty-print JSON that only a machine or a model reads.
Indentation is tokens no one needs.

## Validate

- Syntax: parse it with any RFC 8259 parser. That checks syntax only.
- Schema: validate against your JSON Schema with a Draft 2020-12
  validator, for example:

```bash
uvx --from check-jsonschema check-jsonschema --schemafile schema.json file.json
```

- Duplicate keys: RFC 8259 permits them, and parsers disagree on which
  value wins. Reject them in validation.
- Model output: trust the parse, not the values. A schema guarantees
  shape, not truth. Check the meaning in code: totals sum, dates
  increase, enums match reality.

## Write for the model's input

- Minify. Use `JSON.stringify(data)` or `json.dumps(data)` with no
  indent argument. Lossless, and far fewer tokens than indented JSON.
- Drop fields that are null or empty in every record, when absence and
  empty mean the same thing. Otherwise keep the field and say so in the
  prompt.
- Send only the fields and rows the task needs. The cheapest token is
  the one you never send.
- Send integers above 2^53 (nanosecond epochs, unsigned 64-bit
  identifiers) as strings, end to end. Every float64 pipeline, including
  JavaScript `JSON.parse`, rounds them.

## Write for the model's output

Use structured outputs (constrained decoding). Supply a JSON Schema and
turn on strict mode. The engine masks invalid tokens, so the output always
parses and always matches the schema. This is an API guarantee, not a
prompt request.

- OpenAI: `response_format` with `type: "json_schema"` and `strict: true`
- Anthropic: structured outputs and strict tool use
- Amazon Web Services (AWS) Bedrock: `outputConfig.textFormat` (Converse)
  or `output_config.format` (InvokeModel, Claude models)
- Self-hosted (vLLM and similar): guided decoding with a grammar file

OpenAI and Anthropic reject schemas that break these rules. Follow them
on every provider:

- Set `additionalProperties: false` on every object.
- List every field in `required`.
- Express an optional field as a nullable union:
  `"type": ["string", "null"]`.
- Tell the model when to return `null`.
- Use `enum` for any field with a fixed value set.

No provider enforces these conventions, but they matter:

- Keep descriptive field names and a one-line `description` on each
  field. The model reads them.
- Put reasoning fields before conclusion fields. Output keys follow
  the order of the schema's properties. A schema that lists `answer`
  before `reasoning` cuts chain-of-thought and lowers accuracy on hard
  tasks.
- Add evidence fields for values that must be checkable. Tie each value
  to a source: a document, a text span, or a tool result.
- Add a status field for values that may be missing or guessed.
- Version the schema in the payload if records outlive deployments.

Strict mode does not fix two failures. Check both on every response:

1. Refusal. The model declines for safety and returns a `refusal` field
   instead of your schema. Branch on it.
2. Truncation. `max_tokens` cuts the output before the JSON closes.
   Check `finish_reason` or `status: incomplete` before parsing.

## Traps

- Strict mode accepts a subset of JSON Schema. OpenAI rejects `allOf`,
  `not`, `if`/`then`/`else`, and `dependentRequired`. Anthropic rejects
  `not`, recursive schemas, and numeric limits such as `minimum`.
  Bedrock limits `allOf`. Check your provider's list before you design
  the schema, and put cross-field rules in code. In the JSONSchemaBench
  paper (<https://arxiv.org/abs/2501.10868>), OpenAI structured outputs
  covered 31% of the GitHub Easy schemas, 22% of GitHub Medium, and 0% of
  GitHub Hard.
- First-call latency. A new schema compiles to a grammar before the
  first request: a delay on OpenAI, up to about 90 seconds on Bedrock.
  Bedrock caches the grammar for 24 hours. Set client timeouts above 120
  seconds, reuse schemas, and expect a changed schema, even a
  `description` edit, to compile again.
- Shape is not truth. Forced schema adherence makes the model fabricate
  when the input lacks the data. Prefer an empty or `null` value with an
  evidence gap over a well-formed guess.
- Some models pretty-print JSON and pay for the whitespace. Others
  already emit one line. Read your model's raw output first. If it
  pretty-prints, add this instruction to the system prompt: "Write the
  JSON minified: one line, no spaces or line breaks outside string
  values." If it already minifies, the instruction only costs tokens.
