# Versioning

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

zig-sdk uses semantic versioning with a major version of zero. Each release supports exactly one MCP specification revision<sup>[1](#ref-1)</sup>.

**Applies to:** zig-sdk 0.y.z.

## Rules

- A minor release (`0.y.0`) can change the public API, move to a new MCP specification revision, or move to a new Zig release.
- A patch release (`0.y.z`) contains fixes only.
- Each release supports exactly one MCP specification revision. There is no overlap window.
- Each release pins one Zig version in `build.zig.zon` as `minimum_zig_version`.
- Release tags have the form `vX.Y.Z` and are GPG-signed.

## Steps: move to a new MCP revision

1. Vendor the new schema fixtures under `test/fixtures/` and update `UPSTREAM.zon`.
2. Update `src/mcp/protocol/version.zig`.
3. Update the protocol types until `zig build test census` passes.
4. Update the conformance harness pin in `conformance/README.md`.
5. Record the removed behaviour in `CHANGELOG.md` under "Removed".
6. Make a minor release.

## Consumers

Pin a tag with `zig fetch --save-exact`. The `--save` form rewrites the reference to a commit hash, which is also fine.

## References

1. <a name="ref-1"></a> [MCP-VERSIONING](Bibliography#mcp-versioning): The current protocol version and how revisions are negotiated.
