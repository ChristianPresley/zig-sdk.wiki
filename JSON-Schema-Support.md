# JSON Schema Support

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.0.1 -->

Tool input and output schemas are JSON Schema 2020-12<sup>[1](#ref-1)</sup>. The SDK validates tool arguments and structured output with its own validator in `src/mcp/schema/validator.zig`. The validator has no regular expression engine, so it evaluates a subset of the vocabulary.

**Applies to:** JSON Schema 2020-12, zig-sdk 0.0.1 (unreleased).

## Supported keywords

- Types: `type` with one name or a list. `integer` accepts `1.0`.
- Values: `enum`, `const`.
- Objects: `properties`, `required`, `additionalProperties`, `propertyNames`, `minProperties`, `maxProperties`, `dependentRequired`, `dependentSchemas`.
- Arrays: `items`, `prefixItems`, `contains`, `minContains`, `maxContains`, `minItems`, `maxItems`, `uniqueItems`.
- Numbers: `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf`.
- Strings: `minLength`, `maxLength`. The length counts code points.
- Logic: `allOf`, `anyOf`, `oneOf`, `not`, `if`, `then`, `else`.
- References: `$ref` to a location in the same document, `$defs`, `$anchor`. Boolean schemas.

Annotations such as `title`, `description`, `default`, `examples`, `format` and `x-*` keys are kept but not evaluated<sup>[2](#ref-2)</sup>.

## Rejected keywords

The server rejects a tool at registration when its schema has one of these keywords:

- `pattern`, `patternProperties`
- `unevaluatedProperties`, `unevaluatedItems`
- `$dynamicRef`, `$dynamicAnchor`, `$recursiveRef`, `$recursiveAnchor`
- `contentEncoding`, `contentMediaType`, `contentSchema`
- `$id` below the root

`Server.Options.allow_unsupported_schema_keywords` accepts them as annotations instead.

A `$ref` to another document is always rejected. The SDK never fetches a schema from the network<sup>[3](#ref-3)</sup>. A `$schema` value other than the 2020-12 dialect is rejected.

## Limits

| Limit | Default | On overflow |
| --- | --- | --- |
| `max_depth` | 32 | The schema is rejected, or the instance is invalid. |
| `max_subschemas` | 4096 | The schema is rejected. |
| `max_ref_hops` | 64 | The instance is invalid. |
| `max_errors` | 32 | The report is truncated. |
| `eval_budget` | 100 000 | The instance is invalid. |

## Derived schemas

`Server.addTool` derives the input schema from the argument struct at compile time. Optional fields are not required. A `pub const json_schema` declaration adds `description` and `x-mcp-header` per field. The derived schema sets `additionalProperties: false`.

## References

1. <a name="ref-1"></a> [JSONSCHEMA-CORE-2020-12](Bibliography#jsonschema-core-2020-12): JSON Schema: A Media Type for Describing JSON Documents.
2. <a name="ref-2"></a> [JSONSCHEMA-VALIDATION-2020-12](Bibliography#jsonschema-validation-2020-12): JSON Schema Validation.
3. <a name="ref-3"></a> [MCP-TOOLS-2026-07-28](Bibliography#mcp-tools-2026-07-28): Tools, the rules for input schemas.
