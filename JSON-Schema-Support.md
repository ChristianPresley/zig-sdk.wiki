# JSON Schema Support

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

Tool input and output schemas are JSON Schema 2020-12<sup>[1](#ref-1)</sup>. The SDK validates tool arguments and structured output with its own validator in `src/mcp/schema/validator.zig`. The validator evaluates a subset of the vocabulary. It has its own regular expression engine for `pattern` and `patternProperties`.

**Applies to:** JSON Schema 2020-12, zig-sdk 0.1.0. The regular expression engine: the zig-sdk release after 0.1.0.

## Supported keywords

- Types: `type` with one name or a list. `integer` accepts `1.0`.
- Values: `enum`, `const`.
- Objects: `properties`, `patternProperties`, `required`, `additionalProperties`, `propertyNames`, `minProperties`, `maxProperties`, `dependentRequired`, `dependentSchemas`.
- Arrays: `items`, `prefixItems`, `contains`, `minContains`, `maxContains`, `minItems`, `maxItems`, `uniqueItems`.
- Numbers: `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf`.
- Strings: `minLength`, `maxLength`, `pattern`. The length counts code points.
- Logic: `allOf`, `anyOf`, `oneOf`, `not`, `if`, `then`, `else`.
- References: `$ref` to a location in the same document, `$defs`, `$anchor`. Boolean schemas.

A property name that `properties` or `patternProperties` matches is not an additional property<sup>[1](#ref-1)</sup>. `propertyNames` can contain a `pattern`.

Annotations such as `title`, `description`, `default`, `examples`, `format` and `x-*` keys stay in the schema, but the validator does not evaluate them<sup>[2](#ref-2)</sup>.

The compiler compiles the target of each local `$ref` at registration. Thus a reference cannot bring an unchecked subschema to the validator.

## Regular expressions

The engine in `src/mcp/schema/regex.zig` reads the ECMA-262 dialect<sup>[4](#ref-4)</sup> that JSON Schema recommends<sup>[2](#ref-2)</sup>. The server compiles each expression one time, when it registers the tool. The compiled schema keeps the program.

The engine compiles a pattern to a Thompson automaton and runs it as a Pike machine<sup>[5](#ref-5)</sup>. It never goes back in the input. The time of one match is linear in the input length multiplied by the program size. Thus a pattern such as `(a*)*b` cannot cause catastrophic run time.

A search has no implicit anchor, so `"pattern": "b"` matches `"abc"`. Use `^` and `$` to match the full string. The engine has no flags. `^` and `$` match only at the start and at the end of the string.

The engine reads the pattern and the input as Unicode code points. It uses the rules of the ECMA-262 `u` flag for escapes. The engine supports these features:

- Literals and the escapes `\t`, `\n`, `\r`, `\f`, `\v`, `\0`, `\cX`, `\xHH`, `\uHHHH`, `\u{H...}` and surrogate pairs.
- The dot. It does not match a line terminator.
- Classes with ranges and negation, and the class escapes `\d`, `\D`, `\w`, `\W`, `\s`, `\S`. `\s` includes the Unicode space separators.
- The assertions `^`, `$`, `\b`, `\B`.
- Groups, named groups, non-capture groups and alternation.
- The quantifiers `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}` and their lazy forms. A lazy quantifier gives the same result as a greedy one, because the engine only tells if a match exists.
- The property escapes `\p{Any}`, `\p{ASCII}` and `\p{ASCII_Hex_Digit}`, and their `\P` forms.

The engine accepts four forms from ECMA-262 Annex B<sup>[4](#ref-4)</sup>. A `{` that does not start a quantifier is a literal. A `}` or a `]` outside a class is a literal. A `-` next to a class escape in a class is a literal, as in `[\w-.]`. An identity escape can escape each code point that is not an ASCII letter or digit.

### Regular expression features that the engine does not support

The server rejects a tool at registration with `error.UnsupportedKeyword` when a pattern uses one of these features:

- Backreferences: `\1` to `\9` and `\k<name>`.
- Lookahead and lookbehind: `(?=`, `(?!`, `(?<=`, `(?<!`.
- Pattern modifiers such as `(?i:x)`.
- Legacy octal escapes such as `\01`.
- Other Unicode property escapes such as `\p{Letter}` or `\p{Script=Greek}`.

`Server.Options.allow_unsupported_schema_keywords` accepts them. Then the validator ignores that `pattern`, and a `patternProperties` entry with that expression matches no property name.

The server always rejects a pattern that is not a valid ECMA-262 expression, or that is larger than the limits. `addTool` then returns `error.InvalidSchema`.

## Rejected keywords

The server rejects a tool at registration with `error.UnsupportedKeyword` when its schema has one of these keywords:

- `unevaluatedProperties`, `unevaluatedItems`
- `$dynamicRef`, `$dynamicAnchor`, `$recursiveRef`, `$recursiveAnchor`
- `contentEncoding`, `contentMediaType`, `contentSchema`
- `$id` below the root

`Server.Options.allow_unsupported_schema_keywords` accepts them as annotations instead.

The compiler always rejects a `$ref` to another document (`error.RemoteRef`). The SDK never fetches a schema from the network<sup>[3](#ref-3)</sup>. The compiler also rejects a `$schema` value other than the 2020-12 dialect (`error.UnsupportedDialect`).

## Limits

| Limit | Default | On overflow |
| --- | --- | --- |
| `max_depth` | 32 | The compiler rejects the schema, or the instance is invalid. |
| `max_subschemas` | 4096 | The compiler rejects the schema. |
| `max_ref_hops` | 64 | The instance is invalid. |
| `max_errors` | 32 | The report stops at the limit. |
| `eval_budget` | 100 000 | The instance is invalid. |
| `max_pattern_bytes` | 4096 | The compiler rejects the schema. |
| `max_regex_states` | 4096 | The compiler rejects the schema. |

`max_regex_states` counts the instructions of one compiled expression. A counted repetition multiplies the size of its operand. The engine also rejects groups in groups deeper than 128 levels.

## Derived schemas

`Server.addTool` derives the input schema from the argument struct at compile time. The schema does not require optional fields. A `pub const json_schema` declaration adds `description`, `x-mcp-header` and `pattern` per field. Only a string field can have a `pattern`, else the compilation fails. The derived schema sets `additionalProperties: false`.

```zig
const Args = struct {
    code: []const u8,
    pub const json_schema = .{
        .fields = .{ .code = .{ .description = "Currency code", .pattern = "^[A-Z]{3}$" } },
    };
};
```

## References

1. <a name="ref-1"></a> [JSONSCHEMA-CORE-2020-12](Bibliography#jsonschema-core-2020-12): "JSON Schema: A Media Type for Describing JSON Documents".
2. <a name="ref-2"></a> [JSONSCHEMA-VALIDATION-2020-12](Bibliography#jsonschema-validation-2020-12): JSON Schema Validation.
3. <a name="ref-3"></a> [MCP-TOOLS-2026-07-28](Bibliography#mcp-tools-2026-07-28): Tools, the rules for input schemas.
4. <a name="ref-4"></a> [ECMA-262-REGEXP](Bibliography#ecma-262-regexp): ECMAScript Language Specification, RegExp objects and Annex B.
5. <a name="ref-5"></a> [COX-REGEXP-VM](Bibliography#cox-regexp-vm): "Regular Expression Matching: the Virtual Machine Approach".
